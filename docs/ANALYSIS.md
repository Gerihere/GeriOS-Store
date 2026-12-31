# The ten reports of 30 December 2026, and what follows
Marks: **[H]** measured on your XC40 D3 2020, IHU 3.2. **[S]** simulated. **[I]** concluded from both; not measured. **[O]** reported by others.

## What was measured [H]
| Test | Decoded/s | Drawn/s | Refreshes/s | Upload avg/most, ms | Delay avg/most, ms |
|---|---|---|---|---|---|
| 374 x 428, 30/s, software | 30.1 | 29.7 | 59.4 | 3.9 / 21.2 | |
| 374 x 428, 30/s, hardware | 30.1 | **19.8** | 59.8 | 3.6 / 15.4 | 39 / 75 |
| 748 x 856, 30/s, software, preview | 30.1 | 29.8 | 58.8 | 11.9 / 31.3 | |
| 748 x 856, 30/s, software, full size | 30.1 | 29.8 | 58.7 | 12.3 / 22.4 | |
| 748 x 856, 30/s, hardware, full size | 30.1 | 29.8 | 58.9 | 11.9 / 28.0 | 45 / 69 |
| 748 x 856, 60/s, hardware, full size | 60.1 | **29.4** | 58.9 | 12.4 / 24.8 | 32 / 63 |
| the same again | 60.2 | **29.2** | 58.3 | 12.6 / 30.2 | 30 / 51 |
| the same, no Wi-Fi, no USB music | 60.2 | **29.4** | 58.8 | 12.3 / 28.2 | 31 / 56 |

"Refreshes" is how often the app's page was drawn, "delay" is from giving the decoder a picture until it was back. The two GeriProbe files are the same scan, exported twice, two seconds apart.

**Second by second.**
- 60/s: every full second has 28 to 30 pictures and 57 to 60 refreshes, in all three runs. It is not a slow start, not heat, not a slow drift: it is locked to one half.
- 374 x 428 hardware: 19 or 20 pictures in every one of the 19 seconds, with 59 or 60 refreshes. Locked to one third of the refreshes, two thirds of the clip.
- The passed tests lost 4 to 7 pictures each in 20 seconds. In report 03 all 7 fell in seconds 1 to 3, in 05, 06 and 07 some came later, one at a time. In second 2 or 3 of the software tests the page was also drawn less often (54 or 55 a second).
- "Decoder too slow" is 0 in every test. The radio's decoder does 748 x 856 at 60 a second.
- Software at full size takes 30 to 31 ms on average for a picture that lasts 33.3 ms, 52 ms at most. It passes, with next to nothing left. **For CarPlay only the hardware decoder is an option.**
- Memory: during a test the lowest free value is 2 to 16 MB below the start; afterwards it is back to within 1.4 MB. App addresses grow by 64 kB with each hardware test in reports 08 to 10. Over 20 seconds nothing can be said about a leak: five minutes are needed.
- The picture check counts one more than "drawn" in some tests (398/397): a picture that was checked but not yet drawn when the test ended.

**One correction to the summary that came with the reports.** "Zero incorrect pictures" is right for every picture that was checked: those that were drawn. The dropped ones were never looked at.

## Why half of the pictures were dropped at 60/s
0.9.1 has **one** place for a picture between the decoder's thread and Qt's drawing thread. The drawing thread gives it back only after both textures were uploaded, 12.4 ms [H] into a refresh of 16.7 ms. In the 4 ms that are left, the decoder's thread has to notice this (it looks about every 2 to 3 ms) and copy 960 kB out of the decoder's memory. If that takes longer, the next refresh finds nothing, and the one after it finds one picture: exactly every second refresh, whatever else happens on the unit.

Proof in the model [S]: the **unmodified 0.9.1 program** (same bytes as in your car), with the upload time from your report, `tests/reproduce.py`:

| Copying takes | 0 to 2 ms | 3 ms | 4 ms | 5 ms and more | your car |
|---|---|---|---|---|---|
| drawn/s, 60/s clip | 60.0 | 39.9 | 33.3 | **30.0** | **29.4** |

So it is not the decoder, not Wi-Fi, not USB music, and not the drawing itself. The copying time is the one number that 0.9.1 did not measure; 5 ms or more is concluded [I]. 0.9.2 measures it.

## Why the small clip got only 19.8/s
The upload takes 3.6 ms there, so time is not the reason. The model gives your numbers only if the decoder hands out the small pictures **in groups of three**, some milliseconds apart: the first gets the one place, the second waits, the third pushes the second out. Two of three are drawn.

| [S] unmodified 0.9.1, 374 x 428 | drawn/s | delay avg / most |
|---|---|---|
| one at a time | 30.0 | 37 / 38 ms |
| groups of two, 4 ms apart | 30.0 | 40 / 56 |
| groups of three, at the same instant | 10.3 | 39 / 72 |
| **groups of three, 2 to 4 ms apart** | **20.2 to 20.5** | **40 / 70 to 72** |
| your car [H] | **19.8** | **39 / 75** |

Rate, average delay and longest delay fit together only in that line [I]. *Why* the decoder does this for the small size is not known; it has three output buffers, which is a hint and no more. 0.9.2 counts the groups.

## What 0.9.2 does
1. **Queue of 4** (new, the normal way): four places. The next picture is copied while the one before is uploaded; a group of three finds room. Taken in order, at the clip's pace.
2. No picture gets old in it: if in six pictures there was always one left over, so many are left out.
3. **Three pairs of textures in turn**, so that none is written while the graphics chip may still draw with it. PowerVR's maker describes that case as one that costs time.
4. **As in 0.9.1**: the old way, for comparison in the same session.
5. **Queue, pixel buffer**: the same through an OpenGL ES 3 pixel buffer and textures of a fixed kind. According to the maker's guide the transfer then starts by itself; whether that shortens the 12 ms on this old driver is open.
6. Every report says where the time goes: Qt's page, our part, the wait for the screen, brightness, colour, copying, groups, waiting pictures, age.

| [S] same assumed times | as in 0.9.1 | queue of 4 |
|---|---|---|
| 60/s, full size | 30.0 | 60.0 |
| 30/s, full size | 30.0 | 30.0 |
| 30/s, small, groups of 3 | 20.1 | 30.0 |

**Do not expect 60 in the car.** The model knows no other work. In your car a refresh with an upload has only about 4 ms to spare, single uploads took 25 to 30 ms, and with the queue *every* refresh carries one. My expectation is somewhere between 45 and 58 a second [I]; the series will tell. If uploads stay the limit, the next step would be a second OpenGL context that uploads on its own thread. That is riskier on this driver and is **not worth doing now**, because:

**CarPlay does not need 60.** The receiver that works in another car asks the iPhone for 30 pictures a second at most (`maxFPS` 30 in SensusCarPlay's `src/session.h`). What counts is 30/s that never stumbles, in groups or not. That is what the queue is for. SensusCarPlay's own drawing code has the same single place, so a later receiver gains from this too.

## What to look at in the next report
| Line | Tells |
|---|---|
| test 1 against 2 | is the small clip at 30 now? Test 1 must show about 19.8 again, or the session is not comparable |
| "pictures found together", "apart" | are there really groups of three? |
| "copying" | is it really 5 ms or more? |
| test 4 (live) "age of a picture" | the delay that a finger on the map would feel, without phone and cable |
| test 5 against 6 and 7 | 60/s: old, queue, pixel buffer |
| "then until shown" | how much of a refresh is left over |

Sources: Imagination, "Uploading Textures into PBOs" and "Texture Uploading" (docs.imgtec.com); SensusCarPlay-Source, commit aafaf94.
