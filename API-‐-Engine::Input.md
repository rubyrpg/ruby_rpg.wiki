# Engine::Input

Module for reading keyboard and mouse state. Tracks button presses, releases, and cursor position.

---

## Class Methods - Keyboard/Mouse Buttons

### `self.key?(key)` → Boolean

Returns `true` while the key is held down (first frame through last frame).

**Parameters:**
- `key` (Integer) - GLFW key code, e.g. `GLFW::KEY_S`, `GLFW::MOUSE_BUTTON_LEFT`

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

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/input.rb
