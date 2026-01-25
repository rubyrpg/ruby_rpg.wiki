# [Engine::Physics::Components::Rigidbody](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/physics/components/rigidbody.rb)

> **Experimental** - The physics system is still in development and may change significantly.

Adds physics simulation to a GameObject - gravity, velocity, collisions.

```ruby
Engine::Physics::Components::Rigidbody.create(
  mass: 1.0,
  gravity: Vector[0, -9.81, 0],
  velocity: Vector[0, 0, 0]
)
```

## Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `mass` | Float | `1` | Mass in kg |
| `gravity` | Vector | `[0, -9.81, 0]` | Gravity force |
| `velocity` | Vector | `[0, 0, 0]` | Current velocity |
| `angular_velocity` | Vector | `[0, 0, 0]` | Rotation speed |
| `coefficient_of_restitution` | Float | `1` | Bounciness (0-1) |
| `coefficient_of_friction` | Float | `0` | Friction (0-1) |

## Methods

### `apply_impulse(impulse, point)`

Apply a force at a point (affects both velocity and rotation).

```ruby
rigidbody.apply_impulse(Vector[100, 0, 0], hit_point)
```

### `apply_angular_impulse(impulse)`

Apply rotational force.

```ruby
rigidbody.apply_angular_impulse(Vector[0, 10, 0])
```

## Notes

- Add colliders (SphereCollider, CubeCollider) for collision detection
- Set `gravity` to `Vector[0, 0, 0]` for zero-G
