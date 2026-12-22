# Terrain

A terrain is ground you sculpt and paint in the Scene view. The console keeps its height grid in RAM and builds the triangles around the camera every frame: full detail near it, bigger and bigger cells farther out. A terrain of 256 x 256 cells draws about as many triangles as one of 32 x 32.

**Terrain** in the **Object > Add Object...** list adds one: a flat grid of 32 x 32 cells, with a static collider so the player walks on it.

## Sculpting and painting

Select the terrain. Its tools are at the top left of the Scene view:

| Tool | Dragging over the ground |
|------|--------------------------|
| Raise, Lower | Moves it up or down |
| Smooth | Evens out bumps |
| Flatten | Brings it to the height where the drag started |
| Paint | Gives cells the layer picked in the inspector |

One drag is one undo step. The brush's radius, strength and falloff are in the inspector.

Each layer is a texture, and each cell has one layer. There can be four.

## Settings

| Setting | What it does |
|---------|--------------|
| Size X, Size Z | Width and depth in metres, centred on the object. |
| Resolution | Cells per side: 16, or 32 to 256 in steps of 32. Changing it resamples the heights. |
| Texture repeat | A layer's texture covers this many cells: 1, 2, 4, 8 or 16. |
| Detail distance | Ground this many cells around the camera is drawn at full detail, 12 to 64. |
| Export as a mesh | Exports every triangle instead of the grid. See below. |

Lighting is baked into the grid's points, so the ground is shaded by every baked light in the scene. The player and [agents](agents.md) stand on the ground as it is drawn.

## What it costs

- **RAM:** about 4 bytes a cell, plus 1 KB a layer. 64 x 64 cells with three layers take 20 KB; as a mesh they would take over 400 KB.
- **Triangles:** at most about 2000 a frame at a detail distance of 12, however big the terrain is, and usually under 1600. A longer distance costs more.

The inspector shows both for the selected terrain. Bigger cells cost nothing extra: for more ground, raise the size before the resolution.

## When it is exported as a mesh

The grid is drawn in one fixed way. The terrain goes out as an ordinary mesh, with a warning in the console, when:

- it is rotated,
- a [runtime light](lighting.md) reaches it,
- a layer's material shines or is semi-transparent,
- it is a spawn pool,
- its resolution or its texture repeat is not one of those above,
- it is over 770 m long (at the default GTE scaling of 100), or 16 times as long as it is wide,
- four other terrains come before it in the scene.

A mesh can have 64 cells a side at most, uses far more RAM and draws all its triangles when they are in view. **Export as a mesh** asks for one: only a small terrain should be.

The Scene view always shows full detail.
