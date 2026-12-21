# ARM-01 print log

**18 of 65 pieces printed. 47 outstanding.** The last owner count was November 25, 2026. No print was reported active. The Kobra 3 Max was reported down November 27. Fit, strength and assembly checks remain open.

[Hardware checklist](bom.md) | [Printer decision and settings](../../nextSteps.md#prototype-print-queue) | [Mac setup](../../docs/mac-setup.md) | [Pinned CAD inventory](cad/thor-printable-assets-v1.json)

## Where to resume

1. Check whether the earlier test CommonBearingFix is still available and fits. If accepted, move one piece from the queue to completed. That brings the count to 19 of 65 and leaves 46 pieces with an estimated 1596.35 g of PLA.
2. Confirm the printer and available PLA. The QIDI Q2 was a replacement candidate. Its bed layout was screened digitally. A change of printer requires fresh slicing and checks of orientation, supports, brim and clearances.
3. The next planned single piece is **Art3Pulley**. The old Kobra estimate was 44.50 g and 2 h 23 min. This printed component is separate from the stepped-bore metal pulley in the [drive checklist](bom.md#timing-pulleys).

The November 25 desktop tracker and Anycubic queue are transcribed here so the counts and estimates can be read on any device. The Windows 3MF projects, G-code and local receipts are outside Git. Project names below identify the original files. Each project already includes the stated quantity.

## Completed pieces

| Part | Printed | PLA estimate (g) |
| --- | ---: | ---: |
| CommonBearingFix (small bearing retainers) | 3 | batch |
| GripperFinger (one gripper finger) | 1 | batch |
| mirrored GripperFinger (the other gripper finger) | 1 | batch |
| BaseBearingFix (base bearing ring) | 1 | 40.60 |
| BaseTop (top of the base) | 1 | 144.51 |
| BaseBot (lower base) | 1 | 288.84 |
| BaseBoxBody (electronics enclosure) | 1 | 316.28 |
| BaseBoxCover (electronics enclosure lid) | 1 | 110.59 |
| Art1Bot (lower part of the first joint) | 1 | 91.88 |
| Art1Top (upper part of the first joint) | 1 | 143.85 |
| Art1GearMotor (base motor pinion) | 1 | 7.40 |
| Art2BodyA (upper-arm body) | 1 | 184.61 |
| Art2BodyB (matching upper-arm body) | 1 | 225.39 |
| Art2BodyUnion (upper-arm joiner) | 1 | 72.17 |
| Art2BodyBCover (successful reprint) | 1 | 78.70 |
| Art2BodyACover1 | 1 | 39.44 |

The first five pieces shared a 25.84 g batch. Including that batch, the completed estimate is **1770.10 g**. The first Art2BodyBCover was rejected. Only its successful reprint counts.

## Outstanding projects

The four-piece plate failed about three times. Both Art2SideCover pieces, Art3Pulley and Art56GearPlate remain in the table. Failed attempts and the rejected cover consumed an unknown amount of filament.

| Anycubic project | Pieces | PLA (g) | Estimated time |
| --- | ---: | ---: | ---: |
| Art1FanHolder x2.3mf | 2 | 4.21 | 0h 24m |
| Art23Optodisk x2.3mf | 2 | 4.79 | 0h 22m |
| Art2BodyACover2.3mf | 1 | 36.70 | 1h 55m |
| Art2BodyAWindow.3mf | 1 | 32.33 | 1h 43m |
| Art2MotorGear x2.3mf | 2 | 15.04 | 0h 58m |
| Art2SideCover x2.3mf | 2 | 126.63 | 4h 31m |
| Art3Body.3mf | 1 | 309.49 | 15h 04m |
| Art3Pulley.3mf | 1 | 44.50 | 2h 23m |
| Art3TensionerBody x2.3mf | 2 | 2.30 | 0h 12m |
| Art3TensionerPulley x2.3mf | 2 | 3.16 | 0h 12m |
| Art4BearingFix x2.3mf | 2 | 2.14 | 0h 09m |
| Art4BearingRing.3mf | 1 | 27.95 | 1h 38m |
| Art4Body.3mf | 1 | 257.09 | 11h 21m |
| Art4BodyBot.3mf | 1 | 37.94 | 2h 00m |
| Art4BodyFan x2.3mf | 2 | 29.55 | 1h 35m |
| Art4MotorFix.3mf | 1 | 4.32 | 0h 17m |
| Art4MotorGear.3mf | 1 | 7.07 | 0h 28m |
| Art4Optodisk.3mf | 1 | 9.20 | 0h 31m |
| Art56GearPlate.3mf | 1 | 51.44 | 3h 02m |
| Art56MotorCoverRing.3mf | 1 | 33.27 | 1h 30m |
| Art56MotorHolderA x2.3mf | 2 | 12.37 | 0h 44m |
| Art56MotorHolderB x2.3mf | 2 | 13.26 | 0h 45m |
| Art56SmallGear x2.3mf | 2 | 17.27 | 1h 05m |
| CommonBearingFixThrough x4.3mf | 4 | 3.83 | 0h 18m |
| GripperActiveArm.3mf | 1 | 3.51 | 0h 14m |
| GripperArm x2.3mf | 2 | 2.33 | 0h 09m |
| GripperBot.3mf | 1 | 27.61 | 1h 36m |
| GripperPassiveArm.3mf | 1 | 3.68 | 0h 14m |
| GripperTop.3mf | 1 | 17.81 | 0h 58m |
| Optional - CommonBearingFix.3mf | 1 | 1.16 | 0h 05m |

These 30 projects cover **45 pieces and 1141.95 g**, including the conditional retainer. Estimates are per project, including brims and supports.

## Geometry holds

| Part | Pieces | Reason |
| --- | ---: | --- |
| Art1Body | 1 | [Original solid and feature history](../docs/thor-full-print-mesh-audit.md) still need acceptance. |
| Art4TransmissionColumn | 1 | [Nonmanifold mesh edges](../docs/thor-column-mesh-diagnostics.md) block packaging. |

Older drafts allow 455.56 g combined for these two pieces. That brings the outstanding estimate to **1597.51 g**. All weights are planning estimates. Actual usage, scrap and remaining spool weights are unknown.

## Keeping the count current

After each print, record the date, part, usable quantity, rejects and any fit observations here. Move only usable copies out of the queue. Update totals here, in the [BOM](bom.md#printing) and in the [handoff](../../nextSteps.md#prototype-print-queue). Record actual weights separately from estimates.
