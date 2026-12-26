# Physics

`ruby_rpg` uses [Box3D](https://github.com/erincatto/box3d) through the
`box3d_bindings` gem. The engine owns a single global physics world and steps it
automatically in the game loop before component updates.

- Units: metres, kilograms, seconds.
- Default gravity: `Vector[0, -9.81, 0]`.
- Default sub-steps: `4`.

## Quick start

```ruby
Engine::Physics.gravity = Vector[0, -9.81, 0]

# Static floor
Engine::StandardObjects::Cube.create(
  pos: Vector[0, -0.5, 0],
  scale: Vector[20, 1, 20],
  components: [
    Engine::Physics::Components::CubeCollider.create(
      half_extents: Vector[10, 0.5, 10]
    )
  ]
)

# Dynamic sphere
Engine::StandardObjects::Sphere.create(
  pos: Vector[0, 5, 0],
  scale: Vector[1, 1, 1],
  components: [
    Engine::Physics::Components::Rigidbody.create,
    Engine::Physics::Components::SphereCollider.create(
      radius: 0.5,
      density: 1.0,
      restitution: 0.7
    )
  ]
)
```

## Configuration

```ruby
Engine::Physics.gravity = Vector[0, -9.81, 0]
Engine::Physics.sub_steps = 4
Engine::Physics.world # underlying Box3D::World for advanced use
```

The game loop calls `Engine::Physics.step(delta_time)`. `Engine.stop_game` and
`Engine.close` reset the physics world and configuration.

## Components

- [Rigidbody](Physics-Rigidbody)
- [Colliders](Physics-Colliders)

## Events and queries

- [Events and Raycasts](Physics-Events-and-Raycasts)

## Parenting and compound colliders

Colliders on a GameObject and its descendants become shapes on the nearest
ancestor `Rigidbody` body. This lets you build a compound collider from child
GameObjects.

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

Adding a `Rigidbody` beneath an ancestor that already has one raises
`Engine::Physics::NestedRigidbodyError`. Colliders with no physics ancestor
create their own static body.

## Transform synchronisation

Bodies start at the GameObject's world position and rotation. Each physics step
copies body transforms back to the GameObjects. Directly changing a GameObject's
`pos` or `rotation` after starting is detected and teleports the body; dynamic
bodies are woken.

## Serialization

Physics components serialize their configuration. Native bodies and shapes are
rebuilt when a scene is loaded.

## Limitations

- Box3D bindings do not expose joints yet.
- Collider geometry/offset changes after start do not rebuild existing shapes.
- Box3D v0.1.0 shapes have no local transform; compound offsets are baked at
  creation time.

See `samples/physics/physics.rb` for a runnable demo.
