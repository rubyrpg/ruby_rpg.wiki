# Engine::Font

Used for text rendering via `Engine::Components::UIFontRenderer` or `Engine::Components::FontRenderer`. Uses metadata and texture atlas generated at import time.

---

## Constants

### `TEXTURE_SIZE`

Size of the texture atlas in pixels.

### `GLYPH_COUNT`

Characters per edge of atlas. Total glyphs = `GLYPH_COUNT * GLYPH_COUNT`.

### `CELL_SIZE`

Pixels per character cell in the atlas.

---

## Constructor

### `Font.new(font_file_path)` → Font

**Parameters:**
- `font_file_path` (String) - Path to font file relative to game root. Used to locate imported atlas and metrics.

---

## Instance Methods

### `texture` → Texture

The font atlas texture for rendering characters.

### `string_offsets(string)` → Array

Character positions based on font metrics (spacing, size, line height).

**Parameters:**
- `string` (String) - Text to calculate offsets for

**Returns:** Array of `[x, y]` offset pairs

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/font.rb
