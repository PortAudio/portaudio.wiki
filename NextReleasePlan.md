h1. Planning for the Next Release

This page describes the changes that we are planning to include in the next release.

Note that the release is made directly from master So any changes that are already merged into master will be included.

h2. YES - include these

[[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3772573|Correction to WASAPI host API implementation for WinRT platform]] - needs response from Dmitry

[[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3752003|pa_mac_core_blocking: fix hang when running stream stopped]] - needs Ross' approval

Fix for [[url:https://app.assembla.com/spaces/portaudio/tickets/251-callback-hangs-after-upgrading-to-alsa-lib-1-1-2-on-linux/details|callback hangs after upgrading to alsa-lib 1.1.2 on Linux]] - tested, needs Git MergeRequest

h2. MAYBE

Ross says there are some internal changes and refactoring for HotPlug that could go in now without making any API changes.

[[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3751483|Update PortAudio CMake Support]] - needs testing and review

[[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3719213|Portaudio PulseAudio HostAPI]] This is a very useful new feature. But it has not been tested much.

h2. NO - include in a future release

Hotplug feature.

h2. Already Merged

These are included in the release:

* Fix for C99 initializers in pa_front.c
* Use Git SHA instead of SVN revision for versionText
* pa_mac_core: fix assert when reading or writing with non-power of 2 channels, now Scarlett 6i6 works
* pa_mac_core: stop stream instead of asserting when device unplugged

