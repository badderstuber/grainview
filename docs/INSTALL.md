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
