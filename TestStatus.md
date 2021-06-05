# Current Status of PortAudio Tests

Here are the results of the PortAudio Test Suite on various platforms. Please see the [[Test Plan|TestPlan ]].

The core Test Suite consists of the following tests. They are placed in the "bin" directory when built using 'make':

* paloopback
* paqa_errs
* patest_multi_sine
* patest_leftright
* paex_record
* patest_stop_playout
* patest_wire
* paex_write_sine

## Last Result by Platform

For status, please use:
* "pass" if all tests pass.
* "FAIL" if any tests fail. List failing tests. Assume any test not listed has passed.

When you add a test result, please copy the old result to an Archive table below.

| OS | Device | API | Status | Failures | Test Date | Revision | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Mac 11.2.3 | Headphones | Core Audio | FAIL | paex_record invalid channels | 2021-06-05 | 19.7.0 | Phil Burk |
| Linux | Built-In | ALSA | FAIL | massive pops in paloopback, missing blip in patest_stop_playout | 2011-03-02 | 1626 | Phil Burk |
| Linux | USB | ALSA | ? |  |  |  |  |
| Linux | Firewire | ALSA | ? |  |  |  |  |
| Windows XP | Built-In | WMME | ? |  |  |  |  |
| Windows XP | USB | ASIO | ? |  |  |  |  |
| Windows XP | Firewire | ASIO | ? |  |  |  |  |
| Windows 7 | Built-In | WMME | ? |  |  |  |  |
| Windows 7 | USB | ASIO | ? |  |  |  |  |
| Windows 7 | Firewire | ASIO | ? |  |  |  |  |

## Archive of Test Results

Please put newest results first.

### Macintosh

| OS | Device | API | Status | Failures | Test Date | Revision | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Mac 10.6 | Built-In | Core Audio | FAIL | pops in paloopback | 2011-02-26 | 1609 | Phil Burk |

### Unix

| OS | Device | API | Status | Failures | Test Date | Revision | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Linux | Built-In | ALSA | FAIL | massive pops in paloopback, missing blip in patest_stop_playout | 2011-03-02 | 1626 | Phil Burk |

### Windows

| OS | Device | API | Status | Failures | Test Date | Revision | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- |
