# Cybernoid HTML5 Editor — architecture and authoring contract

**Current milestone:** v0.7 (12 October 2026). This is an application reference, **not** new evidence about how the original game works. Original binary findings remain on the numbered game-reference pages. The browser app lives in `app/`; launch `app/index.html`. The Python editor remains read-only legacy reference and is not a runtime dependency.

## Native Amiga filename support (v0.2)

The Amiga file is named **`GAME` without a dot-extension**. The former file-picker `accept` attribute filtered by `.game`, `.bin` and a MIME type, which hid the real file in some macOS/browser selection dialogs. The `app/index.html` input now intentionally has **no `accept` filter**: the browser shows all file names and uses the `Game` constructor to validate supported size, descriptors and source row strides *after* selection. Accepting a filename in the picker is not the same as accepting its binary contents.

The top bar consistently says **Load GAME / Export GAME**. Downloads retain the extensionless `GAME` name. The Cybernoid logo is loaded from `app/Cybernoid Logo.png`; responsive CSS constrains its display width and height even on phones. The app is a static site with relative paths within `app/`, not the legacy Python `editor/` directory.

## Layout

- **Top toolbar:** Load GAME; Import Edits JSON; Save Edits JSON; Export GAME; Undo/Redo; Help.
- **Left:** level buttons, graphical logical room grid, physical-room mapping details, zoom and overlays. Future topology editing is intentionally accommodated in the design but disabled.
- **Centre:** native 320×176 gameplay room displayed at integer zoom; drawing modes and messages.
- **Right:** original 961-tile palette, tile-ID search, classification filter, current tile/cell inspector, edit enabling and audit status.

Panels scroll independently. 20×11 room coordinates map to x/y tile cells. The separate 20×12 front-end screen is deliberately **not** presented as a gameplay room.

## Source model and navigation

The core file `app/cybernoid-data.js` reads the complete supported **383,230-byte** GAME binary into memory. It retains an untouched original byte array and a mutable copy. It checks three level descriptors and all four row-stride values before allowing editing. This is a safety gate against unsupported release/layout variants, **not** proof that all supported-size releases are equivalent.

`Game.layout(level)` contains the allocated logical grid and active slots; `Game.physical(level, logical)` resolves the actual room to display. Runtime addresses convert to file offsets with `offset = runtime - $EE06`, as documented by `tools/cybernoid_project.py`. `Game.roomAddress(level,p,x,y)` handles row-interleaving and Level-4 eight-wide packing. The left-hand map's grid is **presentation**. Changing map topology is research-gated; no adjacency tables, lookup entries or source room packing are rewritten in this release.

See [Levels, rooms and topology](03-levels-rooms-and-topology.md) for the actual address formulae and [Further Investigations](Further%20Investigations.md) for topology research questions.

## Rendering

The browser decodes the original `$1FBE8` bank of 961 16×16, 4-plane tiles into a disposable off-screen Canvas atlas. For each scanline, four big-endian words are consumed in **plane order 0, 1, 2, 3**; bit 15 is leftmost, bit 0 rightmost; the bits combine into a four-bit palette index (`plane 0` = bit 0). Each palette entry is a 12-bit Amiga `$RGB` word with each nibble expanded from `0..15` to `0..255` by multiplying by 17.

Gameplay uses Palette B (`$3FFF0`) in Levels 1–3. Level 4 uses Palette B with indices 0–7 overridden from `$1CD10`. The optional Palette A (`$3FFD0`) toggle is **display-only**. The artwork atlas is regenerated on level/palette-mode changes; no palette values are written by the first release. See [Graphics, palettes and front-end](04-graphics-palettes-and-frontend.md).

## Supported editing operations

Pencil, line (Bresenham geometry), rectangle outline, filled rectangle and bounded same-tile flood-fill operate on **tile IDs**, not pixels. Right-click samples a tile. Undo/Redo group each mouse gesture as one transaction. Geometry here follows the reusable resource-neutral *style* of Indy Heat's `layer-tools.js`; there is no imported Indy Heat game-specific code or brush binary format in v0.2.

