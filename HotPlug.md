HotPlug refers to the capability to detect newly connected devices once PortAudio is running, and also to gracefully deal with disconnected devices. We would like to add support for this to PortAudio. Some progress has already been made by David Stuart, Robert Bielik and Ross Bencina.

The feature is discussed in ticket #11:
[https://app.assembla.com/spaces/portaudio/tickets/11-add-callback-api-for-detecting-connection-removal-of-devices/details](https://app.assembla.com/spaces/portaudio/tickets/11-add-callback-api-for-detecting-connection-removal-of-devices/details)

The feature has a work-in-progress implementation on the hotplug branch in SVN:
[https://app.assembla.com/spaces/portaudio/subversion/source/HEAD/portaudio/branches/hotplug](https://app.assembla.com/spaces/portaudio/subversion/source/HEAD/portaudio/branches/hotplug) There is an annotated version of the SVN log for the hot-plug branch here: [HotPlug_SVN_Log](https://app.assembla.com/spaces/portaudio/wiki/HotPlug_SVN_Log).


API Design
-----------------

Key requirement: the new hotplug feature should be transparent to existing clients that don’t directly use the hotplug API.

### API Invariants

Prior to calling Pa_UpdateAvailableDeviceList():

* There no observable changes are made to the PA device list.
* Opening a disconnected device results in a "device unavailable" error
* Opening the specified device actually opens that device (not some other device). i.e. not only is the PA device list stable, but the PA device indices should reliably map to unchanging native devices, even if native devices are connected and disconnected. [note: this may not be the case in some host APIs right now.]

During/after calling Pa_UpdateAvailableDeviceList():

* Open streams are unaffected by hotplug. Audio is not interrupted (unless a device associated device with the stream is disconnected). Open stream handles remain valid and must be closed by the client.
* The device list is updated with the currently connected devices (similar to calling Pa_Initialize())
* No device notifications are dropped during refresh. (I.e. if devices are inserted/removed during refresh an additional notification may be received after Pa_UpdateAvailableDeviceList() returns).
* (?) DeviceInfo pointers for disconnected devices become invalid 

Unclear:

* There may be scope for a notification race around Pa_Initialize. Possibly allow for setting the connection notification callback prior to calling Pa_Initialize


Current API, From Hotplug Branch
------------------------------------------------

### Public API

The public hotplug API is listed below in full (this was derived from a diff of `portaudio.h` in the hotplug branch.

`Pa_Initialize()` is extended with the following information:

```
 @note The device list returned by Pa_GetDeviceCount() et al. is frozen 
 at the time Pa_Initialize() is called, and not updated dynamically, even if 
 hardware devices (e.g. USB or firewire devices) are connected or disconnected 
 during the course of the program's lifetime. If it is required to re-scan the 
 list of devices, one must call Pa_UpdateAvailableDeviceList() or, completely
 uninitialize PortAudio using Pa_Terminate(), and then reinitialize it by calling
 Pa_Initialize().
```

A new `Pa_UpdateAvailableDeviceList()` function is added (could be renamed `Pa_RefreshDeviceList()`):

```
/** Update the list of available devices to match currently available hardware devices.
 PortAudio's list of available devices is usually frozen at the time Pa_Initialize() is 
 called. Pa_UpdateAvailableDeviceList() may be called to refresh PortAudio's list
 of available devices at any time while PortAudio is initialized.

 @note Open streams will not be affected by calls to this function, but
 any previously returned PaDeviceInfo pointers are invalidated once this
 function is called.

 @return an error code indicating whether the device refresh was successful.
 */
PaError Pa_UpdateAvailableDeviceList( void );
```

It is possible to register a callback that is called when devices are inserted and/or removed:

```
typedef void PaDevicesChangedCallback( void *userData );

PaError Pa_SetDevicesChangedCallback( void *userData, PaDevicesChangedCallback* devicesChangedCallback ); 
```

### Internal Host API Interface

This is the interface that each host API implementation must implement in order to support hot-plug. Three methods are added to `PaUtilHostApiRepresentation` which is defined in `pa_hostapi.h`. The interface involves 3 methods: `ScanDeviceInfos`, `CommitDeviceInfos`, `DisposeDeviceInfos`. `pa_front.c` calls these methods to update the device list using a two-phase approach. It first rescans all of the host APIs, if this succeeds then it calls CommitDeviceInfos to "install" the new device infos.

```
   /**
     Collect current native device information and compute a new device count.
     This method should not result in the host API making any changes to its 
     internal data structures, instead it is the first step in a two-stage commit 
     process which will be completed only if all host API scans return with no errors.

     Some time later the caller will either (1) pass scanResults and newDeviceCount
     to CommitDeviceInfos() to complete the transaction, or (2) pass scanResults 
     and newDeviceCount to DisposeDeviceInfos() to abort the transaction.
     */
    PaError (*ScanDeviceInfos)( struct PaUtilHostApiRepresentation *hostApi, PaHostApiIndex index, void **scanResults, int *newDeviceCount );

    /**
     Replace the previous device information with the device information
     passed in as an argument via scanResults. This is the second/final stage of 
     the two-stage transaction required for updating the available device information.
     This function should free any resources associated with the previous device 
     information.
     @FIXME: this function should probably not return an error code as it should not be 
     permitted to fail.
     */
    PaError (*CommitDeviceInfos)( struct PaUtilHostApiRepresentation *hostApi, PaHostApiIndex index, void *scanResults, int deviceCount );

    /**
     Free device information previously returned by ScanDeviceInfos(). This function
     will be called in cases where the update available device info transaction 
     failed for some reason.
     */
    PaError (*DisposeDeviceInfos)( struct PaUtilHostApiRepresentation *hostApi, void *scanResults, int deviceCount );
```

### Summary Source Changes in Hotplug Branch

* `portaudio.h` new API
* `pa_hostapi.h` internal rescan interface
* `pa_front.c` implements the 2-phase device list refresh
* `pa_win_ds.c` has a (presumably working) device refresh implementation for DirectSound
* `pa_win_hotplug.c` implements device insertion/removal notifications for Windows using `RegisterDeviceNotificationW` `DEVICE_NOTIFY_ALL_INTERFACE_CLASSES` API. Includes a device cache to track which devices are currently connected (@Robert: not exactly sure why this cache is needed?)
* `patest_update_available_device_list.c` is a simple test of the hotplug API that displays device insertion/removal events, rescans devices, and lists them.

Other files with minor changes 

* `portaudio.def` export new API symbols
* `pa_win_wmme.c` zero function ptrs for no-op device refresh



Proposed Changes/Additions to Hotplug Branch
-----------------

(Updated August 27, 2016)

### Add “connectionId” Field to PaDeviceInfo. 

A “connection id” is an integer id that uniquely identifies a device, so long as the device is plugged in and PortAudio is initialized. Its purpose is to identify (correlate) devices across calls to Pa_UpdateAvailableDeviceList().

```
typedef struct {
...
    unsigned long connectionId;
} PaDeviceInfo;
```

connectionIds are unique and not reused (until PA is terminated). Disconnecting and reconnecting a device results in a new connectionId. If a device is not disconnected, it should retain the same connectionId across calls to Pa_UpdateAvailableDeviceList(). There may be corner-cases where there is no programmatic way to implement this behavior -- we will have to finish the implementations to learn this.

Use case: 5 duplicate USB microphones (all with the same name, indistinguishable except for their PA device index and connectionId), use connectionId to correlate individual devices across device list refresh. Disconnect one device, others retain their connectionIds. (Host API implementations will need to use low-level knowledge such as USB connection paths to implement this).

N.B.: connectionId is considered orthogonal to the “persistent device identifiers” concept discussed below.

Alternative names: monotonic device id, hotplug seed, device locator, insert id, session id

### Remove Error Return From CommitDeviceInfos/DisposeDeviceInfos Internal Interface.

These internal functions should be coded in such a way that the never fail. Returning an error code probably doesn’t make sense.


Open Questions
-----------------

Device disconnection may require async error reporting, or at least an async “error” state, which is not currently implemented. A Pa_GetStreamError() function could query why a stream failed (e.g. due to disconnection). This is bound up with adding an error state to the stream state machine. (Ross to move documentation for stream state machine into the main documentation.)

After device list refresh, what happens to PaDeviceInfo structs that reference disconnected devices?

Review names for functions and fields. (Do this once we’re happy with the API). E.g. Pa_UpdateAvailableDeviceList → Pa_UpdateDeviceList or Pa_RefreshDeviceList.

Evan proposed a Pa_GetDeviceError function to probe for whether a device is still connected (Returns PaNoError if the device appears healthy, or an error code if some kind of problem (such as disconnected state) is identified.). It’s unclear whether this is usefully implementable. To be explored. (Note that you can already track device insertion/removal events and call refresh if you want to know whether a device is still connected).

Do we want a way to poll for device changes in addition to the callback? (Wouldn’t be hard to implement with a couple of atomic counters).

Robert pointed out that WASAPI has its own notification mechanism  for insertion/removal of WASAPI endpoints (this might be needed for e.g. virtual endpoints which would no show up as devices).. Therefore we may need to support per-API notification engines. (Right now we assume there is only one per platform.) Not sure which other APIs have their notification mechanisms.

Evan proposed having an API to map between device indexes and connectionIds. Although this is possible, it could be implemented by the client as a simple search over device info structures (PA would have to implement it that way). This could be added later, and doesn’t seem worth adding until connectionId API has been implemented/proven.

Sqweek raised the issue of “Default output device” transparently switching between headphone and speakers when headphones are plugged in. It’s not entirely clear whether this conflicts with our goal of hotplug not messing with open streams. Ross thinks this is a detail for individual host APIs to deal with.


Rejected Options
-------------------------

### Rejected Alternatives to connectionId

* Monotonic device list (devices are added, but never removed)
* Use device name (not unique enough for “5 duplicate headsets” use-case)
* Use PaDeviceInfo pointer to uniquely identify connection (probably not good if we allow for reallocating device ptrs, i.e. suffers from ABA problem)


---

Related Features That Will Not Be Implemented As Part of HotPlug
-----------------------------------------------------------

### Add Persistent Device Identifiers to PaDeviceInfo
(“Persistent” here means across Pa_Initailize()/Pa_Terminate(), across application invocations, and/or across reboots).
Possibly add two opaque string fields to PaDeviceInfo:

* persistentDeviceDescriptor (e.g. Maybe a GUID or combination of USB vendorId, productId and serial number. Fallback would be the device name string.)
* deviceConnectionPath (e.g. a string representing the path of the device from the root USB hub. Fallback would be an empty string)

When combined with the host API ID, the persistentDeviceDescriptor  and deviceConnectionPath  could be used to persistently identify audio devices, whether they were connected to the same hardware port, or a different port. This covers both the use-case of storing a reference to a device irrespective of how it is connected (just use persistentDeviceDescriptor to identify the device) or storing references to multiple identical devices that are connected to different ports (use a combination of persistentDeviceDescriptor, deviceConnectionPath). Although the fields may reference host-api neutral hardware identifiers, they should be treated as blobs and couldn’t necessarily be used to correlate hardware devices across multiple host APIs.

Although it is not proposed to implement this feature in the public API, similar mechanisms may be needed internally to ensure that session ids for existing devices are stable -- especially when multiple devices with the same name are present.

### Select Which Host APIs to Initialize, Allow Initializing/Terminating Specific host APIs While PA is Running.

The following ticket covers selecting which host API to initialize:
[https://app.assembla.com/spaces/portaudio/tickets/10](https://app.assembla.com/spaces/portaudio/tickets/10)

Initializing/terminating host APIs while PA is active overlaps with hotplug in so far as it causes the global device list to change. It’s unclear whether there would be a big impact here. There might be some tweaks required for host APIs that share common underlying code (e.g. COM initialization.)

