h1. Planning for the Next Release

This page describes the changes that we are planning to include in the next release.

h2. Proposed Schedule

* Friday, September 16, deadline for new merge requests (including e.g. ALSA fix)
* Friday week, September 23, deadline for approval of merge requests.
** Anything that's still in review on Sept 23 will not be merged for the release. Then we take the RC snapshot.
** Freeze master branch. (Or make a release branch?)
** Run all tests release candidate.
* Friday September 30 - Release 

h2. YES - include these


h2. MAYBE

[[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3876603|Doxygen documentation: Fix Front Page formatting%2C fix broken links%2C link to MinGW build instructions on Wiki]] - Waiting for +1




h2. NO - include in a future release

Hotplug feature.

[[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3719213|Portaudio PulseAudio HostAPI]] This is a very useful new feature. But it has not been tested much. Ross says it could have a big impact if it gets rushed into Linux distros. So let's test it awhile in the nightly snapshot before releasing it as "stable".

Ross says there are some internal changes and refactoring for HotPlug that could go in now without making any API changes.

h2. Already Merged

The release is made directly from master So any changes that are already merged into master will be included.

* Fix for C99 initializers in pa_front.c
* Use Git SHA instead of SVN revision for versionText
* pa_mac_core: fix assert when reading or writing with non-power of 2 channels, now Scarlett 6i6 works
* pa_mac_core: stop stream instead of asserting when device unplugged
* [[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3772573|Correction to WASAPI host API implementation for WinRT platform]]
* Fix for [[url:https://app.assembla.com/spaces/portaudio/tickets/251-callback-hangs-after-upgrading-to-alsa-lib-1-1-2-on-linux/details|callback hangs after upgrading to alsa-lib 1.1.2 on Linux]]
* [[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3848293|Remove Microsoft Copyright Header Files]]
* [[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3829453|pa_mac_core_blocking: fix hang when running stream stopped]]
* [[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3751483|Update PortAudio CMake Support]] - Robert has okayed it, need to get more testers during RC
* [[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3873413|pa_front: bump version to 19.6.0 for release]] - Updated from 19.5 --> 19.6 due to extension added to WASAPI host-API specific


h2. Full List of Changes

Here's the full list of commits since the last stable snapshot:

[[url:https://app.assembla.com/spaces/portaudio/git/compare/portaudio:master%2e..portaudio:pa_stable_v19_20140130_r1919|master:HEAD vs pa_stable_v19_20140130_r1919]]
