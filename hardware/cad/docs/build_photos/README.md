# Robot v4 + head v7: assembly run book

The build from the bottom up: the tub (electronics box), the lid with its wall, the pan stack, then the pan-only head
with the 5" screen face (head v7). Each step has the parts and hardware it needs, what to do, and a render or photo of
what it should look like. Photos of the real build go in this folder, named `NN_what_it_shows.jpg`, and get added under
the step they belong to. Renders (`NN_render_*.png`) come from `parts/base_v4.scad` and `parts/head_v7.scad`. Wiring
details are in `hardware/wiring.md`. All the printable files are made by `hardware/cad/export.sh` into `hardware/cad/out/`.

**Version 1** (head v6: tilting, OLED mouth, LED eyes, on the v4 turret, cowl and tilt linkage) is built and working
and kept as option A. Its run book, renders and photos are in [archive/](archive/README.md).

> **Cables through the pan joint.** The camera's USB cable and the face panel's USB-C cable pass the turret top's hole,
> the hub's 19 mm bore and the hub's cable window, which opens into a 20.6 mm gap over the pan servo. A moulded USB-A
> plug will not make that turn: route the cables **small end first, from below**, with a pull cord (step 3.5).

| Step | What | Status |
|---|---|---|
| 1 | Tub: feet, inserts, Orin, power, button, antennas | ✅ |
| 2 | Lid with its wall, servo adapter | ✅ |
| 3 | Pan stack: skirt, pan servo, hub, onto the lid | ✅ |
| 4 | Head v7: turret top, shell, ears, camera, panel, back panel | ✅ (photos 42, 44-48) |

![Assembly, cutaway](43_render_v7_assembly_cutaway.png)
*43: the whole robot with head v7, cut through the middle (left, centre) and from the front right. Colours as in the key;
on the right the ear with its socket plug (red, a speck at the top of the rim).*

## Parts legend (what to print)

Only the current version of each part is kept; older versions are in the git history (and version 1's in `archive/`).

**The base** (source `parts/base_v4.scad`):

| File | Print | What it is |
|---|---|---|
| `base_tub_v4.3mf` | 1 | the electronics box: Orin carrier, 12 V split block, DC jack, power button |
| `base_lid_v4.3mf` | 1 | the flat lid and the stationary round wall, one piece |
| `base_skirt_v4.3mf` | 1 | slips over the wall; carries the pan servo's sleeve, the plate and the pillow block |
| `base_rail_shim_v4.3mf` | 0 or 1 | only for a skirt printed before 2026-11-21 (no stop rails): see step 3.2 |
| `base_pan_strap_v4.3mf` | 1 | under the pan servo, 2 x M3 |
| `base_hub_v4.3mf` | 1 | the tube through the pillow block onto the pan servo's horn; the cables' way through the pan joint |
| `base_adapter_shelf_v4.3mf` | 0 | glue-in L for the servo adapter - not used: the adapter is stuck to the pan servo's mount instead (step 2) |

**The head** (source `parts/head_v7.scad`):

| File | Print | What it is |
|---|---|---|
| `head_top_v7.3mf` | 1 | turret top: a 6 mm plate on the hub flange, with the ring that hangs over the skirt (printed grey) |
| `head_shell_v7.3mf` | 1 | the head: front wall with the screen window and the camera seat, the side pods, open back. Front face down, no supports |
| `head_back_v7.3mf` | 1 | the back panel, flush in the open back |
| `head_camstrap_v7.3mf` | 1 | holds the C920 board on its seat |
| `head_ear_v7.3mf` | 2 | ear cups: 30 mm, then a 1 mm 20 mm step (filament change at 8 mm for a second colour). Back face down |
| `head_plugs_v7.3mf` | 1 set | pins that fill the ears' antenna sockets: 2 each of 3.6, 3.8, 4.0 mm (left to right). Brim |

Not used now: `head_stalks_v7` / `head_ball_v7` (antennas, dropped).

---

# The base

## Step 1: tub ✅

**Part:** `base_tub_v4.3mf` (print 1). It holds the Orin carrier, the 12 V split terminal block, the DC jack and the power button.
**Hardware:** 4 x 1 inch rubber feet, 8 x M2.5 heat-set inserts (4 corner + 4 side bosses, for the lid), 1 x M3 heat-set insert (terminal block boss),
the 12 V DC jack, the 19 mm momentary power button (Geekworm T100, LED ring), two Wi-Fi antenna connectors, the split terminal block (2 poles of a uxcell X3-2012 strip) and 1 x M3 screw.

1. **Feet.** One rubber foot in each of the four 26 mm pockets under the corners.
2. **Inserts.** M2.5 into the eight bosses around the rim; M3 into the terminal block's boss in the power channel (the 32 mm gap between the Orin and the left wall).
3. **Back wall.** 12 V jack in its hole at the left of the port window, the two antenna connectors in the 6.5 mm holes above the window.
4. **Power button** in the 19.2 mm hole in the left wall; its two "ON" leads to pins 1 and 2 of the carrier's 12-pin button header.
5. **Orin.** Carrier onto its bosses, ports to the back wall in line with the port window. Orin power: a right-angle barrel plug in the carrier's DC jack.
6. **Power.** Jack + / − to the split block, the block to the carrier's DC jack and to the servo adapter (its leads go up through the lid's cable slot). The block's screws face up, so they can be tightened with the lid off.