**Current safety contract (v0.7):** Ordinary painting never overwrites an existing control marker or owned compound tile. The editor now supports a conservative **add-only** subset of semantic placements (listed below), which create the complete original-game footprint in one Undo/Redo transaction. Unsupported controls, moving/removing existing entities and general raw special painting remain locked. Earlier version sections below record historical behaviour; v0.6 supersedes their former "reference-only" rule for approved objects.

Current protections cover control markers and anchored footprints including `$232`, `$242`, `$24D`, `$300`, `$30C`, `$31C`, `$329`, `$346`, and the landing-pad pair. Four unexplained Level-4 out-of-range words are retained and protected.

## Saving, import and GAME export

**Save Edits** writes a text JSON patch with format name `cybernoid-html5-edits`, version 1, source file CRC32/length and per-cell `{level,p,x,y,before,after}` records. **Import Edits** validates the base source CRC32, cell bounds, unique coordinates, expected before-values and safe placement rules before applying changes. The CRC32 is a convenience guard against accidental mismatches, **not** an authenticity signature.

**Export GAME** generates a *whole* binary by copying the loaded source bytes and writing current edited map words at their documented two-byte offsets. It produces exactly 383,230 bytes for the supported game. Unedited bytes, including source quirks and unmapped blocks, are unchanged. An untouched import→export is byte-identical by construction.

The HTML5 app outputs **GAME** as a full binary and does not overwrite the loaded file on disk. WHDLoad-specific filename and loader changes are deferred until the owner requests that integration; the editor does not alter the WHDLoad slave or BOOT.

## Validation scope — important

v0.2 runs a **bounded, new browser-native audit**: logical mapping sanity; one START source per level matching the start-room table; adjacent `$324/$325` pads; eight Level-4 portal records with trigger/destination grid checks; verified compound footprints; ELE paired endpoints; ≤56 generic controllers per room; and out-of-range room words except the four known anomalies. Errors block GAME export and the status includes the first affected level/physical room/cell where known.

**Not yet equivalent to** `tools/cybernoid_semantics.py` or the full existing Python entity audit. In particular v0.2 does not perform all cross-room warnings, ST/ED inheritance checks or automatic enemy script validation. An audit PASS must not be represented as a complete semantic guarantee or as an Amiga runtime test. Retain the Python tools as reference until parity is verified.

## Known limitations / next milestones

1. Validate exact graphics and source-preserving binary export with the owner's actual GAME; native execution testing is separate.
2. Port remaining semantic validation and atomic entity operations before enabling special-object editing.
3. Provide a separate Tile Editor mode: enlarge an authentic 16×16 indexed raster, adapt reusable Indy Heat pixel tools/stencils/brushes, and write back `$80`-byte planar tile records using the proven format.
4. Investigate runtime room-entry/exit checks and logical slot activation before enabling topology editing on the left.
5. Add controlled palette edit screens and support for original release-profile differences.

## Verification for v0.2

- JavaScript syntax checks passed for `app/cybernoid-app.js` and `app/cybernoid-data.js`.
- A Node-based test loaded the **synthetic 383,230-byte fixture** through the browser binary-model code, verified four level layouts, core audit PASS, and a byte-identical no-edit binary output.
- Static HTML inspection confirmed the `GAME` input has **no `accept` filter**, the toolbar uses `GAME`, and the logo has a relative file URL with bounded responsive CSS sizing.
- A new headless-Chromium UI test was attempted but browser navigation was blocked by the test environment; **v0.2 UI and local filename-selector behaviour still require owner browser testing**. Prior v0.1 browser tests do not constitute v0.2 runtime confirmation.

This is **not** a verified test against the owner's original GAME, actual operating-system file chooser, or native Amiga/WHDLoad execution.

## v0.3: Navigation, palette and tile groups (12 October 2026)

The **Individual tiles** selection is now five columns wide (5 × 54 CSS canvas pixels = 270 px), avoiding the horizontal overflow caused by the former six-column 324 px palette. Indexed tile images still use nearest-neighbour display. Canvas hit-testing uses the same five-column indexing. Zoom now permits 200, 250, 300, 350, 400, 450, 500, 550 and 600 per cent, including +/- keyboard steps. The selected zoom applies to every screen's native canvas dimensions, rather than assuming 20×11 height.

