# Crimpdeq Assembly

This chapter shows how to assemble a Crimpdeq using the custom PCB and 3D-printed case.

Most assembly steps are the same for PCB V1 to V4. The main differences are the external wiring pad layout, especially the battery/switch wiring, and how the parts sit in the case.

<p style="text-align:center;"><img src="../../assets/Crimpdeqs_v3.jpg" alt="Assembled Crimpdeq V3" width="90%"></p>

## 1. Gather Parts and Tools

### Parts

- [Crimpdeq PCB](https://github.com/crimpdeq/crimpdeq-pcb/releases/latest)
  - See the [PCB manufacturing guide](./pcb.md#how-to-manufacture) if you need to order one.
- [Crimpdeq 3D-printed case](./case.md) that matches your PCB revision
- WH-C07 load cell, or a compatible load cell with similar dimensions
  - You can salvage one from a [crane scale](https://www.aliexpress.com/item/1005002719645426.html) ([Amazon alternative](https://www.amazon.es/dp/B08133JCM6)) or buy it separately.
- 3.7 V LiPo battery sized for your case release:
  - Case `v3.1.0` and earlier: [2000 mAh, 10 × 34 × 50 mm](https://www.aliexpress.us/item/3256809404408618.html)
  - Case `v3.2.0` and later: 800 mAh 102530, 10 × 25 × 30 mm with its protection board, with both leads leaving one 25 mm end
- Switch for your case release:
  - Case `v4.0.0` and earlier: [KCD11 two-terminal switch](https://www.aliexpress.us/item/2255800787248498.html)
  - Case `v4.1.0`: SS12F15VG4 slide switch (SPDT, three terminals), with a 19.6 mm flange and a 3 mm knob with 3.2 mm of travel
- Insulated hookup wire and heat-shrink tubing
  - The V4 case wire routes are sized for 24 AWG silicone wire.
- 4 screws for the lid:
  - Case `v3.1.0` and earlier: M2.5 screws (M2.5×10 for the V3 case)
  - Case `v3.2.0` and later: countersunk Phillips self-tapping screws sold as M2.5×10, measuring 2.4 mm across the thread, 4.8 mm across the head and 10.3 mm overall

### Tools

- Soldering iron and solder
- Wire cutters and strippers
- Multimeter

## 2. Identify Your PCB Layout

Before soldering, identify which PCB layout you have and follow the matching wiring table.

| PCB V1 | PCB V2 |
| --- | --- |
| <img src="../../assets/pcb_pinout.png" alt="Crimpdeq PCB V1 pad layout" style="display:block; width:240px; max-width:100%; margin:0 auto;"> | <img src="../../assets/pcb_v2_pinout.png" alt="Crimpdeq PCB V2 pad layout" style="display:block; width:240px; max-width:100%; margin:0 auto;"> |
| The load cell uses numbered pads `12`–`15`; the battery uses `16` and `17`. | The load-cell and power pads are labeled `E+`, `E-`, `A-`, `A+`, `VBAT`, and `SW+`. |

**PCB V3** has eight labeled pads: `E-`, `A-`, `A+`, and `E+` for the load cell along one edge, and `B-`, `B+`, `SW+`, and `SW-` for the battery and switch along the edge next to the USB-C connector. The labels are printed on both sides of the board.

![Crimpdeq PCB V3 pad layout](../../assets/pcb_v3_pinout.png)

**PCB V4** has eight plated through-hole pads along its two long edges, next to the USB-C connector. With the top side up (ESP32-C3 module, USB-C connector, and LEDs) and the USB-C connector toward you, the load-cell column `J3` is on the left (`E+`, `S+`, `S-`, `E-`, from the module end) and the battery/switch column `J4` is on the right (`SW-`, `SW+`, `B+`, `B-`). The `J3` labels are printed on the bottom side only; the `J4` labels are on both sides. The bottom side also has the `EN`, `GND`, and `BOOT` pads for [download-mode recovery](../../firmware/web_tools.md#if-the-flasher-cannot-connect).

![Crimpdeq PCB V4 pad layout](../../assets/pcb_v4_pinout.png)

The photos in this chapter show a V1 or V3 PCB, as noted in each caption. Use the tables below—not the wire positions in the photos—to connect a V2 or V4 PCB.

## 3. Solder the Connections

> ⚠️ **Battery safety**: Keep USB power disconnected while wiring. Prevent the battery leads from touching each other, and insulate every splice and switch terminal with heat-shrink tubing. Complete the unpowered checks below before connecting either battery lead.

### Load cell

| Function            | Typical wire color | PCB V1 pad | PCB V2 pad | PCB V3 pad | PCB V4 pad |
| ------------------- | ------------------ | ---------- | ---------- | ---------- | ---------- |
| Excitation positive | Red                | `E+ (15)`  | `E+`       | `E+`       | `E+`       |
| Excitation negative | Black              | `E- (14)`  | `E-`       | `E-`       | `E-`       |
| Signal positive     | Green or blue      | `S+ (12)`  | `A+`       | `A+`       | `S+`       |
| Signal negative     | White              | `S- (13)`  | `A-`       | `A-`       | `S-`       |

> ⚠️ **Note**: Wire colors are not guaranteed. Confirm the labels or documentation for your load cell before soldering.

Reference photo of the load cell wires after soldering them to a V1 PCB:

<p style="text-align:center;"><img src="../../assets/loadcell_pcb.jpg" alt="Load cell wires soldered to a V1 PCB" width="65%"></p>

Reference photo of a V3 PCB with the load cell wired to `E-`, `A-`, `A+`, and `E+`, and the battery wired to `B-` and `B+`:

<p style="text-align:center;"><img src="../../assets/crimpdeq_v3_assembly_1.jpg" alt="Load cell and battery wired to a V3 PCB" width="75%"></p>

### Battery and switch

With a KCD11 switch (case `v4.0.0` and earlier), before soldering the switch terminals, feed both switch wires from inside the case through the switch opening and slide heat-shrink tubing onto them. Solder the switch outside the case; you will press it into the opening later. Do not attach the switch before feeding the wires through the opening.

The slide switch of case `v4.1.0` drops into the case from above, so do not feed its wires through the wall. Slide heat-shrink tubing onto the wires and solder them to the switch outside the case.

Leave both battery leads disconnected until instructed to connect them below.

#### PCB V1

1. Solder a wire from `B+ (17)` to either switch terminal.
2. Leave the other switch terminal available for the battery positive wire.

The completed circuit will place the switch in series with the positive lead: `battery + → switch → B+ (17)`.

#### PCB V2

1. Solder a wire from `SW+` to either switch terminal.
2. Connect the other switch terminal to `VBAT` with a short jumper.
3. Plan the shared `E-` connection for the load-cell and battery negative wires.
   - If both wires do not fit cleanly in the pad, make a short insulated pigtail from `E-` with one branch for each wire.

The completed connections will be:

- `battery + → VBAT`
- `VBAT → switch → SW+`
- `battery − → E-`

> ⚠️ **Important V2 difference**: Unlike V1, V2 keeps `VBAT` connected to the battery while the switch is off. This allows the battery to charge while the device is off. Do not place the switch between the battery and `VBAT`.

#### PCB V3

1. Solder one switch wire to `SW+` and the other to `SW-`.
2. Feed both wires through the switch opening and solder each one to a switch terminal. The switch has no polarity.

The completed connections will be:

- `battery + → B+`
- `battery − → B-`
- `SW+ → switch → SW-`

Like V2, V3 keeps `B+` connected to the battery while the switch is off, so the battery charges while the device is off. The switch only turns the device on and off; do not place it between the battery and `B+`.

<p style="text-align:center;"><img src="../../assets/crimpdeq_v3_assembly_2.jpg" alt="Switch wires from SW+ and SW- fed through the switch opening of the V3 case" width="75%"></p>

#### PCB V4

The battery and switch connections are the same as on V3: `battery + → B+`, `battery − → B-`, and `SW+ → switch → SW-`. On V4, `SW+` is tied to `B+` on the board.

The V4 pads are plated holes. In the case, every wire reaches its pad from below, so insert each stripped wire from the bottom side, solder it, and trim it flush on the top side. Cut the wires long enough to follow the routes in [Install Everything in the Case](#pcb-v4-1).

The slide switch of case `v4.1.0` has three terminals in a row. Solder the `SW+` and `SW-` wires to the middle terminal and to one end terminal, in either order, and leave the other end terminal empty. Cover both joints with heat-shrink tubing. The end terminal you use goes toward the lid when you install the switch, so that the device is on with the knob up.

### Check before connecting the battery

With both battery leads still disconnected, use a multimeter in continuity or resistance mode to check that:

- Battery positive is not shorted to ground (`B+` to `B-` on V1, V3, and V4, or `VBAT` to `E-` on V2).
- Each load-cell wire reaches the correct pad for your PCB revision.
- The switch opens and closes its path.
  - On V1, check between the free switch terminal and `B+`.
  - On V2, check between `VBAT` and `SW+`.
  - On V3 and V4, check between `SW+` and `SW-`. The slide switch of case `v4.1.0` must close its path with the knob toward the end terminal you soldered.

Resolve any unexpected short or open connection before proceeding.

### Connect the battery

- **PCB V1:** connect battery positive (red) to the free switch terminal, then connect battery negative (black) to `B- (16)`.
- **PCB V2:** connect battery negative (black) to the shared `E-` connection, then connect battery positive (red) to `VBAT`.
- **PCB V3 and V4:** connect battery negative (black) to `B-`, then connect battery positive (red) to `B+`.

## 4. Install Everything in the Case

### PCB V1 and V2

1. Place the load cell in its position in the 3D-printed case.
2. Route the load cell wires so they are not pinched by the PCB or the lid.
3. Place the battery in the battery compartment.

<p style="text-align:center;"><img src="../../assets/crimpdeq_assembly_1.png" alt="Load cell and battery placed on the case" width="75%"></p>

4. Position the PCB in the case.
5. Tuck the wires neatly around it so nothing sits under the board.
6. Insert the KCD11 switch into the switch opening.

<p style="text-align:center;"><img src="../../assets/crimpdeq_assembly_2.jpg" alt="PCB V1 positioned in the case" width="65%"></p>

<p style="text-align:center;"><img src="../../assets/crimpdeq_assembly_3.jpg" alt="Wires arranged around a PCB V1" width="65%"></p>

### PCB V3

In the V3 case, the front wall is the one with the USB-C and switch openings.

1. Place the load cell in the main body with the white strain-gauge cover facing up and its wires toward the front wall.
2. Route the load-cell wires to the front of the case, where the load-cell pads will sit:
   - Case `v3.1.0` and earlier: run them under the battery position.
   - Case `v3.2.0`: run them forward from the strain-gauge cover, in front of the battery, then along the outer side of the support column nearest the load-cell pads.
3. Place the battery with its leads at the rear:
   - Case `v3.1.0` and earlier: lay it flat on top of the load cell.
   - Case `v3.2.0`: set its rear end on the two pads behind the load cell; its front rests on the strain-gauge cover.

   Run the leads up behind the battery and forward along its side to the `B-` and `B+` pads.
4. Press the KCD11 switch into the switch opening.
5. Hold the PCB with the ESP32-C3 module and LEDs facing up. Tilt it to insert the USB-C connector into the front-wall opening, then lower the board onto its two support columns in front of the battery.
6. Check that no wire sits on top of the support columns or the battery, where the lid clamps press.

The photos below show case `v3.1.0`.

<p style="text-align:center;"><img src="../../assets/crimpdeq_v3_assembly_3.jpg" alt="PCB V3 seated in the case above the battery" width="75%"></p>

<p style="text-align:center;"><img src="../../assets/crimpdeq_v3_assembly_4.jpg" alt="PCB V3 seated with its USB-C connector in the front wall" width="75%"></p>

### PCB V4

In the V4 case, the front wall is the one with the USB-C and switch openings; left and right below are as seen from the front. Install the parts in this order: load cell, switch, battery, PCB. The [case model](./case.md#revision-4-current) shows where each part sits in case `v4.1.0`.

1. Place the load cell with the white strain-gauge cover facing the floor and its wires toward the front wall. It rests on four floor pads, with its wires running under it to the front.
   - Case `v4.1.0`: lower its four edge notches over the four screw posts.
   - Case `v4.0.0`: fit its four edge notches over the floor pins.
2. Install the switch, right of the USB-C opening:
   - Case `v4.1.0`: bend the wires toward the front screw post beside the switch. Hold the switch upright with its soldered end terminal up and its knob toward the front wall, then lower it from above. The knob goes into the wall slot, and the lower end of the flange goes into the groove behind the wall.
   - Case `v4.0.0`: press the KCD11 switch into its opening. Bend its wires up behind the solder joints.
3. Lay the battery flat on the top face of the load cell, with the end that its leads leave toward the front wall. If the leads leave off center, turn the battery over so that they leave right of center. Run them right along the front of the battery to the lane beside the PCB support column; case `v4.0.0` has a recess for them in the column.
   - Case `v4.1.0`: center the battery between the two rear screw posts, with its rear edge in line with the fronts of the posts. The lid pushes it into its final position.
4. Hold the PCB with the ESP32-C3 module, USB-C connector, and LEDs facing up. Lower it straight down: the USB-C connector drops into the front-wall opening, which is open at the top, and the board rests on the two fingers of the support column.
5. Check that each wire reaches its pad from below along its lane: the load-cell wires left of the support column to `J3`, and the battery leads right of it to `J4`. Route the switch wires to `SW+` and `SW-`:
   - Case `v4.1.0`: run them left, behind the front screw post and in front of the battery.
   - Case `v4.0.0`: run them over the battery beside the board, then forward and down.
6. Check that no wire sits on top of the board or the USB-C connector, where the lid presses.

The slide switch in case `v4.1.0`, seen from inside the case. The wires go to the two upper terminals, shown joined by one block; the lower terminal stays empty:

<p style="text-align:center;"><img src="../../assets/case_v4_switch.png" alt="Slide switch behind the front wall of the v4.1.0 case, beside the front screw post" width="75%"></p>

## 5. Verify the Powered Wiring

With USB still disconnected, use the multimeter in DC voltage mode to confirm the polarity and switch behavior:

- **PCB V1:** place the black probe on `B-` and the red probe on `B+`. The meter should show battery voltage only while the switch is on.
- **PCB V2:** place the black probe on `E-`. With the red probe, confirm that `VBAT` always shows battery voltage and `SW+` shows battery voltage only while the switch is on.
- **PCB V3 and V4:** place the black probe on `B-`. With the red probe, confirm that `B+` always shows battery voltage and `SW-` shows battery voltage only while the switch is on.

On case `v4.1.0`, also check that the switch is on with the knob up, beside the `ON` label.

Turn the switch off before closing the case.

## 6. Close the Case

1. Place the lid on the main enclosure.
   - On V3 and V4, align the lid's two LED holes over the RGB status LED and the red charging LED.
   - On V4, the lip under the lid drops inside the main walls and centers the lid.
   - On case `v4.1.0`, lower the lid straight down. It must sit flush without force before the screws go in; if it does not, lift it and check the battery, the switch, and the wires.
2. Fasten it with the 4 screws.
   - On case `v3.2.0` and later, the self-tapping screws cut their own thread in the case. Drive them with a hand screwdriver and stop as soon as each head sits flush; on V4 cases, the countersunk heads snap off under more torque. When refitting a screw, turn it backwards until it drops into its existing thread before tightening it.

<p style="text-align:center;"><img src="../../assets/crimpdeq_v3_side.jpg" alt="V3 case front wall with the USB-C port and power switch" width="45%"></p>

## 7. Next Steps

1. Flash the firmware (see [Firmware](../../firmware/index.md)).
2. Calibrate the device (see [Calibration](../../calibration/index.md)).
