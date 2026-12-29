# Laser stage zone: design

Status: on hold for research into the guidelines; nothing here is approved for building. Tracks openmixer#442.

## Summary

Every laser frame already passes one gate (`om_laser::Gate`) that blanks points outside a rectangle. Today the operator guesses that rectangle with two sliders, "Size" and "Lowest beam". The stage zone works it out instead: describe the room, the people and the projector, and OpenMixer computes which part of the projector's field may be lit, shows it in a top and a side view, and blanks everything else.

**This is a guardrail against mistakes, not a safety system.** It checks a model, and it cannot see the room or where the projector really points. The operator, the hardware stop, the projector's own scan-fail protection and any permits stay required, as `docs/features/laser.md` says.

## Goals

1. A beam that would enter an area with people in the model is blanked, whatever drew it.
2. The operator sees which beams are refused, and why, before arming.
3. The zone only ever tightens the existing limits.
4. A missing, damaged or changed layout means no output, never the old zone or no zone.
5. The geometry is pure Rust in `om-laser`, tested without a window or hardware.

## Non-goals

- Judging any exposure "safe", or supporting audience scanning.
- Declaring compliance with any rule, or stating a legal beam height.
- Moving heads: DMX fixtures are colour only today, with no pan or tilt.
- Relaying other software's laser content (see the spike decision in `laser.md`).

## The room model

Metres. `x` is across the stage, `y` runs from the stage to the back of the room, `z` is up.

| Item | Fields | Effect |
| --- | --- | --- |
| Room | Width, depth, height; each wall and the ceiling can be marked open | A solid wall or ceiling ends a beam. The floor never does. |
| People area | Rectangle and floor height; several allowed (crowd, balcony, performers) | No-go: the rectangle grown by the side clearance, from the room floor up to its own floor height plus the overhead clearance |
| Object | Box, "ends beams" or "reflective" | A screen or solid set piece ends a beam. A reflective one is no-go. |
| Projector | Position, yaw, pitch, roll, horizontal and vertical scan angle | Where beams start and point |

A new layout has one people area covering the whole floor. The operator shrinks it; forgetting to draw the crowd therefore blocks too much, not too little. Outdoors is a room with every wall and the ceiling open. Boxes are aligned with the room; raked seating is a few stepped areas.

Default clearances are 3.0 m overhead and 2.5 m to the side, the distances in the FDA variance form for a show under an operator's control. Overhead is measured from any surface people may stand on, so a crowd that climbs on chairs needs more. Whether they can be lowered is on hold.

## From room to zone

The field is a 256 × 256 grid of allowed or blocked cells (8 KiB). At a ±20° scan angle a cell is 0.16°, or 7 cm at 25 m. For each cell:

1. Turn the field position into a direction, then rotate it by the projector's aim.
2. Find the first solid surface the ray meets.
3. Block the cell if there is none, or if the ray enters a no-go volume before it.

Three rules keep the errors on the blocking side:

- **Cell size.** No-go boxes are grown, and objects that end beams shrunk, by a cell's half-diagonal at the box's farthest distance, so a thin object cannot fall between rays.
- **Unknown scanner mapping.** Projectors map input to angle linearly or by tangent, and the two differ by up to 0.3° at ±20° and 1.1° at ±30°. A cell is allowed only if both mappings allow it.
- **Margin.** Blocked areas then grow by an angle, 2° by default (0.9 m at 25 m), for aiming and measuring error.

A projector inside a no-go volume, or a field with nothing allowed, is an error and cannot be armed.

### Worked example (also a test)

Projector 5 m up, level, ±20°. The crowd stands on the floor and ends 25 m away; a solid wall is at 30 m.

| Step | Lowest beam |
| --- | --- |
| Clear 3 m at 25 m: atan(2 / 25) | 4.6° below level |
| With the 2.5 m side clearance: atan(2 / 27.5) | 4.2° below level |
| With the 2° margin | 2.2° below level, "Lowest beam" about −0.10 |

## Gate changes

`Limits` gains an optional zone; the existing brightness, size and height limits still apply first. Two points need care:

- **Segments, not only points.** The current rectangle is convex, so a line between two allowed points stays inside it. A zone with a balcony cut out is not. The gate therefore walks the cells from the previous sample to each lit one and blanks the sample if any is blocked. It does so even when the previous sample was dark, because real scanners lag the signal, and it carries the last position across frames.
- **Order.** The zone is applied before the dwell and minimum-extent checks, so a figure cut down to a small remainder is blanked whole.

