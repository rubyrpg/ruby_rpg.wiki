# [Engine::Components::FontRenderer](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/renderers/font_renderer.rb)

Renders text in 3D space.

```ruby
Engine::Components::FontRenderer.create(
  font: Engine::Font.create(font_file_path: "assets/fonts/arial.ttf"),
  string: "Hello World"
)
```

## Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `font` | Font | The font to use (see [Font](API-‐-Engine%3A%3AFont)) |
| `string` | String | The text to display |

## Methods

### `update_string(text)`

Change the displayed text at runtime.

```ruby
font_renderer.update_string("Score: #{score}")
```

## Notes

- Font must be imported first (see [Font](API-‐-Engine%3A%3AFont))
- For UI text, use `UI::FontRenderer` instead
