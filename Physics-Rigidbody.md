# [Engine::Physics::Components::Rigidbody](https://github.com/rubyrpg/ruby_rpg/blob/main/lib/engine/physics/components/rigidbody.rb)

Adds a simulated Box3D body to a GameObject. Colliders on the same GameObject or
its descendants become shapes on this body.

```ruby
Engine::GameObject.create(
  pos: Vector[0, 5, 0],
  components: [
    Engine::Physics::Components::Rigidbody.create(
      body_type: :dynamic,
      linear_velocity: Vector[0, 0, 0],
      angular_velocity: Vector[0, 0, 0],
      linear_damping: 0.0,
      angular_damping: 0.0,
      gravity_scale: 1.0,
      enable_sleep: true,
      awake: true,
      bullet: false
    ),
    Engine::Physics::Components::SphereCollider.create(radius: 0.5)
  ]
)
```

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `body_type` | Symbol | `:dynamic` | `:static`, `:kinematic` or `:dynamic` |
| `linear_velocity` | Vector | `[0, 0, 0]` | Initial linear velocity (m/s) |
| `angular_velocity` | Vector | `[0, 0, 0]` | Initial angular velocity (rad/s) |
| `linear_damping` | Float | `0.0` | Linear damping |
| `angular_damping` | Float | `0.0` | Angular damping |
| `gravity_scale` | Float | `1.0` | Per-body gravity multiplier |
| `enable_sleep` | Boolean | `true` | Allow the body to sleep |
| `awake` | Boolean | `true` | Start awake |
| `bullet` | Boolean | `false` | Enable continuous collision detection |
| `motion_locks` | Hash | `nil` | e.g. `{ linear: [:x, :z], angular: [:y] }` |

## Properties

- `body_type`, `body_type=`
- `linear_velocity`, `linear_velocity=`
- `angular_velocity`, `angular_velocity=`
- `linear_damping`, `linear_damping=`
- `angular_damping`, `angular_damping=`
- `gravity_scale`, `gravity_scale=`
- `enable_sleep`, `enable_sleep=`
- `awake?`, `awake=`
- `bullet?`, `bullet=`
- `motion_locks`, `motion_locks=`
- `mass` - computed from attached shape density and volume
- `body` - underlying `Box3D::Body` for advanced use

## Forces and impulses

```ruby
rigidbody.apply_force(Vector[0, 100, 0])                   # at centre of mass
rigidbody.apply_force(Vector[0, 100, 0], Vector[0, 1, 0])  # at world point
rigidbody.apply_torque(Vector[0, 10, 0])

rigidbody.apply_linear_impulse(Vector[5, 0, 0])                # at centre of mass
rigidbody.apply_linear_impulse(Vector[5, 0, 0], hit_point)
rigidbody.apply_angular_impulse(Vector[0, 5, 0])
```

`apply_force` and impulse methods accept `wake: false` to leave sleeping bodies
asleep.

## Parenting rules

- Do not add a `Rigidbody` under an ancestor that already has one; this raises
  `Engine::Physics::NestedRigidbodyError`.
- A `Rigidbody` with a non-physics parent is simulated in world space and its
  local transform is updated from the simulated world transform.
- A GameObject may have multiple colliders (or child colliders) for a compound
  shape.
