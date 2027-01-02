---
description: "Set up the player in a psxsplash PS1 scene, bake a navigation mesh from colliders, add triggers, and divide levels into rooms and portals."
---

# Player, Navigation & Rooms

## The player

One **Player** component per scene marks where the player starts and how it moves (fields in [Objects & Components](objects.md#player)). Put the **Player** component where you want the player to start; the exporter drops its start point straight down onto the nearest upward-facing floor within 100 units and raises it by the player's **Height**.

The player walks on a **navigation mesh** baked from your geometry, not on physics:

1. Give floors and ramps a **Collider** set to **Static**.
2. The export bakes walkable regions from static colliders that are flat enough (**Max slope**), wide enough (**Radius**) and reachable by steps no taller than **Step height**.
3. The player stays on those regions. Static walls stop it.

If the bake finds nothing, the inspector says **The player can't walk**: with no ground, the camera stays at the origin and the controller is ignored. When meshes lack a collider, **Make meshes walkable** gives them a Static one.

### Seeing the bake

Select nothing, and the scene settings have a **Navigation** section: the number of regions and portals, and switches for **Show in viewport** (region outlines), **Labels** (R0, R1 ... click one to select it) and **Portals** (the edges the player can cross between regions). **Region** shows a selected region's floor height and surface.

### The Navigation component

A **Navigation** component bakes walkable ground without a player, or overrides the player's bake: **Agent height**, **Agent radius**, **Step height**, **Max slope**. If the scene has one, its values win.

Finer bake settings (cell size, region merging) are in the scene file and keep their defaults; see the scene format notes in the editor's repository.

### Platforms to jump onto

The edges of the walkable ground stop the player in the air as well as on foot, so by default it cannot jump onto a raised block. Give the block a **Static** collider and turn on its **Platform** switch:

- A jump that rises above the block's top lands on it. A lower one slides down the side and lands beside it.
- The player can walk off the block at every edge, and falls to the ground below. Put ground there, or a trigger that catches the fall.
- The top needs room to stand: wider than twice the player's **Radius** in both directions, or the bake leaves no region on it.

How high the player jumps is its **Jump height**. Blocks no taller than **Step height** need no switch: the player walks up onto them.

### Platforms that move

A platform that a [path](paths.md), an [animation or a cutscene](timeline.md) moves takes the player along: lifts, ferries, moving steps. It is set up the same way, with a **Static** collider and the **Platform** switch. The export sees that something moves it and gives its top a region of its own.

- The player jumps onto it and off it, or walks when its top is level with the floor. Jumping straight up on a moving platform lands on it again.
- Its sides stop the player, and push them out of the way when it moves sideways.
- The ground below it stays walkable. A lift that comes down on the player pushes them out to the side, so leave room there.
- Agents don't ride on it, and they walk through its sides.
- Turning and scaling don't carry the player, only moving does.
- While the object is switched off, its top is gone too.
- A scene can have 16 of them. The export warns when a top is too small to stand on.

## Colliders and triggers

| Component | Does |
|-----------|------|
| **Collider: Static** | Walkable and solid scenery. Part of the nav bake. |
| **Collider: Dynamic** | A box tested against the player every frame. Fires `onCollideWithPlayer`. Scripts can move it. |
| **Trigger box** | A volume that calls `onTriggerEnter(index)` and `onTriggerExit(index)` on its own script. |
| **Hit box** | Calls `onCollision(self, other)` when the object touches another one with a Hit box, by groups. |
| **Interactable** | Calls `onInteract` when the player presses a button within **Radius**, `onInteractEnter` and `onInteractExit` as they enter and leave it. |

A dynamic collider's box does not turn when you rotate the object.

## Rooms and portals

Indoor scenes draw faster if only the rooms the camera can see are drawn. Add **Room** objects as boxes around areas, and **Portal** objects on the openings between them.

![Rooms in the viewport](../assets/images/viewport.webp)

- **Room**: **Size** and **Offset** are the box in metres. Each static triangle goes to the room whose box holds most of its corners; triangles that fit none go to a catch-all room that is always drawn. The component shows what the last export made of it: triangles, cells and portals. **At start** is what the game draws of the room when the scene loads: **Through portals** (when the camera is in it or sees it through a portal), **Hidden** (never) or **Always** (whenever it is in view, for rooms without portals).
- **Portal**: **Room A** and **Room B** pick the two rooms (by name, so keep Room names unique) and **Width** and **Height** size the opening on the object's X and Y axes. The viewport's arrow points from A into B. From either room, the camera sees into the other through the portal.

The scene settings read **Culling: rooms and portals, N rooms** once one Room exists; with none it reads **Culling: frustum (BVH)**. The **Scene type** dropdown is stored but not read by the engine: culling follows the Rooms.

A scene holds at most 31 Rooms. A portal with a missing, duplicated or identical Room names shows what to fix under the component, and the export stops until you do.

Press **Build > Room Debug Overlay** and then Play to see each room's wireframe in the game.

Scripts can hide, force and query rooms with [`Room`](../lua/api-reference.md#room), and the scene script's [`onRoomChange`](../lua/events.md#scene-callbacks) runs when the camera changes room. Cutscenes and animations can hide and show rooms at a frame with a [Room Visibility track](timeline.md#room-and-lua-event-tracks).
