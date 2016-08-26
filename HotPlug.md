HotPlug refers to the capability to detect newly connected devices once PortAudio is running, and also to gracefully deal with disconnected devices. We would like to add support for this to PortAudio. Some progress has already been made by David Stuart, Robert Bielik and Ross Bencina.

The feature is discussed in ticket #11:
[https://app.assembla.com/spaces/portaudio/tickets/11-add-callback-api-for-detecting-connection-removal-of-devices/details](https://app.assembla.com/spaces/portaudio/tickets/11-add-callback-api-for-detecting-connection-removal-of-devices/details)

The feature has a work-in-progress implementation on the hotplug branch in SVN:
[https://app.assembla.com/spaces/portaudio/subversion/source/HEAD/portaudio/branches/hotplug](https://app.assembla.com/spaces/portaudio/subversion/source/HEAD/portaudio/branches/hotplug) There is an annotated version of the SVN log for the hot-plug branch here: [HotPlug_SVN_Log](https://app.assembla.com/spaces/portaudio/wiki/HotPlug_SVN_Log).

Current API, from hotplug branch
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

### Summary of code in the hotplug branch

* `portaudio.h` new API
* `pa_hostapi.h` internal rescan interface
* `pa_front.c` implements the 2-phase device list refresh
* `pa_win_ds.c` has a (presumably working) device refresh implementation for DirectSound
* `pa_win_hotplug.c` implements device insertion/removal notifications for Windows using `RegisterDeviceNotificationW` `DEVICE_NOTIFY_ALL_INTERFACE_CLASSES` API. Includes a device cache to track which devices are currently connected (@Robert: not exactly sure why this cache is needed?)
* `patest_update_available_device_list.c` is a simple test of the hotplug API that displays device insertion/removal events, rescans devices, and lists them.

Other files with minor changes 

* `portaudio.def` export new API symbols
* `pa_win_wmme.c` zero function ptrs for no-op device refresh



Random Notes
----------------------

Robert says that WASAPI has its notification mechanism for insertion/removal of WASAPI endpoints (this might be needed for e.g. virtual endpoints which would no show up as devices). Maybe we need to support multiple notifications per platform?

