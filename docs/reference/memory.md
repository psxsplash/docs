---
description: "PS1 memory and performance limits in psxsplash: status bar meters, fixed pools, the profiler overlay and how to stay within budget."
---

# Memory & Performance

The PS1 has little of everything, and psxsplash games run into the same walls. The editor shows where you stand against each wall while you work.

## Hardware limits

| Resource | Limit |
|----------|-------|
| Main RAM | 2 MB, shared by engine, scene data, render buffers and the Lua VM |
| [VRAM](glossary.md#vram) | 1 MB (1024 x 512 at 16 bits) |
| [SPU](glossary.md#spu-sound-processing-unit) RAM | 512 KB of audio |
| CPU | 33 MHz MIPS R3000A, no FPU |
| SPU voices | 24 at once |

## The status bar meters

At the bottom of the editor, for the scene as it would export right now:

| Meter | Counts |
|-------|--------|
| **VRAM** | Out of 1024 KB: two 320 x 240 framebuffers, the font column, texture atlases and their palettes ([CLUTs](glossary.md#clut-color-look-up-table)) |
| **SPU RAM** | Out of 512 KB: your [audio clips](../editor/audio.md), the largest [song](../editor/audio.md#songs) of the project, and what is kept for reverb |
| **RAM** | Main RAM left for the scene after the engine: scene data, render buffers, streaming slots, and a per-object cost |
| **Triangles** | Triangles in the scene (not the number visible at once) |

The numbers come from the same export Play uses, so they follow every edit. The [scene settings](../editor/scene-settings.md#vram-layout) show where textures sit in VRAM.

## Where main RAM goes

- **Scene data**: objects, meshes, collision, navigation, UI, cutscenes, animations, skinned clips, Lua bytecode.
- **Triangles**, part of the scene data: 52 bytes each up to about 2,500 in a scene. Above that the export lets the triangles of a mesh share their corners, and most take 12 to 20 bytes. Skinned, shiny and streamed meshes stay at 52, and so does a mesh lit at runtime with **Smooth**.
- **Render buffers**: two [ordering tables](glossary.md#ot-ordering-table) and two [primitive buffers](glossary.md#bump-allocator), sized from the scene. See [Render buffers](../editor/scene-settings.md#render-buffers).
- **Per object**: every object costs RAM at load whether or not it has a script: a few hundred bytes for its runtime state, plus two Lua tables. A scene of a thousand-plus objects can run out of RAM on that alone. The editor warns **Too many objects for RAM** and can select the biggest group. Merging objects (the **Merge meshes** import setting) fixes it.
- **Streaming slots**, when [world streaming](../editor/world-streaming.md) is on.
- **A [song](../editor/audio.md#songs)**: its patterns while it plays. In a scene whose scripts call `Music.Play`, also its samples, which pass through main RAM as it starts.
- **Lua VM and engine state.**

### Parts of the engine a game doesn't use

The engine has every feature in it. When a game starts, the memory of the ones it doesn't use goes to the heap, where the scene and its scripts can have it:

| Feature | RAM | It is used when |
|---------|-----|-----------------|
| Networking | 39 KB | a script names `Net` |
| Movies | 31 KB | a script names `Movie` |
| Shadows | 18 KB | an object has a shadow |
| Skinned meshes | 16 KB | an object has a skin, or a script names `SkinnedAnim` |
| Terrain | 15 KB | the scene has terrain |
| Cutscenes and animations | 14 KB | the scene has one, or a script names `Cutscene` or `Animation` |
| Songs | 14 KB | a script names `Music` |
| Sprites and tilemaps | 12 KB | the scene has a sprite sheet or a tilemap, or a script names `Sprite` or `Tile` |
| Agents | 11 KB | an object has an agent, or a script names `Agent` |
| Particles | 5 KB | an object has an emitter, or a script names `Particles` |
| Memory card | 4 KB | a script names `MemCard`, or the scene has localised strings |

It counts for the whole game: one scene that uses a feature keeps it for all of them. Comments in a script don't count. The boot logo's 48 KB always go to the heap once it has played.

The **RAM** meter includes all this, and its tooltip lists the features your game doesn't use. An edit during **Play** that needs one of them isn't sent to the running game. Stop it and press Play again.

### Fixed pools

The engine reserves fixed-size pools for these, which is also why the editor enforces the limits:

| Pool | Size |
|------|------|
| UI canvases | 24 |
| UI elements | 256 across the scene |
| Cutscenes | 16 per scene, 8 tracks each |
| Animations | 8 playing at once |
| Rooms | 31 per scene |
| Runtime lights | 16 per scene, 4 per mesh |
| Hit boxes | 128 per scene |
| `Persist` entries | 16 numbers |

## The profiler overlay

A psxsplash built with `make PROFILER=1` draws a pie chart and a table in the corner of the screen. The engine times each part of a frame with the GPU timer and updates the overlay every frame.

| Field | What it times |
|-------|---------------|
| **PF** | The whole game tick, in milliseconds: everything the CPU does for one frame, from the start of animation to the end of the frame's work. It does not include waiting for vblank. At 30 fps a frame has 33.3 ms, at 60 fps 16.7 ms, so a PF above that drops frames. |
| **AN** | Animation: cutscenes, object animations, screen effects and skinned meshes. |
| **RN** | Rendering: transforming, clipping and sorting the visible triangles, sprites and UI into the frame's draw list. |
| **CL** | Collision: the player's box against the scene's colliders, `onCollideWithPlayer` events, trigger boxes, reverb zones and hit boxes. |
| **LU** | Lua: every active object's `onUpdate`. |
| **CT** | Controls: button events to scripts, interactions and the player's movement input. |
| **NV** | Navigation: gravity, jumping and keeping the player on the nav regions. |
| **OT** | Other: the rest of PF, such as agents, the camera, streaming, CD reads, networking and scene loads. |

Each row shows milliseconds and its share of PF. The pie shows the same shares.

To lower each one:

- **RN** is usually the biggest. Draw fewer triangles at once: split indoor scenes into [rooms and portals](../editor/navigation-rooms.md#rooms-and-portals), use fog to shorten the view, and give objects you see from far away [levels of detail](../editor/levels-of-detail.md). The status bar's triangle meter counts what a frame can see.
- **LU**: move work out of `onUpdate` into events, and remove `onUpdate` from objects that do not need it.
- **CL**: fewer colliders and trigger boxes, or simpler boxes. Hit boxes cost by the pairs whose groups match.
- **AN**: fewer skinned meshes playing at once, and fewer bones.
- **CT**: button callbacks run every time a button changes, so keep them short.
- **NV**: fewer, larger nav regions.
- **OT**: many agents, or a streamed world loading regions, show up here.

## Keeping to budget

### Textures (VRAM)

1. **Use 4 bpp when the texture allows.** The inspector offers it when a texture has 16 colours or fewer. See [Materials & Bit Depth](../editor/materials.md).
2. **Keep textures small.** 64 x 64 and 128 x 128 are normal PS1 sizes; 256 x 256 is the maximum.
3. **Reuse textures.** Each distinct texture takes VRAM.

### Geometry

1. **Use rooms and portals** for indoor scenes, so only visible rooms are drawn. See [Rooms and portals](../editor/navigation-rooms.md#rooms-and-portals).
2. **Use fog** to shorten how far the console draws.
3. **Watch the primitive buffer.** A frame that needs more than it holds leaves triangles out, and stops with "Out of memory" if sprites or text do not fit. The settings show the busiest frame under Play. When that stays far below the buffer's size, type a smaller one: it saves twice the difference in RAM.
4. **Check FPS** with **Build > Performance Overlay**.

### Skinned meshes (RAM)

Each frame of each clip stores 24 bytes per bone. Fewer bones, shorter clips and a lower **Bake rate** all shrink it. The inspector's **Baked** block lists the size of every clip.

### Audio (SPU RAM)

ADPCM takes about 0.57 bytes per sample, so a 5-second clip at 22050 Hz is about 63 KB. Lower the **Sample rate**, keep clips short, and plan for 24 voices at most.

### Lua (RAM and CPU)

1. **React to events instead of polling.** `onUpdate` runs every frame for every object that defines it.
2. **Define only the callbacks you use.** The engine checks a bitmask; undefined callbacks cost nothing.
3. **`Persist` holds 16 numbers.** For anything larger or longer-lived, use the memory card API.
