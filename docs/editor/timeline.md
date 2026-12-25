---
description: "How to make cutscenes and animations for PS1 in psxsplash with timeline tracks and keys for camera, objects, lights, UI and sound."
---

# Cutscenes & Animations

![The timeline under the viewport](../assets/images/timeline.webp)

The **Timeline** panel animates a scene: moving the camera, objects and lights, showing and hiding UI, filling a progress bar, playing sounds and skinned-mesh clips, rumbling the controller. It docks as a second tab beside the **Project** panel.

There are two kinds of sequence, built the same way:

| | **Cutscene** | **Animation** |
|-|--------------|---------------|
| Played from Lua with | `Cutscene.Play(name)` | `Animation.Play(name)` |
| At a time | One | Up to 8 |
| Camera tracks | Yes | No |
| Audio events | Yes | No |

Use a cutscene for a scripted moment that takes over the camera. Use animations for things in the world: a door swinging, a lift, a pulsing light.

## Opening and creating

Open the panel from **View > Timeline** (it lists every cutscene and animation), or press **Edit in timeline** next to a sequence in the scene settings under **Cutscenes and animations**. **New cutscene** and **New animation** create one. Double-click the name to rename it; Lua plays it by that name. Names are 1 to 24 characters.

## The panel

The top bar has the sequence picker (**CUTSCENE** or **ANIMATION** and its name), **Back to frame 0**, **Play / Pause** (**Space**), **Loop**, the current **Frame**, the **Length** in frames and its time in seconds, **Add track** and a button to fit the whole length in the panel. Frames run at **30 per second**.

Below, the tracks run down the left and time runs across. The red line is the scrub head. Click or drag in the ruler to scrub: the **Scene** view poses the cameras, objects, lights and UI at that frame, and restores everything when you stop. Nothing is changed in the scene itself.

## Tracks

**Add track** asks for a property and a target. A track drives one property of one target.

