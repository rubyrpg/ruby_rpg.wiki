## What is `Engine::Debugging` for?
This namespace holds functions for diagnosing and investigating issues as well as logging important information.

## API
### `self.breakpoint(&block)`
Pauses execution, exits fullscreen and gives you mouse control back to investigate an issue in the console. Once the debugger is quit, the screen mode and cursor are restored and the game will continue. Also the game is paused for the duration to avoid huge `delta_time` issues causing things to teleport around.

`block`: A block to use your own debugging tool, if none is given then `binding.pry` is used.

### `self.debug_opengl_call`
Wraps a block in debugging code for opengl. This allows for parsing of error messages emitted by OpenGL. Without this complex errors can be hidden and the screen turn black.

### `self.print_opengl_version`
Prints the current opengl implementation versions. Useful for understanding issues in shaders and other rendering bugs.


***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/debugging.rb