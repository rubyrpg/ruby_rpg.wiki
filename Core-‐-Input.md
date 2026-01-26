# [Engine::Input](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/input.rb)

Module for reading keyboard and mouse state. Tracks button presses, releases, and cursor position.

```ruby
# Check if spacebar is held
if Input.key?(Engine::Input::KEY_SPACE)
  jump
end

# Check if 'E' was just pressed this frame
if Input.key_down?(Engine::Input::KEY_E)
  interact
end
```

## Available Keys

Key constants are defined in `Engine::Input`. Common ones:

| Category | Constants |
|----------|-----------|
| Letters | `Engine::Input::KEY_A` through `KEY_Z` |
| Numbers | `Engine::Input::KEY_0` through `KEY_9` |
| Arrows | `Engine::Input::KEY_UP`, `KEY_DOWN`, `KEY_LEFT`, `KEY_RIGHT` |
| Modifiers | `Engine::Input::KEY_LEFT_SHIFT`, `KEY_RIGHT_SHIFT`, `KEY_LEFT_CONTROL`, `KEY_RIGHT_CONTROL`, `KEY_LEFT_ALT`, `KEY_RIGHT_ALT` |
| Function | `Engine::Input::KEY_F1` through `KEY_F12` |
| Special | `Engine::Input::KEY_SPACE`, `KEY_ENTER`, `KEY_TAB`, `KEY_BACKSPACE`, `KEY_ESCAPE` |
| Mouse | `Engine::Input::MOUSE_BUTTON_LEFT`, `MOUSE_BUTTON_RIGHT`, `MOUSE_BUTTON_MIDDLE` |
| Actions | `Engine::Input::PRESS`, `RELEASE`, `REPEAT` |

---

## Class Methods - Keyboard/Mouse Buttons

### `self.key?(key)` → Boolean

Returns `true` while the key is held down (first frame through last frame).

**Parameters:**
- `key` (Integer) - Key constant from `Engine::Input`

### `self.key_down?(key)` → Boolean

Returns `true` only on the frame the key was pressed.

**Parameters:**
- `key` (Integer) - Key constant from `Engine::Input`

### `self.key_up?(key)` → Boolean

Returns `true` only on the frame the key was released.

**Parameters:**
- `key` (Integer) - Key constant from `Engine::Input`

---

## Class Methods - Mouse Position

### `self.mouse_pos` → Vector

Mouse position in pixels (2 components). `[0, 0]` is bottom-left.

### `self.mouse_delta` → Vector

Pixels moved since last frame (2 components). Works even when cursor is disabled/hidden. Useful for FPS camera controls.
