# 10. Tile collision, solidity and destruction

## Looks do not decide collision

**Verified:** Cybernoid does not infer solidity from tile pixels. Room-source cells store 16-bit tile/control words. The loader builds a live collision grid from those words; a background-looking tile may be solid, and an animated tile may be a control instruction.

## Passability table

A verified **67-word** table at runtime `$113FC` identifies values whose live collision cell is cleared to zero by the room loader. `$1DD/$1DE` are repeated, so the number of unique IDs differs from the stored word count. Ordinary tiles absent from the table normally remain solid. The reference implementation is `tools/cybernoid_tile_properties.py`, and `outputs/cybernoid_tile_properties.csv` lists all 961 IDs with source classifications for Levels 1–3 and Level 4.

The HTML5 palette and collision overlay use these classifications:

- Green = passable.
- Red = solid.
- Orange = destructible.
- Purple = special/control value; further runtime behaviour may apply.
- Yellow = Level-4 energy-field hazard.

These are a **display key**, not a replacement for the source word or evidence about secondary runtime effects. A tile can belong to a destructible compound even if its individual collision value is passable.

## Destructible tile groups

Verified single-cell destructibles: `$068`, `$069`, `$06B`, `$0ED`.

Recognised larger groups: `$232-$237` (2×3), `$242-$245` (2×2), `$300` organic cannon ten-cell footprint, `$30C` large cannon eleven owned cells. See [Special markers and entities](05-special-markers-and-entities.md) for exact arrangements and contextual cells **not** owned by a structure.

## Control words are not ordinary background tiles

START, PORTAL, RNET, CRP, ELE, side-gun tips, animated mechanisms and other source controls trigger object/setup code while loading a room. A control value can appear in the passability table *and* have additional effects. The editor therefore reports passability, special status and entity ownership separately.

There is **no second hidden background word** underneath a control marker. Moving one requires an explicitly chosen replacement tile.

## Level-4 lethal energy-field exception

The animated source values `$257-$25E` are normally passable in Levels 1–3. When building a Level-4 room, the dispatcher instead substitutes the live collision sentinel `$1234`; collision sensing routes contact to the player death/explosion path. This must be judged from **source ID plus level**. The animation frames displayed on screen do not change the stored source word and must never be used to infer a different collision type during editing.

## Side guns' complete source footprints

```text
31C 31D               fixed two-cell cannon
326 327 328 329       right-facing gun ($329 is controller/tip)
346 347 348 349       left-facing gun ($346 is controller/tip)
```

The last left-gun component has a verified `$359` alternative. All original side-gun source footprints are complete. Runtime firing animations use other graphics IDs. Several same-direction guns in a room share a countdown and may produce a projectile on a different mount from the visible animation. This is an original oddity, not a rule forbidding multiple guns.

## Editing protections

In the first HTML5 releases, raw paint refuses protected control words and known compound footprint cells; atomic semantic object operations remain future work. A **captured rectangle** can include special/hazard/source words for documentation but is marked reference-only if it contains such data; capture/export does not alter GAME. Known original anomalous Level-4 words remain untouched.

## Research evidence and status

Primary sources: original GAME room-loader/passability code; `tools/cybernoid_tile_properties.py`; `tools/cybernoid_semantics.py`; `tools/cybernoid_entities.py`; [Runtime object pools](06-runtime-object-pools.md). Exact editor animation cadence, non-cyclic firing animations and other special/hazard placement operations are tracked in [Further Investigations](Further%20Investigations.md).
