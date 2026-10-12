# Further Investigations — Cybernoid Amiga

**Single register of unresolved questions.** Keep genuine game-engine facts on the permanent subject page; keep this page for open questions, evidence needed and investigation priorities. Do not start parallel investigation pages or repeat completed research. Updated for HTML5 editor v0.4 (12 October 2026).

Confidence terminology: **Verified** = backed by original binary/runtime path or live testing; **Strong inference** = plausible but not completely proved; **Unresolved** = insufficient evidence; preserve source data verbatim.

## Priority 1 — room topology and changeable level maps (Unresolved)

**Already verified:** 20×11 room tiles; 150 physical gameplay rooms; physical counts 15/23/32/80; logical slot allocations 24/32/32/80, eight slots per row; Levels 1–3 have physical lookup tables at `$3FD66`, `$3FD96`, `$3FDD6`. Level 4 uses direct logical/physical mapping. Normal transitions adjust logical room by ±1 or ±8. See [Levels, rooms and topology](03-levels-rooms-and-topology.md).

**Open questions before a user-editable topology map:**

- Which gameplay code decides whether a ship can exit a room on each edge? Are visual/collision edges sufficient, or are there explicit active-slot/boundary tests?
- Which conditions gate a transition into a slot currently marked inactive? The original inactive lookup entries are real zero words, not sentinel values.
- Does the engine assume a fixed width of eight logical slots, and are row counts/counters and map traversal constants hard-coded?
- Is it safe to *remap* an existing active logical slot to a different physical room without adjusting other linked data, including room start locations, portal transitions and special events?
- Can an allocated-but-inactive slot become safely active without data relocation, and what visible display/navigation effects result?
- Which additional changes would be needed to change the actual number or arrangement of physical room allocations? This is beyond fixed-size repacking.

**Next evidence:** trace the room-exit and lookup code, document runtime entry points and conditions, then test a deliberately minimal lookup remapping on a **disposable copy of GAME**, recording its exact before/after lookup and all START/portal relationships. Until proved, the HTML5 left-hand room grid is **read-only topology** and does not expose remapping or slot activation.

## Priority 2 — HTML5 feature parity and edit/export validation (In progress)

- Port the remaining semantic checks from `tools/cybernoid_semantics.py` and `tools/cybernoid_entity_ops.py`. First HTML5 release checks core invariants only; it must not claim complete Python audit parity.
- Implement atomic move/add/delete for supported special entities, preserving the verified owner/underlay rules. Do not add a ninth portal record without relocation research.
- Investigate the highest-priority non-destructive editing workflow for START, landing, cannon and ELE pairs before enabling their manipulation.
- Validate the browser import and source-preserving export on the owner's actual original GAME; local first-pass synthetic-binary testing is not equivalent to live hardware testing.

## Priority 3 — tile/palette authoring (Planned)

- Implement a 16×16 indexed pixel tile editor with palette operations, brushes, Undo/Redo, and exported bitplanes. Base drawing geometry can borrow resource-neutral routines from the Indy Heat editor.
- Define safe operations on the 961 existing tile IDs versus speculative extra tiles. Current bank is a fixed `$80`-byte record ×961, with fixed-size repacker restrictions.
- Check tile usage and animation families before providing destructive graphics edits; tiles used by source control sequences may have relationships not apparent from their appearance.
- Add editing for Palette A, Palette B and the Level-4 `$1CD10` eight-word override, with awareness of the `$1CD30` Palette B restore table.
- Consider whether front-end faux-room/HUD editing should be separate screens/modes rather than ordinary gameplay rooms.

## Known binary anomalies (Unresolved; unchanged)

Four Level-4 source words lie outside the tile bank range `0..960`; all four are in the same aligned 512-byte file block `$3E200–$3E3FF`:

| Level 4 physical room | Tile (x,y) | Runtime address | File offset | Raw 16-bit word | Possible low-byte interpretation |
|---|---|---|---|---|---|
| 40 | (2,10) | `$4D1F4` | `$3E3EE` | `$086F` | `$006F` |
| 44 | (5,8) | `$4D01A` | `$3E214` | `$B087` | `$0087` |
| 44 | (6,8) | `$4D01C` | `$3E216` | `$8D26` | `$0026` |
| 47 | (18,9) | `$4D1EC` | `$3E3E6` | `$0F4B` | `$004B` |

