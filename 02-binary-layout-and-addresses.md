# 2. Binary layout and addresses

## Plain-language view

`GAME` is a raw, self-relocating Motorola 68000 binary, **not** an AmigaDOS HUNK executable. Runtime addresses in the current research differ from byte offsets in the input file:

```text
runtime address = file offset + $EE06
file offset     = runtime address - $EE06
```

These equations describe the documented relocated payload; do not apply them to unrelated file envelopes or other releases without checking. Python reference: `tools/cybernoid_project.py` (`RUNTIME_DELTA`, `runtime_to_offset`, `read_u16`).

## File size and envelope

**Verified for the currently researched version:** `GAME` is 383,230 bytes (`$5D8FE`). The relocated payload starts at file offset `$007C`; the six final file bytes `$5D8F8-$5D8FD` are zero and preserved exactly, not silently merged into game data. The browser editor checks known descriptors and row strides before accepting this release profile.

## Fixed addresses

Unless stated otherwise, addresses below are **runtime addresses**.

| Purpose | Address/range | Size or format |
|---|---:|---|
| completion/sequel preview image | `$1DA90-$1F9CF` | 8,000 bytes; 160×100, four planes |
| completion preview palette | `$1F9D0-$1F9EF` | 16 Amiga colour words |
| main tile bank | `$1FBE8-$3DC67` | 961 × `$80`-byte 16×16 tiles |
| Level-4 palette override | `$1CD10-$1CD1F` | eight colour words |
| Palette B restore duplicate | `$1CD30-$1CD3F` | eight colour words |
| Level-4 portal table | `$1659E-$165FD` | eight 12-byte records |
| enemy-script pointers | `$3FCFC-$3FD3B` | 16 longwords |
| Levels 1–3 descriptor pairs | `$3FD4E-$3FD65` | three `(lookup,map)` longword pairs |
| Level 1 logical lookup | `$3FD66-$3FD95` | 24 words |
| Level 2 logical lookup | `$3FD96-$3FDD5` | 32 words |
| Level 3 logical lookup | `$3FDD6-$3FE15` | 32 words |
| gameplay HUD/header strip | `$3FF4E-$3FF9D` | 20×2 16-bit words |
| start-room IDs | `$3FFB8-$3FFBF` | four 16-bit words |
| row strides | `$3FFC0-$3FFCF` | four longwords |
| Palette A | `$3FFD0-$3FFEF` | 16 colour words |
| Palette B | `$3FFF0-$4000F` | 16 colour words |
| enemy-script bytes | `$40217-$40401` | 16 variable streams |
| front-end text/state | approx. `$40402-$40847` | menu/high-score/name-entry strings and commands |
| Level 1 room map | `$4084A-$42227` | interleaved 20×11 rooms |
| Level 2 room map | `$42228-$449AF` | interleaved 20×11 rooms |
| Level 3 room map | `$449B0-$480AF` | interleaved 20×11 rooms |
| Level 4 room map | `$480B0-$50A2F` | direct eight-room-wide grid |
| post-level layouts | `$50A30-$50F2F` | four 20×8 layouts |
| front-end faux room | `$50F30-$5110F` | shared 20×12 backdrop |

Room source formulas and the distinction between *logical* and *physical* rooms are documented in [Levels, rooms and topology](03-levels-rooms-and-topology.md).

## Not all nearby memory is saved image data

The tile bank **ends before `$3DC68`**. Subsequent regions include runtime workspace/blitter-related allocations; treating them as extra tile records shifts graphics and corrupts source interpretation.

## Reason for recording real addresses

Precise locations let future researchers reproduce extraction, follow 68000 callers, compare edition variants, decide whether an edit requires relocation, and eventually label a reassemblable source. Where runtime behaviour has not been proved, record the address and evidence without inventing semantics.