![Tub feet](28_render_tub_feet.png)
*28: the tub from below: four 26 mm x 2 mm pockets for 1 inch rubber feet.*

![Back wall](25_render_back_wall.png)
*25: the back wall: 12 V jack (bottom left), the full-height port window, the two antenna holes above it.*

![Ports and window](29_render_ports_vs_window.png)
*29: the back wall from outside with the Orin carrier behind it: the window exposes HDMI to USB-C; the jack is at the left.*

![Tub with the Orin, wired](31_tub_orin_wired.jpg)
*31: the tub from above, lid off: the Orin NX with its fan, ports toward the back wall (bottom of the photo); the power button and the 12 V jack at the lower left; the split terminal block (white, cable-tied) in the power channel on the left; the red / black 12 V leads to the servo adapter; brass M2.5 inserts in the bosses around the rim.*

## Step 2: lid with its wall, servo adapter ✅

**Part:** `base_lid_v4.3mf` (print 1).
**Hardware:** the Waveshare Bus Servo Adapter (A), a double-sided adhesive (foam) pad, M2.5 screws into the tub's eight inserts, M2.5 heat-set inserts in the wall's columns (for the skirt).

1. **Inserts** into the wall's insert columns.
2. **Leads.** The adapter's power and USB leads come up the lid's cable slot from the tub.
3. **Close.** Lid onto the tub, screws into the eight inserts.
4. **Servo adapter on the pan servo's mount** (not on the lid's standoffs: on the first build, with a servo lead plugged in, it stood about 20 mm tall and held the skirt 4 mm high, photo 36).
   Stick the board on edge to the side of the pan servo's mount (the sleeve end under the skirt's plate) with a double-sided adhesive pad, connectors clear of the lid
   (photos 46, 47). Simpler than the glue-in shelf (`base_adapter_shelf_v4`, designed but not used) and it can be peeled off. Plug the pan servo's lead in first.