As now, points are blanked, never clamped onto the border.

## Outline check and arming

If the projector is knocked by 5°, beams move 2.2 m at 25 m and the model still shows no problems. So with a stage zone on, arming has two steps:

1. **Check outline.** With the room clear of people and the projector at its own lowest power, OpenMixer traces the edge of each allowed area through the gate. The operator compares it with the room.
2. **Arm.** Available only after the operator confirms that outline.

The confirmation covers one exact layout, projector setup and destination. Changing any of them disarms and clears it. It is not stored, so an app start always needs a new check: the rig may have moved. It should also be repeated for each show (see the research below). The brightness cap is a share of the projector's power, so the page must not call the outline "eye-safe"; 5 % of a 10 W projector is still 500 mW.

The outline also exposes a mirrored or upside-down axis, which software cannot detect. If the outline is symmetric, a mirrored axis makes no difference.

With the stage zone off, arming works as it does today.

## Interface

A "Stage zone" section in Settings → Laser:

- Top and side views. Items are dragged; every value also has a number field, so nothing needs a mouse.
- The allowed field is drawn as beams, refused parts in the error colour with a pattern as well, not colour alone.
- A list of findings that names the item: "Beams reach Balcony 1", "Beams leave through the open ceiling".
- With no findings it says "No problems found in this model". The word "safe" is not used.

Rust computes the zone, the shapes and the findings; TypeScript only draws them. Colours come from theme tokens.

## Outdoors

A beam that ends on nothing is blocked, with no override in the MVP. A single "legal height" cannot be offered: the rules depend on the country, the airspace and the beam. In the US, the FAA asks for Form 7140-1 at least 30 days ahead for visible beams above 50 nW/cm² in navigable airspace. By its formula a 1 W, 1 mrad beam stays above that level for about 50 km.

## Wavelength and power

Colour is not a safety control. For visible beams, eye hazard comes mainly from power, spread and exposure time. By the FAA's formula, a 1 W, 1 mrad beam exceeds the 0.25 s eye limit out to about 221 m; 10 W reaches about 700 m. The MVP keeps beams away from people and shows no exposure figure. A hazard-distance readout can come later if it is labelled as information.

## Code

- `om-laser/src/stage/`: `layout` (types, validation), `geometry` (rays and boxes), `zone` (the grid and findings), `outline`. No new dependency.
- `om-laser/src/gate.rs`: the zone and the segment walk.
- `om-ui/src/preferences/laser.rs`: the layout, with the next free preferences version. Damaged layout data marks the layout invalid, which refuses arming; it does not fall back to defaults.
- `openmixer/src/laser_service.rs`: the outline mode, the confirmation and disarm on change. The zone is computed when the layout changes, not per frame.
- `om-ui-tauri`: the Laser page.
- Docs: `laser.md`, `DESIGN_PATTERNS.md`, the user guide.

The audio thread is not involved.

## Tests

- The worked example, within one cell.
- A balcony, a reflective object, an open wall and an upside-down projector each block the expected directions.
- Property test: for random layouts, a finely sampled ray through any allowed cell never enters a no-go volume before a solid surface.
- Property test: adding a zone never lights a sample the current gate blanks.
- A segment that jumps across a blocked area between two allowed points is blanked, also across a frame boundary.
- Arming is refused with no outline confirmation, after any layout change, and with damaged layout data.
- Window screenshots of the editor in each theme and at the minimum size.

None of this replaces a check on a real projector by someone qualified to run it.

## Stages

1. Geometry, zone and findings, with tests.
2. Gate: zone and segment walk.
3. Preferences, outline check and arming.
4. The top and side view editor.
5. Hardware check.

Later, on the same geometry: a 3D view, saved venues, venue presets, several projectors, rotated boxes, fixture models, moving heads with pan and tilt limits.

## Alternatives considered

- **Compute only the two slider values.** Much smaller, but a rectangle cannot leave out a balcony or a performer.
- **Start in 3D.** Placing things accurately is harder in 3D, and the front end has no 3D library yet. The geometry is the same, so 3D can be added without redoing it.
- **Polygons instead of a grid.** Exact, but combining several cut-outs, the margin and both scanner mappings is far more code to get right than a grid.

