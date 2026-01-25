# [Engine::Components::PerspectiveCamera](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/perspective_camera.rb)

The main camera for 3D games. Objects further away appear smaller.

```ruby
Engine::Components::PerspectiveCamera.create(
  fov: 45.0,
  aspect: 1920.0 / 1080.0,
  near: 0.1,
  far: 1000.0
)
```

## Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `fov` | Float | Field of view in degrees (vertical) |
| `aspect` | Float | Aspect ratio (width / height) |
| `near` | Float | Near clipping plane distance |
| `far` | Float | Far clipping plane distance |

## Notes

- Only one camera can be active at a time
- Position and rotate the camera by moving/rotating its GameObject
- The camera looks down the negative Z axis (forward)
