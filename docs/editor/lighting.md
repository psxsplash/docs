---
description: "PlayStation lighting in psxsplash: add point lights, bake them into vertex colours, or light meshes at runtime on the console."
---

# Lighting

The PS1 has no per-pixel lighting. psxsplash lights a mesh in one of two ways: colours **baked** into its vertices at export, or a few **runtime** point lights added per triangle on the console.

## The Light component

Add one from **Add Object > Point light**, or **Add component > Light** on any object.

| Field | Meaning |
|-------|---------|
| **Type** | **Point** shines in every direction, **Spot** in a cone, **Directional** from far away (like the sun). |
| **Colour** | The light's colour. |
| **Intensity** | How bright it is. 1 is normal. |
| **Range** | How far it reaches before fading out. Point and spot only. |
| **Spot angle**, **Inner angle** | Spot only. Inside the inner cone the light is at full strength and fades out to the spot angle. 0 fades from 80% of the spot angle. |

The switch on the component header turns it off. The viewport's **PS1** view shows the baked result on the walls and floor, so you see a light's effect as you move it.

## Baked lighting

A mesh with **Lighting: Baked vertex** (the default) gets the scene's lights baked into its vertex colours when the scene exports. It costs nothing at runtime, and it is what the courtyard example uses. Triangles are lit per vertex, so large triangles shade smoothly only if the mesh has vertices to carry it: split big floors and walls if a light looks blotchy.

**Smooth normals** on the mesh changes whether the bake, and [**Smooth** runtime lighting](#runtime-lighting-on-a-mesh), treat surfaces as flat or curved. See [Materials & Bit Depth](materials.md#mesh-colours-and-lighting).

## Painted lighting

A mesh with **Lighting: Painted** exports vertex colours you paint yourself. Select one or more meshes, pick the brush in the viewport's toolbar (++b++) and drag over them. The first stroke switches a mesh to **Painted**, starting from the colours it had. A stroke is one undo step.

| Control | Does |
|---------|------|
| Colour | The brush colour. ++ctrl++ + click in the viewport picks up the colour under the cursor. |
| **Radius** | The brush size in metres. |
| **Strength** | How far a stroke takes a vertex towards the colour, 0 to 1. Going over it again in the same stroke adds nothing. |
| **Falloff** | 0 is a hard edge, 1 fades from the centre to the rim. |
| **Fill** | Sets every vertex of the selected meshes to the brush colour. |
| **Bake occlusion** | Darkens the selected meshes where other geometry closes in around them, on top of the colours they have. **Distance** is how far away geometry still counts, **Strength** how dark it gets. |

- Only vertices take colour, so a big triangle needs to be split before it can hold detail.
- Painted colours do not follow the scene's ambient colour or its baked lights afterwards.
- **Clear paint** on the Mesh component removes the colours and goes back to **Baked vertex**. If the model later has a different number of vertices, the paint no longer fits: the mesh exports baked lighting and the inspector says so.
- Skinned meshes cannot be painted. For an object in a prefab instance, open the prefab and paint it there. A terrain has [its own tools](terrain.md).

## Runtime lights

A **point** light can instead run on the console, so scripts can move it, recolour it and switch it on and off with the [`Light` API](../lua/api-reference.md#light), and [timeline tracks](timeline.md#tracks) can animate it. Turn on **Runtime** on the light.

- At most **16** runtime lights per scene.
- At most **4** reach one mesh. Extra lights are left out.
- Skinned meshes are not lit at runtime.
- A mesh lit at runtime leaves runtime lights out of its baked colours; every other mesh bakes them in.

### Runtime lighting on a mesh

**Runtime lighting** on the mesh picks what these lights do to it. A new object takes it from the model's import settings, **Lighting for new objects**:

| Setting | Behaviour |
|---------|-----------|
| **Auto** | Lit if a runtime light's range reaches the mesh at export. Each triangle gets one shade. |
| **On** | Always lit, in the same way. Use it for meshes that move into a light's range. |
| **Smooth** | Always lit, at every vertex, so the light runs across the surface without steps. About three times the cost while a light is changing. |
| **Off** | Never lit at runtime. |

Use **Smooth** where the single shades show: walls and floors of big triangles, and round shapes. Leave small props on **Auto**.

A mesh keeps its lit colours until it or a light reaching it moves, switches or changes colour, so a light that is only switched on and off costs little between switches. A light that moves or flickers lights every triangle again every frame: keep its range small. Leave lights that never change baked.
