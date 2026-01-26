# [Engine::Mesh](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/mesh.rb)

Contains geometry data for rendering: vertices, texture coordinates, normals, tangents, and colours. Also stores triangle indices. Data is pre-generated at import time and formatted for direct GPU upload.

## Importing Meshes

1. Place a `.obj` file in your assets folder:
   ```
   assets/
     models/
       spaceship.obj
   ```

2. Run the importer:
   ```bash
   bundle exec import assets
   ```

3. The importer generates vertex and index data files:
   ```
   assets/
     _imported/
       models/
         spaceship.vertex_data   # Vertices, normals, UVs, tangents
         spaceship.index_data    # Triangle indices
   ```

4. Load the mesh using the original path (without extension):
   ```ruby
   # Load a mesh from your game's assets (source: :game is default)
   mesh = Engine::Mesh.for("assets/models/spaceship")

   # Load a built-in engine mesh
   cube = Engine::Mesh.for("cube", source: :engine)

   # Access built-in engine meshes via convenience methods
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

### `self.for(path, source: :game)` → Mesh

Loads a mesh from imported data. Results are cached.

**Parameters:**
- `path` (String) - Path relative to game/engine root (e.g. `"assets/sphere"`). Automatically finds imported data.
- `source` (Symbol) - `:game` (default) for your assets, `:engine` for built-in engine meshes.

### `self.quad` → Mesh

Returns a built-in quad mesh (two triangles forming a square). Useful for sprites and UI.
