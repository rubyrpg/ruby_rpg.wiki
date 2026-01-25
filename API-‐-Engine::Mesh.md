# [Engine::Mesh](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/mesh.rb)

Contains geometry data for rendering: vertices, texture coordinates, normals, tangents, and colours. Also stores triangle indices. Data is pre-generated at import time and formatted for direct GPU upload.

```ruby
# Load a mesh from your game's assets
mesh = Engine::Mesh.for("assets/models/spaceship")

# Access built-in engine meshes
quad = Engine::Mesh.quad
```

---

## Serialization

Mesh is serializable. Use `.for()` to load meshes (results are cached).

| Attribute | Type | Description |
|-----------|------|-------------|
| `mesh_file` | String | Path to the mesh file |
| `source` | Symbol | `:game` for your assets, `:engine` for built-in meshes |

---

## Class Methods

### `self.for(path)` → Mesh

Loads a mesh from imported data. Results are cached.

**Parameters:**
- `path` (String) - Path relative to game root (e.g. `"assets/sphere"`). Automatically finds imported data.

### `self.quad` → Mesh

Returns a built-in quad mesh (two triangles forming a square). Useful for sprites and UI.
