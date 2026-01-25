# [Engine::Components::OrthographicCamera](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/orthographic_camera.rb)

Camera with no perspective - objects stay the same size regardless of distance. Useful for 2D games or UI.

```ruby
Engine::Components::OrthographicCamera.create(
  width: 1920,
  height: 1080,
  far: 1000.0
)
```

## Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `width` | Float | View width in world units |
| `height` | Float | View height in world units |
| `far` | Float | Far clipping plane distance |

## Notes

- Only one camera can be active at a time
- Position and rotate the camera by moving/rotating its GameObject
