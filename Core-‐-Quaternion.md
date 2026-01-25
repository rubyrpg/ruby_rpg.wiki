# [Engine::Quaternion](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/quaternion.rb)

Mathematical representation of 3D rotation. Avoids gimbal lock issues that Euler angles have. Combine rotations by multiplication.

Think of a quaternion as "the action of rotating" - multiply them to chain rotations.

## Common Examples

```ruby
# Create from Euler angles (degrees) - pitch, yaw, roll
look_down = Quaternion.from_euler(Vector[-30, 0, 0])   # tilt down 30°
turn_right = Quaternion.from_euler(Vector[0, 90, 0])  # face right

# Rotate around a specific axis
spin = Quaternion.from_angle_axis(45, Vector[0, 1, 0])  # 45° around Y

# Chain rotations (order matters!)
# This turns right THEN tilts down
combined = look_down * turn_right

# Apply to a game object
game_object.rotation = Quaternion.from_euler(Vector[0, 45, 0])

# Rotate over time (in update loop)
def update(delta_time)
  # Spin 90 degrees per second around Y axis
  spin_speed = 90 * delta_time
  current = game_object.rotation
  rotation_this_frame = Quaternion.from_angle_axis(spin_speed, Vector[0, 1, 0])
  game_object.rotation = rotation_this_frame * current
end
```

## Why Quaternions?

Euler angles are intuitive but break at certain orientations (gimbal lock). Quaternions avoid this and interpolate smoothly.

| Euler Angles | Quaternions |
|--------------|-------------|
| `Vector[pitch, yaw, roll]` | 4 components (w, x, y, z) |
| Easy to read | Not human-readable |
| Gimbal lock at ±90° pitch | No gimbal lock |
| Can't interpolate smoothly | Smooth interpolation |

**Rule of thumb:** Use Euler angles for setting initial rotations, quaternions for runtime manipulation.

---

## Class Methods

### `self.from_euler(euler)` → Quaternion

Creates quaternion from Euler angles.

**Parameters:**
- `euler` (Vector) - 3-component vector of angles in degrees

### `self.from_angle_axis(angle, axis)` → Quaternion

Creates rotation around an axis.

**Parameters:**
- `angle` (Float) - Degrees to rotate
- `axis` (Vector) - 3-component axis to rotate around (must be non-zero)

---

## Constructor

### `Quaternion.new(w, x, y, z)` → Quaternion

Direct component construction. Components are not human-readable - prefer factory methods.

**Parameters:**
- `w` (Float) - W component
- `x` (Float) - X component
- `y` (Float) - Y component
- `z` (Float) - Z component

---

## Instance Methods

### `==(other)` → Boolean

Compares quaternion components.

**Parameters:**
- `other` (Quaternion) - Quaternion to compare

### `*(other)` → Quaternion

Combines rotations: applies `self` then `other`.

**Parameters:**
- `other` (Quaternion) - Second rotation to apply

**Returns:** Combined rotation

### `to_euler` → Vector

Converts to Euler angles (degrees). May produce unexpected values due to multiple valid representations.

### `to_angle_axis` → Vector

Returns axis-angle representation. Vector direction is axis, magnitude is angle in degrees. Useful for angular velocity.

