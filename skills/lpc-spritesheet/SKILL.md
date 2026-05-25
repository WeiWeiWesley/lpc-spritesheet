---
name: lpc-spritesheet
description: Use when setting up LPC (Liberated Pixel Cup) spritesheets in Godot — AnimatedSprite2D setup, AtlasTexture frame slicing, .tres generation from PNG uid, and hybrid manual/code workflows
---

# LPC Spritesheet Setup in Godot 4.3+

All examples target Godot 4.3+ with no deprecated APIs.

> **Related skills:** **animation-system** for AnimatedSprite2D playback logic and AnimationTree, **assets-pipeline** for PNG import settings and compression, **player-controller** for movement that drives animation state.

---

## 0. Pre-Flight: Measure Every PNG Before Slicing

**ALWAYS run this on every PNG before writing any AtlasTexture region.**

```bash
python3 - <<'EOF'
import struct, sys

path = "path/to/anim.png"

# Basic dimensions (no dependencies)
with open(path, "rb") as f:
    f.read(8); f.read(4); f.read(4)
    w = struct.unpack(">I", f.read(4))[0]
    h = struct.unpack(">I", f.read(4))[0]
rows, cols = h // 64, w // 64

# Actual frame count (requires Pillow: pip install Pillow)
try:
    from PIL import Image
    img = Image.open(path).convert("RGBA")
    actual = 0
    for col in range(cols):
        strip = img.crop((col * 64, 0, col * 64 + 64, h))
        if any(px[3] > 0 for px in strip.getdata()):
            actual = col + 1
    print(f"width={w}  height={h}  rows={rows}  actual_frames={actual}")
except ImportError:
    print(f"width={w}  height={h}  rows={rows}  cols={cols}  [Pillow missing: pip install Pillow]")
EOF
```

Example output:
```
width=832  height=256  rows=4  actual_frames=8
```

---

## 1. LPC Format Rules

Universal LPC Spritesheet Generator produces PNGs where:
- Every **standard** frame is **64 × 64 px** (weapon oversize variants use 128 or 192 px — see Section 8)
- Total width is always **832 px** (13 columns) regardless of actual frame count — unused columns are transparent
- Row count is the only structural variable: most animations have 4 rows, some have 1

**Direction index (when rows = 4):**
```
Row 0 → Up
Row 1 → Left
Row 2 → Down
Row 3 → Right  ← use this; flip_h handles left
```

> Using `y = row * 64` where `row ≥ rows` reads transparent pixels → character disappears.

### Deriving animation properties from pre-flight output + filename

No hardcoded frame table needed. Apply these four rules after running the pre-flight check:

| Property | Rule |
|----------|------|
| `frame_count` | `actual_frames` from pre-flight (pixel scan) |
| `row` | `0` if `rows == 1`, else `3` |
| `loop` | `true` if filename contains any of: `idle`, `walk`, `run`, `climb`, `sit` — otherwise `false` |
| `fps` | `float(actual_frames)` — one full cycle per second; **exception:** `idle` → `4.0`, `combat_idle` → `5.0` |

These rules cover every animation the generator produces, including future additions.

---

## 2. Download Strategy

Use **ZIP: Split by animation** (not the single Spritesheet PNG). Each file is named by animation, making the filename-based rules above directly usable.

Place downloaded PNGs in `res://assets/characters/`.

---

## 3. Three Setup Approaches

### Approach A — Editor UI (professional standard)

1. **Run pre-flight check** (Section 0) to get actual `rows` and `actual_frames`
2. Select `AnimatedSprite2D` → Inspector → `Sprite Frames` → **New SpriteFrames**
3. Bottom panel opens → click `+` to add animation → set name, FPS, loop
4. Click **Add frames from sprite sheet** → select PNG
5. Set grid: **Horizontal = 13, Vertical = `<rows from pre-flight>`** (size auto-becomes 64×64)
6. Click the cells in the correct row → **Add N Frames**
7. Save: Inspector → SpriteFrames dropdown → **Save As** → `res://assets/characters/player_frames.tres`