The left-hand **Other Screens** row restores screens from the original GAME without allowing unsupported writes:

| Selection | Original binary source (runtime address) | Tile layout | Display palette |
| --- | --- | --- | --- |
| Menu / High scores | `$50F30` | 20×12 shared faux room | A `$3FFD0` |
| End Level 1 | `$50A30` | 20×8 | Gameplay B by default (presentation palette not yet independently traced) |
| End Level 2 | `$50B70` | 20×8 | Gameplay B by default |
| End Level 3 | `$50CB0` | 20×8 | Gameplay B by default |
| End Level 4 | `$50DF0` | 20×8 | Gameplay B with Level-4 override by default (actual staging untraced) |
| Gameplay HUD strip | `$3FF4E` | 20×2 | Current gameplay palette |

Post-level offsets are sequential `base + (level-1) × $140` (320 bytes per screen). The front-end reuses one tile-template behind menu/high-score text, which is drawn separately by the original game; the editor therefore does not claim to show the complete dynamic menu/high-score presentation. The existing Palette A reference switch still allows comparing palettes for post-level/HUD views; front-end always uses A. Previewing End Level 4 selects the documented eight-colour Level-4 override even if the last gameplay room visited belonged to another level. Runtime palette staging for the presentation screen itself remains under investigation. All these viewers are read-only by design.

The optional **Show player at START** draws a schematic ship outline at a `$02B` tile if the current gameplay room contains one. It does not load graphics or write bytes and must not be confused with authentic player BOB/sprite artwork. Recovering the authentic player artwork and positioning is on [Further Investigations](Further%20Investigations.md).

### Alternative grouped tile selector

`app/tile-groups.js` contains two categories. **Recurring artwork** consists of 2×2 patterns actually counted in the original GAME maps, which can be placed as whole stamps using Pencil. An attempted stamp that overlaps any protected tile or extends outside a room is refused in its entirety. `Game.commit()` receives the collection as one transaction for Undo/Redo. **Compound objects** are reference-only because placing `$242`, `$232`, `$31C`, `$329` and `$346` without their full semantic rules would create unsafe runtime objects. The group selector does not claim these recurring patterns are original engine-managed entities.

The extracted pattern counts and examples (from original `data/GAME`, GitHub `master`, 12 October 2026) are recorded in [Graphics and palettes](04-graphics-palettes-and-frontend.md). New source findings discovered while converting Python should be recorded in their game-reference pages, not only here.

**Testing boundary:** these are browser-editor implementation behaviours. There is not yet a verified end-to-end live Amiga test for v0.3; the original game's animation, player sprite and non-gameplay palette behaviour remain separate topics.

## v0.4 — non-destructive user-selected source groups (12 October 2026)

**Goal:** let an owner point to a meaningful *visual group* in a retail GAME room and share its exact underlying source structure for research/catalogue improvement. This is intentionally separate from permission to place or alter special objects.

Workflow: load GAME; choose **Tile groups → Select group from room**; drag a rectangle over a gameplay room; release; rename the resulting selection; click **Export selected group**. The editor downloads a human-readable `.cygroup.json` file. **Import group** can re-open it in a session. Session captures are not persisted automatically and must be exported to retain them across a new GAME load.

The v1 JSON contract is:

```json
{
  "format": "cybernoid-tile-group",
  "version": 1,
  "name": "Example group",
  "width": 2,
  "height": 2,
  "tiles": [3, 6, 4, 5],
  "source": { "source_crc32": "example-only", "level": 1, "logical_room": 0, "physical_room": 0, "x": 12, "y": 4 },
  "reference_only": false
}
```

The `tiles` array contains **raw source 16-bit words in row-major order**; unlike a PNG it preserves semantics, palette-independent graphic identities, unknown values and exact tile positions. The documented `source` object is provenance, not a runtime structure. GUI export also includes a short human-readable note. The editor validates maximum room dimensions (20×11), array length and unsigned 16-bit values on import. It does not allow code execution or accept arbitrary script content from group files.

