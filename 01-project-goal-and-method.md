# 1. Project goal and method

## What are we trying to build?

The practical target is a **Cybernoid level editor for the Amiga version** that can:

- show every gameplay room using the original graphics;
- show the logical arrangement of rooms within each level;
- recognise important gameplay objects and control markers;
- edit rooms without damaging unrelated game data;
- save a structured project or shareable editor selections;
- patch those changes back into a playable `GAME` binary.

A full re-source/recompile of the entire game is a possible later step, but it is **not required for normal fixed-size level editing**. The current editor is a browser-native HTML5 application in `app/`, with no Python runtime dependency. Python sources under `tools/` and the legacy `editor/` remain evidence and parity references.

## Why not just treat the game as a big tile map?

Because a room square is not always just scenery. Some numeric values are instructions to the room loader. For example, a room square can mean:

- player start;
- portal trigger;
- automatic enemy spawn limit;
- crawler enemy;
- paired moving object endpoint;
- large multi-tile cannon;
- animated energy field.

Some values also happen to point at valid graphics tiles. The editor needs to know both **the raw 16-bit value actually stored in the room** and **the gameplay meaning the engine assigns to that value**.

## Lossless first, semantic second

### Raw/lossless layer

The extractor retains the original source `GAME`, all known fixed-size data, raw room words, raw palette words, graphics data, enemy-script bytes and unknown/unmapped bytes. Repacking starts from an exact copy of the source binary and writes only known fixed-size fields in place.

### Semantic layer

A separate layer describes room values in human terms: `$1D5` is a portal; eleven cells belong to a `$30C` cannon; one RNET marker may be skipped after its primary pool fills; and two ELE markers form a paired mover. This layer informs safe editing but **never replaces the original source word**.

## Verified milestones

- The Python extractor/repacker has produced a byte-for-byte unchanged round-trip of the documented 383,230-byte GAME image.
- The HTML5 app works directly with the original extensionless GAME file and exports a complete GAME from its preserved source bytes and validated ordinary room edits.
- The browser audit is **not yet** a complete port of the older Python audit. Its results should not be confused with Amiga runtime testing.

## Investigation and delivery workflow

The **root `wiki/` directory is the canonical Wiki checkout** (and may have its own Git repository). This index and its subject pages are permanent game-reference material. Unsolved questions live together in [Further Investigations](Further%20Investigations.md), not in speculative one-off pages.

When converting another Python section into HTML5, inspect the matching original-game evidence, update the appropriate Wiki reference and record any new unknowns in the one investigation register. Editor-only UI decisions belong in [HTML5 Editor](HTML5%20Editor.md).

Editor file changes are supplied as complete replacement files in a ZIP; do not replace live repository files or push commits without the owner's instruction. The owner's own GAME/Amiga observations are the acceptance tests.

## Why some editing remains conservative

The game uses fixed-capacity runtime object pools; a source marker does not necessarily yield an independent live enemy, mechanism or animation. Where verified limits exist, the editor may eventually enforce them through **atomic, semantic** operations. Until then it prioritises read-only inspection and reference-only capture/export for special, animated or compound source groups.