![Servo adapter on the pan servo's mount](46_adapter_on_servo_mount.jpg)
*46: the skirt from below: the pan servo's mount with its strap and horn, the servo adapter stuck on edge to its side, the pan servo's lead and the white USB-C cable plugged in.*

![The adapter's adhesive pad](47_adapter_adhesive_pad.jpg)
*47: the adapter peeled back: the adhesive pad on the back of the board; the 12 V leads and the USB-C cable stay plugged in.*

![Servo adapter board](20_servo_adapter_board.jpg)
*20: the Waveshare Bus Servo Adapter (A), 33 x 43 mm. Left long edge: two servo connectors and the UART header; right long edge: USB-C, the DC screw terminal and the 9-12.6 V barrel jack. Power goes in on the DC screw terminal.*

![Lid with the servo adapter](33_lid_servo_adapter.jpg)
*33: the lid from above on the first build, the adapter still on its standoffs: the 12 V leads (red / black) and the braided USB cable come up through the cable slot at the back.*

![Lid with the adapter on its standoffs](36_lid_adapter_on_standoffs.jpg)
*36: why the adapter moved: on its standoffs, the pan servo's lead plugged into it stands up out of the board and held the skirt 4 mm high.*

![Base closed, from the back](32_base_closed_rear.jpg)
*32: the base closed, from the back: lid and round wall on the tub; on the back wall the 12 V jack (left), the two antenna connectors and the port window.*

## Step 3: pan stack, onto the lid ✅

**Parts:** `base_skirt_v4.3mf`, `base_pan_strap_v4.3mf`, `base_hub_v4.3mf`.
**Bought:** ServoCity 1" pillow block, 1 x STS3215 (ID 1 = pan).
**Screws:** 4 x M4 (pillow block), M3 x 8 (pan strap), 4 x short M3 ~6 (hub into the horn: they must not bottom out in the horn), 4 x M2.5 ~8 (skirt into the wall).
**On the bench:** the servo adapter powered and on USB, with `tools/servo_test` to switch a servo's torque off (`py goto.py --id N --release`) so it turns by hand.

1. **Pillow block** onto the skirt's plate: skirt upside down, block on the top face, 4 x M4 into the plate's inserts.
2. **Pan servo** up into the sleeve from below: shaft up on the bearing's axis, the body running toward the **front** (the sleeve's open end), case top pressed against the stop rails.
   First plug the lead from the servo adapter into one of its bottom sockets.
   The sleeve is **52.6 mm deep and the servo case only 32**: the servo stops on two stop rails 20.6 mm below the plate, which leaves room above it for the horn, the hub's closed end and the hub's cable window.
   **Skirts printed before 2026-11-21 have no stop rails:** print `base_rail_shim_v4.3mf` and push one bar up each side wall of the sleeve, against the plate's underside, before the servo goes in (no glue; keep them at the sleeve's open end).

   ![Skirt and pan servo, section](35_render_skirt_servo_section.png)
   *35: section along the pan servo (front to the left): plate and pillow block on top, the hub's closed end on the horn, cut through a stop rail (green), the servo case against it, the strap flush with the sleeve's bottom.*
3. **Pan strap** under the servo, M3 into the inserts; the plugs come out through the strap's cutout.
4. **Hub.** Pan servo torque off. Hub down through the bearing onto the horn with its **cable window facing the front** (over the top of the pan servo). 4 x M3 down the open tube through the hub's floor into the horn. The flange should rest on the bearing and the hub turn freely.

   ![Hub on the pan servo](37_hub_on_pan_servo.jpg)
   *37: the pan servo with the hub on its horn, out of the skirt: the hub's cable window just above the horn, the flange on top.*
5. **Cables through the hub.** The bore is 19 mm and the window opens into a 20.6 mm gap over the servo, so route every cable **small end first, from below**: the USB-A ends stay at the bottom (they go to the Orin) and only the small ends travel up.
   - **Camera:** its cable's small end (unplug it at the camera board) goes up.
   - **Face panel:** a USB-A to right-angle USB-C cable, the USB-C end up.
   - Drop a **pull cord** down through the hub's bore and out of the window, tape a plug to it nose first and pull it up while you guide it into the window from the front of the sleeve. Biggest plug first.
   - Leave a loose loop above the hub for the pan; extra length is coiled loosely in the base (camera cable: keep its ferrite, it ends up near the Orin).
