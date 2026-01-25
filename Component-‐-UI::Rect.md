# [Engine::Components::UI::Rect](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/ui/rect.rb)

Base layout component for UI elements. Positions using ratios (0.0-1.0) relative to parent, plus pixel offsets.

```ruby
Engine::Components::UI::Rect.create(
  left_ratio: 0.0, right_ratio: 1.0,
  top_ratio: 0.0, bottom_ratio: 1.0,
  left_offset: 10, top_offset: 10,
  z_layer: 1
)
```

## Coordinate System

UI uses **Y-down** coordinates (0 at top, increases downward):

```
(0,0) ────────────────▶ X
  │
  │    ┌────────────┐
  │    │  UI Rect   │
  │    └────────────┘
  ▼
  Y
```

## Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `left_ratio` | Float | `0.0` | Left edge as ratio of parent width |
| `right_ratio` | Float | `0.0` | Right edge as ratio of parent width |
| `top_ratio` | Float | `0.0` | Top edge as ratio of parent height |
| `bottom_ratio` | Float | `0.0` | Bottom edge as ratio of parent height |
| `left_offset` | Float | `0` | Pixel offset from left |
| `right_offset` | Float | `0` | Pixel offset from right |
| `top_offset` | Float | `0` | Pixel offset from top |
| `bottom_offset` | Float | `0` | Pixel offset from bottom |
| `z_layer` | Integer | inherited | Render order (higher = on top) |
| `flex_weight` | Float | `1` | Weight when parent uses `justify: :stretch` |
| `flex_width` | Float | `nil` | Fixed width for non-stretch layouts |
| `flex_height` | Float | `nil` | Fixed height for non-stretch layouts |

## z_layer

Controls render order - lower renders first, higher renders on top. Children auto-inherit parent's z_layer + 10 if not set.

## Example

```ruby
# Panel covering left half of screen with 10px padding
Engine::GameObject.create(
  name: "left_panel",
  components: [
    Engine::Components::UI::Rect.create(
      left_ratio: 0.0, right_ratio: 0.5,
      top_ratio: 0.0, bottom_ratio: 1.0,
      left_offset: 10, top_offset: 10,
      right_offset: -10, bottom_offset: -10
    )
  ]
)
```

## Notes

- Root UI elements use screen dimensions as parent
- Combine with [UI::Flex](Component-‐-UI::Flex) for flexbox layouts
