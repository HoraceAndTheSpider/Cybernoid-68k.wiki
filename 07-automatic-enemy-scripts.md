# 7. Automatic enemy scripts

## What these scripts do

ST/ED room markers bound automatic enemy appearances at one edge. Instead of a unique hard-coded movement path for every room, the game chooses from **16 stored bytecode streams**, four for each direction: `BOTTOM_0..3`, `TOP_0..3`, `RIGHT_0..3`, `LEFT_0..3`.

## Storage

The 16 big-endian **longword** script pointers occupy runtime `$3FCFC-$3FD3B`. The script byte streams in the documented release span runtime `$40217-$40401` inclusive; each ends with `$81`. Source decoding and a lossless raw/derived model already exist in `tools/cybernoid_project.py` (`extract_scripts`) and `tools/cybernoid_semantics.py` (`decode_enemy_script`).

## Current script starts (sorted by storage address)

```text
LEFT0   $40217
LEFT1   $40231
LEFT2   $4025A
LEFT3   $4026F
RIGHT0  $40290
RIGHT1  $402A2
RIGHT2  $402BB
RIGHT3  $402CF
TOP0    $402F0
TOP1    $40307
TOP2    $4031D
TOP3    $40333
BOTTOM0 $4033F
BOTTOM1 $40387
BOTTOM2 $403AC
BOTTOM3 $403CD
```

## Three-byte script header

```text
object_count, animation_start, animation_end
```

`object_count` is 1 or 2 in the current library. Two means that the spawn path seeks/uses an adjacent second live-object record. Do not confuse `animation_start`/`animation_end` in this **enemy script header** with independent room-source animation families `$253-$26E` or RACT markers.

## Decoded bytecode

| Encoding | Meaning |
|---|---|
| `$81` | loop to first command after the header |
| `$82` | fire one enemy projectile |
| `$85` | fire three enemy projectiles |
| `$80 count dx dy` | repeat a signed `(dx,dy)` movement pair for `count` updates |
| `$83 count` | remain stationary for `count` updates |
| `dx dy` | otherwise perform one signed movement pair |

`count=$84` requests random duration: the repeated movement instruction uses a random value masked with `$3F`; wait uses a random value masked with `$1F`. In movement pairs, signed bytes represent delta X and delta Y.

All 16 streams in the currently researched GAME decode completely with this interpreter, but the raw bytes remain authoritative.

## Editing status

The fixed-size repacker does not relocate scripts. Any future script editor must preserve the exact allocated stream boundaries and the final `$81` terminator, or first establish a safe relocation/re-source mechanism. The existing HTML5 editor does **not yet** expose bytecode editing. The current tile-animations preview is unrelated to simulation of these enemy scripts.
