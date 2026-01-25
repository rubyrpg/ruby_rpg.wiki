# [Rendering::SSREffect](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/post_processing/ssr_effect.rb)

Screen-Space Reflections - adds real-time reflections by ray-marching through the depth buffer.

```ruby
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.ssr(max_steps: 64, max_ray_distance: 50.0, thickness: 0.5, ray_offset: 2.0)
)
```

## How It Works

```
┌─────────────┐     ┌─────────────┐
│  Ray March  │     │   Combine   │
│  Through    │────▶│  With       │
│  Depth      │     │  Scene      │
└─────────────┘     └─────────────┘
```

1. For each pixel, calculate reflection direction from normal
2. Ray march through the depth buffer to find intersections
3. Sample the scene colour at the hit point
4. Fall back to skybox for rays that miss

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `max_steps` | Integer | `64` | Ray march iterations (higher = more accurate) |
| `max_ray_distance` | Float | `50.0` | Maximum reflection distance |
| `thickness` | Float | `0.5` | Surface thickness for hit detection |
| `ray_offset` | Float | `2.0` | Starting offset to avoid self-intersection |

## Notes

- Only reflects what's visible on screen (can't reflect off-screen objects)
- Rendered at half resolution for performance
- Falls back to skybox when rays don't hit anything
- Works best with smooth surfaces (low roughness in material)

## Examples

```ruby
# High quality reflections
Rendering::PostProcessingEffect.ssr(max_steps: 128, max_ray_distance: 100.0)

# Fast, short-range reflections
Rendering::PostProcessingEffect.ssr(max_steps: 32, max_ray_distance: 20.0)
```
