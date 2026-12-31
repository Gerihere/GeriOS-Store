# GeriOS and GeriProbe • development tests
For IHU 3.2 only. Unofficial apps have full access to the head unit and can crash or restart it. At your own risk, only while parked. Not affiliated with Volvo or Apple.

| App | Version | State |
|---|---|---|
| GeriOS (0x000000C7) | 0.9.2-video | Video test with smoother drawing, live input rehearsal and a series of tests. **Untested on hardware.** Not a CarPlay receiver. |
| GeriOS, older | 0.9.1-video | Video test. Ran on one XC40 D3 2020, IHU 3.2: 748 x 856 at 30 pictures a second, hardware and software. |
| GeriOS, older | 0.8.2-ui | Interface. Ran on the same unit. |
| GeriProbe (0x000000C8) | 1.1.1 | Read-only diagnostics, new: fingerprints of the CarPlay files in storage. **Untested on hardware.** |
| GeriProbe, older | 1.0.1 | Read-only diagnostics. Ran on the same unit. |

To go back: Homebrew, Installed, Versions. Read [docs/RECOVERY.md](docs/RECOVERY.md) before the first test.

| Document | |
|---|---|
| [ANALYSIS](docs/ANALYSIS.md) | the measurements of 30 December 2026, and why pictures were dropped |
| [HARDWARE](docs/HARDWARE.md) | what is known about the unit, and compatibility |
| [CARPLAY](docs/CARPLAY.md) | what is missing for fullscreen CarPlay, and the ways to it |
| [TEST_REPORT](docs/TEST_REPORT.md) | what is simulated and what is verified on hardware |

Source: `GeriOS-0.9.2-video-source.zip`, `GeriOS-0.9.1-video-source.zip`, `GeriOS-0.8.2-ui-source.zip`, `GeriProbe-1.1.1-source.zip`, `GeriProbe-1.0.1-source.zip`. Checksums: `SHA256SUMS`, to be checked with `sha256sum -c SHA256SUMS`. Terms: `LICENSE` and the notices in each archive.
