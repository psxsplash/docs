---
description: "How to give characters and objects a blob or silhouette shadow in a psxsplash PS1 game, what each costs per frame, and which warnings to expect."
---

# Shadows

An object can darken the ground under it in one of two ways:

- A **blob** is a soft dark disc, the shadow most PS1 games used to show where a character is and how high it jumps.
- A **silhouette** is the object's own shape lying on the ground, thrown away from the light. On an animated character it moves with the animation.

## Turning one on

Select an object with a mesh. In the **Mesh** section, set **Shadow**.

| Field | Meaning |
|-------|---------|
| **Shadow** | **Off**, **Blob** or **Silhouette**. |
| **Size** | Blob only. Its radius when the object is on the ground, in metres. Switching to Blob sets it from the size of the object; type a value to change it. |
| **Darkness** | How much the shadow darkens the ground, from 0 (no change) to 100 (black). A blob is this dark at its centre and fades out toward the rim. |

The Scene view shows each shadow under the object.

## Where a silhouette falls

- With no other light near, it falls away from the scene's strongest **Directional** light that is switched on. Without one it falls straight down.
- Point lights with [Runtime](lighting.md#runtime-lights) on pull it away from themselves as the object comes into their range, more the closer it is. Moving, dimming or switching such a light from Lua moves the shadow with it.
- Lights that are only baked do not move it.
- A very low light casts as if it stood higher, so a shadow is never longer than two to three times the height of the object.
- It lies on the floor under the object only: it does not climb walls or drop off steps.
- A floor with a shiny or semi-transparent material does not show it on the console. Use a blob there.
- Where two silhouettes cross, the ground darkens once.
- Light falls through the transparent parts of a texture, so a flat card with a picture of a tree casts a tree. The texture needs a **Bit depth** of 4 or 8: at 16 it casts the whole card.

## On the console

- The shadow lies on the [navigation floor](navigation-rooms.md) under the object and tilts with it on ramps.
- An object that starts off the nav floor and does not move gets a flat shadow under the bottom of its bounds. An object that has moved off the nav floor has none until it is over the nav floor again.
- It fades as the object rises, down to nothing at 2.5 m above the ground. A blob also shrinks.
- It fades out near walk-off edges and in [fog](scene-settings.md).
- The console subtracts the shadow's colour from the ground, so shadows show most on bright ground.
- A blob is an eight-sided fan. Very large blobs show their corners.
- At most **32** shadows per scene. Export lists the extra ones in a warning and skips them.

A blob takes under 1 ms of a frame, which has 33 ms at 30 frames per second. A silhouette draws the object's triangles a second time, in one colour: on a console, three of them, two crates of 12 triangles and a figure of 24, took 5 ms together. Keep it for the player and a few characters or props with few triangles. A mesh without holes or open edges is cheaper, as its triangles facing away from the light are left out. With no shadows in a scene the frame time is the same as without the feature.

## Warnings

- **"its Blob shadow has no navigation floor under it where the scene starts"** (or Silhouette): the object starts off the nav floor, so its shadow is flat under the object until the object moves over the nav floor. Move the object, or keep it for a prop that stands in a gap of the nav floor.
- **"the scene has more shadows than the PS1 draws"**: set some to Off.
- **"world streaming cuts it into parts, so it gets a Blob shadow instead of a Silhouette"**: the object is a large mesh the game loads piece by piece. Its pieces would darken the ground twice where they overlap.
