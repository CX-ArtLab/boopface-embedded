# BoopFace Embedded 0.2.1

> **This is the Arduino Library Manager copy of BoopFace Embedded.**
> The project lives at **[github.com/CX-ArtLab/boopface](https://github.com/CX-ArtLab/boopface)**: full guide, [online simulator](https://boopface.com/hardware/), issues, and the place to leave a star.

Experimental C++11 robot eyes. Import this ZIP with Arduino IDE's
Sketch → Include Library → Add .ZIP Library. Examples appear under
File → Examples → BoopFace Embedded. SerialEyes needs no screen;
OledSSD1306 needs the Adafruit SSD1306 library and a 128×64 I²C OLED.

All board configurations compile in CI; physical verification is pending.

This repository holds the library and its .ino examples only. The firmware project that uses settings exported from the
simulator (embedded/examples/arduino/main.cpp, platformio.ini) is in the full repository, see the guide below.

- Guide and firmware examples: https://github.com/CX-ArtLab/boopface/tree/main/embedded
- Simulator: https://boopface.com/hardware/
- Issues: https://github.com/CX-ArtLab/boopface/issues

Use #include <BoopFace.h> and boopface::Eyes. The caller supplies the
framebuffer, clock and display driver. No Arduino dependency in the core.

PlatformIO: add cxlab/BoopFace@^0.2.1 to lib_deps in platformio.ini.
Arduino Library Manager: search for BoopFace Embedded.
License: MIT (see LICENSE).
