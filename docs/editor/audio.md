---
description: "How to add sound effects and music to a psxsplash game: WAV clips converted to PS1 SPU-ADPCM, playback from scripts, and saving sound RAM."
---

# Audio

Sound effects and music are **audio clips**: WAV files the editor converts to the PS1's SPU format, **SPU-ADPCM**, at export. All clips share the SPU's **512 KB** of sound RAM; the **SPU RAM** meter in the status bar shows how much a scene uses.

## Adding a clip

**Add Object > Audio clip**, or **Add component > Audio clip** on any object, then pick a WAV file.

| Field | Meaning |
|-------|---------|
| **Clip** | A WAV file. Channels are averaged to mono. |
| **Source** | The WAV as it is, and the sound RAM the exported clip takes. |
| **Listen** | **Play** plays the clip the way the console gets it, with its sample rate, the SPU's compression, **Loop**, **Trim silence** and **Volume**. With **Reverb send** on you hear the reverb of the place the object is in: the trigger zone's, the room's or the scene's. A change while it plays starts it again. **Near** and **Far** are not in it. |
| **Name** | What scripts play it by. Starts as the object's name. |
| **Sample rate** | The clip is resampled to this at export. Lower takes less sound RAM and sounds duller. 22050 is a good middle. |
| **Play on start** | The clip plays from the object when the scene starts, without a script, and follows it. |
| **Volume** | How loud a **Play on start** sound is up to **Near**, 0 to 128. |
| **Near**, **Far** | For **Play on start** and sounds a script gives a place in the scene ([`Audio.PlayAt`](../lua/api-reference.md#sounds-with-a-place-in-the-scene)): full volume up to **Near**, silence from **Far** on, both in metres from the camera. The Scene view shows them as two rings around the selected object. A script can give its own. |
| **Loop** | Plays again from the start when it ends, until stopped. |
| **Trim silence** | Cuts the quiet part at the start, so the sound starts the moment it is triggered. |

In the **Project** panel, every audio file has a small play button on its icon. It plays the file as it is, so you can listen before you use it. One sound plays at a time in the editor.

## A sound on a prop

For a fire that crackles or a machine that hums, put an **Audio clip** on the object and turn on **Play on start** and **Loop**. It gets quieter with the distance from the camera and moves left and right, and needs no script.

- Each one keeps one of the 24 voices for the whole scene, also where it can't be heard.
- A clip without **Loop** plays once, and only if the camera is closer than **Far** when the scene starts.
- When the object is switched off, the sound goes on from where it was.
- An object that is off when the scene starts plays nothing, and neither do the copies of a [spawn pool](../lua/api-reference.md#spawn-pools). Play those with `Audio.PlayAt` in `onEnable`.

## Playing a clip

```lua
Audio.Play("creak")                 -- volume 100, centre
Audio.Play("creak", 128, 0)         -- loudest, hard left
local channel = Audio.Play("music", 90)
Audio.Stop(channel)
```

`Audio.Play` returns the channel (0 to 23), or -1 if all 24 voices are busy. Volume runs 0 to 128, pan 0 (left) to 127 (right), 64 centre. In the [block editor](block-editor.md), **play sound** takes a clip name from a list of the scene's clips. A [cutscene](timeline.md#audio-and-skin-events-cutscenes) can play clips at set frames.

See the [`Audio` API](../lua/api-reference.md#audio).

## Sound banks

A scene's own clips all sit in sound RAM for as long as the scene runs. A sound bank is a set of clips that is only there while it is loaded, so a level can swap its ambience, or a dialogue scene its voice lines, inside the 512 KB.

Make banks in **Project Settings > Sound banks**: **Add bank**, name it, then **Add clip** from the project's audio files. Each clip has the name Lua plays it by, a sample rate and a loop switch. Names are letters, digits, `_` and `-`, up to 15. The bank's size shows beside its name.

A scene loads banks with it from its own **Sound banks** section in the scene inspector: switch on the banks it should start with. Lua loads and unloads the rest:

```lua
Audio.LoadBank("forest")
Audio.Play("forest/bird")
Audio.UnloadBank("forest")
```

Up to 8 banks are loaded at once, in the sound RAM the scene's clips, its reverb and a playing [song](#songs) leave. The export warns when a scene preloads a bank that is missing or does not fit. See the [`Audio` API](../lua/api-reference.md#sound-banks).

## Songs

A song is a **FastTracker 2 module** (`.xm`), or a ProTracker one (`.mod`), written in any tracker. It plays on the sound chip from its own small samples, so it takes far less than a recording: a few KB of patterns in main RAM, and its samples in sound RAM.

Add it under **Project settings > Disc > Songs (XM)**. The row shows the voices and the sound RAM it takes, or why it cannot be converted. The file name is what scripts call it by: 1 to 8 letters, digits or `_`.

```lua
function onSceneCreationEnd()
    Music.Play("NIGHT")     -- night.xm
end
```

The song plays on through `Scene.Load`, and asking for the one that already plays changes nothing, so every scene can ask for its own.

- A song takes one voice per channel, from voice 0. `Audio.Play` uses the others: an 8-channel song leaves 16.
- Its samples sit below the sound RAM kept for reverb, and share the rest with the scene's clips and the loaded [sound banks](#sound-banks). A song that would land on either does not play, and a clip or bank that would land on the song is not loaded; the log says so for both. The **SPU RAM** and **RAM** meters count the project's largest song in every scene, since it may be playing there.
- Changing song reads the disc for a moment. Do it as a scene starts.

See the [`Music` API](../lua/api-reference.md#music).

## CD-DA

`Audio.PlayCDDA` plays audio tracks burned on a disc. The editor's disc images hold one data track, and Play and Run on hardware load files over PCdrv, so these calls have nothing to play. A scene with [world streaming](world-streaming.md) on ignores them as well. Use a [song](#songs) for music.

## Keeping it small

- ADPCM takes about 0.57 bytes per sample, so a 5-second clip at 22050 Hz is about 63 KB and at 11025 Hz about 31 KB. Drop to 11025 Hz for effects.
- Keep clips short; loop a short bar instead of a long track.
- There are 24 voices. Plan for the worst case of sounds at once.
