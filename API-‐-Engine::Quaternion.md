# Engine::Quaternion

Mathematical representation of 3D rotation. Avoids gimbal lock issues that euler angles have. Combine rotations by multiplication.

Think of a quaternion as "the action of rotating" - multiply them to chain rotations.

---

## Class Methods

### `self.from_euler(euler)` → Quaternion

Creates quaternion from euler angles.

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

Converts to euler angles (degrees). May produce unexpected values due to multiple valid representations.

### `to_angle_axis` → Vector

Returns axis-angle representation. Vector direction is axis, magnitude is angle in degrees. Useful for angular velocity.

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/quaternion.rb