A group is **reference-only** if it includes special source words, out-of-bank words, or a known owned component of a compound structure. A selected frame of an animation or a gun tip is not equivalent to a safe independent object placement. Groups made solely of ordinary tiles can be stamped only as complete blocks where every target cell passes the existing protected-cell rules. Capture works even with painting disabled; no source bytes change on capture/export/import alone.

## v0.4 — animation-only display substitution

Gameplay-room rendering and the individual-tile catalogue now display the documented cyclic frames for `$24D/$24E`, `$253-$26E`, and `$1E0/$1E1` RACT. Group previews show the same visual frame substitution, whereas special non-gameplay screens remain static; the underlying JSON export and source-cell inspector always use the original raw words.

The option **Animate known tiles** defaults to on and can be disabled to return to the source artwork. A shared 220 ms preview tick produces visually apparent cycles; this tick is explicitly a provisional editor display choice, **not a verified copy of retail animation timing** or of individual controller initialisation/desynchronisation. The temporary frame substitutions do not affect structural audit, hit-testing, collision classification, any file output, Undo/Redo or group provenance. Only cyclic families with documented frame sequences are included; do not fake event-driven cannon firing or movement of BOB objects.

**Testing still needed:** browser/Safari tests and original GAME/Amiga visual confirmation of timing/phase for representative rooms; reconstruction of safe atomic special/hazard placement remains an investigation task. This release does not claim new 68000 code-level timing facts.

## Wiki publishing correction

The root `wiki/` checkout contains its **own Git history** and is the publication target. The six numbered pages listed as missing in October 2026 were found in `docs/wiki/` but were absent from the root checkout, along with the collision reference page `10-...`. The v0.4 ZIP restores those pages at their canonical `wiki/` paths and updates the Wiki index. Updating the main repository alone may not publish the GitHub Wiki: the owner must commit/push the `wiki/` checkout separately.

**Cross-source group safety:** an imported group with a different recorded source GAME CRC32 is shown as reference-only (rather than silently stamping IDs from a possibly different edition). The provenance guard is an editor decision, not a retail game rule.

## v0.5 — visual-first Tile Groups (12 October 2026)

The Tile Groups pane is now a **compact, selectable image grid**. Each card shows the decoded group preview and a short name; a prominent outline plus tick marks the active selection. A lock icon identifies reference-only groups. Keyboard focus is visibly outlined and button `aria-pressed` follows selection. The selection remains highlighted without rebuilding/scattering the entire list each time a card is clicked, and the list scrolls within the available right-column height.

The three compact actions are Capture, Import and Export; source coordinates, reasons for lock, and usage details are in tooltips. Only a personal/captured/imported group exposes an editable name field. The large introductory instructions and per-item source-stat paragraphs have been removed from the live tool panel. Longer explanations belong in Help and the Wiki, not in the workspace. No tile-group format changes were made in this release.

The navigation panel and editor controls were also shortened: topology remains read-only but now shows a compact `active/allocated slots · physical rooms · START` status with technical lookup details on hover; duplicate explanatory paragraphs have been removed.

### Research dependency before unlocking animated/hazard source edits

The existing Python `tools/cybernoid_entity_ops.py` already specifies transactional add/move/delete operations for source `$253-$26E`, independent RACT `$1E0/$1E1` and the atomic `$24D/$24E` horizontal pair. **This is an established Python capability, not a new v0.5 editing feature.** See [Special markers and semantic entities](05-special-markers-and-entities.md) for the exact preconditions. HTML5 currently permits capture and preview only; it does not enable these source values for raw painting or stamp them from captured groups. The JavaScript audit has not reached complete Python parity.

**Verification:** headless Chromium interaction checks used a synthetic supported-size GAME fixture. Pattern selection/`aria-pressed`, locked objects, personal capture/rename/JSON export and narrow-viewport no-horizontal-overflow checks passed. No Amiga runtime or retail-animation speed measurement was performed.

## v0.6 — validated semantic insertion and faster preview (12 October 2026)

**How to place:** choose a supported animation/control tile from the ordinary tile catalogue, enable editing and click **Pencil** in a gameplay room. An anchor automatically stamps all of its required owned cells, including cells to the left/above the clicked position. Under **Tile Groups → Objects**, the canonical compound brushes can be selected and stamped as complete structures. Captured/imported groups become placeable when their exact source words form a fully supported object; the old `reference_only` flag from v0.4's automatic lock is superseded by current validation, but a mismatched source CRC32 still locks import.

