# ARM-01 candidate bill of materials

## Running parts checklist

Inventory reports through November 24, 2026. Delivery estimates are historical. Confirm receipt before reordering. Checked items are owner-confirmed on hand. Open items still
need to be found in existing stock, sourced, or specified.

### On hand

- [x] 1 Arduino Mega 2560 Rev3. Liam confirmed on November 22.
- [x] Nuts, screws, and M3 heat-set inserts. Liam reported them on hand
  on November 24. See the [fastener inventory reference](#fastener-inventory-reference)
  for required sizes and counts when sorting existing stock.

### Ordered, awaiting delivery

Liam confirmed the StepperOnline order on November 22. The final shipping
warehouse and delivery dates are unconfirmed.

- 1 base stepper, 17HS15-0404S. [StepperOnline](https://www.omc-stepperonline.com/nema-17-bipolar-1-8deg-40ncm-56-6oz-in-0-4a-12v-42x42x39mm-4-wires-17hs15-0404s)
- 3 geared shoulder and elbow steppers, 17HS13-0404S-PG5. [StepperOnline](https://www.omc-stepperonline.com/nema-17-stepper-motor-bipolar-l-33mm-w-gear-ratio-5-1-planetary-gearbox-17hs13-0404s-pg5)
- 3 forearm and wrist steppers, 17HS13-0404S1. [StepperOnline 3-pack](https://www.omc-stepperonline.com/3-pack-nema-17-bipolar-1-8deg-26ncm-36-82oz-in-0-4a-42x42x34mm-4-wires-3-17hs13-0404s1)

The November 22 NZ Miniature Bearings order was awaiting dispatch confirmation.

- 1 16014-ZZ base bearing (70 x 110 x 13 mm).
  [NZ Miniature Bearings](https://nzminiaturebearings.com/product/70x110x13-mm-16014-zz--bearing.html)
- 11 625-ZZ bearings (5 x 16 x 5 mm).
  [NZ Miniature Bearings](https://nzminiaturebearings.com/product/5x16x5-mm-625-zz-bearing.html)
- 2 flanged MF84-ZZ bearings (4 x 8 x 3 mm).
  [NZ Miniature Bearings](https://nzminiaturebearings.com/product/f4x8x3-mm-mf84-zz-flanged-bearing.html)
- 40 loose 6 mm GCR15 steel bearing balls.
  [NZ Miniature Bearings](https://nzminiaturebearings.com/product/6mm-bearing-balls-gcr15-bearing-steel-sku-905103.html)

Liam reported buying one gripper servo on November 24. Delivery and exact
variant are unconfirmed. Check the round horn, spline fit, and horn retaining
screw when it arrives. The Thor reference is the MG995 180-degree servo.

#### Amazon belts and magnets

Ordered November 24. The order page showed these estimated
delivery dates.

- 2 packs of 5 MECCANIXITY 208 mm closed GT2 belts, 6 mm wide and 2 mm pitch.
  Ten ordered, two needed. Estimated November 27.
  [Amazon listing](https://www.amazon.com/dp/B0GVKHX27Y)
- 1 Zeelo open GT2 belt roll, 5 m long, 6 mm wide and 2 mm pitch.
  The build needs 1 m of stock. Estimated December 4 to 7.
  [Amazon listing](https://www.amazon.com/dp/B0897CJKS1)
- 1 pack of 50 disc magnets, 8 mm diameter x 1 mm. Twelve needed.
  Estimated November 29 to December 1.
  [Amazon listing](https://www.amazon.com/dp/B0BGKCQ579)

### Printing

- [ ] 18 of 65 pieces printed as of November 25. The 47 outstanding pieces
  include a conditional retainer and two geometry holds. Allow an estimated
  1597.51 g of PLA before waste. Check spool stock and printer availability.
  Art3Pulley is next once the printer is available and its setup verified.
  [Full print log](print-log.md) |
  [Print status](../../nextSteps.md#prototype-print-queue) |
  [Printed part inventory](cad/thor-printable-assets-v1.json) |
  [Amazon Anycubic 1.75 mm PLA 2 kg bundle](https://www.amazon.com/dp/B09X1M967R)

### Drive and mechanical parts

#### Timing pulleys

If using a custom supplier, quote all five from the three pinned STEP references
in `.work/pulley-quote/RAFTEL-Thor-pulley-quote-refs.zip`.
Have the supplier confirm the GT2 tooth profile against the
[ordered Amazon belts](#amazon-belts-and-magnets), the 2 mm pitch, the 6 mm
belt fit, the shaft fits, and set-screw details in a drawing before ordering. One 208 mm closed belt pairs a 20-tooth 5 mm motor
pulley with a 40-tooth output pulley on each wrist side. The open belt is for
the 20-tooth elbow pulley with the 6 mm gearbox side and 5 mm rod side.
[Ondrives custom GT2 pulleys](https://www.ondrivesus.com/custom-timing-pulleys) |
[Quote request](https://www.ondrivesus.com/rfq)

- [ ] 2 GT2 20-tooth wrist motor pulleys, 5 mm bore for 6 mm belts.
  The pinned model has an 18 mm flange and 14.6 mm overall length.
  RobotDigg GT2-20T-5B-6 has an 18 mm flange and 17.5 mm length.
  Amazon WINSINN B077GNZK3J has a 16 mm flange and 16 mm length.
  It is a stock candidate for an unpowered fit check of belt alignment,
  screw engagement, and housing clearance. Neither listing establishes a drop-in fit.
  [Amazon WINSINN 20T 5 mm bore 6 mm belt 5-pack](https://www.amazon.com/dp/B077GNZK3J) |
  [WINSINN drawing](https://m.media-amazon.com/images/I/51yxddzhuJL._SL1000_.jpg) |
  [RobotDigg drawing](https://www.robotdigg.com/upload/attach/201503/8ff1ea84404b1316d12ba5fc394d80f9.png)
- [ ] 2 GT2 40-tooth wrist output pulleys, 5 mm bore for 6 mm belts.
  Pinned CAD has a 28 mm flange, 18 mm hub, 17 mm overall length, and
  two radial 4 mm features at 90 degrees. RobotDigg GT2-40T-5B-6 shows
  a 30 mm flange, 20 mm hub, 18.5 mm length and two M4 set-screw holes.
  Maker Store USA BELT-GT2-6W-5-TP40 matches the flange, bore and length.
  Supplier confirmation of hub and set-screw dimensions is pending.
  [RobotDigg drawing](https://www.robotdigg.com/upload/attach/201503/5cf87c708e8366d03189112a97c7764d.png) |
  [Maker Store USA](https://makerstore.cc/product/belt-gt2-6w-5-tp40/) |
  [Amazon uxcell 40T 5 mm bore 6 mm belt 4-pack](https://www.amazon.com/dp/B0DNFD441N).
  The uxcell listing shows a 28 mm flange, 17 mm length and two M4 screws,
  but leaves the 18 mm hub diameter and screw positioning unconfirmed.
  It is a candidate for an unpowered fit check.
- [ ] 1 GT2 20-tooth elbow pulley with stepped 6 mm and 5 mm bore.
  The saved 14.6 mm long geometry has a 7.5 mm deep 6 mm section from
  the motor side and a 7.1 mm long 5 mm section on the rod side. Use
  the pinned part as the reference for a machined piece or custom quote.
  The stock listings reviewed had straight bores. The 17.5 mm RobotDigg
  stock pulley also needs an envelope check before selection as a donor.
  [RobotDigg custom pulley](https://www.robotdigg.com/product/14) |
  [Thor designer's fit note](https://groups.google.com/g/thor-opensource-3d-printable-robotic-arm/c/waRPW8Ix4ew)

#### Other mechanical parts

- [ ] 6 smooth steel shafts. The pinned mounted CAD shows two 4 mm
  diameter x 14 mm long and four 5 mm diameter, one each at 14.5, 32, 102,
  and 128 mm. Amazon uxcell lists nominal 4 x 14 mm and 5 x 32 mm solid
  dowels. The 4 mm dowel listing allows 0.02 mm over nominal diameter.
  Verify the supplied shaft diameters against the mating bearings.
  One Amazon 5 x 150 mm two-pack covers all four 5 mm shafts if cut to
  length. Cut 128 and 14.5 mm from one rod and 102 and 32 mm from the other,
  allowing for kerf and deburring. The stock listing gives no diameter
  tolerance. The MISUMI straight shaft catalog supports SSFJ5-32,
  SSFJ5-102, and SSFJ5-128, plus SSFJ5-14.5-LKC using its 0.1 mm length
  option. Checkout availability of these configurations is unverified.
  [Amazon 4 x 14 mm dowels](https://www.amazon.com/dp/B07YKXTNNB) |
  [Amazon 5 x 32 mm dowels](https://www.amazon.com/dp/B07MRHM2RV) |
  [Amazon 5 x 150 mm rod two-pack](https://www.amazon.com/dp/B082ZNSRBN) |
  [MISUMI USA shaft catalog](https://us.misumi-ec.com/pdf/fa/2019/2019_US_0202_003.pdf)
- [ ] 2 wrist shaft collars with set screws. The pinned Art56 model shows
  one per side, with a 5 mm nominal bore, 10 mm outside diameter, and
  5 mm axial width. The collar body has a 3 mm radial set-screw feature.
  The Amazon uxcell and VXB listings match the outside dimensions and use
  a 5.05 mm bore. Verify screw retention and clearance on the actual wrist shafts.
  [Amazon uxcell collar 10-pack](https://www.amazon.com/dp/B0CQ2Q5JGK) |
  [VXB collar](https://vxb.com/products/10pcs-set-screw-collars-505mm-bore-shaft-collars-1) |
  [Pinned wrist assembly](https://github.com/AngelLM/Thor/blob/286b081fe6f056d87c379b884781ef77ff6a0159/freecad-src/AssemblyArt56.FCStd)

### Controller, power, and bench

- [ ] If using the Arduino controller path, 1 Thor ControlPCB and the
  upstream set of 8 A4988 carriers. Confirm board revision and driver fit.
  [PCBWay](https://www.pcbway.com/project/shareproject/Thor_ControlPCB.html) |
  [Pololu A4988](https://www.pololu.com/product/1182)
- [ ] ControlPCB hardware for that path. 8 x 100 uF 16 V SMD capacitors,
  8 x 100 kOhm, 8 x 10 kOhm and 3 x 620 Ohm resistors, 3 LEDs (1206
  resistors and LEDs), 1 x 1N4004 diode, 1 x MF-R700 fuse, 169 male header
  positions, 128 female socket positions, 2 two-position terminal blocks,
  and 24 jumpers. [Thor BOM](http://thor.angel-lm.com/documentation/bom/) |
  [Mouser](https://www.mouser.com/en/c/passive-components/)
- [ ] 4 optical endstops with leads and 1 mechanical microswitch per the
  upstream list. Three optical endstops appear in the CAD.
  [RobotDigg optical endstop](https://www.robotdigg.com/product/155/Optical-Endstop-w/-Lead-Wires-for-3D-Printers)
- [ ] Two-wire 12 V fans. Seven 40 x 40 x 10 mm and four 50 x 50 x 10 mm
  per the upstream list. Six of the small fans appear in the CAD.
  [DigiKey 40 mm](https://www.digikey.com/en/products/detail/wakefield-thermal-solutions/DC0401012V2B-2T0/11593082) |
  [DigiKey 50 mm](https://www.digikey.com/en/products/detail/cooltron-industrial-supply/FD5010S12W7-71-2NSC/22519383)
- [ ] 1 on/off switch, 1 momentary reset button (both 16 mm), controller USB
  data cable, motor and sensor extensions, servo lead, and power inlet.
  [Thor electronics guide](http://thor.angel-lm.com/documentation/electronics/)
- [ ] Specify the motor and gripper supplies, branch fuses, harness, rated
  connectors, terminals and strain relief. Specify independent latching
  motor-power interruption with a manual reset.
  [MEAN WELL](https://www.meanwell.com/productSeries.aspx) |
  [AutomationDirect](https://www.automationdirect.com/adc/overview/catalog/safety)
- [ ] Measure the bench and specify the metal adapter plate, rated
  clamps or bolts, gravity restraint and guarding.
  [McMaster-Carr plate stock](https://www.mcmaster.com/products/plates/material~aluminum-2/material~6061-aluminum/) |
  [Physical dependencies](../../docs/roadmap.md#physical-dependencies)
- [ ] Confirm a suitable USB webcam is available. Liam confirmed on
  November 24 that he has yet to buy one for ARM-01. The workstation plan
  keeps it on a rigid overhead support aimed at the pickup area and bins.
  Exact placement and support hardware remain open.
  [Workstation camera plan](../docs/workstation.md#camera-and-calibration) |
  [Logitech C920s candidate](https://www.logitech.com/en-us/shop/p/c920s-pro-hd-webcam.960-001257)
- [ ] Confirm the remaining workstation items are on hand. This includes one
  computer, three shallow bins, one calibration target, and sample objects.
  [Home Depot bins](https://www.homedepot.com/b/Garage-Tool-Storage-Small-Parts-Organizers/Akro-Mils/N-5yc1vZc28pZb2i)

### Fastener inventory reference

Use these counts to check the hardware reported on hand.

- M2 screws in 4 mm x2, 6 mm x3, 10 mm x2 and four M2 nuts per the
  upstream list. Verify the two 10 mm screws and two extra nuts against
  the build. The mounted CAD shows two M2 nuts and no M2 x 10 screws.
- M3 socket-head screws in 6 mm x4, 8 mm x60, 10 mm x4, 12 mm x35,
  14 mm x2, 16 mm x37, 20 mm x12, 25 mm x16, 30 mm x8, 40 mm x15,
  and 46 mm x8. Count the screws already on hand against these quantities,
  especially the 46 mm length. The build also calls for 155 M3 nuts. Buy
  any shortfalls after checking existing stock.
  If you only need nuts, the [Amazon M3 x 0.5 hex nut 200-pack](https://www.amazon.com/dp/B0CR3S4MZT)
  covers the required quantity. The [Amazon M3 kit](https://www.amazon.com/dp/B0GG8MGH1H)
  includes 270 nuts.
  With one kit, the remaining screw quantities are 8 mm x10, 12 mm x5,
  14 mm x2, 16 mm x7, 40 mm x15 and 46 mm x8. Amazon stocks separate packs
  for [8 mm](https://www.amazon.com/dp/B09LH9GBD2),
  [12 mm](https://www.amazon.com/dp/B0CG299D3N),
  [14 mm](https://www.amazon.com/dp/B0G49944S5),
  [16 mm](https://www.amazon.com/dp/B0DJQGGGJS) and
  [40 mm](https://www.amazon.com/dp/B0D5CKKMDL).
- 4 M4 x 20 screws, 4 M4 nuts, 1 M5 x 16 screw, and 1 M5 nut.
  [Bolt Depot metric hardware](https://boltdepot.com/BrowseList?Category=Socket_screws&Units=Metric)
- 6 M3 heat-set inserts (4.2 mm OD x 3 mm). [Thor BOM](http://thor.angel-lm.com/documentation/bom/)

Thor candidate counts and sources were checked on November 22 against the
[upstream bill of materials](http://thor.angel-lm.com/documentation/bom/) and the
[mounted inventory for the pinned CAD](cad/thor-mounted-geometry-v2.json).
The engineering baseline below records the earlier study.

Liam permits eight total actuators and selected Thor as the first CAD study:
six arm axes driven by seven stepper motors, plus one gripper servo.

## Primary provisional BOM — Thor study

Trace the [pinned upstream Thor revision](https://github.com/AngelLM/Thor/tree/286b081fe6f056d87c379b884781ef77ff6a0159), [upstream BOM](http://thor.angel-lm.com/documentation/bom/) and [electronics guide](http://thor.angel-lm.com/documentation/electronics/). The motor frame sizes below identify upstream categories, **not exact manufacturer-qualified part numbers**. Website contents were retrieved over HTTP on 2026-11-11 after HTTPS fetch failures. Cross-check them against the selected CAD and controller revision before ordering.

| Component | Function | Qty | Proposed model | Est. unit cost | Est. total cost | Relevant specification / compatibility evidence | Supplier/source | Verification status | Purchasing status |
|---|---|---:|---|---|---|---|---|---|---|
| Base stepper | Upstream articulation 1 | 1 | Upstream NEMA17, 40 mm body; exact winding/model TBD | Re-quote | Re-quote | Frame length does not define current, torque curve, shaft or driver compatibility | Thor upstream BOM; manufacturer quote pending | Candidate | Researching |
| Geared steppers | Upstream articulation 2/3 drive arrangement | 3 | Upstream NEMA17, 34 mm body, 5:1 gearing; exact model TBD | Re-quote | Re-quote | Confirm coupled-drive mapping, backlash, gearbox rating and matched motor parameters from CAD | Thor upstream BOM; manufacturer quote pending | Candidate | Researching |
| Wrist steppers | Upstream articulations 4/5/6 | 3 | Upstream NEMA17, 34 mm body; exact model TBD | Re-quote | Re-quote | Actual joint coupling, cable routing and torque-speed behavior need analysis | Thor upstream BOM; manufacturer quote pending | Candidate | Researching |
| Gripper servo | Upstream end-effector actuation | 1 | Upstream lists MG995; exact genuine manufacturer/version unqualified | Re-quote | Re-quote | Voltage, stall current, grip force, parallel-jaw behavior and feedback are unverified; cannot assume interchangeable clones | Thor upstream BOM; qualified source pending | Candidate | Researching |
| Controller and drivers | Seven arm-motor channels plus gripper control | 1 set | Thor ControlPCB or documented alternative; revision and driver selection TBD | Re-quote | Re-quote | Upstream lists A4988 drivers; PCB, thermal capability, pin mapping, firmware and safety behavior need independent qualification | Thor electronics guide / upstream hardware sources | Researching | Researching |
| Homing/limit sensors | Establish reference and travel bounds | 1 set | Upstream optical/mechanical endstop arrangement; exact count/revision TBD | Re-quote | Re-quote | Homing does not provide continuous actual joint-state feedback; assess additional sensing | Thor upstream BOM/electronics guide | Researching | Researching |
| Belts, pulleys, bearings, fasteners | Transmission and structural assembly | 1 set | Exact pinned Thor BOM reconciled to CAD | Re-quote | Re-quote | Verify tooth profiles, lengths, shaft fits, pretension and load paths; do not substitute by appearance | Thor upstream BOM; current suppliers pending | Researching | Researching |
| Printed structure and gripper parts | Reuse upstream arm geometry first | 1 set | Pinned Thor native CAD/STEP/STL as study baseline | Re-quote | Re-quote | Material, print orientation, creep, fit and derivative obligations must be recorded | [CAD reuse plan](../docs/cad-reuse.md) | Candidate | Researching |
| Motor supply and gripper regulation | Separate qualified power domains | 1 set | Exact voltage/current topology TBD after motor/controller selection | Re-quote | Re-quote | Stepper phase current is not directly DC supply current; gripper voltage needs separate verification | Manufacturer selection pending | Researching | Researching |
| Cooling | Motor/driver enclosure thermal management | 1 set | Upstream fans/heatsinks reconciled to chosen revision | Re-quote | Re-quote | Upstream fan list is not thermal qualification for ARM-01 duty | Thor upstream BOM | Researching | Researching |
| Independent stop, distribution and harness | Protected motor energy and restart prevention | 1 set | DC-rated stop switching, fuses, wire and connectors TBD | Re-quote | Re-quote | Include steppers and gripper; manage retained bus energy and gravity collapse | Electrical design pending | Researching | Researching |
| Removable mount and restraint | Load transfer and power-loss protection | 1 set | Metal adapter and rated clamps/bolts; restraint design TBD | Re-quote | Re-quote | Thor mass, center of gravity, bolt pattern and bench capacity are not yet measured | Mechanical analysis / bench survey | Researching | Researching |
| Camera, support, bins and markers | Future calibrated sorting workstation | 1 set | Reuse existing equipment where suitable | Re-quote | Re-quote | All positions require Thor-specific reach, collision and camera validation | Existing inventory and current quotes pending | Candidate | Researching |
| **Thor total** | | | | | **Unknown — re-quote required** | **The $501 comparison below does not apply to Thor** | | | |

The ~$500 target remains a goal; neither it nor the $350–725 planning range is demonstrated feasible for this Thor configuration. Next produce a reconciled exact-part BOM, current quotations with currency/tax/shipping, print material/time, and safety-system cost. Retain original arm geometry for baseline comparison before changing links or transmissions. No substitutions or purchases are authorized by this document.

## Comparison only — previous SO-101-derived allowance

The following **$501 historical engineering allowance is for a hypothetical seven-C001 SO-101-derived configuration, not Thor and not an alternative purchasing approval**. Seven identical low-cost servos may be inadequate at the shoulder/elbow. It remains useful for comparing cost drivers and electrical limits. All USD figures are estimates, not supplier quotations, and exclude tax/shipping, tools, printer ownership and paid CAD licenses. A teleoperation leader is excluded.

| Component | Function | Qty | Proposed model | Est. unit USD | Est. total USD | Relevant specification / compatibility evidence | Supplier/source | Verification status | Purchasing status |
|---|---|---:|---|---:|---:|---|---|---|---|
| Smart servo | Six arm joints + gripper | 7 | Feetech ST-3215-C001 reference only | 18 | 126 | 7.4 V variant; cannot approve shoulder/elbow until full-load analysis; see [evidence](#comparison-actuator-evidence) | [Feetech catalogue](https://www.feetechrc.com/Data/feetechrc/upload/file/20240706/2024%E9%A3%9E%E7%89%B9%E5%AE%A3%E4%BC%A0%E5%86%8C.pdf) / exact-variant distributor quote needed | Candidate | Researching |
| USB bus interface | Host to half-duplex TTL servo bus | 1 | Waveshare Bus Servo Adapter (A), SKU25514 | 10 | 10 | No onboard regulator; manufacturer maximum 5 A. Not whole-arm power distribution. Low-voltage exact-board compatibility needs confirmation | [Manufacturer](https://www.waveshare.com/product/bus-servo-adapter-a.htm), [FAQ](https://docs.waveshare.com/Bus_Servo_Adapter_A/FAQ) | Candidate | Researching |
| Protected DC supply | Motor power | 1 | Regulated supply/regulated conversion, exact model TBD | 70 | 70 | C001 bus must remain within verified servo voltage. Explore ~130 W transient envelope; final supply topology and regenerative behavior unresolved | Manufacturer selection pending electrical design | Researching | Researching |
| Printed links, housings and jaws | Arm/gripper structure | 1 set | Selected licensed upstream geometry, adaptation pending | 25 | 25 | Printable plastic parts only; stiffness, creep, orientation and fit unverified; no CAD imported yet | Upstream CAD review in [reuse plan](../docs/cad-reuse.md) | Candidate | Researching |
| Fasteners/bearings/horns | Link assembly and support | 1 set | Exact upstream BOM after design freeze | 25 | 25 | Counts, bearing seats, horn engagement and preload must match selected revision | Upstream assembly/BOM; quote pending | Researching | Researching |
| Mount plate and clamps | Removable rigid load transfer | 1 set | Metal plate + two rated clamps or bolted adapter, final design TBD | 45 | 45 | Desk material/thickness, pullout, slip and overturning validation required; no printed clamp assumed sufficient | Local metal stock/hardware suppliers, quote pending | Researching | Researching |
| Independent stop circuit | Motor energy interruption | 1 set | Latching mushroom + DC-rated switching device + manual reset | 50 | 50 | Ratings must match DC load and fault current. Direct switching only if documented rating supports it; gravity restraint separate | Safety component manufacturer selection pending | Researching | Researching |
| Distribution/protection/harness | Protected motor power, strain relief | 1 set | Branch fusing, rated connectors and wire, exact parts TBD | 35 | 35 | No whole-arm current through unqualified 5 A adapter/daisy chain. Final fuse and conductor sizes require measured peaks and derating | Electrical design and manufacturer data pending | Researching | Researching |
| RGB camera | Future calibrated overhead perception | 1 | Existing USB UVC camera preferred | 30 | 30 | Host compatibility, resolution, distortion and exposure need tests; no camera integration implemented | Existing equipment or UVC vendor, quote pending | Candidate | Researching |
| Camera support | Fixed calibration geometry | 1 | Rigid overhead arm/tripod | 20 | 20 | Must not move with arm vibration; retention and lens view require checks | Existing mount or hardware supplier, quote pending | Researching | Researching |
| Bins, targets, markers | Three sorting destinations/calibration | 1 set | Low-wall bins + printed calibration board | 15 | 15 | Bin dimensions/poses require geometry and camera validation; paper markers are consumables | Reused containers and printed targets preferred | Candidate | Researching |
| Contingency | Reprints, shipping variance, missing small parts | 1 | Budget reserve | 50 | 50 | Not a purchased component | N/A | Researching | Researching |
| **SO-101 comparison planning allowance** | | | | | **501** | **Not a validated complete design or delivered price** | | | |

Status vocabulary: **Researching → Candidate → Specification verified → Approved by Liam → Purchased → Received → Tested**. Specification verified refers to documented exact-item properties, not physical suitability. Purchasing advances only with Liam's confirmation; test status needs retained evidence.

## Comparison actuator evidence

[Feetech's C001 catalogue](https://www.feetechrc.com/Data/feetechrc/upload/file/20240706/2024%E9%A3%9E%E7%89%B9%E5%AE%A3%E4%BC%A0%E5%86%8C.pdf) identifies ST-3215-C001 as 55 g, rated 5 kg·cm and 650 mA at 7.4 V, versus stall 19.5 kg·cm and 2.5 A. These manufacturer ratings are **not** demonstrated ARM-01 continuous-duty capability. With 1 kg·cm = 0.0980665 N·m, rated torque is approximately 0.490 N·m and stall torque 1.912 N·m.

The [STS3215 A/0 datasheet](https://www.feetechrc.com/Data/feetechrc/upload/file/20200611/6372749961523760249976542.pdf) documents a TTL half-duplex interface and 4–7.4 V input; match the purchased suffix and revision rather than extrapolating across the product family. No 12 V supply may be inferred compatible with C001. The catalogue was found through indexed manufacturer text; direct catalogue fetch timed out in this session, while the eight-page datasheet was read successfully. Accessed 2026-11-11.

## Comparison budget alternatives and release gates

- Reuse a camera, mount, bins and fabrication material to reduce the allowance by roughly $50–90. This does not establish the $350 low-end target as feasible.
- Reserve an **additional $100–250 estimate** if shoulder/elbow need larger actuators, reduction, bearings or counterbalance. That shifts the above allowance to approximately $601–751 before tax/shipping. Final engineering may cost more.
- An existing heavier six-axis platform may improve mechanical confidence but exceed both mass and budget goals; compare whole-system cost, not servo cost alone.
- Do not purchase seven C001s merely to fit $500. Finalize CAD revision, measured downstream masses, working torque margin, thermal test method, electronics topology, mounting and license obligations first.
