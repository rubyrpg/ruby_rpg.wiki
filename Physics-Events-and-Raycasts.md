# Physics Events and Raycasts

## Global subscriptions

```ruby
Engine::Physics.on(:contact_begin) { |event| ... }
Engine::Physics.on_contact_end { |event| ... }
Engine::Physics.on_contact_hit { |event| ... }
Engine::Physics.on_sensor_begin { |event| ... }
Engine::Physics.on_sensor_end { |event| ... }

listener = proc { |event| ... }
Engine::Physics.on(:contact_begin, &listener)
Engine::Physics.off(:contact_begin, listener)
```

Event arrays describe the most recent physics step.

### Event objects

- `ContactBeginEvent(a:, b:)` / `ContactEndEvent(a:, b:)`
- `ContactHitEvent(a:, b:, point:, normal:, approach_speed:)`
- `SensorBeginEvent(sensor:, visitor:)` / `SensorEndEvent(sensor:, visitor:)`

`a`, `b`, `sensor` and `visitor` are the collider components involved.
`point` and `normal` are `Vector` values.

## Collider callbacks

Register callbacks directly on a collider component:

```ruby
collider = Engine::Physics::Components::SphereCollider.create(radius: 0.5)

collider.contact_begin { |other| ... }
collider.contact_end   { |other| ... }
collider.contact_hit   { |other, point:, normal:, approach_speed:| ... }
collider.sensor_begin  { |other| ... }
collider.sensor_end    { |other| ... }
```

`other` is the other collider component involved in the event. `on_contact_begin`,
`on_contact_end`, `on_contact_hit`, `on_sensor_begin` and `on_sensor_end` are
aliases. Callbacks can be registered before or after the collider starts and are
removed when the collider is destroyed. Both colliders receive their own
callbacks for a contact.

Callbacks on the collider are explicit blocks; the engine does not scan
components for magic `on_contact_*` methods.

Callbacks are stored on the collider. If another component registers a callback
and can be destroyed while the collider still exists, unregister it in that
component's `destroy`:

```ruby
def start
  @handle = @collider.contact_hit { |other| on_hit(other) }
end

def destroy
  @collider.off_contact_hit(@handle) # pass no block to clear all contact_hit callbacks
end
```

Dispatch stops for a collider as soon as it is destroyed, and destroying or
resetting physics from inside a callback is safe.

Events are enabled on colliders by default. Disable them per collider with
`contact_events: false`, `sensor_events: false` or `hit_events: false`. Both
shapes in a contact must have events enabled for Box3D to report them.

## Raycasts

```ruby
hit = Engine::Physics.raycast(
  Vector[0, 5, 0],
  Vector[0, -1, 0],
  max_distance: 20.0,
  mask_bits: nil,
  category_bits: nil
)

if hit
  hit.collider # collider component hit
  hit.shape    # Box3D::Shape
  hit.point    # Vector
  hit.normal   # Vector
  hit.distance # distance along the ray
  hit.fraction # 0.0-1.0 along the translation
end
```

`raycast` takes an origin and direction and normalizes the direction over
`max_distance`. `cast_ray(origin, translation, mask_bits: nil, category_bits:
nil)` matches Box3D's translation semantics directly.