**Strong inference**, not proven: isolated high-byte corruption could explain all four. Values `$006F`, `$0026` and `$004B` occur elsewhere as ordinary tiles. `$0087` is otherwise absent from gameplay but is a valid blank/solid tile. **Do not repair, convert or normalise these values automatically.**

**Next evidence:** locate and compare a trusted second copy of the **same release/edition**; record edition identity and hashes before comparing.

## Game editions / source profiles (Unresolved)

The installer supports multiple releases, and Action Amiga/original-release graphics differ. Source selection should eventually rely on release-specific signatures (hash/size/descriptor profile), with separate layout profiles rather than treating every binary as identical. Current HTML5 loader deliberately refuses a file with a different size, descriptor or stride profile. Find trustworthy binaries and prove profile-to-format differences.

## RNET auxiliary pools (Partially understood)

The first eight RNET primaries are live; later source markers are skipped. Companions explicitly request low object slots 0–11, which broader transient allocators may also reuse. Preserve real runtime ordering and consider additional observations before enabling arbitrary creation. See [Runtime object pools](06-runtime-object-pools.md).

## ST/ED inherited endpoint semantics (Partially understood)

Automatic edge-spawn endpoints are kept in global words that persist across some room builds. Some authentic maps contain ED-only arrangements, and Level 4 uses row 9 in some DOWN cases. Editing a room can therefore affect subsequent rooms through inherited state; no general-purpose ST/ED editor until route-dependent effects are better established. See [Special markers](05-special-markers-and-entities.md).

## Full source/recompile capability (Long term)

Game-data modelling is much further advanced than a complete reassemblable source. Pending work includes broad code labelling/reassembly comparison, loaded-image/BSS/workspace mapping, relocation strategy for expanded data, cross-version confidence and complete binary build verification. **Not required for the current fixed-size editor.**

## Already solved — do not reopen without contradictory evidence

- All 150 physical rooms and their current logical topology.
- The authentic 961-tile 4-bitplane bank, palettes, Level-4 override, and front-end 20×12 faux-room distinction.
- Fixed-size source-preserving round-trip in Python; the HTML5 output currently uses the unchanged extensionless `GAME` filename (WHDLoad integration deliberately deferred).
- START/landing relationship, eight Level-4 portal records, ELE pairing, compound cannon bodies, ordinary collision passability table, generic controller cap, RNET/CRP source/runtime over-capacity behaviour, enemy-script bytecode basics.
- Multiple same-direction `$329` and `$346` guns are legal but use shared firing timers and may exhibit mismatched animation/projectile timing; **do not** impose a one-gun restriction.

When a task closes an open question, move its final answer into the corresponding permanent reference page, remove it from the active questions here and link to the new reference. Avoid duplicating the long technical detail across both pages.

## v0.3-specific research requests (12 October 2026)

- **Player ship source graphics and render position:** locate authentic player BOB/ship graphics, palette and drawing origin relative to the source `$02B` START tile. At present the optional HTML5 preview is explicitly schematic. Do not represent it as pixel-accurate original artwork until runtime code and graphics have been traced.
- **Post-level screen palette/staging:** the fixed 20×8 tile layouts at `$50A30` etc. are located and can be previewed. Confirm the original palette-selection and any dynamic overlays applied when these screens are displayed; v0.3 uses gameplay Palette B (with a manual Palette A comparison option).
- **More reusable visual tile groups:** the initial raw-map 2×2 patterns are evidence-backed but not exhaustive. Identify larger repeating groups (3×2, 4×2, border/edge motifs, animations) by map occurrence and visual inspection, distinguishing environmental patterns from semantic runtime entities. Do not allow their placement if a complete safe semantic mutation is not yet available.

## v0.4 — animation timing, game-object display and safe placement (October 2026)

**Documented, not an open question:** source `$24D/$24E` five-step displayed pair sequence; seven `$253-$26E` independent four-frame families (descending for `$253-$256`); RACT `$1E0 → $308-$30B` and `$1E1 → $304-$307`; Level-4 live collision `$1234` for source `$257-$25E`. Refer to [Special markers and entities](05-special-markers-and-entities.md), [Graphics and palettes](04-graphics-palettes-and-frontend.md), and [Tile collision](10-tile-collision-and-destruction.md) rather than re-deriving those mappings.

**Unresolved runtime details to investigate in focused passes:**

