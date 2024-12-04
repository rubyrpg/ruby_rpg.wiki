## What is an `Engine::Font`?
Fonts are used for rendering of text in the UI or in the scene via an `Engine::Components::UIFontRenderer` or `Engine::Components::FontRenderer`. They use metadata generated at import time to give metrics for the imported font for things like character spacing, widths etc. They also reference a texture atlas generated at import time that contains the characters to be sampled when drawing the text in the shader.

## API
### `TEXTURE_SIZE`
The size of the texture altas containg the images of the characters from the font.

### `GLYPH_COUNT`
The number of individual characters along one edge of the atlas, the total number of glyphs in the atlas is `GLYPH_COUNT*GLYPH_COUNT`.

### `CELL_SIZE`
The number of pixels along an edge of one of the cells in the texture atlas.

### Constructor
`font_file_path`: The location of the font file. This will be used to work out where the imported files are. It is relative to the root of the game.

### `texture`
The `Engine::Texture` for the font atlas used to render the characters of the text.

### `string_offsets(string)`
An array of `[x, y]` offsets that a string will have when rendered. These offsets are based on the font metrics for spacing, character size and line heights.

`string`: The string from which the offsets will be calculated.


***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/font.rb