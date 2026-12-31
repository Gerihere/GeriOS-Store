# Before the test, and when something goes wrong
0.9.2 has not run on any head unit. Unofficial apps have full access to it and can crash or restart it. You use it at your own risk.

## What to do in the car, about 12 minutes
1. Park. Keep the 12 V supply healthy. Unplug the iPhone. A USB stick in the car. XC40 first; the S60 only after that went well.
2. Update GeriOS in Homebrew. Open it: theme, wallpaper and mode must be as before. If not, stop.
3. Video test, **Test: Series of 7**. Start. It takes three minutes and shows pictures of its own accord. It ends by itself at the first error.
4. **Save to USB.** This report answers most of the open questions.
5. **Test: 5 minutes**, clip 748 x 856 30/s, hardware, queue of 4, input live. Start. Then **Save to USB**.
6. Plug in the iPhone: does the factory CarPlay start as always? Please note it; no report can tell.

To stop while the picture is in full size: tap the picture, then Stop.

## Safe mode
Comes by itself at the next start if the app or the unit went down during a test, or if the radio's decoder was not shut down completely (then both errors are shown). No decoder and no drawing of ours runs then; themes and the USB report still work, and page and report say at which stage it ended. **Save the report first**, then restart the head unit, then "Leave safe mode". Do not repeat the same test.
Switching the car off during a test also leads to safe mode. The page itself is drawn by the unit's Qt in any mode: safe mode cannot protect from a fault there. The app never starts a test by itself and does not start with the car.

## If something goes wrong
| What | Do |
|---|---|
| No picture, or an error | Nothing: the test, and the series, end by themselves. Save the report. |
| Test 7 fails with "pixel buffer" | Expected as possible. The other ways are not affected. Save the report. |
| Wrong colours or stripes in test 7 only | Tap Stop, note it. The picture check looks at what was decoded, not at the screen. |
| "DECODER NOT SHUT DOWN" | **Save to USB.** Leave the app, restart the head unit. Then check that factory CarPlay starts. No further hardware test before the report was looked at. |
| "The decoder does not answer" | Leave the app, restart the head unit. The next start is in safe mode; save the report there. |
| The page is frozen | Home button. If that does not help, restart the head unit the way your car's manual describes. |
| Factory CarPlay does not start afterwards | Restart the head unit. If it still does not, go back to 0.9.1 or 0.8.2 and tell me before any other test. |
| Homebrew cannot be opened | Stop. There is no tested recovery for that case; it needs your bench equipment. |

## Going back
Homebrew: **Installed**, GeriOS, **Versions**: 0.9.1-video (ran on your unit) or 0.8.2-ui (ran on your unit). According to Homebrew's documents the `data` folder stays; all three versions use the same settings file. Going back has **not been tried** on a unit. If it does not work: uninstall GeriOS and put the old `spappstore.json` back; the settings may then be lost. GeriProbe has its own ID and folder and is not touched.
