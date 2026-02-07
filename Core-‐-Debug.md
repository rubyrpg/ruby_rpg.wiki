# [Engine::Debug](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/debug.rb)

Draw debug shapes (lines, spheres) for visual debugging. Shapes are rendered after post-processing, always visible on top of the scene.

---

## Class Methods

### `self.line(from, to, color:)` → void

Draws a debug line between two points. Lines are immediate-mode: call every frame you want them visible, they auto-clear after rendering.

**Parameters:**
- `from` (Vector) - Start point in world space
- `to` (Vector) - End point in world space
- `color:` (Array) - RGB color as `[r, g, b]` where each component is 0.0-1.0. Default: `[1, 1, 1]` (white)

**Example:**
```ruby
class MyComponent < Engine::Component
  def update(delta_time)
    pos = game_object.world_pos

    # Draw coordinate axes
    Engine::Debug.line(pos, pos + Vector[10, 0, 0], color: [1, 0, 0])  # X = red
    Engine::Debug.line(pos, pos + Vector[0, 10, 0], color: [0, 1, 0])  # Y = green
    Engine::Debug.line(pos, pos + Vector[0, 0, 10], color: [0, 0, 1])  # Z = blue
  end
end
```

---

### `self.sphere(center, radius, color:, segments:)` → void

Draws a wireframe debug sphere. Rendered as 3 axis-aligned circles (XY, XZ, YZ planes).

**Parameters:**
- `center` (Vector) - Center point in world space
- `radius` (Numeric) - Sphere radius
- `color:` (Array) - RGB color as `[r, g, b]`. Default: `[1, 1, 1]` (white)
- `segments:` (Integer) - Number of segments per circle. Default: `16`

**Example:**
```ruby
class MyComponent < Engine::Component
  def update(delta_time)
    # Visualize collision sphere
    Engine::Debug.sphere(game_object.world_pos, 5, color: [1, 0, 0])

    # Higher detail sphere
    Engine::Debug.sphere(target_pos, 10, color: [0, 1, 0], segments: 32)
  end
end
```

---

## How It Works

Debug lines are rendered to a lower-resolution texture and upscaled with bicubic filtering. This produces smooth, visible lines (~3px thick) despite macOS OpenGL not supporting `glLineWidth` > 1.

```
┌─────────────────────────────────────────────────┐
│  1. Render lines to 1/3 resolution texture      │
│  2. Bicubic upscale + composite onto scene      │
│  3. Result: smooth ~3px lines                   │
└─────────────────────────────────────────────────┘
```

---

## Common Use Cases

**Visualize directions:**
```ruby
Engine::Debug.line(pos, pos + velocity.normalize * 5, color: [1, 1, 0])
```

**Show raycast:**
```ruby
Engine::Debug.line(ray_origin, hit_point, color: [1, 0, 1])
```

**Bounding box corners:**
```ruby
# Draw edges of a box
corners.each_cons(2) { |a, b| Engine::Debug.line(a, b, color: [0, 1, 1]) }
```

**Collision sphere:**
```ruby
Engine::Debug.sphere(game_object.world_pos, collider_radius, color: [1, 0.5, 0])
```
