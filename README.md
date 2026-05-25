# lpc-spritesheet

A Claude Code plugin that teaches AI agents how to correctly set up [LPC (Liberated Pixel Cup)](https://lpc.opengameart.org/) spritesheets in Godot 4.3+.

## What it does

When you ask Claude to set up an LPC spritesheet, it will:

- Run a pre-flight PNG dimension check before writing any frame regions
- Correctly slice 64×64 frames from the 13-column LPC grid
- Handle 4-row (directional) and single-row (`hurt`, `climb`) PNGs automatically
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
| Pre-flight check | Python one-liner to verify PNG dimensions before slicing |
| LPC format | 64×64 frames, 13-column grid, 4-row directional layout |
| Approach A | Editor UI walkthrough (SpriteFrames panel) |
| Approach B | Programmatic setup via `_add_anim()` in GDScript |
| Approach C | AI-generated `.tres` file using PNG uid from `.import` |
| Hybrid | Load `.tres` then append animations in code |
| Multi-.tres merge | Merge multiple SpriteFrames resources at runtime |
| Playback | `_play()` guard, `flip_h` for direction, one-shot vs looping |
| Common pitfalls | 8 documented failure modes with causes and fixes |

## Standard animation reference

| Animation    | Frames | Rows | Loop  | FPS  |
|-------------|--------|------|-------|------|
| idle        | 2      | 4    | true  | 4.0  |
| walk        | 9      | 4    | true  | 9.0  |
| run         | 8      | 4    | true  | 10.0 |
| jump        | 5      | 4    | false | 10.0 |
| hurt        | 6      | 1    | false | 10.0 |
| climb       | 6      | 1    | true  | 8.0  |
| combat_idle | 2      | 4    | true  | 5.0  |
| slash       | 6      | 4    | false | 12.0 |
| 1h_slash    | 13     | 4    | false | 12.0 |
| spellcast   | 7      | 4    | false | 8.0  |
| shoot       | 13     | 4    | false | 13.0 |

## Requirements

- Godot 4.3+
- LPC spritesheets from the [Universal LPC Spritesheet Generator](https://sanderfrenken.github.io/Universal-LPC-Spritesheet-Character-Generator/)
- Claude Code with plugins support

## License

MIT