| Group | Properties | Target |
|-------|------------|--------|
| Camera | Position, Rotation, H (field of view) | none (cutscenes only) |
| Object | Position, Rotation, Active, UV Offset | An object with a mesh |
| UI | Canvas Visible, Element Visible, Progress, Position, Colour | A canvas, or `canvas/element` |
| Light | Position, Colour, Intensity, Radius, Enabled | An object with a [runtime light](lighting.md#runtime-lights) |
| Rumble | Small motor, Large motor | none |
| Particles | Stop, Play, Burst, Clear on each key | An object with a [particle emitter](particles.md#from-the-timeline) |
| Room Visibility | A room, Visible and Force on each key | none: each key picks its [room](#room-and-lua-event-tracks) |
| Lua Event | An event and an Arg on each key | none: each key calls the scene script's [`onTimelineEvent`](#room-and-lua-event-tracks) |

A cutscene has at most 16 tracks and an animation 8, with 64 keys on each. The count shows as **TRACKS 5 / 16**. Object and light positions must stay within 8 x the scene's [GTE scaling](scene-settings.md#rendering) of the origin. A track's right-click menu has **Remove track** and **Drive instead**, which points the track at another target.

### Some axes only, or from the start

The menu of a camera or object Position or Rotation track (**...** on its lane, or right-click) has two more settings:

- **Animate X**, **Y**, **Z**: turn an axis off and the track leaves it alone. The camera or the object keeps what it has there, so a script or the player can go on moving it. The lane shows the axes left, `Position (Y)`.
- **Offset keys**: the keys are added to where the target is when playback starts. A cutscene can lift the camera 2 m from wherever the player is looking, and an animation played twice moves its object twice. Switching it converts the keys, so the motion in the preview stays the same.

An object's rotation works from the angles it has in the scene, whatever a script turned it to since.

## Keys

- **Double-click a lane** to put a key at the scrub head.
- Drag a key to move it. Drag across lanes to box-select; dragging one moves the selection. **Del** deletes it.
- **Ctrl+C** and **Ctrl+V** copy keys and paste them at the scrub head.
- Select a key and the row at the bottom of the panel shows its **VALUE** and its **CURVE**: the interpolation from the previous key into this one, **Linear**, **Step**, **In**, **Out** or **In-out**. On/off tracks hold each key until the next. A **Particles** key has no curve: its row picks the action, and **COUNT** for a burst. **Room Visibility** and **Lua Event** keys have no curve either; their rows are described [below](#room-and-lua-event-tracks).

## Room and Lua event tracks

Particles, Room Visibility and Lua Event keys are commands, not values: each one fires once, when playback reaches its frame. A slow frame that steps over several frames still fires every key it passed. Room and Lua Event tracks work in cutscenes and animations, and need no target, so one track can carry keys for several rooms or events. The Scene view shows what a Particles track's keys have done to its emitter by the scrub head; room and Lua event keys show nothing there.

- **Room Visibility**: a key's **ROOM** dropdown lists the scene's rooms by number and name (the Room objects in scene order, from 0, as [`Room`](../lua/api-reference.md#room) numbers them). **VISIBLE** and **FORCE** do what `Room.SetVisible(room, visible, force)` does: hide the room, show it again, or with both on draw it whenever it is in view. The room stays as the key left it after the sequence ends or is stopped.
- **Lua Event**: a key's **EVENT** dropdown lists the scene's named events; typing a new name in it adds one. The pencil on a row renames that event, in the scene's scripts too, and the trash can removes an event no key fires. **ARG** is a number passed along, -32768 to 32767. When playback reaches the key, the scene script's `onTimelineEvent(id, arg)` runs.

### Timeline events in scripts

Each named event has a number, its id, which is what the key stores. The export gives scripts the names: a table `TimelineEvents` that every script can read, built before any script runs, so compare `id` with `TimelineEvents.Door` rather than with a number. The export warns, with the line, when a script uses a name the scene does not have. In a [block script](block-editor.md) on the scene, **when timeline event Door fires** does the comparison, and **event's number** is the key's ARG.

```lua
-- Scene script: a cutscene with Lua Event keys Door (arg 1) and Alarm.
function onTimelineEvent(id, arg)
    if id == TimelineEvents.Door then
        Audio.Play("creak")
        Room.SetVisible(arg, true)   -- the arg is the room to open
    elseif id == TimelineEvents.Alarm then
        Cutscene.Stop()
        Cutscene.Play("alarm")
    end
end
```

`onTimelineEvent` runs after the cutscene or animation has moved on for the frame, and before its `onComplete` when that frame ends it. It may play or stop cutscenes and animations; keys already reached on that frame still fire. Room keys on the same frame have already been applied, so `Room.IsVisible` sees them.

## Audio and skin events (cutscenes)

Cutscenes also have an **EVENTS** lane. **Audio event** plays an [audio clip](audio.md) by name at a frame, with a volume and a pan. **Skin clip event** starts a clip on a [skinned object](skinned-animation.md) at a frame, looping or not. Animations take skin clip events but no audio.

A cutscene holds at most 64 audio events and 16 skin events, and a scene at most 16 cutscenes.

## From a script

```lua
Cutscene.Play("intro", {
    onComplete = function()
        Scene.Load(1)
    end
})
Animation.Play("lift")
```

In the [block editor](block-editor.md), **play cutscene** does the same. See the [`Cutscene`](../lua/api-reference.md#cutscene) and [`Animation`](../lua/api-reference.md#animation) APIs.

!!! note "Export checks"
    An export stops with an error when a track targets an object, canvas, element or clip that does not exist, or when an animation holds a camera track or an audio event. It also stops on a Room Visibility key for a room the scene does not have, a Lua Event key whose event is not one of the scene's named events, an id or arg outside -32768 to 32767, and an event name that is not a Lua name (letters, digits and `_`, not starting with a digit) or is used twice.
