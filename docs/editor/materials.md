---
description: "How materials and texture bit depth work in psxsplash, including when 4 bpp saves PS1 VRAM, plus blending and mesh colours."
---

# Materials & Bit Depth

A mesh has one **material** per submesh. Each material is a **Texture** (a PNG) and a **Colour**. With a texture, the colour is not shown in the inspector; without one, the material is that flat colour.

![A texture that could be 4 bpp, and the inspector card that offers the change](../assets/images/texture-4bpp.png)

## Texture bit depth

VRAM is 1 MB and every texture lives there, so bit depth is the biggest lever you have.

| Depth | Colours | VRAM per texel | Notes |
|-------|---------|----------------|-------|
| **4 bpp** | 16 | 4 bits | Needs a 16-entry palette (a CLUT). Smallest. |
| **8 bpp** | 256 | 8 bits | Palette of 256. The default for new meshes. |
| **16 bpp** | 32768 | 16 bits | No palette; 15-bit colour. Largest. |

The depth is per mesh component. The inspector shows it next to the texture's size, for example `64 x 64 · 8 bpp`. **Compare** under the preview flips between the source and the PS1 result.

### The 4 bpp suggestion

When every texture on a mesh has 16 colours or fewer, and 4 bpp would use less VRAM, the inspector shows a card:

> **Texture could be 4 bpp**: crate.png has 7 colours and takes 4.02 KB of VRAM. At 4 bpp it keeps every colour and takes 2.02 KB.

**Convert to 4 bpp** applies it in one undo step. The scene tree marks the object with a warning sign until you do. The suggestion never appears for textures with more than 16 colours; those would lose colour at 4 bpp, and the PS1 preview under the texture field shows exactly how much.

To change the depth the other way, set **Bit depth for new objects** in the model's [import settings](importing.md#import-settings) and re-place the model.

## See-through texels

Texels with less than half alpha are not drawn. A mesh does this by itself when its texture has such texels, and so do decals and [sprite sheets](sprites.md); a UI Image needs its **Cutout** switch. At 4 and 8 bpp it takes one palette entry.

An image without an alpha channel can name a colour that is see-through instead. Set **Transparent colour** under the texture: pick a colour, press **Use #ff00ff** for magenta, or take the colour from the source image with the eyedropper. Only texels of exactly that colour count, so save the image as a PNG without smoothed edges against it.

The colour belongs to the image: every mesh, sheet, UI image, bitmap font and decal that uses it gets it. SplashEdit keeps it beside the image, in `<image>.texture.json`. Move or rename the image in the Project panel and the file goes along; keep the two together when you copy them yourself.

## Blending

**Blend** sets how a material mixes with what is behind it, for glass, water, smoke or light. It is per material, so a bottle can blend while the label on it stays opaque.

| Blend | Result |
|-------|--------|
| **Opaque** | The material covers what is behind it. The default. |
| **50% (half)** | The average of the two. |
| **Add** | Both added: brightens what is behind it. Black is invisible. |
| **Subtract** | Takes the material's colour away from what is behind it: darkens. |
| **Add 25%** | A quarter of the material's colour added. |

These are the four modes of the PS1's GPU; there is no opacity slider. A darker texture or colour gives a weaker Add or Subtract.

- A textured material blends wherever the texture is drawn. If you turned **STP** on for some colours of its palette, only those blend on the console. The Scene view blends the whole texture then.
- In fog, a 50% material takes on half of the fog; one that adds or subtracts fades away.
- A triangle blends with what was drawn before it, and the PS1 draws far triangles first. Two blended surfaces that cross each other, or a large one standing in small ones, can mix in the wrong order. Cut large blended faces into smaller ones.
- A blended triangle costs one or two small commands more. The GPU also has to read the picture behind it, so large blended areas are slow to fill.
- A background baked at Full quality draws them opaque.

## Mesh colours and lighting

**Lighting** on a mesh picks where its vertex colours come from:

| Option | Meaning |
|--------|---------|
| **Baked vertex** | Light from the scene's lights is baked into the vertices at export. Costs nothing at runtime. |
| **Flat** | One flat colour. |
| **Mesh colours** | The colours stored in the model file. A model with none shows flat grey (127, 127, 127), and the inspector says so with a **Use baked lighting** fix. |

**Smooth normals** lights the surface as if it were smoothly curved, for **Baked vertex** and for [**Smooth** runtime lighting](lighting.md#runtime-lighting-on-a-mesh). Off keeps the model's own normals, for hard edges.

## Limits worth knowing

- Textures are at most 256 x 256; larger images are scaled down on import.
- All of a scene's textures share VRAM with two framebuffers and the font column. The **VRAM** meter in the status bar shows the total; the scene settings' **VRAM layout** shows where each atlas sits and lets you [reserve areas](scene-settings.md#vram-layout).
- Several materials on one mesh each take their own texture.

See [Memory & Performance](../reference/memory.md).
