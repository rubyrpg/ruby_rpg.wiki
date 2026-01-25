# [Rendering::DepthOfFieldEffect](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/post_processing/depth_of_field_effect.rb)

Simulates camera focus by blurring objects outside the focal range.

```ruby
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.depth_of_field(focus_distance: 10.0, focus_range: 50.0, blur_amount: 3.0, near: 0.1, far: 1000.0)
)
```

## How It Works

```
       blur        sharp         blur
    ◄─────────►◄───────────►◄─────────►

    ░░░░░░░░░░░████████████░░░░░░░░░░░
    │         │           │          │
    near    focus      focus        far
           distance   + range
```

Objects within `focus_range` of `focus_distance` are sharp. Objects outside this range are blurred based on their distance.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `focus_distance` | Float | `10.0` | Distance to the focus point |
| `focus_range` | Float | `50.0` | Range of sharp focus |
| `blur_amount` | Float | `3.0` | Maximum blur strength |
| `near` | Float | `0.1` | Camera near plane |
| `far` | Float | `1000.0` | Camera far plane |

## Examples

```ruby
# Close-up with shallow focus
Rendering::PostProcessingEffect.depth_of_field(
  focus_distance: 5.0,
  focus_range: 10.0,
  blur_amount: 5.0
)

# Landscape with distant focus
Rendering::PostProcessingEffect.depth_of_field(
  focus_distance: 100.0,
  focus_range: 200.0,
  blur_amount: 2.0
)
```
