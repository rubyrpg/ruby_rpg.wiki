# Engine::Cursor

Controls cursor visibility and behaviour. Hide for custom pointers, disable for FPS camera controls.

---

## Class Methods

### `self.supported_modes` → Hash

Available modes and their GLFW constants.

### `self.enable` → void

Normal cursor behaviour - visible and free to move.

### `self.hide` → void

Invisible cursor that still moves freely. Useful for custom rendered pointers.

### `self.disable` → void

Locks cursor to screen center and hides it. Use `Engine::Input.mouse_delta` for camera controls. Best for first-person games.

### `self.set_input_mode(mode)` → void

**Parameters:**
- `mode` (Symbol) - `:enable`, `:disable`, or `:hide`

### `self.get_input_mode` → Symbol

Current mode: `:enable`, `:disable`, or `:hide`.

### `self.restore_input_mode(mode)` → void

Alias for `set_input_mode`.

**Parameters:**
- `mode` (Symbol) - Mode to restore

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/cursor.rb
