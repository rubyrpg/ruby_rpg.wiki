# Engine::Screenshoter

Programmatic screenshot capture at end of frame.

---

## Class Methods

### `self.screenshot(&block)` → void

Captures a screenshot after the current frame renders.

**Parameters:**
- `block` (Proc) - Receives a `ChunkyPNG::Image` to save or convert to texture.

**Example:**
```ruby
Engine::Screenshoter.screenshot do |png|
  png.save("screenshot.png")
end
```

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/screenshoter.rb
