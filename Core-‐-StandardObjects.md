# [Engine::StandardObjects](https://github.com/rubyrpg/ruby_rpg/tree/master/lib/engine/standard_objects)

Factory methods for creating common 3D primitives. Each creates a `GameObject` with a `MeshRenderer` already attached, using either a custom material or the default white material.

```ruby
# Quick prototyping
cube = Engine::StandardObjects::Cube.create(pos: Vector[0, 1, 0])
sphere = Engine::StandardObjects::Sphere.create(pos: Vector[3, 1, 0])
floor = Engine::StandardObjects::Plane.create(scale: Vector[10, 1, 10])

# With custom material
shiny = Engine::Material.create(shader: Engine::Shader.default)
shiny.set_float("specularStrength", 0.9)

ball = Engine::StandardObjects::Sphere.create(
  pos: Vector[0, 2, 0],
  material: shiny,
  components: [MyBounceComponent.create]
)
```

---

## Available Objects

### `Cube.create(...)` → GameObject

A unit cube (1x1x1) centered at origin.

### `Sphere.create(...)` → GameObject

A UV sphere centered at origin.

### `Plane.create(...)` → GameObject

A flat plane on the XZ axis (horizontal).

---

## Common Parameters

All object factories accept the same parameters:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `pos` | Vector | `Vector[0, 0, 0]` | World position |
| `rotation` | Quaternion/Vector/Numeric | `0` | Orientation |
| `scale` | Vector | `Vector[1, 1, 1]` | Size multiplier |
| `components` | Array | `[]` | Additional components to attach |
| `material` | Material | `nil` | Custom material (uses default if nil) |

---

## Default Material

When no material is provided, objects use `StandardObjects.default_material`:

- White base colour
- Diffuse strength: 0.5
- Specular strength: 0.5
- Specular power: 32
- Roughness: 0.5
- Low ambient light (0.02)

