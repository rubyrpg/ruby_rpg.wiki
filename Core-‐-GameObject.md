# [Engine::GameObject](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/game_object.rb)

All entities in the game are game objects. You can think of them like DOM elements - you can move them around, add behaviour, and nest children.

They have `pos`, `rotation` and `scale` to locate them in the scene. They form a hierarchy where children have transforms relative to their parent. Moving a parent moves all its children.

Game objects have `components` - classes that inherit from `Engine::Component` that define behaviour. This is where most of your game code lives.

```ruby
Engine::GameObject.create(
  name: "My Object",
  pos: Vector[0, 0, 0],
  rotation: Vector[0, 0, 0],
  components: [
    MyComponent.create(speed: 10)
  ]
)
```

---

## Serialization

Uses the `Serializable` pattern. Use `.create()` instead of `.new()`.

| Attribute | Type | Description |
|-----------|------|-------------|
| `name` | String | Object name for identification |
| `pos` | Vector | Position relative to parent |
| `rotation` | Quaternion | Orientation relative to parent |
| `scale` | Vector | Scale relative to parent |
| `components` | Array | Attached Component instances |
| `parent` | GameObject | Parent object (or nil) |

---

## Class Methods

### `self.objects` → Array

All active `Engine::GameObject` instances.

### `self.destroyed_objects` → Array

Objects scheduled for deletion at end of frame.

### `self.destroy_all` → void

Marks all objects for destruction at end of frame.

### `self.create(name:, pos:, rotation:, scale:, components:, parent:)` → GameObject

Factory method to create a new GameObject. **Do not use `.new()` directly.**

**Parameters:**
- `name` (String) - Object name for identification. Default: `"Game Object"`
- `pos` (Vector) - Position relative to parent. Default: `Vector[0, 0, 0]`
- `rotation` (Vector | Quaternion | Numeric) - Rotation relative to parent. Converted to Quaternion. Default: `0`
- `scale` (Vector) - Scale relative to parent. Default: `Vector[1, 1, 1]`
- `components` (Array) - Components to attach. Default: `[]`
- `parent` (GameObject | nil) - Parent object. Default: `nil`

---

## Instance Methods - Transform

### `pos` → Vector

Position relative to parent (3 components: x, y, z).

### `pos=(value)` → void

**Parameters:**
- `value` (Vector) - New position (3 components)

### `rotation` → Quaternion

Orientation relative to parent.

### `rotation=(value)` → void

**Parameters:**
- `value` (Quaternion) - New rotation

### `scale` → Vector

Scale relative to parent (3 components).

### `scale=(value)` → void

**Parameters:**
- `value` (Vector) - New scale (3 components)

### `euler_angles` → Vector

Rotation as euler angles (degrees). Use `rotation` for calculations - euler angles have multiple representations for the same orientation.

### `model_matrix` → Matrix

4x4 transformation matrix combining pos/rotation/scale. Includes parent transforms. Heavily cached.

---

## Instance Methods - Hierarchy

### `parent` → GameObject | nil

The parent object. Position/rotation/scale are relative to this.

### `parent=(value)` → void

**Parameters:**
- `value` (GameObject | nil) - New parent, or `nil` for world space

### `children` → Set

All GameObjects that have this as their parent.

### `add_child(child)` → void

**Parameters:**
- `child` (GameObject) - Object to add as child

---

## Instance Methods - Coordinates

### `world_pos` → Vector

World space position of the object. Computed from the transform hierarchy - if this object has a parent, `world_pos` combines the parent's world position with this object's local position.

```ruby
parent = Engine::GameObject.create(pos: Vector[100, 0, 0])
child = Engine::GameObject.create(pos: Vector[10, 0, 0], parent: parent)

child.pos        # => Vector[10, 0, 0]  (local)
child.world_pos  # => Vector[110, 0, 0] (world)
```

### `world_to_local_coordinate(world)` → Vector

Converts world space point to local space.

**Parameters:**
- `world` (Vector) - World space point (3 components)

### `local_to_world_coordinate(local)` → Vector

Converts local space point to world space.

**Parameters:**
- `local` (Vector) - Local space point (3 components)

### `local_to_world_direction(local)` → Vector

Converts local direction to world direction (ignores position).

**Parameters:**
- `local` (Vector) - Local direction (3 components)

---

## Instance Methods - Components

### `components` → Array

All attached `Engine::Component` instances.

### `component(klass)` → Component | nil

Returns the first component of the given type, or `nil` if none found.

```ruby
audio = game_object.component(Engine::Components::AudioSource)
audio.play
```

### `components_of_type(klass)` → Array

Returns all components matching the given type.

```ruby
lights = game_object.components_of_type(Engine::Components::PointLight)
lights.each { |light| light.intensity = 0.5 }
```

---

## Instance Methods - Lifecycle

### `destroy!` → void

Marks for destruction at end of frame. Destroys children and components recursively. After destruction, all methods except `destroyed?` raise exceptions.

### `destroyed?` → Boolean

Returns `true` if object has been destroyed.