**Single-cell generic controllers:** `$253-$26E` (seven four-frame families, including Level 4 hazards), RACT `$1E0/$1E1`, particle emitter `$09F` and mixed-spawn pits `$200/$2E2` (**Level 4 only**).

**Complete anchor footprints:** `$24D+$24E` two-cell animation, `$232` 2×3 block, `$242` 2×2 block, `$300` organic cannon (ten owned cells), `$30C` large cannon (eleven owned cells, leaving its non-owned contextual bottom-right cell alone), `$31C+$31D` fixed cannon, `$329` right gun and `$346` left gun. The `$346` new placement uses canonical `$349` end-cap; original `$359` variant is preserved when reading source. Choosing an animation frame that is **not** a valid independent source controller (for example `$24E` or `$24F-$252`) does not enable a raw placement.

**Historical v0.6 mutation gate (superseded by v0.7):** the complete destination had to be inside the 20×11 room and each new semantic cell had to be `$000`. Never overwrite an original special or compound cell. Each new generic controller counts toward the room's hard **56-record** budget (runtime slots 157–212; constructor `$114C2`, generic allocator `$10660`). No partial stamping; a failed composite placement changes zero cells. The underlying `Game.commit()` validates again after preview, and saved JSON imports use the same complete-footprint/capacity checks rather than per-cell unchecked writes. The full original Python audit is **not** yet migrated: keep existing conservative export checks.

**Animation display:** the preview interval changed from **220 ms to 150 ms per tick**, an editorial preference, **not** proved retail timing. The prior blanket exclusion of every non-gameplay view was removed: recognised cyclic tile IDs can now animate on the **20×8 end-level layouts** and the HUD strip as preview substitutions, while the menu/high-score faux-room remains a static backdrop. These screens remain read-only. Their raw source words, sprite overlays and dynamic text are not altered by the preview. Any other dynamic end-level content may be a game-drawn object rather than a tile-map frame and requires its own source trace; do not invent missing animation cycles.

**Verification:** JS syntax checks and Node semantic transaction tests passed for single-cell controllers, atomic `$24D` pair, `$242` groups, Undo/Redo, corrupted JSON rejection and byte-identical untouched export. Headless Chromium passed semantic mouse stamping (1/2/4 cells), edit-file roundtrip, exported GAME word verification and a synthetic end-level frame-animation test. All used a **synthetic GAME fixture**, not the owner's Amiga live runtime. Retail GAME animation cadence and special placement acceptance still require Amiga testing.


## v0.7 — atomic replacement of ordinary background tiles (12 October 2026)

**Editor rule change, not new 68000 behaviour.** In v0.6, semantic stamps required every destination word to be `$000`, preventing placement over ordinary scenery. This was a conservative Python-to-HTML5 migration decision, **not a documented limitation of the retail game**. It is now superseded.

A semantic stamp may replace any **unprotected ordinary tile**, including passable `$003` or solid backgrounds; it does **not** first modify the source map to `$000`. Instead the editor builds the complete proposed final footprint in memory, validates its bounds, owned neighbours and the per-room maximum of 56 generic controllers, and either commits the entire operation or leaves the map unchanged. Existing special/control markers, all recognised compound-owned cells and anomalous out-of-range words remain protected against partial replacement; removing or moving an existing mechanism requires a separate semantic operation.

The Undo transaction retains **every original 16-bit word** under the new object, so Undo restores the previous scenery precisely. Save Edits / Import Edits use the same checked, atomic footprint. Both passable and solid ordinary tiles may be replaced; their collision meaning follows the newly written source words, not the overwritten artwork.

**Focused verification:** a synthetic 383,230-byte GAME fixture with original ordinary `$0003` at Level 1 physical room 0 `(10,2)` accepts a one-cell `$253` controller and an overlapping `$24D/$24E` stamp at another ordinary-tile destination; Undo/Redo and saved-edit re-import preserve the original words. Existing protected objects, partial compounds and controller overflow remain blocked. No live Amiga placement test is implied.