## Guidelines research (2026-12-27)

What the sources say, and what it means here. This is a reading by a developer, not legal advice.

| Source | What it says | Read |
| --- | --- | --- |
| 21 CFR 1040.11(c) | Limits demonstration lasers to Class IIIa. It says nothing about operators, automation or distances; those come from the variance needed to exceed that class. | In full |
| FDA Form 3147 (04/24), variance conditions | Above Class I limits: at least 3.0 m above any surface the public may stand on, and 2.5 m below or to the side of any place they may be. Shows are under the "direct and personal control" of a trained operator, placed where all beam paths can be seen at all times, who stops the light in any unsafe condition. Projectors are fixed in place, and masking is part of the system design. | Conditions a to k |
| FDA Form 3640 (08/26), sample checklist | In general, 3 m vertical and 2.5 m horizontal under operator control; 6 m vertical and 2.5 m horizontal without continuous operator control. | Relevant parts |
| ILDA Category A standard, **draft** 7.4 (2022) | The operator has no other duties while the laser is on. A software mask is tested before each show with test patterns. Masking is for the top, bottom and sides of the field, not small areas such as balconies. No beams that end on nothing. | Relevant parts; a later version was not looked for |
| IEC TR 60825-3:2022 | Class 3B and 4 only under a trained operator. Has sections on a display safety record and scan-fail safeguards, and separation figures for an auditorium, a nightclub, a balcony and unattended beams. | Free preview only; **the distances are not in it** |
| ANSI Z136.10 (entertainment) | Not published; the committee page shows it at comment adjudication. | Committee page |
| ANSI Z136.1 | The FDA form names it, or an equivalent standard, for controlling access to radiation areas. | **Not read** |

### What this changes

1. **The DJ should not count as the laser operator.** Someone mixing cannot watch every beam path, and the ILDA draft gives the operator no other duties. Our figures follow the music by themselves, so the design needs a separate person with their own stop. This matters more than the zone, and it applies to the laser output that exists today.
2. **Balconies.** The ILDA draft advises against relying on a mask for them. The proposal above cuts them out of the zone. The cautious reading is to refuse a layout where the projector's field reaches a balcony, and to ask for a different aim or a physical mask.
3. **A smaller MVP may be enough.** If masking is only for the top, bottom and sides, computing a rectangle from the room covers it, with no grid or segment walk.
4. **The outline check belongs to each show, not each app start.** The app can stay open across two shows.
5. **Unattended use is out of scope.** The 6 m figure is recorded, not offered as a mode.

### Still to find out

- The separation figures in IEC TR 60825-3:2022 and what it says about automated shows (paid document).
- What ANSI Z136.1 asks for that affects this design (paid document).
- Rules outside the US, starting with the UK guide that replaced HS(G)95 and the CAA's outdoor guidance.
- A review by a laser safety officer before any of this is built.

## Decisions on hold

Not to be settled until the research above is done:

1. When the outline check is repeated.
2. Whether outdoor beams that end on nothing can ever be allowed.
3. Whether clearances can be lowered.
4. Balconies: cut out of the zone, or refuse the layout.
5. Grid or computed rectangle for the MVP.
6. How the app asks for an operator who is not the DJ.

## Sources

- [FAA AC 70-1B with Change 1](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC70-1B_with_chg1.pdf): when to file, the flight zone levels, and the distance formulas used above (2.6 mW/cm² eye limit). Read directly.
- [FDA Form 3147](https://www.fda.gov/media/72256/download), variance application, and [FDA Form 3640](https://www.fda.gov/media/72658/download), laser light show reporting guide.
- [21 CFR 1040.11](https://www.law.cornell.edu/cfr/text/21/1040.11).
- [ILDA Category A Laser Show Standard, draft 7.4](https://s3.amazonaws.com/publiceditorial.qtxasset.com/live-design/ILDA-Cat-A-Standard-v07pt4.pdf). Marked as a draft, not official ILDA policy.
- [IEC TR 60825-3:2022 preview](https://cdn.standards.iteh.ai/samples/103204/82ee2f0d6cc44336a899fb36b5371e7d/IEC-TR-60825-3-2022.pdf).
- [ANSI Z136.10 subcommittee](https://z136.lia.org/committees/standards-subcommittee/ssc-10-entertainment-displays-exhibitions).
