# Shader.instanced_sprite

The standard shader for 2D sprites. Uses GPU instancing to batch draw calls for good performance. Supports spritesheet animation via `frameCoords`.

```ruby
material = Engine::Material.create(shader: Engine::Shader.instanced_sprite)
material.set_texture("image", Engine::Texture.for("assets/particles.png"))
material.set_vec4("spriteColor", Vector[1, 1, 1, 1])
material.set_vec4("frameCoords", Vector[0, 0, 1, 1])
```

## Uniforms

| Uniform | Type | Default | Description |
|---------|------|---------|-------------|
| `image` | Texture | - | Sprite texture (shared by all instances) |
| `spriteColor` | Vec4 | - | Tint colour with alpha: `[r, g, b, a]` |
| `frameCoords` | Vec4 | - | UV region: `[x, y, width, height]` in 0-1 range |

## Spritesheet Animation

Use `frameCoords` to select a region of the texture. For a 4x4 spritesheet, each frame is 0.25 x 0.25:

```
┌───┬───┬───┬───┐
│ 0 │ 1 │ 2 │ 3 │  row 0
├───┼───┼───┼───┤
│ 4 │ 5 │ 6 │ 7 │  row 1
├───┼───┼───┼───┤
│...│...│...│...│
└───┴───┴───┴───┘
```

```ruby
# frameCoords = [x, y, width, height] in 0-1 UV space
frame_width = 1.0 / columns
frame_height = 1.0 / rows

# Frame 5 (row 1, column 1) in a 4x4 sheet:
material.set_vec4("frameCoords", Vector[0.25, 0.25, 0.25, 0.25])

# Animate by updating frameCoords each frame:
def update(delta_time)
  @frame = (@frame + delta_time * 10).floor % total_frames
  col = @frame % columns
  row = @frame / columns
  material.set_vec4("frameCoords", Vector[col * 0.25, row * 0.25, 0.25, 0.25])
end
```

## When to Use

- 2D games
- Particle systems
- Bullets / projectiles
- Crowds of similar sprites
- Any 2D elements in 3D space

## Notes

- All instances share the same texture and frameCoords
- Individual instance transforms come from the mesh renderer's instancing system
- Pixels with alpha < 0.05 are discarded