Common mistakes:
- Setting Horizontal = actual_frames (e.g. 8) instead of 13 (grid columns) → cells are too wide
- Setting Vertical = 4 for a single-row PNG → wrong crop, transparent frames

### Approach B — Programmatic (AI-collaboration / runtime)

Apply Section 1 rules. Run pre-flight first, then fill in the values:

```gdscript
func _build_sprite_frames() -> void:
    var frames := SpriteFrames.new()
    # row=3: 4-row PNG, right-facing  |  row=0: single-row PNG
    # frame_count and fps come from pre-flight + filename rules (Section 1)
    _add_anim(frames, "idle",   "res://assets/characters/idle.png",   3, 3,  4.0, true)
    _add_anim(frames, "walk",   "res://assets/characters/walk.png",   3, 8,  8.0, true)
    _add_anim(frames, "run",    "res://assets/characters/run.png",    3, 8,  8.0, true)
    _add_anim(frames, "jump",   "res://assets/characters/jump.png",   3, 6,  6.0, false)
    _add_anim(frames, "hurt",   "res://assets/characters/hurt.png",   0, 6,  6.0, false)
    _add_anim(frames, "climb",  "res://assets/characters/climb.png",  0, 6,  6.0, true)
    sprite.sprite_frames = frames

func _add_anim(frames: SpriteFrames, anim_name: String, path: String,
        row: int, frame_count: int, fps: float, loop: bool) -> void:
    var texture: Texture2D = load(path)
    frames.add_animation(anim_name)
    frames.set_animation_speed(anim_name, fps)
    frames.set_animation_loop(anim_name, loop)
    for i in frame_count:
        var atlas := AtlasTexture.new()
        atlas.atlas = texture
        atlas.region = Rect2(i * 64, row * 64, 64, 64)
        frames.add_frame(anim_name, atlas)
```

Trade-off: rebuilds every `_ready()` call; not previewable in editor.

### Approach C — AI-generated .tres (best of both)

Read each PNG's uid from its `.import` sidecar, then write the `.tres` directly. The result is a static resource file loadable in one line — no rebuild cost, previewable in editor.

```bash
# Extract uid for a PNG
grep "^uid=" res://assets/characters/walk.png.import | cut -d'"' -f2
```

Load in code:
```gdscript
func _ready() -> void:
    sprite.sprite_frames = load("res://assets/characters/player_frames.tres")
    sprite.play("idle")
```

---

## 4. .tres File Format

A `SpriteFrames` resource file has three sections:

```gdscript
[gd_resource type="SpriteFrames" format=3 uid="uid://<tres-uid>"]

# One entry per PNG referenced
[ext_resource type="Texture2D" uid="uid://<png-uid>" path="res://assets/characters/walk.png" id="tex_walk"]

# One entry per frame (AtlasTexture = one 64×64 crop)
[sub_resource type="AtlasTexture" id="at_walk_0"]
atlas = ExtResource("tex_walk")
region = Rect2(0, 192, 64, 64)   # x=frame*64, y=row*64, w=64, h=64

[sub_resource type="AtlasTexture" id="at_walk_1"]
atlas = ExtResource("tex_walk")
region = Rect2(64, 192, 64, 64)

# Animation definitions
[resource]
animations = [{
"frames": [{"duration": 1.0, "texture": SubResource("at_walk_0")},
           {"duration": 1.0, "texture": SubResource("at_walk_1")}],
"loop": true,
"name": &"walk",
"speed": 8.0
}]
```

**uid rules:**
- `.tres` uid: generate a new unique string (Godot assigns on first save)
- PNG uid: read from `<name>.png.import` — **must match exactly** or Godot breaks the reference
- `sub_resource` ids: any unique string within the file (e.g. `at_walk_0`)

---

## 5. Hybrid Approach — Manual .tres + Code Supplement

When some animations are set up manually (e.g. `combat_idle`) and others programmatically:

```gdscript
func _build_sprite_frames() -> void:
    # Load manual .tres (contains combat_idle)
    var frames: SpriteFrames = load("res://assets/characters/player_frames.tres")
    # Append remaining animations into the same container
    _add_anim(frames, "idle", ...)
    _add_anim(frames, "walk", ...)
    sprite.sprite_frames = frames
```

The `.tres` must exist before the game runs or `load()` returns null.

---

## 6. Multiple .tres Files — Merge Pattern

For large projects where animation sets are maintained separately:

```gdscript
func _build_sprite_frames() -> void:
    var frames: SpriteFrames = load("res://assets/characters/combat.tres")
    _merge(frames, load("res://assets/characters/movement.tres"))
    _merge(frames, load("res://assets/characters/emote.tres"))
    sprite.sprite_frames = frames

func _merge(target: SpriteFrames, source: SpriteFrames) -> void:
    for anim in source.get_animation_names():
        target.add_animation(anim)
        target.set_animation_speed(anim, source.get_animation_speed(anim))
        target.set_animation_loop(anim, source.get_animation_loop(anim))
        for i in source.get_frame_count(anim):
            target.add_frame(anim, source.get_frame_texture(anim, i))
```

---

## 7. Animation Playback

```gdscript
@onready var sprite: AnimatedSprite2D = $AnimatedSprite2D

func _update_animation(direction: float) -> void:
    if direction != 0.0:
        sprite.flip_h = direction < 0.0   # no left-facing PNG needed

    if not is_on_floor():
        _play("jump")
    elif direction != 0.0:
        _play("walk")
    else:
        _play("idle")

func _play(anim_name: String) -> void:
    if sprite.animation != anim_name:     # guard prevents restart every frame
        sprite.play(anim_name)
```

---

## 8. Oversize Weapon Variants

Some weapon layer PNGs use **128 px or 192 px** frames instead of 64 px. The pre-flight check will reveal this: if `width / 13` is not 64, the PNG is oversize.

```bash
# width=1664 → 1664/13=128 → 128px frames
# width=2496 → 2496/13=192 → 192px frames
```

Update `_add_anim` for oversize frames:

```gdscript
# frame_size = 64, 128, or 192 — read from pre-flight
atlas.region = Rect2(i * frame_size, row * frame_size, frame_size, frame_size)
```

The row and loop rules from Section 1 still apply. Only the frame size constant changes.

---

## 9. Common Pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| **Character invisible / disappears during animation** | Row index points beyond PNG height | Run pre-flight; use `row=0` for single-row PNGs |
| Grid cuts wrong — cells are too wide | Horizontal set to frame count, not grid columns (13) | Set Horizontal = 13 |
| `load()` returns null at runtime | `.tres` not saved before running | Save .tres in editor first |
| Wrong direction shown | Row index off by one | Row 3 = East (right); verify in editor preview |
| Manual .tres overwritten on run | Code calls `SpriteFrames.new()` unconditionally | Use `load()` then append, or remove `_build_sprite_frames()` entirely |
| PNG uid mismatch in hand-written .tres | uid copied incorrectly from `.import` | Re-read `uid=` line from `.import` file |
| Weapon animation cuts wrong with 64 px region | PNG uses 128 or 192 px frames | Check `width / 13` from pre-flight; update frame_size |

---

## 10. Implementation Checklist

- [ ] **Pre-flight run on every PNG** — `rows` and `actual_frames` confirmed before writing any region
- [ ] PNGs placed in `res://assets/characters/` and imported by Godot
- [ ] Grid Horizontal = 13; Vertical = actual `rows` from pre-flight
- [ ] `row`, `loop`, `fps` derived from Section 1 rules — not from a hardcoded table
- [ ] 4-row PNGs use row 3 (right-facing); `flip_h` handles left movement
- [ ] Single-row PNGs (rows == 1) use row 0
- [ ] Oversize PNGs (width / 13 ≠ 64) use the correct `frame_size`
- [ ] `.tres` saved before first game run if using `load()`
- [ ] `_play()` guard prevents animation restart every frame