6. **Onto the lid:** the USB cables down through the lid's cable slot into the tub (to the Orin's ports), then the skirt over the wall (its grooves over the wall's four insert columns), the sleeve's open end to the front.
   4 x M2.5 radially through the skirt into the column inserts. Keep everything under the pan servo below 16 mm above the lid; route servo leads round the side of the sleeve, never under the strap.

**Centre and limits** (`tools/servo_test`, run on the Orin: `sts.py` finds the adapter by its USB ID; stop piper-assistant first, only one program can use the adapter).

- `python3 ping.py 1` reads where the pan servo is and its stored limits, without moving anything.
- **Pan:** head facing straight forward (by hand, torque off, or in small `goto.py --id 1` steps), then `python3 center_here.py 1`: that pose becomes 0.
- **Limits:** start narrow (`LIMITS` in `sts.py`, then `python3 set_limits.py 1`) and widen a step at a time, watching the cables and the load figure `goto.py` prints. First build: **-60 .. +60**.
- **piper-assistant** (`config.yaml`, `vision: follow:`): the same `pan_limits`. Tracking must become pan-only before the tilt servo (ID 2, version 1) leaves the bus - until then leave it plugged in.

---

# The head (v7)

## Step 4: turret top, shell, ears, camera, panel, back panel

![Head v7 assembled, back open](42_v7_head_open_back.jpg)
*42: head v7 assembled on its grey turret top, back panel off: the C920 board under its strap in the brow, the 5" CrowPanel behind the window, the right-angle USB-C plug in the panel's UART socket turning down into the right-hand pod, the cables going down through the floor's opening; brass inserts in the back panel's corner bosses.*

**Inserts first** (12 x M3, 2 x M2.5):

| Where | Inserts |
|---|---|
| turret top, pressed in from its top face | 4 x M3 (the head's screws) |
| shell, back-panel corner bosses | 4 x M3 |
| each ear, from its back face | 2 x M3 (4 in all) |
| shell, camera strap bosses | 2 x M2.5 |

**Screws:** 4 x M3 x 8 (turret top into the hub flange, heads in the counterbores), 4 x M3 x 6 (head floor into the turret top: not 8, the bores are blind),
4 x M3 x 8 (ears, from inside the pods), 2 x M2.5 x 6 (camera strap), 4 x M3 x 8 self-tapping (panel), 4 x M3 x 6 or 8 (back panel).

1. **Turret top** onto the hub's flange (the same 4 x M3 pattern as the old turret), 4 x M3 x 8 from above. Its ring hangs over the skirt with 1.5 mm to spare; the cables come up through its hole.
2. **Ears** onto the pods, before anything goes into the shell (their screws go in from inside the pods): 2 x M3 x 8 each. One part fits both sides; the left ear is the right one turned round.
   Glue a socket plug into each ear's antenna socket (use the size that fits best; its end sits flush with the rim).
3. **Camera.** The C920 board on its seat in the brow, lens through the lens hole; the strap across its back, 2 x M2.5 x 6 into the inserts. The board looks 4 deg up.
4. **Panel.** Glass against the front wall's inner face, the USB-C sockets on the right (seen from the back), 4 x M3 x 8 self-tapping through its corner holes into the bosses. **Snug only:** the bosses are 0.2 mm short so the glass always seats on the wall.
   The right-angle USB-C plug goes into the **upper (UART) socket**: the plug and its cable turn down into the right-hand pod.
5. **Cables** (camera USB, panel USB-C) down through the floor's opening, which matches the turret top's hole.
6. **Head onto the turret top:** 4 x M3 x 6 down through the head's floor into the turret top's inserts, driven from inside through the open back.
7. **Back panel** into the open back, 4 x M3 into the corner bosses.

![Complete, face on](44_v7_complete_face_on.jpg)
*44: complete: head v7 on the base, the face running (eyes and the neutral mouth), ears in light grey, the C920 in the brow.*

![Complete, front](45_v7_complete_front.jpg)
*45: complete, screen off: the head 169 mm wide over the pods, the grey turret top over the blue skirt, the black tub.*

![Head and pan stack lifted off the base](48_v7_head_lifted_off_base.jpg)
*48: the head, turret top and skirt lifted off as one unit (back panel off, lying flat at the right): the lid's wall with the 12 V leads and the USB cable coming up through it, the head's cables (camera, braided panel USB-C) down through the floor's opening.*

**Print notes:** shell front face down, no supports (the back-panel bosses rise on 45 deg gussets; the longest bridge is the floor's cable opening). Matte black or dark grey filament frames the screen best; PLA is fine indoors.
