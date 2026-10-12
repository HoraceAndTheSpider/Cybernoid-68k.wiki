# 6. Runtime object pools and capacity

## Source markers are not the same as live objects

A room may contain more markers than there are runtime records. Different marker families handle exhausted slots differently: some safely skip the new object while others initialise the record beyond their intended band. A semantic editor must model this behaviour rather than apply one generic limit to all source markers.

The main engine object records are `$42` bytes each. A reset clears **213 records**, slots `0..212`. See `tools/cybernoid_semantics.py` and `tools/cybernoid_entities.py` for the existing model and confirmed room counts.

## Runtime slot bands

| Slots | Known usage |
|---:|---|
| 0–11 | auxiliary linked visuals, including RNET companions |
| 13–14 | landing-pad halves |
| 15 | player ship |
| 17 | Back Fire |
| 18 | player projectile |
| 19–32 | generic pickups |
| 31–33 | Cybermace orbiters; overlap upper pickup band |
| 34–41 | RNET primary hostile records |
| 43–52 | ELE linked pairs |
| 54–68 | automatic edge-spawned enemies and pit homing enemies |
| 70–75 | dedicated CRP crawler records |
| 76 | shared CRP overflow in overloaded rooms |
| 96–117 | `$09F` effects/particle children |
| 119–127 | enemy projectiles |
| 129–155 | player special weapons |
| 157–212 | generic room-control/animation objects |

These slot descriptions are not a claim that every range is exclusive; some states and constructors reuse overlapping bands.

## RNET: eight live primaries

Source RNET markers are visited in room **row-major** order. The primary allocator requests slots 34–41 and explicitly checks for exhaustion. Thus source markers 1–8 create live primaries; later markers in that room are skipped. An RNET's later linked companion requests slots 0–11, which may also be touched by other allocators. The HTML5 editor should preserve original excess source markers and eventually show `LIVE` versus `SKIP` roles.

Known over-cap rooms include Level 4 physical rooms 20 (15 source RNET markers), 64 (10), 70 (9). Preserve them; do not mark them corrupt simply for exceeding eight source markers.

## CRP: dedicated slots plus a shared overflow

CRP markers first allocate slots 70–75. The caller does **not** check failure in the same manner as RNET. Exhaustion returns slot 76 and subsequent excess CRP source markers repeatedly overwrite that same slot during room loading.

- First six markers: dedicated slots 70–75.
- Seventh and all later markers: slot 76 is initialised and overwritten in row-major order.
- After room construction, **only the last excess marker** survives in slot 76.

Therefore a room with 26 source CRP markers does **not** create 26 simultaneous crawlers; at most seven live crawler records remain. This is original runtime behaviour, not a reason to auto-repair the map.

## ELE: five pairs hard limit

ELE uses slots 43–52 as **two linked records per pair**. Five pairs fit; the sixth is unsafe because the creation path fails to guard exhaustion before completing the second record. Original peak: four pairs in one room. Safe add/move/delete must count complete horizontal `$1F6/$1F7` and vertical `$1F8/$1F9` pairs.

## Generic controllers: 56 hard limit

A common constructor at `$114C2` draws inactive records from slots 157–212: **56 controllers** total. Source control words using this bank include `$09F`, `$1D5`, `$1E0/$1E1`, `$200/$2E2`, `$232`, `$242`, `$24D`, `$300`, `$30C`, `$31C`, `$329`, `$346`, and **each source cell** in the seven four-frame `$253-$26E` families. Alias controller values `$2E6/$2EE` are also understood by the dispatcher.

A 57th request reaches slot 213, beyond the reset object array. The highest original room found is **Level 4 physical room 77: 52/56 requests**, leaving four available controller records. Use this budget before offering safe special/hazard entity placement.

**Animation graphics and allocation are separate:** the controller consumes one slot regardless of which frame the renderer currently shows. An HTML5 animation preview never creates a controller or changes the GAME source map.

## Other relevant capacities

Automatic edge-spawned enemies use slots 54–68 (15 records). Enemy projectiles use 119–127 (nine records). The `$09F` particle child mechanism uses a transient pool shared with other effects and guards failure, so increasing emitters may reduce actual emitted effects when the pool is busy.

## Global side-gun firing timers (not a pool limit)

All `$329` right-facing guns share timer `$3FF2C`; all `$346` left-facing guns share `$3FF2A`. Individual animation timers coexist with these shared words. The engine can animate a different mount from the mount that emitted the projectile. Original maps contain multiple same-direction guns, including two right guns in Level 4 room 13 and five left guns in Level 4 room 48. **Warn, do not forbid.** Their event-triggered firing graphics must not be mistaken for always-on cyclic animations.

## Editor rule

Read-only inspection and source-accurate group capture are safe even for overloaded rooms. Editing must remain **atomic and capacity-aware** for any mechanism that depends on multiple owned cells or runtime object allocations. Existing Python entity-operation tests remain the parity baseline until equivalent JavaScript mutations are verified.
