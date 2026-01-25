# Engine::Debugging

Diagnostic and logging utilities.

---

## Class Methods

### `self.breakpoint(&block)` → void

Pauses game, exits fullscreen, enables cursor for console debugging. Restores state when debugger exits. Game time is paused to avoid large `delta_time` jumps.

**Parameters:**
- `block` (Proc) - Optional custom debugger. Uses `binding.pry` if not provided.

### `self.debug_opengl_call` → void

Wraps a block with OpenGL error checking. Helps surface hidden GL errors that would otherwise cause black screens.

### `self.print_opengl_version` → void

Prints OpenGL version info. Useful for shader compatibility debugging.

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/debugging.rb
