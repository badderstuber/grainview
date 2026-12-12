# GRAINVIEW — a screen for the Multigrain

GRAINVIEW is a small module with a 1.5" OLED, 7 buttons and an encoder, built around a
Pico 2 W. Its J3 cable plugs into the Multigrain's `JTRACE` debug header, so it can read and
change the module's state over SWD while the audio keeps playing. The same UI also runs on
the Mac in a browser (the emulator), and the Pico serves it over WiFi to a phone or laptop.

Everything below runs from the repo root, with the venv's Python (`tools/venv/bin/python`).
That venv has pyserial, pyOCD and mpremote; your system Python doesn't.

More detail: `PROGRESS.md` (history and how things work), `tools/README.md` (the
lower-level `mg_*` tools), `docs/` (hardware, pin map, settings, recorder).

## Deploy to the module

Plug the Pico into the Mac over USB, then:

    tools/venv/bin/python tools/gv_pico.py deploy

This command:
1. rebuilds `pico/mg_map.py` (the module's addresses, from the Mac tools' data),
2. stops the screen program on the Pico so mpremote can get in,
3. copies `pico/*.py`, the WiFi page (gzipped) and `pico/wifi.json` (if there is one),
4. resets the Pico, which then starts `main.py` on its own.

Check that the result matches the emulator, pixel for pixel:

    tools/venv/bin/python tools/gv_pico.py ui              # the main views
    tools/venv/bin/python tools/gv_pico.py ui --cases      # plus edge cases

If the Pico stops answering on USB (even Ctrl-C), unplug it and plug it back in. If it
still won't respond, hold **BACK** while plugging it in: `main.py` then exits before the screen
starts, leaving the REPL free.

## Build a .uf2 (for other people's GRAINVIEWs)

One file with MicroPython and the whole app built in, so nobody else needs the repo or
Python: they hold BOOTSEL, plug the Pico in, and drag the file onto the RP2350 drive.
`docs/INSTALL.md` is the guide to send along with it.

    tools/venv/bin/python tools/gv_build.py setup   # once: ARM toolchain + MicroPython v1.29.0 into build/
    tools/venv/bin/python tools/gv_build.py         # -> dist/grainview-YYYYMMDD-<git hash>.uf2

On a fresh Pico, the firmware writes a one-line `main.py` (`import gv_main`) the first time it
starts. An update replaces the firmware only, so the files on the Pico (`gv_cfg.json`,
`wifi.json`) are kept. Files on the Pico's filesystem take priority over the built-in ones,
so `deploy` still works on a Pico running this firmware.

## Run the emulator in a browser (Mac)

    tools/venv/bin/python tools/grainview_server.py --mock        # no hardware, fake module
    tools/venv/bin/python tools/grainview_server.py --swd pico    # live, through the GRAINVIEW Pico
    tools/venv/bin/python tools/grainview_server.py               # live, through an ST-Link

Then open <http://localhost:8745/> (`--port` changes it). The server only listens on
localhost, so this works on the Mac only; use WiFi (below) for other devices.

If the Pico is plugged in, it shows the emulator's screen and its buttons drive the
emulator. When the Mac stops sending frames for 3 s, the Pico goes back to its own UI.
`--pico off` leaves the Pico alone.

## Use over WiFi (phone / laptop)

The Pico serves the panel to a browser: you see the live OLED, and the buttons and encoder
work the same as on the module. It works with no Mac running.

**Setup (once):** either open **WiFi setup** under the panel in the browser
(<http://192.168.4.1/wifi> on the hotspot): pick a network, type its password, and the Pico
saves `wifi.json` and joins it. Or copy `pico/wifi.example.json` to `pico/wifi.json`, fill in
your WiFi name and password, and deploy. `wifi.json` is gitignored.

    {"ssid": "your WiFi name", "password": "your WiFi password",
     "ap_ssid": "GRAINVIEW", "ap_password": "grainview"}

**Connect:**
- **On your WiFi:** open <http://grainview.local/>. The Pico joins within about 5-7 s of power-up.
- **No WiFi found:** if the Pico can't join within 15 s, or has no `wifi.json`, it starts its
  own hotspot. Join **GRAINVIEW** (password `grainview`) and open <http://192.168.4.1/>.
  `ap_ssid` and `ap_password` change these; the password needs 8+ characters.

The address in use is shown on the module under **SETUP > GRAINVIEW > IP**. The same page has
**WiFi ON/OFF**, and turning it off and on again restarts the join.

Notes:
- If the WiFi drops after joining, the Pico keeps rejoining it and doesn't switch to the hotspot.
- Up to 3 browsers can connect at once. A browser that stops taking frames for 2 s is
  dropped, so it can't freeze the others.
- In the browser, drag round the encoder to turn it, tap it for PUSH, or use the mouse wheel.
  On a desktop the keyboard works the same as in the emulator.
- The page closes its connection while its tab is hidden.
