# [Engine::Font](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/font.rb)

Used for text rendering via `Engine::Components::UI::FontRenderer` (UI text) or `Engine::Components::FontRenderer` (3D text). Uses metadata and texture atlas generated at import time.

## Importing Fonts

1. Place a `.ttf` font file in your assets folder:
   ```
   assets/
     fonts/
       my_font.ttf
   ```

2. Run the importer:
   ```bash
   bundle exec import assets
   ```

3. The importer generates a texture atlas and metrics file:
   ```
   assets/
     _imported/
       fonts/
         my_font.png   # 1024x1024 texture atlas (16x16 grid of characters)
         my_font.json  # Character width metrics
   ```

4. Load the font using the original `.ttf` path (the engine finds the imported files automatically):
   ```ruby
   font = Engine::Font.create(font_file_path: "assets/fonts/my_font.ttf")
   ```

---

## Serialization

Font is serializable. Use `.create()` instead of `.new()`.

| Attribute | Type | Description |
|-----------|------|-------------|
| `font_file_path` | String | Path to the `.ttf` file (used to locate imported atlas and metrics) |

---

## Constants

### `TEXTURE_SIZE`

Size of the texture atlas in pixels.

### `GLYPH_COUNT`

Characters per edge of atlas. Total glyphs = `GLYPH_COUNT * GLYPH_COUNT`.

### `CELL_SIZE`

Pixels per character cell in the atlas.

---

## Class Methods

### `Font.create(font_file_path:)` → Font

Factory method. **Do not use `.new()` directly** - Font uses the Serializable pattern.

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

