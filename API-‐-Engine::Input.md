# [Engine::Input](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/input.rb)

Module for reading keyboard and mouse state. Tracks button presses, releases, and cursor position.

```ruby
# Check if spacebar is held
if Input.key?(GLFW::KEY_SPACE)
  jump
end

# Check if 'E' was just pressed this frame
if Input.key_down?(GLFW::KEY_E)
  interact
end
```

## Available Keys

Keys are GLFW constants. Common ones:

| Category | Constants |
|----------|-----------|
| Letters | `GLFW::KEY_A` through `GLFW::KEY_Z` |
| Numbers | `GLFW::KEY_0` through `GLFW::KEY_9` |
| Arrows | `GLFW::KEY_UP`, `KEY_DOWN`, `KEY_LEFT`, `KEY_RIGHT` |
| Modifiers | `GLFW::KEY_LEFT_SHIFT`, `KEY_RIGHT_SHIFT`, `KEY_LEFT_CONTROL`, `KEY_RIGHT_CONTROL`, `KEY_LEFT_ALT`, `KEY_RIGHT_ALT` |
| Function | `GLFW::KEY_F1` through `GLFW::KEY_F12` |
| Special | `GLFW::KEY_SPACE`, `KEY_ENTER`, `KEY_TAB`, `KEY_BACKSPACE`, `KEY_ESCAPE` |
| Mouse | `GLFW::MOUSE_BUTTON_LEFT`, `MOUSE_BUTTON_RIGHT`, `MOUSE_BUTTON_MIDDLE` |

Full list: [GLFW Key Documentation](https://www.glfw.org/docs/latest/group__keys.html)

---

## Class Methods - Keyboard/Mouse Buttons

### `self.key?(key)` → Boolean

Returns `true` while the key is held down (first frame through last frame).

**Parameters:**
- `key` (Integer) - GLFW key code

### `self.key_down?(key)` → Boolean

Returns `true` only on the frame the key was pressed.

**Parameters:**
- `key` (Integer) - GLFW key code

### `self.key_up?(key)` → Boolean

Returns `true` only on the frame the key was released.

**Parameters:**
- `key` (Integer) - GLFW key code

---

## Class Methods - Mouse Position

### `self.mouse_pos` → Vector

Mouse position in pixels (2 components). `[0, 0]` is bottom-left.

### `self.mouse_delta` → Vector

Pixels moved since last frame (2 components). Works even when cursor is disabled/hidden. Useful for FPS camera controls.
