---
description: "How to draw simpler meshes in the distance in a psxsplash PS1 game: levels of detail per object, made by the editor or modelled by you."
---

# Levels of Detail

An object far from the camera covers a few pixels, but its triangles cost as much to transform and sort as they do up close. **Levels of detail** give an object simpler meshes that are drawn in its place from a distance on, and a distance from which it is not drawn at all.

## Adding levels

Select an object with a mesh and open **Levels of detail** at the bottom of the inspector.

| Field | Meaning |
|-------|---------|
| **Make a simpler one** | Adds a level with half the triangles of the last one, made from the object's model and saved in the project's `lods` folder. Press it again for a further level, up to three. |
| **Level 1**, **2**, **3** | The mesh drawn from this distance on. The list has every mesh of the project, so you can [import](importing.md) a simpler model of your own and pick it. It is drawn with the object's materials, in the same order. |
| **From** | How far the camera has to be for this level, in metres to the nearest side of the object's bounds. |
| **No texture** | Draws each material in the average colour of its texture. Far away the difference seldom shows, and an untextured triangle is quicker to draw. |
| **Hide from** | From this distance on nothing of the object is drawn. 0 always draws it. |

The Scene view shows the level for where you look from, so fly away from the object to see it change. An object past its **Hide from** distance stays visible there, so that you can still select it. While you paint vertex colours the object shows its own mesh.

The editor cannot always make a simpler mesh: it keeps texture seams, the edges between materials and open borders as they are. When they hold all the triangles there are, it says so. Model a simpler one yourself then. After you change the model, remove the levels made from it and make them again. The same goes for its pivot, which cannot be set while the object has levels, and for another model on the same object, which removes them.

## On the console

- All levels are in RAM all the time. Levels save time per frame, not memory. The triangle meter counts them all, and **in view** the largest of each object.
- An object with levels is drawn or left out as a whole, where other meshes are cut down to the parts in view. So give levels to separate objects, not to one mesh that is the whole scene.
- The levels move, turn and switch on and off with their object. They have no script and no collider: collisions always use the object's own.
- A script sees one object, not one per level. Moving, turning and scrolling the texture show on every level; other changes to its look, such as a new texture, show on its own mesh only.
- Past **Hide from** its blob shadow is gone too, and so is a decal once everything it lies on is hidden. On the simpler levels a decal stays where it is on the object's own mesh.
- Distances go up to 8 times the scene's **GTE scaling**: 800 m at 100.
- An object goes back to a nearer level a little closer than it left it, so it does not flicker when the camera stands right at the distance.
- Skinned meshes and terrains have no levels, and neither has any object in a scene with Fixed cameras. The export leaves them out and says so.
- An object with levels does not [stream](world-streaming.md): it stays in RAM.

## What it is worth

Levels help most on objects with many triangles that you often see from far away: trees, houses, statues across a square. On a box or a wall there is nothing to take away, and **Hide from** or [fog](scene-settings.md) does more. Look at the **RN** time in the [profiler](../reference/memory.md#the-profiler-overlay) from the place in question before and after.
