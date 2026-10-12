# 5. Special markers, compound entities and animation families

## One source word per tile

Every gameplay cell stores **one 16-bit word**. There is no second hidden background word underneath a special object. If a source cell contains `$1D5` for a portal, that word is both the stored tile value and an instruction for the room loader. Removing or moving the portal therefore requires choosing a replacement tile explicitly. The editor must never guess its old underlay.

## Common source markers

| Word(s) | Meaning |
|---:|---|
| `$02B` | player START |
| `$09F` | particle/environment emitter |
| `$1D5` | Level-4 portal trigger |
| `$1E0/$1E1` | RACT animation controllers |
| `$1E2-$1E9` | automatic edge enemy ST/ED markers |
| `$1F0/$1F1/$1F4/$1F5` | RNET directional hostiles |
| `$1F2` | Cybermace bonus |
| `$1F3` | special-weapon ammunition bonus |
| `$1F6-$1F9` | ELE paired mover endpoints |
| `$1FA` | Back Fire pickup |
| `$1FC-$1FF` | CRP crawlers |
| `$200/$2E2` | Level-4 mixed pickup/homing-hostile pit |
| `$232`, `$242` | 2×3 and 2×2 destructible anchors |
| `$24D/$24E` | two-cell animated mechanism |
| `$253-$26E` | seven independent four-frame animation families |
| `$300`, `$30C` | organic and large destructible cannon anchors |
| `$31C` | fixed cannon controller |
| `$324/$325` | landing-pad halves |
| `$329/$346` | right-/left-facing side-gun controllers |

These are room-source values, not independent sprites that may be added without considering object allocations or linked tiles. See [Runtime object pools](06-runtime-object-pools.md).

## Semantic ownership: whole groups, not isolated tile tips

An *entity* is the editor's grouping of source-map cells belonging to one mechanism. This ownership model is derived from the existing Python `tools/cybernoid_entities.py`, `tools/cybernoid_tile_properties.py` and `tools/cybernoid_entity_ops.py`. It does not replace the authentic raw map words.

### `$232` (2×3) and `$242` (2×2)

```text
$232 $233        $242 $243
$234 $235        $244 $245
$236 $237
```

Each has one controller anchor and multiple owned cells.

### `$300` organic cannon — ten owned cells

```text
       300
       066
062 064 063 065
05C 05D 05E 05F
```

The last `$05F` may instead be `$210` in one verified original occurrence. Treat that as a supported original variant.

### `$30C` large cannon — eleven owned cells

```text
116 117 118 119
11A 30C 30D 11D
11E 30E 30F ???
```

The bottom-right `???` at anchor offset `(+2,+1)` is **not owned** by the cannon, although its destruction behaviour can affect nearby content. The original uses several values there, including `$121`, `$049`, `$04A`, `$04B`, `$003`. Semantic moves must leave that contextual cell alone.

### Animated horizontal pair `$24D/$24E`

Only `$24D` instantiates the controller; `$24E` must be the immediate right neighbour. The original sequence of displayed pairs is:

```text
24D 24E
24F 250
251 252
24F 250
24D 24E
```

**Verified frame sequence; runtime cadence not yet documented.** The displayed frames do not replace source-map words. A game-data editor must preserve the 24D/24E pair as one atomic entity.

### Independent `$253-$26E` four-frame cells

Each source cell is a separate controller and picks its initial phase. Verified families:

| Source IDs | Display sequence behaviour | Source/collision significance |
|---|---|---|
| `$253-$256` | four frames; **descending** phase order | solid |
| `$257-$25A` | four frames; ascending phase order | passable L1–3; Level 4 lethal |
| `$25B-$25E` | four frames; ascending phase order | passable L1–3; Level 4 lethal |
| `$25F-$262` | four frames; ascending phase order | solid |
| `$263-$266` | four frames; ascending phase order | solid |
| `$267-$26A` | four frames; ascending phase order | solid |
| `$26B-$26E` | four frames; ascending phase order | solid |

