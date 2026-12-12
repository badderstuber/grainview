# Installing GRAINVIEW

You'll need:
- your GRAINVIEW module (with its Raspberry Pi **Pico 2 W**),
- the file `grainview-….uf2` you were sent,
- a USB cable that carries data (some phone-charging cables don't), and a computer (Mac,
  Windows or Linux; nothing to install).

Your Multigrain must be on firmware **1.4.8.0**. With any other version GRAINVIEW leaves the
module alone and shows **UNKNOWN FIRMWARE**. Update the Multigrain first if needed (Intellijel's
site has the updater).

## Put the software on the Pico

1. Find the small white **BOOTSEL** button on the Pico (at the back of GRAINVIEW).
2. Hold BOOTSEL down and plug the USB cable into the Pico, then into the computer. Let go.
   It's fine if the rack is on or off.
3. A drive called **RP2350** appears on the computer, like a USB stick.
4. Drag the `.uf2` file onto that drive.
5. The drive disappears by itself after a few seconds, and GRAINVIEW starts. That's it.
   (Your computer may complain that the drive was "not ejected properly". That's normal,
   ignore it.)

You can unplug the USB cable now; GRAINVIEW runs from the rack's power.

**Updates:** when you get a newer `.uf2`, do exactly the same. Your settings and WiFi are kept.

## Check the JTRACE header (if you soldered it yourself)

Do this once, before the ribbon goes on for the first time. It only needs a multimeter's
continuity beeper, and the Multigrain stays unplugged throughout, so nothing here can damage it.

**Before you start**

1. Unplug the Multigrain's power ribbon from the back of the module. Switching the rack off is
   not enough. Wait 30 seconds.
2. Unplug anything connected to the JTRACE header.
3. Set the multimeter to continuity mode (the sound-wave or diode symbol). Touch the two probes
   together: it should beep.
4. Use the Multigrain's power header (where the ribbon was plugged in) as the ground point.
   Counting pairs of pins from the −12 V end (the end marked for the red stripe), the second,
   third and fourth pairs are all ground; the middle one of those is the easiest to hit.
   Check 1 below confirms you are on the right pin.

**Pin numbering**

Hold the board so the JTRACE label is above the pins. Pin 1 is then the bottom-left pad, marked
with a tiny white arrow. Its solder pad is square; all the others are round. The header sits in
the ten pads nearest that arrow, in two rows of five.

| Row                   |               |   |   |   |    |
|-----------------------|---------------|---|---|---|----|
| Top row (even pins)   | 2             | 4 | 6 | 8 | 10 |
| Bottom row (odd pins) | **1** (arrow) | 3 | 5 | 7 | 9  |

Pin 2 is directly across from pin 1, pin 4 is across from pin 3, and so on. Pins 3 and 5 are
ground. Every other pin must stay clear of ground and of its neighbours.

**The checks**

For checks 1 to 3, hold the black probe on the ground point and move only the red probe. Touch
the top of each header pin.

| # | Red probe on | Black probe on | Should | If not |
|---|---|---|---|---|
| 1 | Pins 3 and 5 (one at a time) | Ground point | Beep, every time | No beep on either: you are not on a ground pin of the power header, so recount the pairs. No beep on just one: reflow that pin's solder joint. |
| 2 | Pin 1 | Ground point | Stay silent (a very short chirp that stops is fine) | Steady beep: the header is in the wrong ten pads, or pin 1 is bridged to pin 3. |
| 3 | Pins 2, 4, 6, 8, 10 (one at a time) | Ground point | Stay silent | Beep: that pin is bridged to the ground pin across from it or diagonal to it. Clear the solder bridge. |
| 4 | Pins 1, 7, 9 (one at a time) | The pin directly across (2, 8, 10) | Stay silent | Beep: solder bridge between that pair. |
| 5 | Each even pin | The next even pin along (2–4, 4–6, 6–8, 8–10) | Stay silent | Beep: solder bridge between those two. |

Pins 7 and 9 are not tested against ground. They may or may not beep and both are fine.

Finish with a look under good light or a magnifier: every pin should have its own neat cone of
solder, with no blobs joining two pins and no pin left bare.

If all five checks pass and the joints look good, the header is safe to plug into.

**What this does not prove**

These checks find shorts and a misplaced header, which are the faults that matter for safety.
They cannot find a signal pin (1, 2, 4 or 10) whose solder joint looks fine but is not actually
connected, because silence is the expected result on those pins. That fault is harmless: it
shows up as **NO MODULE LINK** the first time GRAINVIEW is plugged in, and the fix is to reflow
the joints on pins 1, 2 and 4. There is no need to probe the header with the module powered.

## Connect it to the Multigrain

The short ribbon from GRAINVIEW (marked **RED** next to the header) goes to the Multigrain's
**JTRACE** header, with the red stripe on pin 1 on both ends. Power GRAINVIEW from the rack
like any module (red stripe = −12 V). When the Multigrain is running, GRAINVIEW shows its sounds.
**NO MODULE LINK** means it can't see the Multigrain: check the ribbon and that the
Multigrain is powered.

## Use it from your phone (WiFi)

GRAINVIEW's screen and buttons also work in a web browser.

**First time:** GRAINVIEW makes its own WiFi network.
1. On your phone, join the WiFi **GRAINVIEW** (password `grainview`).
2. Open **http://192.168.4.1** in the browser. You'll see the panel.

**To use your home WiFi instead** (so your phone stays on the internet):
1. While on the GRAINVIEW network, tap **WiFi setup** under the panel.
2. Tap your network's name (or type it), enter its password, and tap **Save and join**.
3. Put your phone back on your home WiFi, wait about 10 seconds, then open
   **http://grainview.local**.

If `grainview.local` doesn't open (some Android phones don't support those addresses), use
the address shown on the module under **SETUP › GRAINVIEW › IP**. If that page shows
**AP 192.168.4.1**, GRAINVIEW couldn't join your WiFi (usually a mistyped password): it's
back on its own network, so repeat the steps above.

To turn WiFi off altogether: **SETUP › GRAINVIEW › WiFi › OFF**.

## If something goes wrong

- **No RP2350 drive appears:** try another USB cable (it must carry data) or another USB port,
  and make sure BOOTSEL is held down *while* you plug in.
- **The screen stays black after installing:** unplug everything, wait a few seconds, and
  power it up again. If it still won't start, install the `.uf2` again.
