# Physics Colliders

Colliders are components that add Box3D shapes. A collider on a GameObject
without a `Rigidbody` ancestor creates a static body; a collider on a GameObject
with a `Rigidbody` (or under one) attaches to that body as a compound shape.

## Shared options

| Option | Default | Description |
|--------|---------|-------------|
| `center` | `Vector[0, 0, 0]` | Local offset of the shape on the body |
| `density` | `1000.0` | kg/m³, used to compute body mass |
| `friction` | `0.6` | Coulomb friction |
| `restitution` | `0.0` | Bounce (0-1) |
| `rolling_resistance` | `0.0` | Rolling resistance for spheres/capsules |
| `sensor` | `false` | Detect overlaps without blocking motion |
| `contact_events` | `true` | Enable contact begin/end/hit events |
| `sensor_events` | `true` | Enable sensor begin/end events |
| `hit_events` | `true` | Enable contact hit events |
| `category_bits` | `2**64 - 1` | Collision category bits |
| `mask_bits` | `2**64 - 1` | Categories this shape collides with |
| `group_index` | `0` | Non-zero overrides mask filtering |

Collider dimensions are explicit and do not use `GameObject#scale`.

## SphereCollider

```ruby
Engine::Physics::Components::SphereCollider.create(
  radius: 0.5,
  center: Vector[0, 0, 0],
  density: 1.0,
  restitution: 0.7
)
```

`radius` must be positive. Default: `1.0`.

## CubeCollider

```ruby
Engine::Physics::Components::CubeCollider.create(
  half_extents: Vector[0.5, 0.5, 0.5],
  center: Vector[0, 0, 0],
  rotation: Engine::Quaternion.new(1, 0, 0, 0),
  density: 1.0
)
```

`half_extents` components must all be positive. Default:
`Vector[0.5, 0.5, 0.5]`. `rotation` is the shape's local rotation relative to
the collider/GameObject.

## CapsuleCollider

```ruby
Engine::Physics::Components::CapsuleCollider.create(
  radius: 0.5,
  height: 2.0,
  center: Vector[0, 0, 0],
  density: 1.0
)
```

`height` is the total height including both hemispherical caps and must be at
least `2 * radius`. The capsule is aligned with the local Y axis.

## Compound colliders

```ruby
parent = Engine::GameObject.create(components: [
  Engine::Physics::Components::Rigidbody.create,
  Engine::Physics::Components::CubeCollider.create(half_extents: Vector[1, 0.5, 2])
])

Engine::GameObject.create(
  parent: parent,
  pos: Vector[1.5, 0, 0],
  components: [Engine::Physics::Components::SphereCollider.create(radius: 0.5)]
)
```

The child collider's offset and rotation relative to the body are baked into
its shape when the scene starts. Box3D v0.1.0 shapes do not have a mutable
local transform, so changing child offsets after start does not rebuild shapes.

Colliders also expose `shape` (the `Box3D::Shape`) and `body` for advanced use.
