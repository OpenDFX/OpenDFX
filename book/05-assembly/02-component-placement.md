# Component placement

A placement machine picks each part from its tape, tray or tube with a vacuum nozzle, checks it with a camera and puts it down in the wet solder paste.
Modern machines are fast and very accurate, but every part has a target, and smaller targets are harder to hit every time.

What your design controls is the size of those targets and how crowded they are: which packages you choose, and how close together you put them.
Footprint shapes, pin-1 marks and polarity marks also matter a great deal, and have their own chapter (Part 1.4, Footprints and the component library).

## PCB-DFA-021: Use the largest package the board has room for

**Recommendation:** For resistors and capacitors, use 0603 where you have room and 0402 where you need to save space.
Go to 0201 or smaller only when the product truly needs it.
For diodes, transistors, LEDs and chips sold in more than one package, see [PCB-DFA-129](#pcb-dfa-129-when-a-semiconductor-comes-in-several-packages-choose-the-largest-one-that-fits).

**Why:** Smaller parts need more accurate feeders, nozzles, printing and inspection, and slower machine speeds.
They also get less solder (see [PCB-DFA-020](01-solder-paste-and-stencils.md)) and are harder to rework and test.
0603 parts are big enough to carry printed value markings, so inspection cameras can check them; 0402 parts aren't.

**Typical values:** 0603: comfortable · 0402: the everyday floor, placed by the million without trouble · 0201: workable, with more care at every step · 01005 and smaller: only when needed.

**What goes wrong if you don't:** Lower yield, longer lead times and higher prices, for no benefit when the board had room.

**Applies to:** General practice.

**Sources:** [“The pick and place assembly process”](https://www.buzzsprout.com/1066066/episodes/4928099-the-pick-and-place-assembly-process) (Aug 2020), [44:00](https://www.buzzsprout.com/1066066/episodes/4928099?t=2640)–48:00.

*Last reviewed: 2026-12-02*

---

## PCB-DFA-129: When a semiconductor comes in several packages, choose the largest one that fits

**Recommendation:** Many semiconductors, from diodes and transistors to LEDs, regulators and logic chips, are sold in several packages, from easy to build to barely visible.
Before you choose a footprint, look at every package the part is sold in, and take the largest one that fits the space and the product.
Choose a 5-pin SOT-23 rather than a leadless package 1 mm square, for example, or an SO-8 rather than a tiny BGA.
Judge a package by its pitch (the distance between the centers of neighboring pins) and the size of its pads, not by the size of its body.
A BGA with a 0.8 mm pitch is easier to build than a 0.4 mm-pitch QFP, even though the QFP is larger overall (see [PCB-DFA-022](#pcb-dfa-022-at-fine-pitch-choose-a-bga-or-qfn-over-a-leaded-qfp)).

**Why:** Small packages need the same extra care as small resistors and capacitors (see [PCB-DFA-021](#pcb-dfa-021-use-the-largest-package-the-board-has-room-for)), and a finer pitch brings problems of its own.
Small pads need small openings in the stencil, and paste releases badly from a small opening unless the stencil is thin (see [PCB-DFA-020](01-solder-paste-and-stencils.md#pcb-dfa-020-dont-put-one-very-fine-pitch-part-on-a-board-of-large-parts)).
One stencil prints every pad on a side of the board, so a stencil thinned for one tiny part gives every larger part on that side less paste, and a stepped or coated stencil costs more.
The closer the pads, the less room there is for a solder mask dam between them (see [PCB-DFA-032](../01-design-package/04-footprints.md#pcb-dfa-032-put-a-solder-mask-dam-between-every-pad-of-a-fine-pitch-part)).
Mask exposed through film lands less accurately than laser-imaged mask, so it needs extra room round each pad, and at the finest pitches that room leaves a dam too thin to keep (D72).
There, only laser-imaged mask keeps a dam, and laser imaging costs more and not every fab offers it (see [PCB-DFM-046](../03-bare-board-fabrication/07-solder-mask.md#pcb-dfm-046-where-pads-are-close-together-ask-for-laser-imaged-mask-and-open-it-to-the-size-of-the-pad)).
A design program's default mask expansion can leave no dam at all (see [PCB-DFA-033](../01-design-package/04-footprints.md#pcb-dfa-033-set-the-solder-mask-expansion-of-fine-pitch-pads-yourself)).
A 5-pin SOT-23 fits its pads only one way round, so it can't be placed backwards.
A 6-pin leadless package fits either way round, so it depends on a pin-1 mark, and a tiny part leaves little room beside it for that mark or for its reference designator (see [PCB-DFA-034](../01-design-package/04-footprints.md#pcb-dfa-034-make-pin-1-impossible-to-miss) and [PCB-DFA-066](../01-design-package/02-assembly-data.md#pcb-dfa-066-give-every-part-a-unique-reference-designator-placed-next-to-its-own-part)).
The joints of a leadless part are underneath it, where an inspection camera can't see them, unlike the leads of an SOT-23.

![D72: Drawn to scale, plan views of the footprints of one single inverter in three of its packages, side by side at the same scale: a 5-pin SOT-23 with 0.95 mm pitch, a 6-pin USON with 0.5 mm pitch and a 6-pin X2SON with 0.35 mm pitch. Top row: laser-imaged mask with openings the same size as the pads, which leaves dams of 0.35, 0.30 and 0.18 mm between neighboring pads. Bottom row: mask exposed through film, with openings 0.075 mm larger than the pads on each side, which leaves dams of 0.20 and 0.15 mm on the two larger packages and, marked wrong, only 0.03 mm on the X2SON, too thin to keep.](images/three-packages-mask.svg)

*D72 is drawn to scale, after one maker's example land patterns for a single inverter.
The SOT-23 pads are 0.6 by 1.1 mm.
The USON pads are 0.2 by 0.3 mm, with pin 1 0.35 mm long.
The X2SON pads are 0.17 by 0.6 mm.
In the top row, the mask is laser-imaged with openings the same size as the pads, so the whole space between two pads is dam, and all three packages keep more than 0.1 mm.
In the bottom row, the mask is exposed through film, with each opening 0.075 mm larger than its pad on each side, the recommended expansion for film, so every dam is 0.15 mm narrower.
The SOT-23 and the USON still keep 0.2 mm and 0.15 mm, but the X2SON is left with 0.03 mm, too thin to keep.*

**Typical values:** A pitch wider than 0.5 mm is comfortable, and a design program's default mask expansion usually leaves a dam.
A pitch of 0.5 mm is the everyday floor, with the mask expansion set by hand.
Use a pitch of 0.4 mm or finer only when the product needs it.

The two tables below show three of the eight packages that one single inverter is sold in, from the maker's example land patterns and stencil designs.
The first matches D72.
For mask exposed through film, an expansion of 0.075 mm on each side is recommended, and 0.05 mm is the minimum.
A dam of 0.1 mm is the minimum to plan for.

| Package | Size, including the pins | Pitch | Dam, laser-imaged mask at 1:1 | Dam, film-exposed mask at 0.075 mm |
|---|---|---|---|---|
| SOT-23, 5 pins | 2.9 by 2.8 mm | 0.95 mm | 0.35 mm | 0.2 mm |
| USON, 6 pins | 1.45 by 1.0 mm | 0.5 mm | 0.3 mm | 0.15 mm |
| X2SON, 6 pins | 1.0 by 1.0 mm | 0.35 mm | 0.18 mm | 0.03 mm, too thin to keep |

Even at the minimum expansion of 0.05 mm, the X2SON would keep only 0.08 mm.

The second table gives each package's paste opening, the stencil thickness the maker's example is based on, and the area ratio of that opening in a 0.127 mm (5 mil) stencil, the usual thickness for most boards.
Paste releases well only where the area ratio is 0.66 or more (see [PCB-DFA-020](01-solder-paste-and-stencils.md#pcb-dfa-020-dont-put-one-very-fine-pitch-part-on-a-board-of-large-parts)).

| Package | Paste opening | Stencil in the maker's example | Area ratio in a 0.127 mm stencil |
|---|---|---|---|
| SOT-23, 5 pins | 0.6 by 1.1 mm | 0.125 mm | 1.53 |
| USON, 6 pins | 0.2 by 0.3 mm | 0.075 to 0.1 mm | 0.47 |
| X2SON, 6 pins | 0.15 by 0.6 mm | 0.09 mm | 0.47 |

**What goes wrong if you don't:** Solder bridges, parts placed backwards, joints that can't be inspected, and a stencil compromised for every part on the board, all for no benefit when the board had room.

**Example:** Customers have chosen tiny parts for boards with plenty of room for larger ones.
To get every part to solder properly, the assembler had to make compromise after compromise in the stencil.
Had the designers chosen larger parts, the assembler could have made the stencil suit every part, and the whole board would have soldered better.

**Applies to:** General practice.
If a part is sold only in a fine-pitch package, set its mask expansion yourself ([PCB-DFA-033](../01-design-package/04-footprints.md#pcb-dfa-033-set-the-solder-mask-expansion-of-fine-pitch-pads-yourself)), ask for laser-imaged mask ([PCB-DFM-046](../03-bare-board-fabrication/07-solder-mask.md#pcb-dfm-046-where-pads-are-close-together-ask-for-laser-imaged-mask-and-open-it-to-the-size-of-the-pad)), and keep it on the other side of the board from large parts if you can ([PCB-DFA-020](01-solder-paste-and-stencils.md#pcb-dfa-020-dont-put-one-very-fine-pitch-part-on-a-board-of-large-parts)).

**Sources:** [“The pick and place assembly process”](https://www.buzzsprout.com/1066066/episodes/4928099-the-pick-and-place-assembly-process) (Aug 2020), [46:00](https://www.buzzsprout.com/1066066/episodes/4928099?t=2760)–48:00; [“Solder paste printing”](https://www.buzzsprout.com/1066066/episodes/5321710-solder-paste-printing) (Sep 2020), [01:07:00](https://www.buzzsprout.com/1066066/episodes/5321710?t=4020)–01:08:00; [“To BGA or Not to BGA”](https://www.buzzsprout.com/1066066/episodes/19944540-to-bga-or-not-to-bga) (Oct 2026), [16:43](https://www.buzzsprout.com/1066066/episodes/19944540?t=1003)–20:56; a logic maker's datasheet for a single inverter sold in eight packages, with example land patterns and stencil designs (checked Dec 2026); IPC-7525C, stencil design guidelines (area ratio); Chris Denney (author).

*Last reviewed: 2026-12-02*

---

## PCB-DFA-022: At fine pitch, choose a BGA or QFN over a leaded QFP

**Recommendation:** If a chip comes in a 0.4 mm-pitch QFP and a BGA, choose the BGA.
Avoid 0.4 mm-pitch QFPs altogether if you can; 0.5 mm-pitch QFPs are fine.
Choose the very finest packages (0.4 mm-pitch chip-scale packages and finer) only when the product needs to be that small.

**Why:** Fine leads are fragile: they bend in packaging and handling, they don't sit flat (poor coplanarity), and the process drifts.
A BGA or QFN has no leads to damage, and once the printing process is tuned it stays tuned, so its yield is higher.
The drawback is that a defect under a BGA or QFN is harder and more expensive to fix.
At the finest pitches the whole job gets harder: routing needs via-in-pad, the stencil needs coatings or steps, and at about 0.3 mm pitch the part may be dipped in flux and placed with no paste at all, which requires special tools that not every assembler has.

**Typical values:** 0.5 mm-pitch QFP: easy · 0.8 and 0.65 mm-pitch BGA: easy, often easier than a QFP · 0.4 mm-pitch QFP: avoid · 0.4 mm-pitch BGA or chip-scale package: expensive, only when needed · about 0.3 mm pitch: flux-dip assembly.

**What goes wrong if you don't:** Defects that persist however the process is tuned, and some high-volume assemblers refuse to quote 0.4 mm-pitch QFPs at all.

**Applies to:** General practice.
Leaded parts remain the right choice for boards that will be hand-assembled.

**Sources:** [“To BGA or Not to BGA”](https://www.buzzsprout.com/1066066/episodes/19944540-to-bga-or-not-to-bga) (Oct 2026), [11:21](https://www.buzzsprout.com/1066066/episodes/19944540?t=681)–19:32; [“The pick and place assembly process”](https://www.buzzsprout.com/1066066/episodes/4928099-the-pick-and-place-assembly-process) (Aug 2020), [50:00](https://www.buzzsprout.com/1066066/episodes/4928099?t=3000)–53:00; [“Gloves not Mittens”](https://www.buzzsprout.com/1066066/episodes/19269842-gloves-not-mittens) (Jun 2026), [28:00](https://www.buzzsprout.com/1066066/episodes/19269842?t=1680)–29:00.

*Last reviewed: 2026-11-01*

---

## PCB-DFA-023: Leave room around every part, and keep tall parts away from tiny ones

**Recommendation:** Aim for about 1 mm from the edge of one part to the edge of the next.
Where a board is too dense for that, the absolute minimums are in the table below; check with your assembler before designing to them.
Keep tiny parts (0402 and smaller) away from tall ones such as aluminum electrolytic capacitors.

**Why:** A placement nozzle that has just put down a tall part can hit it while placing a tiny part beside it.
A small part placed slightly off can end up under a large part placed next to it, such as a BGA.
Tall parts also cast shadows that hide their neighbors from 3D inspection cameras, and they make rework harder.

**Typical values:** About 1 mm edge to edge, as an everyday rule of thumb (one assembler's).

| Part size (inch / metric) | Absolute minimum gap, side by side | Absolute minimum gap, end to end |
|---|---|---|
| 01005 / 0402 | 0.13 mm | 0.11 mm |
| 0201 / 0603 | 0.18 mm | 0.17 mm |
| 0402 / 1005 | 0.11 mm | 0.08 mm |
| 0603 / 1608 | 0.21 mm | 0.17 mm |

⚠️ **These minimums are hard to achieve.**
They are a leading placement-machine maker's absolute minimums, published by Worthington Assembly.
Use them only after you've confirmed your assembler's machines are specified for them, and agreed it with the assembler before layout.

![D8: Drawn to scale: on the left, a top view of small capacitors 1 mm from a BGA and 1 mm from each other; on the right, a side view of a 10 mm tall aluminum capacitor whose shadow hides a small resistor right beside it from an inspection camera's angled light, while a resistor further away is in clear view.](images/part-spacing.svg)

*D8 is drawn to scale.
On the left, a top view: small capacitors sit 1 mm from the edge of a BGA and 1 mm from each other.
On the right, a side view: a 10 mm tall aluminum capacitor blocks the angled light of a 3D inspection camera.
A small resistor right beside it is in its shadow and can't be measured; a resistor further away is in clear view.
How long the shadow is depends on the camera's angle.*

**What goes wrong if you don't:** Parts knocked off or placed on top of each other, defects that inspection can't see, and boards that are hard to rework.

**Applies to:** Everyday spacing: general practice.
Absolute minimums: varies by manufacturer; check with yours.

**Sources:** [“The pick and place assembly process”](https://www.buzzsprout.com/1066066/episodes/4928099-the-pick-and-place-assembly-process) (Aug 2020), [48:00](https://www.buzzsprout.com/1066066/episodes/4928099?t=2880)–50:00; [“Automated Optical Inspection (AOI) for PCB Assembly”](https://www.buzzsprout.com/1066066/episodes/6598753-automated-optical-inspection-aoi-for-pcb-assembly) (Nov 2020), [45:00](https://www.buzzsprout.com/1066066/episodes/6598753?t=2700)–46:00; [Discrete Component Spacing](https://www.worthingtonassembly.com/s/Discrete-Component-Spacing.pdf) (Worthington Assembly, PDF).

*Last reviewed: 2026-11-01*

---

## Related pages
- [Solder paste printing and stencils](01-solder-paste-and-stencils.md)
- [Reflow soldering](03-reflow-soldering.md)

---
*From OpenDFX for Printed Circuit Boards by Chris Denney · CC BY-SA 4.0*
