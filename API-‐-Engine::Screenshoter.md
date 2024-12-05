## What's the `Engine::Screenshoter` for?
This allows you to programatically take a screenshot at the end of the frame and provide a block to save the file or use it in whatever way you see fit.

## API
### `self.screenshot(block)`
Take a screenshot.

`block`: This block is given a `png` argument which is a `ChunkyPNG::Image` that you can save or convert to t an `Engine::Texture` for later use.


***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/screenshoter.rb
