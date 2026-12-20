# RadioGlobe Web Radio Globe with Raspberry Pi

![Photo of the RadioGlobe: a blue 20 cm desk globe in a white printed cradle with the white wiper arm and reticule over North America and black headphones resting on it, on a white base whose blue display shows Miami and K-LOVE Radio next to three buttons and the jog wheel](images/cover.jpg)

Spin the globe, point the cross-hair at a place, and RadioGlobe plays a web radio station from a city nearby. Two absolute rotary encoders read the latitude and longitude of the reticule, a Raspberry Pi 4 looks up the nearest city in a list of thousands of stations and streams it, and a 20x4 display shows the city and the station name. The jog wheel steps through the stations of a city, the buttons set the volume, and the LED shows when a city is found. A 20 cm desk globe sits on a printed cradle and base.

Remix of [RadioGlobe - Spin to Search Over 15000 Web Radio Stations](https://www.instructables.com/RadioGlobe-Spin-to-Search-Over-Web-Radio-2000-Stat/) by Jude Pullen (Hey Jude), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The software the guide installs is the open source RadioGlobe project (Python, Apache-2.0) by the DesignSpark team. The guide clones it from its own repository at a pinned commit; the same files are in `source/upstream/github/`, with the optional HAT circuit board (Gerber files and schematic) in `source/upstream/github/board/`. The 24 print files are in `print-files/`. The files attached to the original Instructable (STL, SolidWorks part files and the step photos) are in `source/upstream/files/` and `source/upstream/images/`.

RadioGlobe is a desk globe that works as a radio tuner. You turn the globe and swing a small cross-hair (the reticule)
over the map. Two absolute rotary encoders report where the cross-hair points: one sits under the globe and reads how
far the globe has turned (longitude), the other sits in the top of the cradle and reads the angle of the wiper arm
(latitude). A Raspberry Pi 4 looks up the nearest city in a list of web radio stations and plays one through a speaker.
A 20x4 display shows the city, the station and the volume, a jog wheel steps through the stations, two buttons set the
volume and an RGB LED shows the state.

The software is the open source RadioGlobe project (Python, Apache-2.0) by Jude Pullen, Donald Robson and Peter Milne
for DesignSpark. It runs on the Pi; there is no microcontroller to flash. Plan two or three weekends: the print takes
about a day, and the build needs patient fitting, sanding and soldering.

### What you need

- The printed parts (section 2), about 0.35 kg of PLA plus supports; one 1 kg spool is plenty.
- Everything in the Bill of Material: Raspberry Pi 4 Model B with its 5.1 V 3 A USB-C supply and a microSD card, the
  20x4 I2C display, an EC11 jog wheel encoder, three 12 x 12 x 9 mm push buttons, a 5 mm common cathode RGB LED, three
  220 ohm resistors, a prototype HAT for the Pi, perfboard, pin headers, female-female jumper wires (20 cm and 30 cm),
  solid core wire, M2.5 standoffs, a powered speaker with a 3.5 mm plug, a 20 cm (8 inch) desk globe, a 4 mm steel rod,
  a 4 mm flange coupling, a 3.17 mm to 4 mm shaft coupler, M3 heat-set inserts, the M3 screws, PLA, thin super glue,
  sandpaper and masking tape.
- Two absolute encoders, **Bourns EMS22A30-D28-LT6** (1024 positions, 3.3 V supply, 1/8 inch shaft). Neither shop on the
  Bill of Material sells them; order them from an electronics distributor such as DigiKey (search the part number).
  The original build used the 5 V version EMS22A50-D28-LT6, but the HAT feeds the encoders from 3.3 V, so this guide
  uses the 3.3 V version. Do not substitute an incremental encoder: the software reads an absolute position over SPI.
- Tools: soldering iron, step drill bits, needle files, mini hot glue gun and a multimeter. Also a hacksaw or rotary tool
  to cut the rod, a hand drill with a 1/8 inch (3.2 mm) bit and a countersink, small hex keys, side cutters, a craft
  knife, an HB pencil, a cocktail stick and one strand of dark hair for the cross-hair.
- A computer with Raspberry Pi Imager and an SSH terminal, and a 2.4 or 5 GHz Wi-Fi network (or an Ethernet cable).

Optional: instead of wiring the prototype HAT by hand you can order the RadioGlobe HAT circuit board. Its Gerber files
and schematic are in this repository (folder `source/upstream/github/board`); any PCB service can make it.

### 1. Install the software first

Setting up the Pi first lets you test every part on the bench as soon as it is wired.

1. In Raspberry Pi Imager choose Raspberry Pi 4 and the **Raspberry Pi OS Lite** image based on **Bookworm** (Debian 12).
   When a newer release is the default, Bookworm is listed under the other or legacy images. The RadioGlobe software is
   tested on Bookworm; newer releases are untested.
2. In the Imager customisation set the hostname to `radioglobe`, the user name to `radioglobe` with a password of your
   choice, your Wi-Fi name and password, your time zone, and enable SSH. The installer and the service expect the user
   `radioglobe`.
3. Write the card, put it in the Pi, connect the supply and wait two minutes. From your computer log in with
   `ssh radioglobe@radioglobe.local`.
4. Update the system and install git:
   `sudo apt update`, then `sudo apt full-upgrade`, then `sudo apt install git`, then `sudo reboot`.
5. Log in again and run `sudo raspi-config`. Under Interface Options enable **SPI** (encoders) and **I2C** (display).
   Under System Options choose Boot / Auto Login and pick **Console Autologin**; the audio server needs a logged-in
   user. Finish and reboot.
6. Download the software in your home folder and switch to the tested version:
   `cd ~`, then `git clone https://github.com/DesignSparkRS/RadioGlobe`, then `cd RadioGlobe`, then
   `git checkout 6f22ee8826a409eb5dc68316abf4b3145055426e`. The same files are in `source/upstream/github` of this
   repository.
7. Run the installer from that folder: `./install.sh`. It installs VLC and the Python packages into
   `/opt/radioglobe`, copies the station list and sets up a user service that starts the radio at boot. The first run
   takes a while; it reboots the Pi at the end. You can run it again if a package fails to download.
8. Shut the Pi down with `sudo poweroff` before you connect any wiring.

### 2. Print the parts

PLA, 0.4 mm nozzle, 0.2 mm layers and 3 walls work for everything. The original was printed with a 0.6 mm nozzle for the
small detailed parts and a coarser setting for the base and cradle. Two parts must print **without supports**: the
Cradle (or its halves) and the Lower Yoke have closed channels for the encoder cable, and supports in those channels
cannot be removed. Use supports where the others need them. A contrasting colour for the base plate looks good.

| File | Print | Notes |
|---|---|---|
| Base Plate | 1 | 201 x 140 mm; Pi, panel and covers screw to it |
| Front Panel | 1 | Display, buttons, LED and jog wheel |
| Baxk Cover Main, Baxk Cover Inset, Back Cover Mini | 1 each | The three base sections behind the panel |
| Tabs x4 | 1 | One file with four tabs |
| Pi Cap Tap | 1 | Small trim strip for the base |
| Cradle | 1 | 175 x 272 mm, no supports. Small bed: print Cradle - Half - Pt1 and Pt2 instead and glue them |
| Lower Yoke | 1 | No supports |
| Support Yoke | 1 | |
| Base Coupling Hub, Coupling Vanity Cap | 1 each | At the bottom of the globe axis |
| Spacer Ring x2 | 2 | Only if the cradle top needs packing |
| Rotary Encover Base | 1 | Holds the base encoder |
| Rotary Encoder Housing - Hub, Rotary Encoder Housing - Drum, RE Housing Cap | 1 each | Clutch housing of the cradle encoder |
| Wiper Arm, Reticule | 1 each | Print slowly; the reticule carries the cross-hair |
| Jog Wheel Plate | 1 | |
| Jog Wheel Knob - Smooth or - Knurrled | 1 | Pick one |

Clean every part: remove support material, cut off stray strands and deburr holes. The base sections and the panel are
designed tight on purpose; you sand them to fit later.

### 3. Heat-set inserts

Every 4 mm hole in the prints takes an M3 brass insert (about 55 in all). Set the iron to about 220 degrees C, place the
insert on the hole and let it sink in under its own weight with light pressure, keeping it square. Practise on a spare
print first. You can add a forgotten insert at any later stage. In the cradle base socket the original used an M4
insert; with M3 screws only, fit an M3 insert and fill the extra space with a small plug of plastic.

### 4. Prepare the globe and its new axis

1. Spin the globe and look at the equator line. It should run evenly all round, and the two halves of the sphere should
   meet within about 1 to 1.5 mm. A globe that is worse than that will point to the wrong places; exchange it before you
   drill anything.
2. Take the sphere off its stand and keep only the sphere.
3. Roll the 4 mm rod on a flat table to find a straight section and cut 260 mm from it with a hacksaw or rotary tool.
   File both ends smooth with a slight chamfer. Keep the off-cut; you use it to align the base encoder.
4. Countersink the two small holes in the base of the flange coupling so that two M3 x 8 countersunk screws sit flush.
   Slide the flange onto one end of the rod, about 10 mm from the end, and tighten its grub screws.
5. At the North pole open the hole in the sphere to 10.5 to 11 mm with the step drill. File small grooves for the grub
   screws if they touch. Press the flange in from the inside and check that the rod sits centred on the meridian marks;
   if not, open the hole to 12 mm and centre it.
6. Mark the two flange holes on the sphere, rest the globe on a roll of tape and drill them with the 1/8 inch bit at low
   speed. Vacuum out the dust.
7. Fit an M3 insert into each hole from the inside of the flange side, then fix the flange to the globe with the two
   M3 x 8 countersunk screws. The globe is now locked to the rod and the screws are hidden.
8. Press the Base Coupling Hub onto the South pole end so the 4 mm rod spins in it. A turn of tape on the rod gives a
   snug fit.

### 5. Small circuit boards

Cut the perfboard into small pieces with side cutters or a saw. Use hot glue to hold parts while you solder.

**Encoder adapters (two).** The EMS22A has six pins at 2.0 mm pitch. Solder a 6-pin right angle header to a small piece of
2.54 mm perfboard, then bend short pieces of resistor lead wire from each header pin to a point under the matching
encoder pin, glue the board to the encoder and solder the encoder pins to those wires. Check with the multimeter that no
two neighbouring pins are connected; the encoders are expensive. Pin order on the encoder: 1 data in, 2 clock,
3 ground, 4 data out, 5 supply, 6 chip select.

**LED board.** First identify the legs of the RGB LED with a 3 V coin cell: the longest leg is the common cathode
(minus); touching plus to each short leg lights red, green and blue. Mount the LED on a 4 x 4 hole piece, solder a
4-pin header (order red, ground, green, blue) and put one 220 ohm resistor in series with each colour leg. Write down
the order before you trim the legs.

**Jog wheel board.** Solder the EC11 encoder to a small piece with a 5-pin header: the three encoder pins (A, common, B)
and the two switch pins. Pull one header pin between the two groups so you cannot plug a lead in the wrong group.

**Button board.** Place the three buttons on one strip in the spacing of the panel, check the fit against the printed
Front Panel before soldering, then solder them and a header. Bridge each button to its header pin with solder or wire;
all three share one ground pin. Drill two 4 to 5 mm holes for the M3 screws that hold the board and trim the bottom
right corner so it fits the housing. Check each button with the multimeter.

### 6. Wire the HAT

Solder the 2x20 female header to the prototype HAT so it plugs onto the Pi. Then solder right angle pin headers along
the edge for each part and run solid core wire from the GPIO pads to those headers, one wire at a time, checking each
with the multimeter. Tilt the right angle headers slightly so the jumper leads can stack. The pin numbers below are the
Broadcom GPIO numbers the software uses, with the physical pin on the 40-pin header in brackets.

| Part | Signal | Raspberry Pi pin |
|---|---|---|
| Display (I2C backpack) | GND / VCC / SDA / SCL | GND / 5 V (pin 2) / GPIO2 (pin 3) / GPIO3 (pin 5) |
| Cradle encoder (latitude) | chip select | CE0 = GPIO8 (pin 24) |
| Base encoder (longitude) | chip select | CE1 = GPIO7 (pin 26) |
| Both encoders | data out / clock / data in | MISO GPIO9 (pin 21) / SCLK GPIO11 (pin 23) / MOSI GPIO10 (pin 19) |
| Both encoders | supply / ground | 3.3 V (pin 1 or 17) / GND |
| Jog wheel | A / B / push switch | GPIO17 (pin 11) / GPIO18 (pin 12) / GPIO27 (pin 13); common and switch to GND |
| Buttons | top / middle / bottom | GPIO5 (pin 29) / GPIO6 (pin 31) / GPIO12 (pin 32); other side to GND |
| RGB LED | red / green / blue | GPIO22 (pin 15) / GPIO23 (pin 16) / GPIO24 (pin 18), each through 220 ohm; cathode to GND |

The buttons and the jog wheel use the Pi's internal pull-up resistors, so they need no resistors. The display backpack
runs on 5 V; its address must be 0x27 (the common PCF8574T backpack).

### 7. Bench test

Plug the HAT onto the Pi and connect the parts with jumper leads, without the printed parts. Check with the multimeter
that 5 V, 3.3 V and ground are not shorted to each other, then power up.

1. Display: run `sudo apt install -y i2c-tools` and `i2cdetect -y 1`. Address 27 must appear. If the screen lights but
   shows no text, turn the contrast screw on the backpack. If `3f` appears instead of `27`, the backpack uses the
   PCF8574A chip: change `DISPLAY_I2C_ADDRESS = 0x27` to `0x3F` in `/opt/radioglobe/display.py` and reboot.
2. The radio service starts by itself and shows a welcome screen after about 30 seconds. Turn each encoder shaft by
   hand and watch the coordinates change. Press the top and bottom buttons (volume) and the jog wheel.
3. If something does not react, check the log with `journalctl --user-unit=radioglobe.service -b`.

Test in the order display, buttons, LED, jog wheel, encoders. Shut down with `sudo poweroff` before unplugging.

### 8. Cradle and base socket

Trim the bottom of the cradle square and fit it into the socket on the base plate; file until it slides in snugly. Fix
it from below with an M3 x 8 countersunk screw into the insert (section 3). Fit the three inserts in the yoke mounting
and screw on the Lower Yoke with M3 x 6 screws. Adjust the side screws until the cradle stands exactly upright.

### 9. Control panel

1. Open the hole in the Coupling Vanity Cap until it turns freely on the 4 mm rod.
2. Fit the EC11 jog wheel into the Jog Wheel Plate so the locating tab stops it turning; push the knob on to check.
   The threaded bushing goes through the 8 mm hole of the plate. Hot glue holds it if it is loose.
3. The LED leaks light through the panel. Wrap it in black insulating tape, or sand the top flat (stop well before the
   metal inside) for a softer glow. Test it with the coin cell again.
4. File the button holes in the Front Panel until each button presses freely, then screw in the button board with
   M3 x 6 screws.
5. Fit the display with M3 x 6 screws, bending its header pins slightly if they touch, then the LED and the jog wheel.
   Plug a 20 cm jumper lead onto each header and label every lead.

### 10. Encoder housings and the clutch

**Base encoder (longitude).** Screw the encoder into the Rotary Encover Base with its nut, firmly but not tight. Push the
3.17 to 4 mm coupler onto the encoder shaft, leaving a 1.5 mm gap between coupler and housing, and tighten the
coupler's encoder-side grub screw.

**Cradle encoder (latitude).** The drum and hub form a slip clutch, so the wiper arm can be pushed past its stop without
damaging the encoder.

1. Remove all support material from the Rotary Encoder Housing - Hub and - Drum (take your time; the hub is fragile).
   Sand the contact faces until the two parts turn smoothly in each other.
2. Coat the small springs of the hub, the inner rim of the drum and the bottom of the hub with a thin layer of thin
   super glue to harden them. Let it dry completely, then sand the glued faces smooth with 400 grit.
3. Rub HB pencil graphite on the rim and the springs and turn the parts against each other until the motion feels
   smooth. Graphite is a dry lubricant and does not attack PLA.
4. Drill the centre hole of the drum to 1/8 inch so the encoder shaft fits cleanly (the printed hole is too tight).
5. Insert the encoder, check that its small anti-rotation tab sits in its slot and that the shaft is centred, then
   tighten the side screw onto the shaft.
6. Fit the insert and put the M3 x 16 screw through the hub. Close the drum with the RE Housing Cap.

### 11. Base sections, Pi and leads

1. Sand and file the Baxk Cover Main, Baxk Cover Inset, Back Cover Mini and the Front Panel until they sit on the base
   plate with an even small gap (the gap is a design feature that hides small errors). Open the 3.5 mm audio hole and
   the 11 mm hole in the top of the panel.
2. Fix the Pi to the base plate with the M2.5 standoffs and screws (the plate has the 49 x 58 mm Pi hole pattern).
   Ease any tight hole with a drill. Plug the HAT on.
3. Use 20 cm female-female leads for the display, buttons, LED and jog wheel, and 30 cm leads for the two encoders.
   Peel the leads off the ribbon in groups whose colour order differs (no two 4-wire or 6-wire groups alike), so a
   swapped plug is easy to spot.

### 12. Fit the base encoder and thread the cradle cable

1. Push the rod off-cut through the cradle bottom (drill it to 4 mm with a slight wiggle if tight) into the coupler on
   the base encoder. Use it to align the encoder base, then screw the encoder base to the base plate with M3 x 6
   screws. Remove the off-cut and check that the coupler turns freely when the panel is in place; ease the panel if the
   grub screws rub.
2. Plug a 30 cm 6-wire lead onto the base encoder adapter. Give the wires a gentle bend so they do not pull on the
   pins.
3. For the cradle encoder, take a 30 cm 6-wire lead and gently lift the plastic shells off one end with a small
   screwdriver (lift the tab, slide the shell off). Wrap the bare crimps tightly in masking tape to form one slim bundle
   and pull it through the Lower Yoke and the cradle channel. It is easier to thread the two parts separately and
   assemble them afterwards. Push the shells back on the crimps.
4. Plug the other end onto the cradle encoder adapter, one or two wires at a time, and refit the cap.
5. Screw the Support Yoke to the encoder drum and fix it to the top of the cradle with an M3 x 6 screw (open the hole
   with a 5.5 mm bit if the head does not seat). Cover the cradle with masking tape to keep it clean while you work.
6. Screw the base sections and panel to the base plate from below with M3 x 6 screws. Some screws need a long screwdriver;
   use a hand screwdriver, because PLA splits under a power driver.

### 13. Install the globe

1. Loosen the flange grub screws and pull the rod partly out of the globe. Loosen the base coupler grub screw on the rod
   side.
2. Set the globe in the cradle and push the rod down through the globe and the lower cradle into the coupler, without
   tightening it yet. Tighten the flange at the top.
3. Lift the rod a little, slide the Coupling Vanity Cap onto it, push the rod back into the coupler and tighten the
   grub screw with a hex key. Let the cap drop over the coupler.
4. Gently lift the top arm of the cradle over the rod end and let it snap down. If the screw heads rub or there is a gap,
   add a Spacer Ring.

### 14. Wiper arm and reticule

1. Fix the Wiper Arm to the encoder drum. Turn it so it runs parallel to the equator line; the line on a cheap globe
   wanders by 1 to 2 mm, so aim for the average. Adjust the yoke and the support until it sits evenly, and trim the arm
   end if it is too long.
2. Push the Reticule on (friction fit) and swing it to both poles: it should hover at about the same height above the
   surface everywhere.
3. Cross-hair: put a drop of thin super glue on tape stuck to card, dip the end of the hair in it and lay it in one groove
   on the back of the reticule. Add a little more glue with a cocktail stick, cut the hair to length and glue the other
   end. Repeat for the second groove.
4. Hold the reticule tangent to the globe surface, put a tiny drop of glue on the arm joint and let it set. Then take the
   arm off the globe and glue the joint properly, using little glue so nothing reaches the globe. Let it dry.

### 15. Calibrate and play

1. Plug the speaker into the Pi's 3.5 mm jack (a powered speaker or headphones), connect the supply and wait for the
   welcome screen.
2. Turn the globe and the arm so the cross-hair sits exactly where the equator crosses the 0 degree meridian (in the Gulf
   of Guinea). Press and hold the **middle** button for more than 5 seconds until the LED flashes green and the display
   shows "Calibrated". The offsets are saved, so you only do this once; the encoders are absolute and keep their
   position while the power is off. Repeat it whenever the globe or the arm has slipped.
3. Move the cross-hair near a large city, for example London (51.5 N, 0.1 W). While it searches, the LED blinks white;
   when a city is in range the LED goes off and the first station plays.
4. Turn the jog wheel to step through the stations of that city. A short press on the jog wheel switches to city mode
   (LED green), where the jog wheel steps through the nearby cities instead; press again for station mode.
5. The **top** button raises and the **bottom** button lowers the volume in steps of 5 percent.

### 16. Switch off safely

Always shut the Pi down before you pull the plug, or the microSD card can be damaged. Hold the jog wheel pressed for more
than 3 seconds until the shutdown question appears, then press the **middle** button to confirm (the bottom button
cancels). Wait at least 10 seconds after the screen goes dark before you unplug the supply.

### Troubleshooting

| Symptom | What to check |
|---|---|
| Screen dark or blank | Backlight lead and 5 V; contrast screw on the backpack; `i2cdetect -y 1` must show 27 |
| Coordinates do not change | SPI enabled in raspi-config (`lsmod` lists spidev); encoder leads on CE0 / CE1; 3.3 V on pin 5 of each encoder |
| One axis moves the wrong way or is offset | Recalibrate at 0, 0; check the cradle lead goes to CE0 and the base lead to CE1 |
| No sound | Speaker on the 3.5 mm jack and switched on; Console Autologin enabled (the audio server needs it); run `sudo raspi-config` and select the headphone jack as audio output |
| Radio only starts after an SSH login | Console Autologin is not enabled (section 1, step 5) |
| A station does not play | Station web addresses change and some stations go off air at night; try the next one. A newer station list is linked from the upstream README |
| Wiper arm slips too easily after long use | Stick a strip of masking tape inside the clutch rim, overlap the ends, cut through both layers and remove the offcut, then reassemble |
| Software error | `journalctl --user-unit=radioglobe.service -b`; run `bash -x install.sh` again as the user radioglobe |

Bluetooth speakers also work once the wired speaker plays: pair them with `bluetoothctl` (scan on, pair, trust,
connect) as described in the upstream README, and switch the speaker on only after RadioGlobe has started.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-radioglobe-web-radio-globe/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=radioglobe-web-radio-globe)
- [Bill of Material (PDF)](docs/RadioGlobe%20Web%20Radio%20Globe%20with%20Raspberry%20Pi%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/RadioGlobe%20Web%20Radio%20Globe%20with%20Raspberry%20Pi%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 24 print files (STL) this build uses or offers as alternatives: base plate, front panel, the three back covers, tabs, Pi cap, cradle (one piece or two halves for small beds), lower and support yokes, coupling hub and vanity cap, spacer ring, encoder base, encoder clutch housing (hub, drum and cap), wiper arm, reticule, jog wheel plate and two knobs, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2020-07-17`): the STL files (including a reference model of the 200 mm globe), the SolidWorks part files, a debug log and the logo PDF in `files/`, and the author's step photos in `images/`; and in `github/` the RadioGlobe software repository (Apache-2.0, pinned commit 6f22ee88, unchanged) with the HAT Gerber files and schematic in `board/`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Jude Pullen (Hey Jude), RadioGlobe - Spin to Search Over 15000 Web Radio Stations - https://www.instructables.com/RadioGlobe-Spin-to-Search-Over-Web-Radio-2000-Stat/ (Instructable `Instructable, published 2020-07-17`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, SolidWorks part files and photos were published by Jude Pullen (Hey Jude) under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms. Exception: the RadioGlobe software repository in `source/upstream/github/` (the Python software, the HAT Gerber files and the schematic) is licensed under the Apache License 2.0 by its authors; its `LICENSE` file is kept next to it.

Changes in this repository: install steps for the current upstream software (RadioGlobe 1.2 on Raspberry Pi OS Lite Bookworm, Raspberry Pi 4); the 3.3 V version of the absolute encoder to match the 3.3 V supply on the HAT; series resistors for the status LED; a Bill of Material with US-available parts and every screw size on its own row; and a rewritten build guide. Print files unchanged.
