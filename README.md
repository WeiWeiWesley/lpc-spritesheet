# lpc-spritesheet

A Claude Code plugin that teaches AI agents how to correctly set up [LPC (Liberated Pixel Cup)](https://lpc.opengameart.org/) spritesheets in Godot 4.3+.

## What it does

When you ask Claude to set up an LPC spritesheet, it will:

- Run a pre-flight PNG check to measure actual dimensions **and frame count** (via pixel scan) before writing any regions
- Derive `row`, `loop`, and `fps` from rules — not from a hardcoded table — so any animation the generator produces is handled automatically
- Correctly slice 64×64 frames (or 128/192 px for weapon oversize variants) from the 13-column LPC grid
- Generate `.tres` SpriteFrames resources using the PNG's uid from its `.import` sidecar
- Set up `AnimatedSprite2D` with the right FPS, loop, and `flip_h` for left-facing movement

## Install

```bash
claude plugins install https://github.com/WeiWeiWesley/lpc-spritesheet.git
```

## Usage

After installing, Claude will automatically apply this skill when you ask about LPC spritesheet setup. You can also invoke it explicitly:

```
/lpc-spritesheet
```

## What's covered

| Topic | Details |
|-------|---------|
| Pre-flight check | Python script — reads dimensions via `struct`, scans pixels via Pillow to find actual frame count |
| Derivation rules | `row`, `loop`, `fps` computed from pre-flight output + filename; no hardcoded per-animation table |
| LPC format | 64×64 frames (128/192 for oversize weapons), 13-column grid, 4-row directional layout |
| Approach A | Editor UI walkthrough (SpriteFrames panel) |
| Approach B | Programmatic setup via `_add_anim()` in GDScript |
| Approach C | AI-generated `.tres` file using PNG uid from `.import` |
| Hybrid | Load `.tres` then append animations in code |
| Multi-.tres merge | Merge multiple SpriteFrames resources at runtime |
| Playback | `_play()` guard, `flip_h` for direction, one-shot vs looping |
| Oversize variants | 128 px / 192 px weapon PNGs — frame size detection and region calculation |
| Common pitfalls | 7 documented failure modes with causes and fixes |

## Derivation rules

All animation properties are derived — pre-flight output and filename are the only inputs needed.

| Property | Rule |
|----------|------|
| `frame_count` | `actual_frames` from pre-flight pixel scan |
| `row` | `0` if `rows == 1`; `3` if `rows >= 4` |
| `loop` | `true` if filename contains `idle`, `walk`, `run`, `climb`, or `sit`; otherwise `false` |
| `fps` | `float(actual_frames)` — one full cycle per second; **exceptions:** `idle` → `4.0`, `combat_idle` → `5.0` |

## Animation reference

Values below are from the generator source. Pre-flight is authoritative — use these as a sanity check or when Pillow is unavailable.

| Animation      | Frames | Rows | Loop  | FPS  |
|---------------|--------|------|-------|------|
| idle          | 3      | 4    | true  | 4.0  |
| combat_idle   | 3      | 4    | true  | 5.0  |
| walk          | 8      | 4    | true  | 8.0  |
| run           | 8      | 4    | true  | 8.0  |
| climb         | 6      | 1    | true  | 6.0  |
| sit           | 15     | 4    | true  | 15.0 |
| jump          | 6      | 4    | false | 6.0  |
| hurt          | 6      | 1    | false | 6.0  |
| spellcast     | 7      | 4    | false | 7.0  |
| thrust        | 8      | 4    | false | 8.0  |
| slash         | 6      | 4    | false | 6.0  |
| 1h_slash      | 7      | 4    | false | 7.0  |
| 1h_backslash  | 12     | 4    | false | 12.0 |
| 1h_halfslash  | 6      | 4    | false | 6.0  |
| shoot         | 13     | 4    | false | 13.0 |
| emote         | 15     | 4    | false | 15.0 |
| watering      | 7      | 4    | false | 7.0  |

## Requirements

- Godot 4.3+
- LPC spritesheets from the [Universal LPC Spritesheet Generator](https://liberatedpixelcup.github.io/Universal-LPC-Spritesheet-Character-Generator/)
- Claude Code with plugins support

## License

MIT