Level 4 creates a live collision sentinel `$1234` for `$257-$25E`. Those cells can be passed through in Levels 1–3 but cause a lethal collision in Level 4. Their visual display sequence does **not** alter their source value or collision classification.

### RACT controllers `$1E0/$1E1`

`$1E0` displays frames `$308-$30B`; `$1E1` displays `$304-$307`. The two source controls are independent one-cell controllers, **not a compulsory pair**. The HTML5 editor previews these cycles without asserting original exact timing.

### Fixed and side cannons

- `$31C` fixed cannon: source `$31C $31D`; firing animation uses `$31E/$31F`, `$320/$321`, `$322/$323` pairs. These are **event-driven**, not assumed to cycle continuously.
- `$329` right-facing gun: `$326 $327 $328 $329` source strip; original six four-cell firing frames referenced by code at `$4014C`.
- `$346` left-facing gun: `$346 $347 $348 $349`, with one `$359` alternative end cap; original six four-cell firing frames referenced by code at `$4017C`.

Multiple same-direction side guns **are legal** in original maps. Their global firing words `$3FF2C` (right) and `$3FF2A` (left) are shared, so a projectile may appear at one mount while animation appears at another. Warn about this engine behaviour; do not invent a one-gun limit. Do not preview repeated firing as an unconditional tile animation.

## ELE paired movers

`$1F6` start → `$1F7` end on the same row; `$1F8` start → `$1F9` end on the same column. Up to **five pairs** per room can safely instantiate (two object records per pair). High-level editing must move or delete the complete pair and preserve capacity.

## Portals

Each Level-4 portal is a `$1D5` map marker **plus** one of eight 12-byte records at `$1659E`. Each record has six words:

```text
source room | source trigger X | source trigger Y
destination room | destination X | destination Y
```

The six fields are actually `{source_room,trigger_x,trigger_y,destination_room,destination_x,destination_y}`. Stored pixel coordinates convert from room tile grid using `X=tileX×16+32` and `Y=tileY×16+24`, in both directions. Runtime matches source **room plus coordinates**, so separate portals may share a source room when trigger coordinates differ. The current table is fixed at eight entries; arbitrary ninth portal creation is not supported.

## START and landing pad

One `$02B` START marker per level must agree with the logical start-room table. Each level also has one adjacent `$324/$325` landing-pad pair. Treat both as fixed-count move/re-target operations, not independent tile painting.

## ST/ED automatic edge markers

These describe one side's automatic spawn bounds but do **not** always behave as a conventional ordered start/end pair. Some original configurations are ED-only; Level 3 logical room 23 has two ED DOWN markers, Level 4 room 40 has an ED DOWN without ST, and Level 4 rooms 51/55 use row 9 for DOWN markers. Runtime endpoint globals may persist between room builds. Do not normalise original arrangements or enable generic placement until route-dependent behaviour is understood.

## Source preservation and HTML5 editing status

The browser supports **non-destructive group capture/export**, including these source control words. A captured group is data for review, not authorisation to stamp a single controller or incomplete mechanism. Special/control/compound groups remain **reference-only** until their atomic edit operations and Python audit parity are ported. The browser's animated previews draw temporary frame substitutes without changing the 16-bit source words. The sample preview speed is illustrative, not proven retail timing.

## October 2026 investigation: what is already safe in the established operation model?

This pass cross-checked **existing** `tools/cybernoid_entity_ops.py` against `tools/cybernoid_entities.py`, `tools/cybernoid_semantics.py` and the current HTML5 editing restrictions. It identifies the exact *known implementation contracts* for the next JavaScript port; it does **not** claim new original-game timing measurements or that these operations have yet been tested in the HTML5 runtime.

