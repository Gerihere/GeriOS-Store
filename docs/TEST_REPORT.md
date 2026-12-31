# GeriOS 0.9.2-video: test report, 30 December 2026, corrected build of 31 December
**Nothing in 0.9.2 has run on a head unit.** "Simulated" shows that the program does what we intend; it does not show how your unit answers.

## Verified on hardware: XC40 D3 2020, IHU 3.2, earlier versions
| What | Source |
|---|---|
| 0.8.2: starts, full view, touch, themes, wallpapers, settings stay | your report of 28 December |
| GeriProbe 1.0.1: scan and USB report | reports 01, 02 of 30 December |
| 0.9.1: pictures decoded and drawn at 748 x 856, 30 a second, software and hardware; decoder closed without error 7 of 7 times; every picture that was drawn was right | reports 03 to 10 |
| 0.9.1: 60/s decoded, 29.2 to 29.4 drawn; small hardware clip 19.8 of 30 | reports 04, 08, 09, 10 |

**Not verified on hardware:** the queue, the pixel buffer, live input, the series, the new time measurements, five minutes, updating from 0.9.1, going back, factory CarPlay after a test.

## Simulated or tested on a PC
| Test | Real | Stand-in | Result |
|---|---|---|---|
| `tests/test_arm.py`: the GeriOS.exe of the package in an ARM emulator | our whole program, software decoder | Windows CE, Qt, OpenGL, USB, the radio's decoder | 177 of 177 (all 139 of 0.9.1, one adapted, and 38 new) |
| `tests/reproduce.py` | the published 0.9.1 program | the same, with the times of your reports | gives your 29.4, 29.8 and 19.8 |
| `tests/compare.py` | this program | the same | `docs/ANALYSIS.md` |
| `tests/threads.sh`: hand-overs between threads | `decoder.h`, `feed.h` | a PC with real threads; thread, address and undefined-behaviour checkers | ok, about 60000 pictures each way |
| `tests/gl.sh`: our drawing on OpenGL ES 3 | shaders, textures, pixel buffer, place on the screen | Mesa, not PowerVR | 3 clips in 3 ways |
| `preview.py --test` | our page | Qt 6, numbers invented | 20 of 20 |
| `tests/qml51.py` | our page | list of what Qt 5.1 has | ok |
| `tests/settings.cpp` | settings file of 0.8.2, unchanged code | a pretended disk | ok |
| Homebrew `repo-tool.py check` | catalogue and four packages | not the Store on the unit | ok |
| 0.9.1 built again from its published source | | | the same bytes as the published package |
| 0.9.2 built from its source archive in another folder | | | the same bytes |

**Five minutes, simulated:** 748 x 856, hardware way, 9001 pictures bit for bit, none dropped, no memory lost, decoder closed. The emulator has no heat, no other programs and no real decoder: this does not replace the five minutes in the car.

## Limits you should know
- The times in the emulator are chosen, not found: upload from your reports, copying (5 ms) and the groups of three so that 0.9.1 gives your numbers.
- PCs order memory more strictly than ARM processors. That the hand-over between threads is right on four ARM cores rests on the marks in the code and on reading it.
- The unevenness of the live input is invented. No phone was measured.
- The picture check reads decoded pictures. A fault of the graphics driver on the way to the screen is for your eyes.

## Found and fixed while making 0.9.2
1. A clock of the new report ran backwards (4294967295 us) when read before the drawing had begun.
2. With a screen that cannot keep up, pictures got 113 ms old in the queue; now 90 ms, and 70 instead of 91 ms with live input at 60/s.
3. The first version of the thread test let only a few pictures through and would have shown nothing.

4. 31 December, found by an independent ChatGPT review: when the decoder ran but nothing was drawn, the series reported NO PICTURE and still went on to the next test, which opened the radio's decoder again. Confirmed on the first build (second decoder session 2.5 s later), corrected with the reviewer's patch: one session, then the end. Right but slow pictures still let the series go on.

## Files
The first build of 0.9.2 (GeriOS.exe dc9a72a7..., package 7e05196d...) was never published. Please delete it.

    GeriOS.exe                  2bfc834e12b2f11ba5a4cb9a5306e661bf0ff52a739496644b3f7a6a3201064a
    0x000000C7-0.9.2-video.zip  83f5bf498e3f626c643e7fb8ba638f3b1a50eadd358246c5fa5df9a7475ab46f
The other packages and sources are byte for byte those of the repository; all checksums are in the repository's `SHA256SUMS`.
