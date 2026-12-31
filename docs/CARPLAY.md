# Fullscreen CarPlay in GeriOS: what is there, what is missing
30 December 2026. Compared: this source; SensusCarPlay-Source 1.0.18-beta (commit aafaf94, today's newest), read in full where it matters here.
**Not reviewed: the receiver source of GeriOS 0.7/0.8.** It is not in the store repository, nor in its history, nor was it attached; 0.8.2's archive has the interface only. It was made from SensusCarPlay 0.9.0-alpha, so 1.0.18 is the better base in any case. If it holds changes of yours that must be kept, please send it.

Marks: **[H]** your XC40. **[O]** SensusCarPlay's author reports it, from one V90 Cross Country with IHU 3.2; a V60 of 2020 is mentioned for connecting. **[S]** simulated. Nothing of [O] was tried in an XC40.

## Where we stand
| Part | GeriOS 0.9.2 | SensusCarPlay [O] | Left to do |
|---|---|---|---|
| Decoding 748 x 856, 30/s | **works [H]** (0.9.1) | works | nothing |
| Drawing at exactly 748 x 856 | **works [H]** (0.9.1) | works | nothing. With the queue it should also survive groups of pictures [S] |
| Way from "picture came" to the decoder | `src/feed.h`, rehearsed with a clip [S] | works, between two programs | replace the rehearsal by a real sender |
| Connecting, pairing, session | nothing | works by cable | see "The three locks" |
| Touch | taps on our own page [H] | works, two fingers | coordinates 0..747 x 0..855 to the session. Little code. Our area is 1:1, so no scaling |
| Music, prompts | nothing. The package is registered for media sound (priority 0) | works | port `voice.h`, `route.h` |
| Microphone, Siri | nothing | works; Siri while the radio plays is not confirmed | port the microphone part of `voice.h` |
| Phone calls | nothing | works since 0.21 | `lent.h`, `release.h`: the car's Bluetooth must let go of the phone and get it back, also after a crash |
| Steering wheel | nothing | next, previous, play work; Siri button and others open | `wheel.h` reads along in the memory in which the radio's programs call each other |
| Coming and going | safe mode, orderly end of the decoder [H for the normal end] | works; long list of special cases | states, timeouts, giving everything back in order |
| Driver display | nothing, untouched | works | later, own switch, as you decided |

## The three locks
Everything after "connecting" depends on these. None of them is a question of speed or of missing code.

**1. Proof to the iPhone.** An iPhone only talks CarPlay to a device with Apple's authentication chip and certificate. SensusCarPlay asks **the chip that Volvo built into the car**, through the driver `IPD1:` (`src/chip.h`). It copies no key and breaks no protection, and the chip answers as it does for the factory CarPlay. But Apple licensed that chip for Volvo's product, not for ours, and it is the factory's authentication system. That is outside "authentication systems untouched", so it is not in this release.

**2. The door.** The unit's firewall lets nobody in on unknown ports. SensusCarPlay adds rules for its own ports; they vanish when it ends. You approved that for own ports. It also **blocks port 7000**, the factory receiver, so that the phone does not go there. That is still open in your decisions. A way that needs no block, to be tried: the car's own setting for the automatic start of CarPlay, turned off by the driver. It helped a V60 owner to connect [O]; whether it can replace the block is not known.

**3. The factory CarPlay next to us.** While the phone is with us, the factory program shows a connection error after 20 seconds. SensusCarPlay prevents that by **writing into the memory of `DiPO.exe`** (`quiet.h`), and it changes lists in the menu program's memory so that CarPlay stays among the sources (`choice.h`, `fourth.h`). You decided no to both. Without them expect: the error message, CarPlay missing in the list of sources, perhaps a lost tile. Music and touch should not depend on it, but **its documents name nobody who has tried it without them**. The check in `quiet.h` also knows only one version of `DiPO.exe`; yours may be another.

## Ways to go
| Way | Authorised? | Fullscreen | Can we do it? |
|---|---|---|---|
| **A. Licence.** CarPlay and the chips come through Apple's MFi Program | yes, the only one that fully is | yes | Apple says companies and organisations may apply, so not as a private project. Volvo's agreement for the head unit would be needed as well |
| **B. Separate box with its own licensed CarPlay hardware**, GeriOS only shows its picture and sends touch | only if the box itself is licensed; many adapters sold are not, ask the maker for the MFi listing | yes, if it offers 748 x 856 | Decoder, drawing and `feed.h` fit. Open: how the unit reaches the box. A USB device needs a driver for Windows CE; a network connection from the unit outwards may pass the firewall, not tried. Sound through the car still needs `voice.h` |
| **C. Receiver in GeriOS** from SensusCarPlay (GPL, allowed with source) | **no**: neither Apple nor Volvo. The code is lawful to use under its licence; using the car's chip is another matter | yes [O] | The most complete. Needs locks 1 and 2, better with 3 |
| **D. SensusCarPlay beside GeriOS**, unchanged, from its author | as C | yes [O] | Your decision and risk as owner. It would show directly whether your XC40 can do it at all. It does everything listed in the locks, including the writing into `DiPO.exe` and, if left on, the driver display |
| **E. Reading the factory CarPlay's pictures** | touches nothing, only reads | **no**: they are 748 x 480 | Would only be a stretched picture. Not worth it |

I am not a lawyer; this is how the parts work and what their makers say, not advice on what you may do.

**Recommendation.** B is the only way for a private project that leaves everything in the car untouched, and its open question (can the unit reach a box?) can be looked into without a phone. C and D are the ones shown to work, and are open only if you, knowing the above, change your own rule about lock 1. I would not mix the two: first the decision, then the code.

## What I need from you
1. The series and the five-minute report of 0.9.2.
2. Lock 1: may a later version use the car's authentication chip? Until you say otherwise: no.
3. Lock 2: may port 7000 be blocked while GeriOS runs? Until you say otherwise: no.

## Next version, whatever you decide
0.9.3, no phone, nothing of the car touched: touch coordinates over the full picture with a visible mark and their delay in the report; playing a sound from the package through the normal media way, to see whether priority 0 is enough; behaviour when sound, video and the tile change at once. All three are needed for A, B and C.

Sources: Apple, "How the Program Works" (mfi.apple.com/en/how-it-works) and Apple Platform Security, "Verifying accessories"; SensusCarPlay-Source, README, `docs/how-it-works.md` and the files named above.
