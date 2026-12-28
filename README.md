# GeriOS 0.8.2-ui • development test
For IHU 3.2 only. Untested on hardware. Supersedes the 0.8.0-dev catalogue entry. Same app ID C7, version code 10. It will not coexist with another app with that ID.

This build is for testing the GeriOS interface. Tap the tile to request full screen. Tap the three rows to cycle the theme, wallpaper and day/night mode. The app saves its preferences in its own data folder. Close via Sensus Home and reopen to check persistence. No CarPlay receiver, vehicle data, audio or driver display functions are included.

Use an isolated bench unit with a recovery plan for the first hardware test. Unofficial native apps have full access to the IHU and can cause crashes or restart loops. Stop on instability. A catalogue check does not validate the hardware.

## Build and preview from the source archive
Install the listed Python dependencies with `python -m pip install -r requirements.txt`. Run `python preview.py` for the desktop interface (temporary settings) or `python preview.py --test` for simulated clicks. Run `python build.py` to create out/package. The settings test uses a fake disk and can be built with `g++ tests/settings.cpp -o settings`.
The ARM app built successfully. Qt 6 desktop simulated taps, the C++ settings test and the Homebrew repository check passed. Windows CE and the car's Qt runtime were not exercised.
See NOTICE.txt in the source for credits and LICENSE for terms.
