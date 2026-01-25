# [Engine::Components::UI::Flex](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/ui/flex.rb)

Flexbox-like layout container. Requires a [UI::Rect](Component-‐-UI::Rect) on the same GameObject.

```ruby
Engine::Components::UI::Flex.create(
  direction: :row,
  gap: 10,
  justify: :stretch
)
```

## Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `direction` | Symbol | `:row` | `:row` (horizontal) or `:column` (vertical) |
| `gap` | Float | `0` | Pixels between children |
| `justify` | Symbol | `:stretch` | How to distribute children (see below) |

## Justify Options

```
:stretch (default)
┌──────────────────────────────┐
│ ┌────────┐ ┌────────┐ ┌────┐│
│ │ flex:2 │ │ flex:2 │ │ 1  ││  ← children fill space by weight
│ └────────┘ └────────┘ └────┘│
└──────────────────────────────┘

:start
┌──────────────────────────────┐
│┌──┐┌──┐┌──┐                  │
││  ││  ││  │                  │  ← packed at start
│└──┘└──┘└──┘                  │
└──────────────────────────────┘

:end
┌──────────────────────────────┐
│                  ┌──┐┌──┐┌──┐│
│                  │  ││  ││  ││  ← packed at end
│                  └──┘└──┘└──┘│
└──────────────────────────────┘

:center
┌──────────────────────────────┐
│         ┌──┐┌──┐┌──┐         │
│         │  ││  ││  │         │  ← centered
│         └──┘└──┘└──┘         │
└──────────────────────────────┘

:space_between
┌──────────────────────────────┐
│┌──┐        ┌──┐        ┌──┐ │
││  │        │  │        │  │ │  ← space between items
│└──┘        └──┘        └──┘ │
└──────────────────────────────┘

:space_around
┌──────────────────────────────┐
│  ┌──┐      ┌──┐      ┌──┐   │
│  │  │      │  │      │  │   │  ← equal space around each
│  └──┘      └──┘      └──┘   │
└──────────────────────────────┘

:space_evenly
┌──────────────────────────────┐
│    ┌──┐    ┌──┐    ┌──┐     │
│    │  │    │  │    │  │     │  ← equal gaps everywhere
│    └──┘    └──┘    └──┘     │
└──────────────────────────────┘
```

## Child Setup

For `:stretch` - use `flex_weight`:
```ruby
Engine::GameObject.create(
  parent: flex_container,
  components: [
    Engine::Components::UI::Rect.create(flex_weight: 2)  # 2x space vs weight:1 siblings
  ]
)
```

For other justify modes - use fixed sizes:
```ruby
Engine::GameObject.create(
  parent: flex_container,
  components: [
    Engine::Components::UI::Rect.create(flex_width: 100, flex_height: 50)
  ]
)
```

## Example

```ruby
# Horizontal button bar at bottom of screen
bar = Engine::GameObject.create(
  name: "button_bar",
  components: [
    Engine::Components::UI::Rect.create(
      left_ratio: 0.0, right_ratio: 1.0,
      top_ratio: 0.9, bottom_ratio: 1.0
    ),
    Engine::Components::UI::Flex.create(direction: :row, gap: 10, justify: :center)
  ]
)

# Add buttons
3.times do |i|
  Engine::GameObject.create(
    name: "btn_#{i}",
    parent: bar,
    components: [
      Engine::Components::UI::Rect.create(flex_width: 80, flex_height: 40)
    ]
  )
end
```

![Flex example](Flex%20example.png)
