# Laser stage zone: design

Status: proposed, not started. Tracks openmixer#442.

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

Default clearances are 3.0 m overhead and 2.5 m to the side. They can be raised, not lowered.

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

The confirmation covers one exact layout, projector setup and destination. Changing any of them disarms and clears it. It is not stored, so each app start needs a new check: the rig may have moved. The brightness cap is a share of the projector's power, so the page must not call the outline "eye-safe"; 5 % of a 10 W projector is still 500 mW.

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

## Decisions for the owner

The proposal takes the stricter option on each:

1. The outline check is repeated every time the app starts.
2. Outdoor beams that end on nothing are always blocked.
3. Clearances can be raised but not lowered.

## Sources

- [FAA AC 70-1B with Change 1](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC70-1B_with_chg1.pdf): when to file, the flight zone levels, and the distance formulas used above (2.6 mW/cm² eye limit). Read directly.
- [ILDA, U.S. laser laws and regulations](https://www.lasershowsafety.info/styled/nonstacks/us-laws.html): 3.0 m overhead and 2.5 m to the side, quoted from condition 13(a) of the FDA variance application. **Secondary source:** the FDA text itself was not read.
- IEC TR 60825-3:2022 (laser displays and shows) is a paid document and was **not read**. Someone with access should compare its separation distances with these defaults before stage 3.
