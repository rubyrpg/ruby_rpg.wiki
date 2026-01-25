# Engine::Mesh

Contains geometry data for rendering: vertices, texture coordinates, normals, tangents, and colours. Also stores triangle indices. Data is pre-generated at import time and formatted for direct GPU upload.

---

## Class Methods

### `self.for(path)` → Mesh

Loads a mesh from imported data. Results are cached.

**Parameters:**
- `path` (String) - Path relative to game root (e.g. `"assets/sphere"`). Automatically finds imported data.

**Returns:** `Engine::Mesh`

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/mesh.rb