1. Exact timing and phase-update 68000 code paths for `$24D`, `$253-$26E` and RACT. Identify counter increments and room-entry initialisation, including whether multiple controllers share an update cadence or phase offsets. HTML5 v0.6 currently uses a **150 ms preview**, not a proven retail frame rate.
2. Event-driven graphics for `$31C/$329/$346` guns, including source/tip replacements and their shared global firing timers. Do not run these as unconditional animation loops. Identify any other special/hazard graphics whose source tile is a controller rather than a static frame.
3. The runtime behaviour of independent energy-field control cells in Level 4, including collision sentinel `$1234`, the animation frame shown and any neighbouring effects. This affects safe placement/editing, not merely drawing.
4. Complete semantic insertion/movement/deletion rules, runtime capacities and underlay ownership for the animated families, portals, pits, RNET, CRP, special pickups, ST/ED and large cannons. Port existing Python semantic transaction validation **before** exposing special-group stamping.
5. Independent player-ship BOB graphics for an authentic START preview (the current preview remains schematic); matching original graphics/palette/origin is a separate targeted investigation.

**New evidence collection tool:** v0.4's **Select group from room** exports `.cygroup.json` records with actual source cell IDs, dimensions and room coordinates. The owner can provide a captured selection to identify larger visual group candidates, animation adjacency, alternative component shapes, or unusual source controls. This is evidence from the map **not proof of independent safe placement or a complete runtime entity**. When a group is understood, add the verified rule to the relevant subject reference, update the built-in group catalogue and remove any completed issue here.

**Documentation status:** the root `wiki/` is the canonical GitHub Wiki checkout; `docs/wiki/` is the historical mirror. Restore/push missing root Wiki pages before removing old documentation. Do not treat an existing `docs/wiki` file as a publicly available GitHub Wiki page until it has been added and pushed in the separate Wiki checkout.

## Investigation pass — atomic animated/hazard placement readiness (12 October 2026)

Comparison of the current HTML5 restrictions with the existing, previously tested Python entity-operation model shows that the editor **does not need another discovery pass just to establish the elementary map footprint** of `$253-$26E`, `$1E0/$1E1` or `$24D/$24E`. The precise source-cell ownership and Add/Move/Delete constraints are already implemented in `tools/cybernoid_entity_ops.py`; they have now been recorded in [Special markers and entities](05-special-markers-and-entities.md). Do not repeat this Python-level analysis when porting them.

**Implemented in v0.6:** the approved atomic **Add** subset has been ported to `app/cybernoid-data.js`: independent `$253-$26E`, RACT, `$09F`, Level-4 pits, the `$24D/$24E` pair and canonical compound anchors. It enforces $000 destinations, complete footprints, 56-controller budget and all-or-nothing import/stamping/Undo. Previously captured `.cygroup.json` groups can become placeable where their contents now form a verified whole object. Browser checks used a synthetic fixture only.

**Implementation still open:** tested atomic *move/delete* operations (including choosing replacement tiles), special cases such as fixed-count START/portal/landing and ELE pairs, capacity-driven RNET/CRP ordering, full legacy audit parity and other engine-managed pickups/markers. Do not broaden insertion to arbitrary SPECIAL IDs or allow editing existing linked objects without atomic backend support.

**Original-runtime research still open:** locate the 68000 update counters/phase logic for each animation family, determine exact game-time cadence and controller phase initialisation, test inserted `$257-$25E` cells in a spare Level-4 room against native GAME execution, and assess any interactions with nearby control markers or other runtime slots. These remain **unverified**; the current browser's fixed preview period is illustrative. Similarly, event-driven cannon firing frames are not unconditional loops.

UI requirement for all follow-on passes: keep the Tile Groups panel visual and intuitive (preview thumbnails, short names, selected outline/tick, lock icons and tooltips), avoiding explanatory paragraphs. This is also mandatory in root `AGENTS.md`.

## End-level animation and display investigation (October 2026)

**Editor issue resolved:** v0.4/v0.5 disabled animation substitution on all non-room screens via a drawing shortcut. v0.6 allows already-known cyclical source tile IDs to preview on post-level layouts and HUD; menu/high-score remains a static backdrop. This fixes the UI omission without altering GAME bytes.

**Still unresolved in retail GAME:** which original post-level visuals are animated tile controllers versus separate dynamically drawn text, objects and effects? The raw 20×8 post-level maps live at runtime `$50A30` onward (one `$140`-byte layout per level); find the live end-of-level renderer/timer before claiming accurate non-tile sprite movement or cadence. Need a genuine GAME frame-source census and owner live-game comparison; current browser testing uses synthetic 20×8 layouts. The **150 ms interval is not a traced engine constant**.
