HotPlug refers to the capability to detect newly connected devices once PortAudio is running, and also to gracefully deal with disconnected devices. We would like to add support for this to PortAudio. Some progress has already been made by David Stuart, Robert Bielik and Ross Bencina.

The feature is discussed in ticket #11:
[https://app.assembla.com/spaces/portaudio/tickets/11-add-callback-api-for-detecting-connection-removal-of-devices/details](https://app.assembla.com/spaces/portaudio/tickets/11-add-callback-api-for-detecting-connection-removal-of-devices/details)

The feature has a work-in-progress implementation on the hotplug branch in SVN:
[https://app.assembla.com/spaces/portaudio/subversion/source/HEAD/portaudio/branches/hotplug](https://app.assembla.com/spaces/portaudio/subversion/source/HEAD/portaudio/branches/hotplug)

Current API, from hotplug branch
------------------------------------------------

The current hotplug API is listed below in full (this was derived from a diff of `portaudio.h` in the hotplug branch.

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

