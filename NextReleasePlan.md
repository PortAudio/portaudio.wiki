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

[[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3881793|Document API Version Availability (e.g. `Available as of 19.5.0`).]] - Waiting for +1
[[url:https://app.assembla.com/spaces/portaudio/git/merge_requests/3876603|Doxygen documentation: Fix Front Page formatting%2C fix broken links%2C link to MinGW build instructions on Wiki]] - Waiting for +1


h2. MAYBE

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


h2. API/ABI Changes in This Release

h3. Changes to portaudio.h

There were no changes to existing `portaudio.h` API/ABI in this release. The API was extended as follows:

Prior to March 3, 2015, `Pa_GetVersion()` always returned 1899 in the `V19` version of PortAudio. 

On March 3, 2015, enhanced version retrieval APIs were added to `portaudio.h`:

* `Pa_GetVersion()` now returns a useful number, e.g. 0x00130501 for 19.5.1
* added `paMakeVersionNumber` macro for comparing to `int` version returned by `Pa_GetVersion()`
* added `PaVersionInfo` struct with version major, minor, subminor, versionControlRevision, versionText
* added `Pa_GetVersionInfo()` gets `PaVersionInfo` struct
* `Pa_GetVersionText()` is deprecated; use `Pa_GetVersionInfo()->versionText`

On March 3, 2015, the version number was set to 19.5.0. (5 was chosen to reflect that there were 4 prior V19 stable snapshots.)

This new release has version number 19.6.0.

The Host-API-specific structures for WDM/KS and WASAPI were altered in this release. This is an ABI change. Client code depending on these particular host-API-specific APIs will need to be recompiled and linked against a compatible PortAudio version. See below.

h3. Changes to WDM/KS Host-API-specific Struct in pa_win_wdmks.h

* Added `flags` and `channelMask` fields to `PaWinWDMKSInfo`. [[url:https://app.assembla.com/spaces/portaudio/git/commits/4aa340a57e98e1bfd7f3ab1449226de76ed8f9aa|4aa340a57e]]

These changes were made on April 9, 2014. At that time `Pa_GetVersion()` returned 1899. The changes are present when the version number is 19.5.0 or greater.

Forward/backward compatibility: The implementation checks the `size` field of `PaWinWDMKSInfo`. The old version will reject new structs, and the new version will reject old structs. In both cases `paIncompatibleHostApiSpecificStreamInfo` is the error returned.


h3. Changes to WASAPI Host-API-specific Struct pa_win_wasapi.h

* Added `streamCategory` and `streamOption` to `PaWasapiStreamInfo` [[url:https://app.assembla.com/spaces/portaudio/git/commits/4e194eaecfab9c5ca01a90602e5ddd3baf1f4e5c|4e194eaecf]]

These changes were made on October 19, 2015. At that time `Pa_GetVersion()` returned 19.5.0. The changes are present when the version number is 19.6.0 or greater.

Forward/backward compatibility: The implementation checks the `size` field of `PaWasapiStreamInfo`. The old version will reject new structs, and the new version will reject old structs. In both cases `paIncompatibleHostApiSpecificStreamInfo` is the error returned.


h2. Full List of Changes

Here's the full list of commits since the last stable snapshot:

[[url:https://app.assembla.com/spaces/portaudio/git/compare/portaudio:master%2e..portaudio:pa_stable_v19_20140130_r1919|master:HEAD vs pa_stable_v19_20140130_r1919]]
