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

## Component callbacks

Implement any of these methods on a collider or another component on the same
GameObject (or on the owning body's GameObject):

```ruby
def on_contact_begin(other)
  # other is the other collider component
end

def on_contact_end(other)
end

def on_contact_hit(other, point:, normal:, approach_speed:)
end

def on_sensor_begin(other)
end

def on_sensor_end(other)
end
```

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