| Source mechanism | Proven/implemented Python operation model | Capacity / restrictions |
|---|---|---|
| `$253-$26E` | Any source word in the seven four-frame families may be treated as an independent **one-cell** controller. `add_single_controller`, `move_single_controller` and `delete_single_controller` retain the original 16-bit source word. | Each added cell costs **one** generic controller. New destination defaults to original tile `$000`, or else requires an **explicit** overwrite decision. No independent linked neighbour is required. |
| `$1E0` / `$1E1` | Independent single-cell RACT controllers, supported by the same single-controller operations. | Each costs **one** generic controller. They are **not** mandatory source pairs. |
| `$24D/$24E` | Special atomic `add_animated_pair_24d`, `move_animated_pair_24d`, `delete_animated_pair_24d` operations. The owned adjacent pair must be complete before a move/delete. | Exactly two horizontally adjacent cells; anchor cannot be at X=19; **one** controller cost for `$24D`, **none** for `$24E`. |
| `$200` / `$2E2` | Single-cell mixed pit controller supported in the established backend. | **Level 4 only** and **one** generic controller each. `$2E6/$2EE` are known engine aliases deliberately excluded from ordinary Add. |

All Add operations check the current room's generic-controller budget: slots `157..212`, at most **56** total. The old Python backend rejects a request that would exceed `used + cost <= 56`. Move/Delete additionally check the expected source word and require a deliberately selected clear/underlay tile; the default is `$000`, never an inferred hidden background. The Python backend does not silently overwrite a non-zero destination (`_ensure_cells_available`, default `allow_overwrite=False`). The browser must preserve those behaviours, group multi-cell operations into one Undo transaction and validate before GAME export.

**Important hazard distinction:** the original level-dependent behaviour is independent of this UI editing policy. `$257-$25E` source cells are passable in Levels 1–3 but produce lethal collision sentinel `$1234` in Level 4. It would be incorrect to disable every such source tile in Level 4 merely because it is dangerous, *or* to allow its placement as an ordinary graphic tile without the controller budget and intentional hazard choice. Exact runtime animation timing/phase and collision-with-neighbours remain separate research questions.

**Status:** Python semantic editing constraints are established and can inform a focused JavaScript port. The v0.5 browser release changes presentation only. Gameplay proof of newly inserted hazards and the original update timing remain outstanding; see [Further Investigations](Further%20Investigations.md).

## Current browser authoring policy — v0.6 (not new runtime discovery)

The established add rules in `tools/cybernoid_entity_ops.py` have now been transferred as conservative **atomic insertion** into `app/cybernoid-data.js`. This is an implementation milestone based on the already documented game structures, not evidence of different retail engine behaviour.

- Independent source controllers `$253-$26E`, `$1E0/$1E1`, `$09F` and L4-only `$200/$2E2` can be inserted into `$000` cells. Every insertion consumes one of the **56 generic controller slots**.
- `$24D` creates its exact `$24D/$24E` source pair (one controller; five-frame animation). No source-only `$24E`, `$24F-$252` placement is permitted.
- Selecting known compound anchors (`$232`, `$242`, `$300`, `$30C`, `$31C`, `$329`, `$346`) places the full canonical owned footprint. The `$30C` contextual bottom-right square is not an owned cell and is left untouched.
- Canonical multi-tile templates can be stamped as groups; partial or ambiguous source arrangements remain reference-only. Semantic insertion refuses any existing non-zero destination value and does not remove/move existing objects. The 56-controller cap applies to the **whole resulting room**.
- New source words are written through the same transaction guard whether placed with the mouse or imported from saved JSON. Runtime tests of newly inserted mechanisms remain required; especially event-driven cannon firing and Level 4 lethal fields.

**Separate display change:** animation preview is now 150 ms per step and documented cyclic tile-ID families may be drawn on the original end-level tile backdrops. This does **not** prove they are ticked at that rate during the actual post-level scene, nor reconstruct dynamic objects drawn over those backgrounds.
