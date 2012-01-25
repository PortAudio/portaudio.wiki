h1. Current Status of PortAudio Tests

Here are the results of the PortAudio Test Suite on various platforms. Please see the [[TestPlan |Test Plan]].

The core Test Suite consists of the following tests. They are placed in the "bin" directory when built using 'make':

* paloopback
* paqa_errs
* patest_multi_sine
* patest_leftright
* patest_record
* patest_stop_playout
* patest_wire
* patest_write_sine

h2. Last Result by Platform

For status, please use:
* "pass" if all tests pass.
* "FAIL" if any tests fail. List failing tests. Assume any test not listed has passed.

When you add a test result, please copy the old result to an Archive table below.

|_. OS |_. Device |_. API |_. Status |_. Failures |_. Test Date |_. Revision |_. Tester  |
| Mac 10.6 | Built-In | Core Audio | FAIL | pops in paloopback | 2011-02-26 | 1609 | Phil Burk |
| Mac 10.6 | Firewire | Core Audio | ? |  |  |  |  |
| Linux | Built-In | ALSA | FAIL | massive pops in paloopback, missing blip in patest_stop_playout | 2011-03-02 | 1626 | Phil Burk |
| Linux | USB | ALSA | ? |  |  |  |  |
| Linux | Firewire | ALSA | ? |  |  |  |  |
| Windows XP | Built-In | WMME | ? |  |  |  |  |
| Windows XP | USB | ASIO | ? |  |  |  |  |
| Windows XP | Firewire | ASIO | ? |  |  |  |  |
| Windows 7 | Built-In | WMME | ? |  |  |  |  |
| Windows 7 | USB | ASIO | ? |  |  |  |  |
| Windows 7 | Firewire | ASIO | ? |  |  |  |  |

h2. Archive of Test Results

Please put newest results first.

h3. Macintosh

|_. OS |_. Device |_. API |_. Status |_. Failures |_. Test Date |_. Revision |_. Tester  |


h3. Unix

|_. OS |_. Device |_. API |_. Status |_. Failures |_. Test Date |_. Revision |_. Tester  |
| Linux | Built-In | ALSA | FAIL | massive pops in paloopback, missing blip in patest_stop_playout | 2011-03-02 | 1626 | Phil Burk |

h3. Windows

|_. OS |_. Device |_. API |_. Status |_. Failures |_. Test Date |_. Revision |_. Tester  |
