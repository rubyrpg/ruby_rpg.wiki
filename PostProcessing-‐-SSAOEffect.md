# [Rendering::SSAOEffect](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/post_processing/ssao_effect.rb)

Screen-Space Ambient Occlusion - darkens corners and crevices where ambient light would be blocked, adding depth and realism.

```ruby
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.ssao(kernel_size: 16, radius: 0.5, bias: 0.025, power: 2.0, blur_size: 2, depth_threshold: 1000.0)
)
```

## How It Works

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Sample     │     │    Blur     │     │   Darken    │
│  Depth &    │────▶│  Occlusion  │────▶│   Scene     │
│  Normals    │     │   Map       │     │             │
└─────────────┘     └─────────────┘     └─────────────┘
```

1. Sample nearby depth values around each pixel
2. Calculate how "occluded" each pixel is
3. Blur to reduce noise
4. Darken the scene based on occlusion

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `kernel_size` | Integer | `16` | Sample count (max 64, higher = better quality) |
| `radius` | Float | `0.5` | Sample radius in world units |
| `bias` | Float | `0.025` | Depth comparison bias (reduces artifacts) |
| `power` | Float | `2.0` | Occlusion strength (higher = darker) |
| `blur_size` | Integer | `2` | Blur kernel size |
| `depth_threshold` | Float | `1000.0` | Max depth difference for blur |

## Runtime Adjustment

SSAO parameters can be adjusted at runtime:

```ruby
ssao = Rendering::PostProcessingEffect.ssao
Rendering::PostProcessingEffect.add(ssao)

# Later...
ssao.radius = 1.0
ssao.power = 3.0
ssao.update_params
```

## Examples

```ruby
# Subtle ambient occlusion
Rendering::PostProcessingEffect.ssao(power: 1.5, radius: 0.3)

# Strong stylized look
Rendering::PostProcessingEffect.ssao(power: 4.0, radius: 1.0, kernel_size: 32)
```
