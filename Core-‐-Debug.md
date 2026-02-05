# [Engine::Debug](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/debug.rb)

Draw debug shapes for visual debugging. Lines are rendered after post-processing, always visible on top of the scene.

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
