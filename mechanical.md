# Mechanical design

## Goals

Small enough to sit next to a keyboard, rugged enough to be picked up and dropped back on the desk, and serviceable: every part that might break can be swapped without reprinting the shell. All parts are FDM-printed PLA.

Status tags: ✅ tested or measured · 🔄 printed, test fit pending · 🔧 designed, not yet tested

## Modeling approach

The enclosure is modeled in SolidWorks, and every part is driven by a single global-variable table (~300 parameters: component envelopes, wall thicknesses, clearances, hole positions). When a measured part arrived different from its datasheet, I changed one number and rebuilt, instead of editing each part by hand.

Before each print batch the exported STLs are checked with Python scripts for pairwise interference between all parts, clearance at mating faces, and whether STL meshes are closed.

<!-- TODO: CAD screenshot (isometric) and a section view showing the internal layout -->

## Layout

The 98 × 84 × 52 mm body is split into three zones front to back:

- **Rear:** both drive motors (with encoders) and the power section (charger, buck regulator, power switch) on a separate printed power rack.
- **Middle:** the 2S battery, accessible through a bottom hatch without opening the shell.
- **Front:** speaker, time-of-flight sensor behind a small window, and the ESP32-S3.

Two carrier boards sit on an upper deck. The head (screen eyes, ear LED rings, touch pad, microphone) sits on a neck post and nods on an MG90S servo.

## Key design decisions

### Head faceplate held by magnets

*Status: 🔧 designed, force estimated*

The front face comes off often (screen access), so it is held by four pairs of Ø4 × 2 mm N52 magnets instead of screws or clips. I estimated (not yet measured) the pull force per pair at about 4.6 N with a 0.2 mm gap, dropping to about 2.1 N at 1 mm. Pried from the bottom edge, the face takes about 6–9 N to open and then releases cleanly. Force can be tuned by adding tape over the magnets.

### Locating lip moved for printability

*Status: 🔧 designed; rear shell prints in January*

The locating lip between the head's rear shell and faceplate was originally on the rear shell. The rear shell can only print opening-down, which left just 1 mm of lip touching the bed and the mating face floating. I moved the lip to the faceplate and turned the rear shell side into a relief cut, so the rear shell's whole rim now prints flat on the bed.

### Snap-fit ear cups

*Status: ✅ coupons tested*

The ear cups snap on like a watch back: three short internal bumps engage a 45° groove on the head. Interference is 0.15 mm, chosen after printing test pieces at 0.1 and 0.2 mm (both worked; I took the middle). The failure mode is deliberate: if pulled too hard, the thin cup wall flexes and slides off, and if anything breaks it's the 1 g cup (a 15-minute reprint), not the head shell. An earlier design with a rear snap ring was dropped because the LED ring's 9 mm center hole couldn't fit over it.

### Neck travel limited by geometry

*Status: 🔧 designed*

The servo slot in the head bottom is 34 mm wide, which gives a mechanical stop at about 22.3°. The servo code will limit the nod to ±20°, so the servo never stalls against the shell.

### Fixed-height cliff sensor brackets

*Status: ✅ bench data · 🔄 bracket test fit pending*

I first planned spring-loaded adjustable brackets. Bench data changed that: on a dark desk, sensor readings between 2 and 12 mm height stayed well separated from the "no desk" reading (see test log), and the firmware is designed to set its threshold automatically at startup. Fixed brackets are smaller, need no springs or guide posts, and hold the sensor more rigidly. Height is 8 mm; 6 and 10 mm blocks are spares.

### Motor retention after testing

*Status: ✅ foam test · 🔄 new strap printing*

The motors are held from above by a strap with a foam pad. A three-level test (foam slot 0.4 / 0.5 / 0.6 mm) settled on 0.6 mm. The same test showed the strap only constrained the motor vertically; the motor could still slide sideways. I redesigned the strap (now printing for test fit) with an outer tab and inner legs that also take the force of pressing on the drive sprocket. Rejected options: a collar outside the side wall (only works once the hub is clamped), a block between the two motors (loads the encoder housing), and fixed stops in the shell (block the gearbox from being inserted).

### Battery hatch sized from the real part

*Status: ✅ measured*

The battery's datasheet length is 72 mm; measured, it is 73–74 mm because of the protection board and heat shrink. The hatch opening went from 74 to 76 mm. The pack only has about 1 mm of clearance on each side, so the print checklist includes clearing support residue from the battery bay.

### One-piece expansion dovetail

*Status: 🔧 designed, confirmation print pending*

Accessories mount on a rear dovetail rail through one standard interface block with 0.18 mm clearance per side (confirmation print pending). I dropped a separate PLA latch: PLA is too stiff for a reliable latch-and-slide, and the stacked tolerances of a separate spring piece either jammed or sat proud. A small detent pocket is kept in the shell for a future latch, since it can't be added after printing.

### Fastener consolidation

Screws are consolidated to four M2 types, all 6 mm long. Frequently opened joints use heat-set inserts, not screws into plastic.

## Printing

- Prusa MK4S and Ultimaker at the university makerspace, PLA, 0.15 mm layers.
- Orientation chosen per part so mating faces print on the bed; tree supports only inside the two large shells.
- Current prints are test-fit versions. Fit issues found here go back into the variable table before the final print.
