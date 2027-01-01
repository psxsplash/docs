---
description: "The psxsplash Lua API reference for PS1 games: functions for objects, input, camera, player, UI and multiplayer networking."
---

# Lua API Reference

Every function the engine gives your Lua scripts, as of the current psxsplash source. Numbers that carry fractions are [fixed-point](fixed-point.md).

## Net

Linking consoles over the serial port (SIO1). See [Multiplayer](../editor/multiplayer.md) for how sessions, slots and the host work, and for running several consoles from the editor.

### Session

```lua
Net.Connect([baud [, rxMode [, server]]])  -- start a session -> true
Net.Connect(server)             -- the same, with the server alone
Net.Disconnect()                -- leave it (tells the others if connected)
Net.IsConnected()               -- -> true once connected
Net.State()                     -- -> 0 not connected, 1 connecting, 2 connected,
                                --    3 version mismatch, 4 scene mismatch
Net.IsHost()                    -- -> true on the console that owns world objects
Net.LocalSlot()                 -- -> this console's slot (255: none yet)
Net.PlayerCount()               -- -> players in the session
Net.Stats()                     -- -> table of link counters
```
`Net.Connect` uses the scene's Network id to check that every console runs the same scene. `baud` defaults to 57600. `rxMode` is `0` Auto (the default), `1` Polled or `2` Interrupt. `server` is a `"host:port"` string, `"127.0.0.1:6699"` when left out. It is used when the game runs over PCdrv with networking; `baud` and `rxMode` are for the serial cable used otherwise.

`true` only says the call was made: ask `Net.IsConnected` or `Net.State` for the connection. An open link is kept, so call `Net.Disconnect` before changing the `server`.

`Net.Stats` fields include `bytesRx`, `bytesTx`, `frames`, `crcErrors`, `resyncs`, `serialErrors`, `rttMillis`, `goodput`, `queueDepth`, `baud`, `rxMode` and `heapKB`.

### Avatars and world objects

```lua
Net.SetLocalAvatar(actor)           -- the actor this console sends as its player
Net.SetRemoteAvatar(slot, actor)    -- the local actor that shows slot's player
Net.SetReplicationEnabled(enabled)  -- send this console's avatar at all (default true)
Net.RegisterActor(actor)            -- host owns this actor -> false if 48 are registered, or it is no actor
Net.UnregisterActor(actor)
Net.SyncActor(actor)                -- send the object's self.sync table -> bool
```
Each takes an actor handle from [`Actor.Find`](#actor). The local avatar defaults to the player. Turn replication off in scenes with no avatar, such as a menu or a lobby. `Net.SyncActor` returns `false` if the object has no `self.sync` table or it does not fit in 254 bytes; the other consoles apply it only for a registered actor, and only when it comes from the host.

### Messages

```lua
Net.Send(eventId [, arg])   -- two integers, reliable -> bool
Net.SendData(str)           -- a string of 1 to 256 bytes, reliable and in order -> bool
Net.ReliableQueueDepth()    -- -> queued, capacity
```
The other consoles receive these in the scene script's `onNetEvent(id, arg)` and `onNetData(str)`. Both send functions return `false` when not connected or when the reliable queue is full, and the message is dropped; check the result, or compare `Net.ReliableQueueDepth()` before sending a batch.

### Across scene loads

```lua
Net.SetPersistent(enabled)  -- keep the session through the next Scene.Load
Net.IsPersistent()          -- -> bool
```
Call `Net.SetPersistent(true)` before `Scene.Load`, then `Net.Connect()` again in the new scene: the console keeps its slot. Avatar mappings and registered actors are still dropped with the old scene.

---

## Entity

Manage game objects in the scene.

### Finding Objects

```lua
Entity.Find(name)
```
Find an object by its name in the scene tree (string). Returns the object or `nil`.

```lua
Entity.FindByIndex(index)
```
Find an object by its array index (0-based). Returns the object or `nil`.

```lua
Entity.FindByScriptIndex(index)
```
Find the first object with a matching Lua script file index. Returns the object or `nil`.

```lua
Entity.GetCount()
```
Returns the total number of objects in the scene.

```lua
Entity.ForEach(callback)
```
Iterate all active objects. The callback receives `(object, index)` for each. Skips inactive objects.

```lua
Entity.ForEach(function(obj, i)
    Debug.Log("Object " .. i .. " is active")
end)
```

### Active State

```lua
Entity.SetActive(object, bool)
```
Show or hide an object. Fires `onEnable` or `onDisable` callbacks.

```lua
Entity.IsActive(object)
```
Returns `true` if the object is active.

```lua
Entity.SetVisible(object, bool)
```
With `false` the object is no longer drawn and has no shadow, but it stays active: it still collides, triggers and runs its script. An object whose mesh is marked [Hidden](../editor/objects.md#transform) starts that way.

```lua
Entity.IsVisible(object)
```
Returns `false` for an object hidden with `SetVisible` or marked Hidden, `true` otherwise. It says nothing about being active or on the screen.

### Position

```lua
Entity.GetPosition(object)
```
Returns a Vec3 table `{x, y, z}` in world coordinates.

```lua
Entity.SetPosition(object, vec3)
```
Set position instantly (no physics, no interpolation).

```lua
-- Example
local pos = Entity.GetPosition(self)
Entity.SetPosition(self, Vec3.new(pos.x + 1, pos.y, pos.z))
```

### Rotation

```lua
Entity.GetRotationY(object)
```
Get the Y-axis rotation as an angle in pi-units.

```lua
Entity.SetRotationY(object, angle)
```
Set the Y-axis rotation. Angle is in pi-units (1 = 180 degrees, `FixedPoint.new(1) / 2` = 90 degrees).

```lua
Entity.SetRotation(object, vec3)
```
Set the full rotation from a Vec3 of Euler angles `{x, y, z}` in pi-units. Applied as a Y * X * Z rotation matrix (same convention as `Camera.SetRotation`).

### Direction Vectors

Get an object's local axes in world space, derived from its current rotation. Each returns a Vec3 `{x, y, z}`.

```lua
Entity.GetForward(object)   -- local +Z in world space
Entity.GetRight(object)     -- local +X in world space
Entity.GetUp(object)        -- local +Y in world space
```

```lua
-- Spawn something 2 units in front of an object
local fwd = Entity.GetForward(self)
local pos = Entity.GetPosition(self)
local spawnPos = Vec3.add(pos, Vec3.mul(fwd, FixedPoint.new(2)))
```

### Local Movement

Move an object along its **own** local axes (relative to its rotation), by a fixed-point `step`. These are convenience wrappers over `GetForward`/`GetRight`/`GetUp` + `SetPosition`.

```lua
Entity.MoveForward(object, step)
Entity.MoveBackward(object, step)
Entity.MoveLeft(object, step)
Entity.MoveRight(object, step)
Entity.MoveUp(object, step)
Entity.MoveDown(object, step)
```

```lua
-- Drive an object forward along its facing each frame
function onUpdate(self, dt)
    Entity.MoveForward(self, FixedPoint.new(1) / 32)
end
```

!!! note "No collision"
    Like `SetPosition`, these move the transform directly - they ignore navigation regions and collision. They affect the object, not the [player](#player).

### Texture Manipulation

Change how an object's polygons are textured at runtime. Useful for scrolling textures, sprite-sheet animation, and swapping texture pages.

```lua
Entity.SetUVOffset(object, u, v)
```
Set an **absolute** UV offset (0-255 each) applied non-destructively at render time. The source polygon UVs are left untouched, so you can animate this freely every frame. This is the same value driven by the **UV Offset** [timeline track](../editor/timeline.md#tracks).

```lua
Entity.SetUVs(object, {u, v})
```
**Additively** shift the UVs of every polygon on the object by `(u, v)`. The two whole numbers go in by position: a table with `x` and `y` fields, such as a Vec3, stops the script with an error. Unlike `SetUVOffset`, this mutates the stored polygon UVs, so repeated calls accumulate.

```lua
Entity.SetTPage(object, {x, y})
```
Set the texture page for every polygon on the object - effectively swapping which region of VRAM it samples from. `x` is the page's column, 0 to 15, and `y` its row, 0 or 1, given by position as in `SetUVs`.

```lua
-- Scroll a texture horizontally (e.g. a waterfall or conveyor belt)
local scroll = 0
function onUpdate(self, dt)
    scroll = (scroll + 1) % 256
    Entity.SetUVOffset(self, scroll, 0)
end
```

### Parenting

```lua
Entity.SetParent(parent, child, offset)
```
Snap `child` to `parent`: the child is placed at the parent's position plus `offset` (a Vec3 expressed in the **parent's local space**) and inherits the parent's rotation. This is a one-shot reparent each call - to keep a child attached, call it every frame in `onUpdate`.

```lua
-- Keep a "held item" attached to a character's hand bone offset
function onUpdate(self, dt)
    local hand = Entity.Find("Character")
    Entity.SetParent(hand, self, Vec3.new(FixedPoint.new(0), FixedPoint.new(1), FixedPoint.new(0)))
end
```

The scene tree is flattened at export, so a parent in the editor does not carry its children along. `Entity.SetParent` is how you attach at runtime.

### Self Properties

Object scripts have shorthand access via `self`:

```lua
self.position      -- {x, y, z} (read/write)
self.active        -- boolean (read/write)
self.rotation      -- {x, y, z} (read/write)
self.rotationY     -- angle in pi-units (read/write)
```

---

## Vec3

3D vector math. All functions return new tables.

```lua
Vec3.new(x, y, z)          -- Create vector
Vec3.add(a, b)              -- a + b
Vec3.sub(a, b)              -- a - b
Vec3.mul(v, scalar)         -- v * scalar
Vec3.dot(a, b)              -- Dot product (scalar)
Vec3.cross(a, b)            -- Cross product (vector)
Vec3.length(v)              -- Magnitude ||v||
Vec3.lengthSq(v)            -- Squared magnitude (faster, no sqrt)
Vec3.normalize(v)           -- Unit vector (length = 1)
Vec3.distance(a, b)         -- Distance between two points
Vec3.distanceSq(a, b)       -- Squared distance (faster)
Vec3.lerp(a, b, t)          -- Linear interpolation: a + (b-a)*t
```

### Examples

```lua
local a = Vec3.new(1, 0, 0)
local b = Vec3.new(0, 1, 0)

local sum = Vec3.add(a, b)           -- {1, 1, 0}
local cross = Vec3.cross(a, b)       -- {0, 0, 1}
local dot = Vec3.dot(a, b)           -- 0
local one = FixedPoint.new(1)
local mid = Vec3.lerp(a, b, one / 2) -- {0.5, 0.5, 0}
local dist = Vec3.distance(a, b)     -- ~1.41
```

!!! tip "Use squared versions for comparisons"
    `Vec3.distanceSq` and `Vec3.lengthSq` avoid a square root. If you're comparing distances (e.g., "is the player within range?"), compare squared distances instead.

---

## Input

Controller button constants and state queries.

### Button Constants

```lua
Input.CROSS          Input.CIRCLE         Input.SQUARE         Input.TRIANGLE
Input.L1             Input.L2             Input.R1             Input.R2
Input.START          Input.SELECT
Input.UP             Input.DOWN           Input.LEFT           Input.RIGHT
Input.L3             Input.R3
Input.MOUSE_LEFT     Input.MOUSE_RIGHT
```

`MOUSE_LEFT` and `MOUSE_RIGHT` are the PlayStation mouse's buttons. They share their
values with `R1` and `L1`, so check `Input.GetDevice(player)` when a script has to tell
a mouse click from a shoulder button.

```lua
Input.LSUP           Input.LSDOWN         Input.LSLEFT         Input.LSRIGHT
Input.RSUP           Input.RSDOWN         Input.RSLEFT         Input.RSRIGHT
```

The stick directions work like buttons: `onButtonPress` fires when a stick is pushed past
the threshold and `onButtonRelease` when it comes back below three quarters of it, and
`IsPressed`, `IsHeld` and `IsReleased` take them too. Only a real stick presses them; the
D-pad stays `UP`, `DOWN`, `LEFT` and `RIGHT`, so a menu can handle both without stepping
twice.

```lua
Input.SetAnalogDeadZone(x)
Input.GetAnalogDeadZone()
```
The threshold for every player, from 0 to 1 (1 is the stick at its edge; fractions are
FixedPoint, such as `FixedPoint.new(1) / 2`). The scene's default is **Stick buttons** on
its Player component, 0.5 unless changed; `SetAnalogDeadZone(nil)` goes back to 0.5.

### Players

Up to eight players. Player 1 is the controller in **port 1** and player 2 the one in
**port 2**. With a multitap in port 1, its slots B, C and D are players 3, 4 and 5; with
one in port 2, its slots B, C and D are players 6, 7 and 8. Slot A of a multitap is still
player 1 or 2.

### State Queries

```lua
Input.IsPressed(player, button)
```
Returns `true` **only on the frame** the button was pressed (edge trigger).

```lua
Input.IsReleased(player, button)
```
Returns `true` **only on the frame** the button was released.

```lua
Input.IsHeld(player, button)
```
Returns `true` **every frame** while the button is held down.

```lua
Input.GetAnalog(player, stick)
```
Read an analog stick. `stick` 0 = left stick, 1 = right stick. Returns two values,
`x, y`, as fixed-point numbers from about -1.0 to 1.0 (0 = centered). Right and down are positive, so
the left stick pushed forward gives a negative `y`. On a digital pad the D-pad stands in for
the left stick and L1 and R1 for the right stick's `x`, and a mouse gives `0, 0`.

```lua
Input.GetDevice(player)
```
What is plugged in for that player: `"none"`, `"pad"` (digital), `"analog"` (an analog
pad or stick), `"mouse"`, or `"other"` (for example a light gun).

```lua
Input.GetMouse(player)
```
The mouse motion since the last frame, as two integers `dx, dy` (right and down are
positive). `0, 0` when that player has no mouse.

A `player` outside 1-8 reads as nothing plugged in: `false`, `0, 0` or `"none"`.

```lua
-- Player 1, left stick
local x, y = Input.GetAnalog(1, 0)

-- Two players
if Input.IsPressed(1, Input.CROSS) then jump(1) end
if Input.IsPressed(2, Input.CROSS) then jump(2) end

-- A mouse-driven cursor
if Input.GetDevice(1) == "mouse" then
    local dx, dy = Input.GetMouse(1)
    cursorX = cursorX + dx
    cursorY = cursorY + dy
    if Input.IsPressed(1, Input.MOUSE_LEFT) then click(cursorX, cursorY) end
end
```

The older one-player functions still work. Each is the function above with `player`
fixed to 1 or 2:

```lua
Input.IsPressedPlayer1(button)    -- same as Input.IsPressed(1, button)
Input.IsReleasedPlayer1(button)   -- same as Input.IsReleased(1, button)
Input.IsHeldPlayer1(button)       -- same as Input.IsHeld(1, button)
Input.GetAnalogPlayer1(stick)     -- same as Input.GetAnalog(1, stick)

Input.IsPressedPlayer2(button)    -- same as Input.IsPressed(2, button)
Input.IsReleasedPlayer2(button)   -- same as Input.IsReleased(2, button)
Input.IsHeldPlayer2(button)       -- same as Input.IsHeld(2, button)
Input.GetAnalogPlayer2(stick)     -- same as Input.GetAnalog(2, stick)
```
A `button` that is not a number gives `false`. A `stick` of 1 reads the right stick;
anything else, or none, reads the left one.

!!! note "Button events carry the player"
    The `onButtonPress` / `onButtonRelease` object callbacks fire for presses on any of
    the eight players, and get the player number as their third argument:
    `onButtonPress(self, button, player)`.

### Driving something other than the player

```lua
Input.BindToActor(player, actor)
```
Point a controller's built-in locomotion at any [actor](#actor). `player` is `1` to
`8`. The pad then walks and turns that actor with the engine's normal movement,
collision and camera handling, instead of the scene's Player.

```lua
Input.GetBoundActor(player)   -- -> actor id as a plain number
```

```lua
-- hand pad 1 back to the player
Input.BindToActor(1, Actor.GetPlayer())
```

Binding is how you build local co-op or possessable NPCs.

!!! warning "GetBoundActor returns an id, not a handle"
    It gives you the actor **index** as a number. Pass it through
    `Actor.FindByIndex` before calling any other `Actor.*` function on it.

---

## Camera

Control the scene camera.

```lua
Camera.FollowPsxPlayer(bool)
```
Sets if the camera should be controlled by the Player. Set false if you want to use the lua functions below to control the camera. 

```lua
Camera.GetPosition()
```
Returns the camera's world position as vec3 `{x, y, z}`.

```lua
Camera.SetPosition(vec3) -- {x, y, z}
```
Set camera position. It takes a table only: three separate numbers do nothing.

```lua
Camera.GetRotation()
```
Returns the camera's world rotation as Vec3 `{x, y, z}`

```lua
Camera.SetRotation(vec3)
```
Set camera rotation in pi-units. Applied as Y * X * Z rotation matrix. Accepts a Vec3 only, as `SetPosition` does.

```lua
Camera.MoveForward(stepAmount)
```
Moves the camera forward along its rotation by `stepAmount` units, a whole number or a FixedPoint. The three below take the same.

```lua
Camera.MoveBackward(stepAmount)
```
Moves the camera backward along its rotation.

```lua
Camera.MoveLeft(stepAmount)
```
Moves the camera left along its rotation.

```lua
Camera.MoveRight(stepAmount)
```
Moves the camera right along its rotation.

```lua
Camera.GetForward()
```
Returns the camera's forward vector as Vec3 `{x, y, z}`

```lua
Camera.GetH()
```
Returns the current projection plane distance (H register). Default is 120, or the scene's [Field of view](../editor/scene-settings.md#rendering). Higher values = narrower FOV (more telephoto), lower = wider FOV.

```lua
Camera.SetH(h)
```
Set the projection H register. Clamped to 1-1024. Use this to change the field of view at runtime.

The vertical field of view is `2 * arctan(120 / H)`.

| H | Approx. Vertical FOV |
|---|-----|
| 60 | ~127° (ultra wide) |
| 120 | ~90° (default) |
| 200 | ~62° |
| 400 | ~33° (telephoto) |

### Following an actor

```lua
Camera.SetFollowTarget(actor)
```
Point the follow camera at any [actor](#actor) instead of the player. The camera
keeps its usual orbit behaviour; only the thing it orbits changes.

```lua
Camera.GetFollowTarget()   -- -> actor handle: the player, or the last target set
Camera.ClearFollowTarget() -- stop following; the camera holds its last transform
```

This is how you hand the camera to a vehicle or a spectator target. `GetFollowTarget` keeps giving the last target after `ClearFollowTarget`; `Camera.FollowPsxPlayer(true)` makes it the player again.

!!! warning "Navigation controller override"
    In scenes with a Player and navigation regions, the navigation controller continuously overrides camera position and rotation. Manual camera changes via these functions will be overwritten on the next frame. The Camera API is primarily useful during cutscenes, which temporarily suspend the navigation controller.

```lua
Camera.LookAt(x, y, z)
Camera.LookAt(vec3)
```
Turn the camera toward a world point, in whole numbers or FixedPoints. It sets the camera's rotation once; call it each frame to keep tracking.

!!! tip "Check out the example script"
    "Lua Free Cam" in the patterns section uses these camera functions.

---

## Screen

Effects over the whole picture: fades, flashes, camera shake, letterbox bars and a motion trail. Durations are in frames at 30 per second, like cutscene keys; 0 is at once. The same effects are [timeline](../editor/timeline.md) tracks (Screen Fade, Fade Color, Letterbox, Screen Shake, Motion Trail) and Blocks.

```lua
Screen.FadeOut(r, g, b, frames)
```
Fade the whole screen, UI and text included, to the colour `r, g, b` (0-255 each) over `frames`. The screen stays that colour until `Screen.FadeIn`.

```lua
Screen.FadeIn(frames)
```
Fade back from the fade colour to the picture over `frames`.

```lua
Screen.IsFading()        -- -> boolean
```
True while a `FadeOut` or `FadeIn` is still running (not while the screen just stays faded).

```lua
Screen.Flash(r, g, b, frames)
```
Add the colour `r, g, b` to the whole screen and let it die away over `frames`.

```lua
Screen.Shake(amplitude, frames)
```
Shake the 3D view by up to `amplitude` pixels (0-64), dying away over `frames`. The camera itself does not move and the UI stays still.

```lua
Screen.Letterbox(height, frames)
```
Slide black bars `height` pixels tall over the top and bottom of the 3D view over `frames`; `Screen.Letterbox(0, frames)` removes them. The UI stays above the bars.

```lua
Screen.Trail(strength)
```
Motion trail: each frame blends the previous one back in, half and half. Any nonzero `strength` turns it on (the blend is fixed; the value only says on or off), 0 turns it off. It needs the double-buffered 320x240 mode; in a single-buffer mode the call does nothing and logs once.

```lua
-- Fade to black, then load the next scene (which starts unfaded)
local leaving = false

function onInteract(self)
    leaving = true
    Screen.FadeOut(0, 0, 0, 20)
end

function onUpdate(self, dt)
    if leaving and not Screen.IsFading() then Scene.Load(1) end
end
```

A new scene starts with every effect off. A cutscene's screen tracks keep their last value when it ends by itself (one that ends faded out stays faded until `Screen.FadeIn`); `Cutscene.Stop()` takes off the effects that cutscene drove.

---

## Player

Control the player.

```lua
Player.GetPosition()
```
Returns the player's position as Vec3 `{x, y, z}`.

```lua
Player.SetPosition(x, y, z)
Player.SetPosition(Vec3) -- {x, y, z}
```
Set player position. Accepts a Vec3 table or three values.

!!! warning "Three whole numbers are 1/4096ths of a unit"
    `Player.SetPosition(1, 2, 3)` puts the player almost at 0, 0, 0: a whole number in the three-value form counts 1/4096ths of a unit, the same as the `_raw` of a FixedPoint. A FixedPoint there, and any number in a Vec3, is in units. Use `Player.SetPosition(Vec3.new(1, 2, 3))`.

```lua
Player.GetRotation()
```
Returns the player's rotation as Vec3 `{x, y, z}`

```lua
Player.SetRotation(Vec3)
```
Set players rotation. Accepts Vec3

!!! tip "Check out the example script"
    "Player Position and Rotation" in [Patterns](patterns.md).

### Third person

What a script needs to put the camera behind the player. The editor's **Third person** project template is built on it.

```lua
Player.SetMoveYaw(yaw)
```
Walk by this yaw instead of the way the player faces: forward goes that way, and right to the right of it. Give it the camera's yaw every frame, in the units of `SetRotation` (1 is 180 degrees). `nil` goes back to the player's own facing, and so does the next scene.

```lua
Player.GetMoveDirection()
```
The yaw the controls walked the player toward in the last frame, from -1 to 1, for a body mesh to turn to. `nil` when nothing was held. A wall in the way does not change it.

```lua
Player.IsGrounded()
Player.GetVerticalSpeed()
Player.SetVerticalSpeed(speed)
```
`IsGrounded` is `false` in a jump or a fall. The vertical speed is in engine units per second, up positive, and 0 on the ground; setting one above 0 takes the player off the ground, in the air too. In a scene without [navigation](../editor/navigation-rooms.md) the player does not fall: `IsGrounded` is always `true` and setting a speed does nothing. A double jump:

```lua
local jumped = false

function onButtonPress(self, button, player)
    if button ~= Input.CROSS or player ~= 1 then return end
    if Player.IsGrounded() then
        jumped = false                      -- the built-in jump follows
    elseif not jumped then
        jumped = true
        Player.SetVerticalSpeed(Player.GetProperty(PlayerProperty.JumpVelocity))
    end
end
```

To turn the camera with the right stick or L1 and R1, take them from the player first: `Player.SetAction(PlayerAction.TurnLeft, nil)`, and the same for `TurnRight`, `LookUp` and `LookDown`.

### Actions

```lua
Player.SetAction(action, inputs)
```
Choose what drives one of the player's actions. `action` is one of `PlayerAction.Forward`,
`Back`, `StrafeLeft`, `StrafeRight`, `TurnLeft`, `TurnRight`, `LookUp`, `LookDown`, `Jump`,
`Sprint` and `Interact`. `inputs` is a list of `Input` constants, one constant, or `nil` to switch the
action off:

```lua
Player.SetAction(PlayerAction.StrafeLeft, {Input.L1})
Player.SetAction(PlayerAction.StrafeRight, {Input.R1})
Player.SetAction(PlayerAction.Jump, nil)                 -- no jumping
Player.SetAction(PlayerAction.TurnLeft, nil)             -- turning off, walking still works
Player.SetAction(PlayerAction.TurnRight, nil)
Player.SetAction(PlayerAction.Forward, {Input.UP, Input.RSUP})
```

A stick direction bound to a movement or turning action stays analog: pushed halfway, it
moves at half speed. A button moves at full speed and turns at 70% of the turn speed.

Until a script sets an action, it keeps its usual binding for the pad that is plugged in:
the D-pad and left stick move, the right stick turns and looks (L1/R1 turn on a digital
pad), Cross jumps, and L3 sprints (Square on a digital pad). `Interact` has no usual
binding: until a script sets it, each interactable object answers to the button chosen for it
in the editor. Once set, the listed inputs use whichever object is in range, and `nil` turns
interaction off. See [Interact](#interact).

```lua
Player.GetAction(action)     -- the inputs it reads now, as a list (nil for Interact while unset)
Player.ResetActions()        -- every action back to its usual binding
```

Actions reset when a scene loads.

### Properties

```lua
Player.SetProperty(property, value)
Player.GetProperty(property)
```

| `PlayerProperty` | Value |
|------------------|-------|
| `MoveSpeed` | Walking speed per frame (at 30 fps), in engine units, a FixedPoint (same unit as `Agent.SetSpeed`) |
| `SprintSpeed` | Sprinting speed, same unit |
| `TurnSpeed` | Turning and looking speed at full stick, per frame, in the units of `SetRotation` (1 is 180 degrees) |
| `SprintMode` | `PlayerSprint.Hold`: sprint while the button is held. `PlayerSprint.Toggle`: a press starts it, and a second press or stopping ends it |
| `JumpVelocity` | Launch speed of a jump, engine units per second |
| `Gravity` | Engine units per second squared |

The scene sets them all from the Player component when it loads.

---

## UI

Canvas and element manipulation. Canvases and their elements are built in the [UI canvas editor](../editor/ui-canvas.md).

### Canvas Operations

```lua
UI.FindCanvas(name)                      -- Find canvas by name -> index or -1
UI.SetCanvasVisible(nameOrIndex, bool)   -- Show/hide (accepts name string or index number)
UI.IsCanvasVisible(nameOrIndex)          -- Check visibility -> boolean
```

### Element Lookup

```lua
UI.FindElement(canvasIndex, name)        -- Find element by name -> handle or -1
UI.GetElementCount(canvasIndex)          -- Number of elements in canvas
UI.GetElementByIndex(canvasIndex, i)     -- Get element by position -> handle
UI.GetElementType(handle)               -- 0=Image, 1=Box, 2=Text, 3=Progress, 4=Line, 5=Triangle
```

### Visibility

```lua
UI.SetVisible(handle, bool)
UI.IsVisible(handle)
```

### Text

```lua
UI.SetText(handle, text)                -- Max 63 characters; keeps the element's Align
UI.GetText(handle)                      -- Returns string
```

### Progress Bar

```lua
UI.SetProgress(handle, value)            -- 0-100 (clamped)
UI.GetProgress(handle)                   -- Returns number
```

### Sheet Cell

An Image backed by a sprite sheet cell (set in the editor's **Sheet** field) can show another cell of the same sheet:

```lua
UI.SetFrame(handle, cell)                -- cell 0-255, row by row from the top left
UI.GetFrame(handle)                      -- Returns the cell, or -1 for a plain Image
```

`SetFrame` does nothing on an Image that is not backed by a sheet. It ends the animation the Image was playing.

### Sheet Animation

An Image backed by a sheet can play the sheet's animations:

```lua
UI.PlayAnim(handle, name, restart)       -- an animation of the Image's sheet, returns true when it plays
UI.StopAnim(handle)                      -- the Image keeps the cell it shows
UI.IsAnimPlaying(handle)                 -- false once an animation that does not loop has ended
```

Without `name`, `PlayAnim` plays the animation picked in the editor, or the one played last. With `restart` `true` it begins at the first frame, also when it is playing already. It returns `false` for a plain Image, a name no sheet has, or an animation of another sheet. Calling it again for the animation that is playing changes nothing, so a script can call it every frame. An Image that is hidden, or on a hidden canvas, stands still and goes on when it is shown.

### Color

```lua
UI.SetColor(handle, r, g, b)            -- RGB 0-255
UI.GetColor(handle)                     -- Returns r, g, b (three values)
UI.SetProgressColors(handle, bgR, bgG, bgB, fillR, fillG, fillB)
```

### Position & Size

```lua
UI.SetPosition(handle, x, y)
UI.GetPosition(handle)                   -- Returns x, y
UI.SetSize(handle, w, h)
UI.GetSize(handle)                       -- Returns w, h
```

Positions are screen pixels from the top left corner, also for an element with
an anchor set in the editor: `SetPosition` takes the element off its anchor.
`GetPosition` and `GetSize` give what is drawn, with the anchor added and the
part outside the screen cut away, so do not write back what you read from an
element that is partly off the screen. A Line element is drawn between its own
two end points and does not move with `SetPosition`. `SetPosition` on an element stretched between two anchors
also ends the stretch, so give it a size with `SetSize` afterwards.

### Immediate-Mode Drawing

Draw primitives straight to the GPU this frame, without any pre-authored element. Coordinates are PS1 screen pixels (320x240); colors are RGB 0-255. Call these from `onUpdate` to keep them on screen - they are **not** persistent and must be re-issued every frame.

```lua
UI.DrawLine(p1, p2, color)
```
Draw a single-pixel gouraud line from `p1` to `p2`. Each argument is a 2- or 3-element array table: `{x, y}` for the points, `{r, g, b}` for the color.

```lua
UI.DrawTriangle(p1, p2, p3, c1, c2, c3)
```
Draw a filled gouraud triangle. `p1`/`p2`/`p3` are `{x, y}` points; `c1`/`c2`/`c3` are per-vertex `{r, g, b}` colors (the fill is smoothly interpolated between them).

```lua
UI.DrawTexturedTriangle(sheet, p1, p2, p3, uv1, uv2, uv3 [, c1, c2, c3] [, blend])
```
Draw a triangle textured from a [sprite sheet](../editor/sprites.md)'s texture. `sheet` is the sheet's name or its index (from [`Sprite.SheetIndex`](#sheets-and-animations)). `p1`/`p2`/`p3` are `{x, y}` points and `uv1`/`uv2`/`uv3` the matching `{u, v}` texel positions, counted from the top left of the sheet's texture.

- `c1`/`c2`/`c3`: optional per-vertex `{r, g, b}` tints. Give all three or none; the default, `{128, 128, 128}`, draws the texture as it is.
- `blend`: `"half"`, `"add"`, `"subtract"` or `"addQuarter"`, or the numbers `1` to `4`. Left out, `"opaque"`, `0` or any other value draws it opaque. Only the texture's semi-transparent texels blend; the others stay opaque.

The call draws nothing when any of `p1` to `uv3` is not a table, and stops the script with an error when only one or two tints are given. An unknown sheet draws a flat magenta triangle and logs the name once.

```lua
function onUpdate(self, dt)
    -- A red line across the screen
    UI.DrawLine({10, 120}, {310, 120}, {255, 0, 0})

    -- A triangle with a different color at each corner
    UI.DrawTriangle(
        {160, 40}, {120, 120}, {200, 120},
        {255, 0, 0}, {0, 255, 0}, {0, 0, 255})

    -- The top-left 16x16 of the "hud" sheet, as one half of a square
    UI.DrawTexturedTriangle("hud",
        {10, 10}, {42, 10}, {10, 42},
        {0, 0}, {16, 0}, {0, 16})
end
```

!!! note "Drawn on top, every frame"
    These primitives are sent immediately and are not depth-sorted with your scene. Because they don't persist, you must call them each frame you want them visible. Pair with [`PSXMath.Convert3DTo2D`](#psxmath) to anchor them to world objects.

---

## Audio

Play sound effects and music. Clips are set up with an [Audio clip component](../editor/audio.md).

```lua
Audio.Play(nameOrIndex, volume, pan)
```
Play a clip. Returns channel number (0-23) or -1 if all voices busy.

- `nameOrIndex`: clip name (string) or index (number)
- `volume`: 0-128 (default 100)
- `pan`: 0-127, where 0=left, 64=center, 127=right (default 64)

```lua
Audio.Find(name)         -- Find clip by name -> handle or nil
Audio.Find(clip, bank)   -- Find a sound bank's clip -> handle or nil
Audio.Stop(channel)      -- Stop a specific channel
Audio.SetVolume(channel, volume, pan)  -- Adjust mid-playback; without pan it goes back to the center
Audio.StopAll()          -- Stop all channels
```

A name alone looks in the scene's clips first, then in the loaded [sound banks](../editor/audio.md#sound-banks); `"bank/clip"` looks in that bank only. A scene clip's handle is its index.

### Sound banks

```lua
Audio.LoadBank(name)      -- true when loaded (or already was)
Audio.UnloadBank(name)    -- true when a bank of that name was loaded
Audio.IsBankLoaded(name)  -- true or false
```

`Audio.LoadBank` reads the bank off the disc while the game waits, so call it between rooms or at a fade. It returns `false`, and prints why, when the bank is not on the disc, does not fit in sound RAM, 8 banks are already loaded, or CD music, a movie or world streaming has the drive. Banks the scene preloads have none of those limits on the drive. `Audio.UnloadBank` stops the bank's voices; its handles then play nothing and `Audio.Play` returns -1. Bank names ignore case. Loaded banks go when the scene does.

```lua
if Audio.LoadBank("forest") then
    Audio.Play("forest/bird", 100)
end
-- later
Audio.UnloadBank("forest")
```

### Sounds with a place in the scene

```lua
Audio.PlayAt(nameOrIndex, where, options)
```
Play a clip from a place in the scene, as heard from the camera: it gets quieter with the distance, and moves left and right. Returns channel number (0-23), or -1 if all voices are busy, the clip is unknown, or `where` is not a place.

- `nameOrIndex`: clip name (string) or index (number)
- `where`: an entity or the player (`Actor.GetPlayer()`), which the sound then follows, or a Vec3
- `options`: optional table:
    - `near`: full volume up to this distance (default: the clip's Near in the editor, 2 m unless you change it)
    - `far`: silence from this distance on (default: the clip's Far, 12 m)
    - `volume`: 0-128, the loudest the sound gets (default 100)
    - `falloff`: `"linear"` (default) or `"squared"`, which drops faster close by
    - `pan`: `false` keeps the sound in the middle (default `true`)

```lua
local METRE = FixedPoint.new(1) / 100     -- at a GTE scaling of 100

local growl = Audio.PlayAt("growl", self, {
    near = 2 * METRE, far = 12 * METRE, volume = 100, falloff = "squared"
})

Audio.PlayAt("splash", Vec3.new(3 * METRE, 0, 5 * METRE))
```

`near` and `far` are in world units, like positions: metres divided by the scene's [GTE scaling](../editor/scene-settings.md#rendering). `near = 2` is 200 m at the default scaling. Given alone, a `far` that is not more than the clip's Near sets `near` to a sixth of it, and a `near` that is not less than the clip's Far sets `far` to six times it.

- A clip that does not loop is not played when it starts beyond `far`: the call returns -1 and takes no voice.
- A looping clip keeps its voice while it is out of range, and is heard again when the camera comes back.
- Every call takes its own voice, so ten enemies can play the same clip at once.
- When the entity is switched off or goes back to its [spawn pool](#spawn-pools), the sound goes on from where it last was. `Audio.Stop` ends it.
- An entity that is inactive when the sound starts is not followed: the sound stays where the entity is at that moment, also when it is switched on later. `Audio.Attach` makes it follow then.
- Close to the camera (0.005, 0.5 m, or `near` when that is more) left and right fade to the middle, so a sound that passes does not jump from ear to ear.

```lua
Audio.Attach(channel, where)  -- Move the source to another entity, the player or a Vec3
Audio.Detach(channel)         -- Stop following: the sound keeps the volume it has
```
Both work on a sound of `Audio.PlayAt` only. `Audio.Attach` also takes up a sound again after `Audio.Detach`.

`Audio.SetVolume(channel, volume)` on such a sound sets the loudest it gets, and its `pan` is not used. After `Audio.Detach` it sets volume and pan as for any other sound.

!!! note "While the scene is being created"
    A camera that follows the player is put in its place at the end of the first frame. In `onCreate`, `onSceneCreationStart` and `onSceneCreationEnd`, and in the first `onUpdate`, a clip that does not loop is measured from where the camera was before. Looping clips are right from the end of the first frame.

### CD-DA Playback

Play music tracks burned onto the disc as CD-DA audio. CD-DA only works when running from a disc image, and the editor writes no CD-DA tracks into the images it makes (see [Audio](../editor/audio.md#cd-da)). Track numbers start at 2 because track 1 is the data track.

```lua
Audio.PlayCDDA(trackNo [, loop])
```
Start playing a CD-DA audio track by track number. With `loop` set to `true` the track starts again from its beginning each time it reaches its end. `Audio.PauseCDDA` and `Audio.StopCDDA` end the looping, and a track resumed with `Audio.ResumeCDDA` plays once to its end.

```lua
Audio.PauseCDDA()
```
Pause the currently playing CD-DA track.

```lua
Audio.ResumeCDDA()
```
Resume a paused CD-DA track.

```lua
Audio.StopCDDA()
```
Stop CD-DA playback entirely.

```lua
Audio.TellCDDA(callback)
```
Query the current playback position. The result is returned asynchronously through a callback function. The callback receives a single fixed-point value representing the playback position in seconds. It is not called when no track is playing.

```lua
Audio.TellCDDA(function(position)
    Debug.Log("CD-DA position: " .. position)
end)
```

```lua
Audio.SetCDDAVolume(left, right)
```
Set the CD-DA output volume for left and right channels independently. Give both.

!!! warning "No CD-DA from the editor"
    CD-DA needs audio tracks on the disc. Play and Run on hardware load files over PCdrv, and the disc image the editor writes has one data track. Use [audio clips](../editor/audio.md) for music. A scene with [world streaming](../editor/world-streaming.md) on ignores `Audio.PlayCDDA` as well.

---

## Light

Control runtime point lights. Only lights marked runtime in the scene exist at runtime; baked lights are part of the vertex colours and cannot be found. See [Lighting](../editor/lighting.md).

```lua
Light.Find(name)
```
Find a light by its object name. Returns a light handle (a number), or `nil` if there is no such light.

```lua
Light.SetPosition(light, vec3)
```
Move a light. Takes a Vec3 table `{x, y, z}` in world coordinates, the same units as [`Entity.SetPosition`](#entity).

```lua
Light.SetColor(light, r, g, b)           -- RGB 0-255 (clamped)
Light.SetRadius(light, radius)           -- same units as positions; light fades to zero at this distance
Light.SetIntensity(light, intensity)     -- 1.0 = normal brightness
Light.SetEnabled(light, enabled)         -- true / false
```

```lua
-- A torch that follows an object
local torch = Light.Find("Torch")

function onUpdate(self, dt)
    Light.SetPosition(torch, Entity.GetPosition(self))
end
```

Light functions do nothing if the handle is not a valid light.

---

## Background

Switch the scene's baked backgrounds: pictures drawn ahead of time and shown from a fixed camera. At most one shows at a time.

```lua
Background.Show(name)   -- -> true, or false when there is no such background
```
Show the background with that name (an exact match: case counts). Its picture fills the screen behind the world, and the objects baked into it are no longer drawn; they still collide, trigger and carry navigation. The camera jumps to the background's position and rotation, takes its [H](#camera) when it has one, and stops following the player. Showing another background while one is up swaps them.

```lua
Background.Hide()
```
Back to the 3D scene: the background's objects are drawn again, and camera following and H go back to what they were before the first `Show`. The camera stays where it is. Does nothing when no background is showing.

```lua
Background.Current()    -- -> name or nil
```
The name of the background showing, or `nil` when none is.

A background the scene starts on is already showing when the first script callback runs, so `onCreate` sees it in `Background.Current()`.

---

## Scene

Multi-scene management.

```lua
Scene.Load(sceneIndex)
```
Request a scene transition. The load is **deferred to end-of-frame** - code after this call still executes.

```lua
Scene.GetIndex()
```
Returns the current scene's index (0-based, the position in the [build list](../editor/scene-settings.md#build-scenes)).

### Spawn pools

Objects cannot be created while the game runs. A [spawn pool](../editor/objects.md#spawn-pools) is the way to make bullets, pickups or enemies appear: the scene is exported with a number of hidden copies of an object, and these functions take one out and put it back.

```lua
Scene.Spawn(poolName, x, y, z [, rotationY])  -- -> object, or nil
```
Take a copy out of the pool: it moves to the position, turns to `rotationY` (pi-units, as in `Entity.SetRotationY`) when given, and switches on, which runs its `onEnable`. `nil` when all copies are out, or when no pool has that name. The object works with every `Entity` function.

```lua
Scene.Despawn(object)  -- -> bool
```
Put a copy back: it switches off, which runs its `onDisable`, and the next `Scene.Spawn` can hand it out again. `false`, and nothing happens, for anything that is not a copy that is out. `Entity.SetActive(object, false)` puts it back as well.

A copy comes out as it went back, but for its position: what scripts changed on it (its textures, its script's variables) stays changed until its `onEnable` sets it again.

```lua
Scene.PoolCount(poolName)  -- -> active, capacity
```
How many copies are out, and how many the pool has. Both are 0 for a name no pool has.

```lua
-- A script on any object: Square drops a rock where the player stands. "rocks" is a pool of 8.
function onButtonPress(self, button)
    if button ~= Input.SQUARE then return end
    local p = Player.GetPosition()
    if not Scene.Spawn("rocks", p.x, p.y, p.z) then
        Debug.Log("all 8 rocks are out")
    end
end

-- The rock's own script. Every copy runs it, with its own `life`.
local life = 0

function onEnable(self)
    life = 60                       -- a copy keeps its old values: set them here
end

function onUpdate(self, dt)
    life = life - 1
    if life <= 0 then Scene.Despawn(self) end
end
```

`onCreate` runs once for every copy when the scene loads, not at each spawn. A copy keeps its rotation from the last time it was out when `rotationY` is left out.

---

## Room

Show, hide and query the [rooms](../editor/navigation-rooms.md#rooms-and-portals) of an indoor scene. Rooms are numbered from 0 to `Room.Count() - 1`. The catch-all room that holds the triangles outside every Room box is not one of them, and is always drawn.

```lua
Room.Count()
```
The number of rooms in the scene, not counting the catch-all. 0 in a scene without rooms.

```lua
Room.SetVisible(room, visible, force)
```
- `visible` false: the room is never drawn, and the camera does not see into it through portals. Objects that moved at run time and skinned meshes are hidden too while their position is inside the room's box. `force` does nothing then.
- `visible` true: the room is drawn as usual again, when the camera is in it or sees it through a portal.
- `visible` and `force` true: the room is drawn whenever it is in view, whether or not a portal leads to it.

`visible` and `force` count as `false` when left out, so `Room.SetVisible(room)` hides the room. A `room` that is not a room number does nothing. When a scene loads, every room is as its **At start** says.

```lua
Room.IsVisible(room)    -- -> boolean or nil
```
`false` for a room hidden with `SetVisible`, `true` otherwise. It reports what `SetVisible` set, not whether the room is on screen. `nil` when `room` is not a room number.

```lua
Room.GetCurrent()       -- -> room or nil
```
The room the camera is in, or `nil` when it is in none (or only in the catch-all). It is `nil` in `onSceneCreationStart` and `onCreate`; from `onSceneCreationEnd` it is the room the player starts in, and from the first frame drawn on it follows the camera.

When the current room changes, the scene script's [`onRoomChange(oldRoom, newRoom)`](events.md#scene-callbacks) runs.

A cutscene or animation can do what `Room.SetVisible` does at a frame, with a [Room Visibility track](../editor/timeline.md#room-and-lua-event-tracks).

```lua
-- Keep the cellar dark until the lever is pulled
local CELLAR = 3   -- its number: print Room.GetCurrent() while standing in it

function onSceneCreationEnd()
    Room.SetVisible(CELLAR, false)
end

function openCellar()
    Room.SetVisible(CELLAR, true)
end
```

---

## Persist

Cross-scene persistent data storage. Survives scene loads but is lost on power-off.

```lua
Persist.Set(key, value)   -- Store a whole number with a string key; nil removes it
Persist.Get(key)          -- Retrieve -> number or nil if not set
```

!!! warning "Limits"
    Maximum **16 key-value pairs**, with keys of up to 31 characters. Values are whole numbers: store a FixedPoint as its raw value (`Convert.FpToInt`) and turn it back with `Convert.IntToFp`. `true` is kept as `1`; `false` removes the key, as `nil` does, so `if Persist.Get("door") then` works. When a value cannot be kept, the console names its key and the old value stays.

!!! tip "RAM vs. memory card"
    `Persist` keeps data only until power-off. To write a real save that survives a reboot and shows up in the BIOS, use [`MemCard`](#memcard).

---

## MemCard

Read and write real saves on a physical (or emulated) PlayStation memory card. Unlike `Persist`, these survive power-off and appear in the BIOS memory card manager. See [Scene Settings](../editor/scene-settings.md#memory-card) for project setup (region/product code, save title, BIOS icon).

`port` is `0` (slot 1) or `1` (slot 2). **Every function returns two values**: a result and an error string. On success the error is `nil`; on failure the result is `false`/`nil` and the error is a human-readable message - nothing fails silently.

!!! warning "Blocking operations"
    Saving, loading, formatting and listing **block** for the duration of the card access (tens of milliseconds, occasionally more). Do them at deliberate save points, never every frame.

### MemCard.IsPresent

```lua
local present, err = MemCard.IsPresent(0)
```
Returns whether a card is inserted in the given port. (Absence is reported via `present == false`, not as an error.)

### MemCard.Save

```lua
local ok, err = MemCard.Save(port, key, table)
local ok, err = MemCard.Save(port, key, table, title)
```
Serialize a Lua table and write it as a save named `key`. Optional `title` overrides the project's configured BIOS title for this save.

Supported value types inside the table: `nil`, booleans, integers, strings, **nested tables**, and `FixedPoint` values. Functions, threads and other userdata cause an error. Tables may nest up to 16 levels deep (cycles are rejected).

```lua
local ok, err = MemCard.Save(0, "slot1", {
    level = 3,
    hp = FixedPoint.new(100),
    name = "HERO",
    flags = { door1 = true, bossDead = false },
})
if not ok then Debug.Log("Save failed: " .. err) end
```

### MemCard.Load

```lua
local data, err = MemCard.Load(port, key)
```
Load and deserialize a save. Returns the reconstructed table (with the same value types you saved) or `nil` plus an error if the save is missing or corrupt.

```lua
local data, err = MemCard.Load(0, "slot1")
if data then
    Persist.Set("level", Convert.FpToInt(data.hp))  -- example
    Debug.Log("Loaded " .. data.name)
end
```

### MemCard.Delete

```lua
local ok, err = MemCard.Delete(port, key)
```
Delete a save by key.

### MemCard.List

```lua
local names, err = MemCard.List(port)
```
Return an array of file names on the card (up to 15). Useful for showing existing saves or checking whether a slot is taken.

### MemCard.FreeBlocks

```lua
local blocks, err = MemCard.FreeBlocks(port)
```
Return the number of free 8 KiB blocks on the card (a standard card has 15). Check this before saving to a near-full card.

### MemCard.Format

```lua
local ok, err = MemCard.Format(port)
```
Write a fresh, empty Sony filesystem to the card. **Erases everything on the card** - only offer this behind an explicit "format card" confirmation.

---

## Cutscene

Control cutscene playback. Only one at a time. Cutscenes are built in the [timeline](../editor/timeline.md).

```lua
Cutscene.Play(name)
Cutscene.Play(name, {
    loop = true,               -- Loop the cutscene
    onComplete = function()    -- Called when cutscene ends (not per-loop)
        -- ...
    end
})
Cutscene.Stop()                -- Stop current cutscene
Cutscene.IsPlaying()           -- Check if any cutscene is playing -> boolean
Cutscene.Pause()               -- Hold the cutscene where it is
Cutscene.Resume()              -- Let it go on
Cutscene.IsPaused()            -- True while it is held -> boolean
```

A paused cutscene keeps its place, its `onComplete` and its loop, and `Cutscene.IsPlaying` stays `true`. The camera stays where the cutscene had it. Controller vibration and camera shake stop until it goes on; a sound it has started plays to its end.

---

## Music

[Songs](../editor/audio.md#songs) on the sound chip. A song's `name` is its file name without the extension: 1 to 8 letters, digits or `_`, with lower case read as upper case.

```lua
Music.Play(name)            -- -> true, or false for a name no song can have
```
Play the song from its start, once this frame is over. It repeats until `Music.Stop` or another song, and plays on through `Scene.Load`. If it is already playing, nothing changes. A song that is not on the disc, or does not fit in sound RAM beside the scene's clips, leaves silence and a line in the log. A CD audio track stops for a song.

```lua
Music.Stop()
Music.SetVolume(volume)     -- 0 to 128 (the start value), kept from song to song
Music.IsPlaying()           -- -> true while a song plays
Music.IsPlaying(name)       -- -> true while that song plays
```

```lua
local order, row = Music.Position()
```
Where the song is: the position in its order list, from 0, and the row of the pattern there. Nothing when no song plays. Use it to time things to the music:

```lua
function onUpdate()
    local order, row = Music.Position()
    if row and row % 8 == 0 and row ~= last then flash() end
    last = row
end
```

---

## Movie

Play movies off the disc: full-screen, or into a texture while the game runs. A movie's `name` is its file name without the extension: 1 to 8 letters, digits or `_`, with lower case read as upper case. Any other name makes `Movie.Play` and `Movie.PlayOn` return `false`.

Movies stream from the disc drive. Play loads the scenes over PCdrv and puts the movies listed under Project settings > Movies on a disc in the drive, so they play there too. Run on hardware has no such disc: there `Movie.PlayOn` returns `false` and a `Movie.Play` movie ends at once with the result `"failed"`.

The editor builds the movie player into the engine only when a scene or a script uses `Movie`. In an engine built without it, every `Movie` function stops the script with an error that says so.

### Full-screen movies

```lua
Movie.Play(name)                -- -> true if queued
Movie.Play(name, {
    skip = true,
    onComplete = function(result, shown, dropped)
        -- ...
    end
})
```
Plays `MOVIES/<NAME>.STR` from the disc. It returns `true` when the movie is queued, and `false` for a bad name, while another movie is queued or playing, or when `behind` is not a 16-bit image. The movie starts on the next frame, so code after the call still runs. A `Scene.Load` in the same frame waits for the movie.

| Option | Meaning |
|--------|---------|
| `skip` | `true` lets the player end the movie with **Start** or **Cross** on controller 1. A button already held when it starts does not count. |
| `loop` | `true` starts the movie again each time it ends. A looping movie without `onUpdate` (and not `behind`) can always be skipped, since nothing else would end it. |
| `x`, `y` | The picture's top-left corner on the screen. Each one left out centres the picture that way. |
| `overlay` | `true` plays a movie smaller than the screen over the game's last picture, frozen, instead of on black. Ignored with `thenScene`, `rgb24` or `behind`. |
| `speed` | The drive speed the movie was made for: `2` reads it at double speed, any other number at single speed. Left out, the speed the disc is read at. |
| `thenScene` | A scene index (as for `Scene.Load`). The current scene is freed before the movie starts, and this one loads when it ends. `onComplete` and `onUpdate` are ignored with it. |
| `rgb24` | 24-bit colour instead of 15-bit. Only with `thenScene`, where it is on unless set to `false`; any other movie is 15-bit. |
| `behind` | A UI image handle from [`UI.FindElement`](#element-lookup). The movie plays into that image, which is drawn behind the 3D scene from then on, and the game keeps running. The image needs a 16 bpp **Bit depth** and the movie must be its size, or the movie fails. |
| `onUpdate` | `function(frame)`, called every frame the movie plays with the number of frames shown so far. The controllers are read before it, so `Input` works. |
| `onComplete` | `function(result, shown, dropped)`, called when the movie is over. `result` is `"ended"`, `"skipped"`, `"stopped"` or `"failed"`; `shown` and `dropped` count frames. It may call `Movie.Play` again to chain the next movie. |

Without `behind`, the game stops while the movie plays: no game logic and no Lua but the movie's `onUpdate`. It carries on from where it was when the movie ends. A movie without `thenScene` needs about 200 KB of free memory for 320x240 beside the scene; with `thenScene` the scene is freed first, so it fits beside a scene of any size. A movie that cannot start (not on the disc, no room for it) ends with `"failed"`. A scene load ends a `behind` movie without calling its `onComplete`.

Sound effects and CD music stop when a movie starts; restart the music in `onComplete`. While a movie plays, the `Audio` CD-DA functions stop the script with an error.

```lua
Movie.Stop()          -- -> true if a movie was playing
```
End the playing movie at its next frame, its picture still up. `onComplete` gets `"stopped"`. Called from `onUpdate`, it ends the movie on the frame the script just saw.

```lua
Movie.IsPlaying()     -- -> true while a movie is queued or playing
Movie.Frame()         -- frames shown so far by the playing movie, 0 when none plays
Movie.ReadSpeed()     -- the drive's speed: 1 or 2, or 0 without a drive (PCdrv)
```

```lua
-- An intro that the player can skip, then the title scene
Movie.Play("INTRO", { skip = true, thenScene = 1 })
```

### Movies on a texture

```lua
Movie.PlayOn(target, name [, options])   -- -> true if it started
Movie.StopOn()
```
Play `MOVIES/<NAME>.SBS` into a texture while the game runs around it, for a TV screen or a monitor. The file is read into memory when the call is made.

- `target` is an object, whose triangles' 16 bpp texture gets the movie (the rectangle its UVs cover, on the first texture if it has several; every mesh sharing that texture shows the movie too), or a UI image handle from `UI.FindElement` of a 16 bpp image. Make the rectangle's sides multiples of 16 pixels.
- `options` is a table: `fps` (default 15), `loop` (default `true`) and `onComplete`, a function called with `"ended"` when a movie that does not loop has shown its last frame.

One plays at a time: starting another replaces it, without calling the first one's `onComplete`. `Movie.StopOn` stops it, also without `onComplete`. The texture keeps the last frame shown until the scene loads again.

`Movie.PlayOn` returns `false` when the target has no 16 bpp texture, the file is not on the disc or does not fit in memory, a full-screen or `behind` movie is playing, or the drive is busy: start it before CD music.

---

## Animation

Control animation playback. Multiple simultaneous instances. Animations are built in the [timeline](../editor/timeline.md).

```lua
Animation.Play(name)
Animation.Play(name, {
    loop = true,
    onComplete = function()
        -- ...
    end
})
Animation.Stop(name)           -- Stop all instances of named animation
Animation.Stop()               -- Stop ALL animations
Animation.IsPlaying(name)     -- True if any instance is active -> boolean
Animation.Pause(name)          -- Hold every instance of the named animation
Animation.Pause()              -- Hold ALL animations
Animation.Resume(name)         -- Let them go on; without a name, all
Animation.IsPaused(name)       -- True if an instance is held -> boolean
Animation.GetFrame(name)       -- The frame it is at, 30 a second, or -1 when it isn't playing -> number
Animation.SetFrame(name, frame) -- Go on from that frame, paused or not
```

`SetFrame` moves what the animation moves at once. Sounds, skin clips and events before that frame are skipped. An animation that isn't playing stays off, so call `Play` first: `Animation.Play("Lift") Animation.SetFrame("Lift", 45)` starts it a second and a half in.

A paused animation keeps its place, its `onComplete` and its loop, and `Animation.IsPlaying` stays `true`. `Animation.Play` of a paused animation starts a second instance; use `Animation.Resume` to go on with the first.

---

## SkinnedAnim

Control bone-based skinned mesh animations. See [Skinned Animation](../editor/skinned-animation.md).

Each skinned object can play one clip at a time. `object` is the object with the Skinned animation component: its handle (`self`, `Entity.Find`, `Scene.Spawn`) or its name. A name stands for the first object that has it, so use the handle for the copies of a [spawn pool](#spawn-pools). The **clip name** is the `name` inside the `.anim` file, which is the animation's name in the model file.

### SkinnedAnim.Play

```lua
SkinnedAnim.Play(object, clipName)
SkinnedAnim.Play(object, clipName, {
    loop = true,                -- Loop the animation (default: false)
    fade = 8,                   -- Crossfade frames at 30 fps from the current pose (default: 0, snap)
    onComplete = function()     -- Called when a non-looping clip finishes
        -- ...
    end
})
```

Start playing a skinned animation clip. If the object is already playing, the new clip replaces it immediately, unless `fade` is set: the mesh then blends from the pose it was showing into the new clip over that many 30 fps frames.

```lua
-- Play idle loop
SkinnedAnim.Play("MyCharacter", "idle", { loop = true })

-- Play attack, then return to idle
SkinnedAnim.Play("MyCharacter", "attack", {
    onComplete = function()
        SkinnedAnim.Play("MyCharacter", "idle", { loop = true })
    end
})
```

### SkinnedAnim.Stop

```lua
SkinnedAnim.Stop(object)
```

Stop the skinned animation on the given object. The mesh freezes at its current pose. Also releases any `onComplete` callback.

### SkinnedAnim.IsPlaying

```lua
SkinnedAnim.IsPlaying(object) -- -> boolean
```

Returns `true` if the named skinned object is currently playing an animation, paused or not.

### SkinnedAnim.Pause

```lua
SkinnedAnim.Pause(object)    -- Hold one object's clip
SkinnedAnim.Pause()          -- Hold every clip
SkinnedAnim.Resume(object)   -- Let it go on; without a name, all
SkinnedAnim.IsPaused(object) -- -> boolean
```

Holds the pose, a crossfade included. Unlike `SkinnedAnim.Stop` it keeps the `onComplete` callback. A new clip, from `SkinnedAnim.Play`, a cutscene or an agent's state, is not paused.

### SkinnedAnim.GetClip

```lua
SkinnedAnim.GetClip(object) -- -> string or nil
```

Returns the name of the clip the object plays or played last, or `nil` if there is no such skinned object. Before anything has played it is the object's first clip. Ask [`SkinnedAnim.IsPlaying`](#skinnedanimisplaying) whether it is still playing.

```lua
local clip = SkinnedAnim.GetClip("MyCharacter")
if clip == "idle" then
    SkinnedAnim.Play("MyCharacter", "walk", { loop = true })
end
```

### SkinnedAnim.GetBone

```lua
local pos, rot = SkinnedAnim.GetBone(object, bone)  -- bone: name or index
local pos, rot = SkinnedAnim.GetBone(object, bone, offset, rotation)
```

Returns where a bone is right now: its world position as a Vec3, and its world rotation as a Vec3 (the same convention as `Entity.GetRotation`). Returns `nil` if the object is not skinned or the bone does not exist. Use it to attach a weapon or an effect to a hand.

`offset` (Vec3, world units) is a point in the bone's own frame: the returned position is then that point as the bone carries it, such as a muzzle or a grip. `rotation` (Vec3, `Entity.SetRotation` units) turns the returned rotation within the bone's frame, so an item can sit at an angle to the hand. Both are optional, default to zero, and either can be `nil`.

```lua
local hand = SkinnedAnim.GetBone("Hero", "hand_r")
if hand then Entity.SetPosition(Entity.Find("Sword"), hand) end

-- A muzzle point 0.1 units along the hand bone's Y axis, and the gun held at a quarter turn.
local one = FixedPoint.new(1)
local muzzle, rot = SkinnedAnim.GetBone("Hero", "hand_r", Vec3.new(0, one / 10, 0), Vec3.new(0, 0, one / 2))
```

Objects placed from `GetBone` in `onUpdate` draw one frame behind the skinned mesh, because the skin pose is computed before `onUpdate` runs.

---

## Controls

Enable/disable player movement input, per player.

!!! warning "Two-player API change"
    These are now **per-player**, matching the [Input](#input) split. The old `Controls.SetEnabled` / `Controls.IsEnabled` names were **removed**. For a single-player game use the `Player1` variants.

```lua
Controls.SetEnabledPlayer1(bool)   -- true = player 1 can move, false = frozen
Controls.SetEnabledPlayer2(bool)   -- player 2 (controller port 2)
Controls.IsEnabledPlayer1()        -- Check state -> boolean
Controls.IsEnabledPlayer2()        -- Check state -> boolean
```

Use this during cutscenes, dialogue, or any time the player shouldn't move. Disabling controls only freezes built-in movement/look - button event callbacks still fire, so menus and dialogue advancement keep working.

```lua
-- Freeze everyone for a cutscene
Controls.SetEnabledPlayer1(false)
Controls.SetEnabledPlayer2(false)
```

!!! note "Built-in movement is shared"
    The engine's built-in player movement responds to **both** controller ports moving the **same** player (so a second pad acts as a co-pilot). These toggles enable/disable each port's contribution to that movement. For genuinely independent two-player gameplay, disable the built-in movement and drive a second character yourself from the [`Input.*Player2`](#input) functions plus [`Entity`](#entity) movement.

---

## Interact

Interactable objects: enable or disable them, change their reach, ask if the player is near.

```lua
Interact.SetEnabled(object, bool)       -- Enable/disable + hide prompt
Interact.IsEnabled(object)              -- Check state -> boolean
Interact.SetRadius(object, radius)      -- How close the player must be, in world units
Interact.GetRadius(object)              -- -> radius
Interact.SetFacingAngle(object, angle)  -- How far off-centre the player may face it
Interact.GetFacingAngle(object)         -- -> angle (1 when the facing check is off)
Interact.IsInside(object)               -- Is the player within the radius? -> boolean
Interact.GetTarget()                    -- The object a press would use now -> object or nil
```

`IsInside` only looks at the radius; [`onInteractEnter` and `onInteractExit`](events.md#player-interaction) run when it changes. `GetTarget` is the object the interact button uses this frame: the closest one in range, faced if it asks for that, with its cooldown over. Between them a script can draw any prompt it likes:

```lua
function onUpdate(self, dt)
    UI.SetVisible(prompt, Interact.GetTarget() == self)
end
```

The button that uses an object is set per object in the editor. A script can replace it for
every object at once with `Player.SetAction(PlayerAction.Interact, inputs)`, stick directions
included, or turn interaction off with `nil`; `Player.ResetActions()` goes back to the editor's
buttons:

```lua
Player.SetAction(PlayerAction.Interact, {Input.TRIANGLE, Input.LSUP})
```

Radius and facing angle start at the values set in the editor and take effect on the next interaction check, so they can change while the game runs (a weapon swap changing its reach, for example). Radii above about 724 units are clamped.

The facing angle uses the same units as [`Entity.SetRotationY`](#entity): 1 is 180 degrees. It is the widest angle between the player's forward direction and the object that still counts as facing it, so 0.5 allows 90 degrees either side. An angle of 1 or more turns the facing check off.

```lua
-- Called when the player switches weapon; target is an interactable entity
function equipSpear(target)
    Interact.SetRadius(target, 3)         -- longer reach
    Interact.SetFacingAngle(target, 0.25) -- must be aimed: 45 degrees either side
end
```

---

## Trigger

Trigger boxes. A box is its index in the scene, the number `onTriggerEnter` gets; `TriggerBoxes.<object name>` is that index by name.

```lua
Trigger.IsInside(index)                         -- Is the player in the box? -> boolean
Trigger.GetInside()                             -- The index of every box the player is in, or nothing
Trigger.SetEnabled(index, bool)                 -- Turn the box off or on
Trigger.SetEnabled(index, bool, fireEvents)     -- false: without calling the box's script
Trigger.IsEnabled(index)                        -- Check state -> boolean
```

`TriggerBoxes` is a table the export makes for scenes whose scripts use it, from the names of the objects the Trigger boxes are on. Use it rather than a number: indexes change when a Trigger is added or removed. A name that is not one word goes in brackets. Two boxes on objects of one name: it has the first, and the export says so.

```lua
if Trigger.IsInside(TriggerBoxes.Lava) and not Trigger.IsInside(TriggerBoxes["Stone bridge"]) then
    applyDamage(1)
end
```

A box that is off calls nothing, never has the player inside, and its reverb is off too. Turning it off with the player in it calls its `onTriggerExit`, and turning it on with the player in it calls `onTriggerEnter`, on the next check; pass `false` as `fireEvents` for a change without the call. A box that works once:

```lua
function onTriggerEnter(index)
    Trigger.SetEnabled(index, false, false)
    Audio.Play("ambush")
end
```

`GetInside` returns the indexes as separate values, lowest first, so `local first = Trigger.GetInside()` is one of them or `nil`, and `{Trigger.GetInside()}` is all of them.

---

## Collision

The groups of [Hit boxes](../editor/objects.md#hit-box), for objects that touch each other. Events: [`onCollision`, `onCollisionEnd`](events.md#touching-other-objects).

```lua
Collision.InGroup(object, groups)      -- Is it in one of these groups?
Collision.IsTouching(object, other)    -- Do the two touch now?
Collision.GetGroups(object)            -- The groups it is in
Collision.SetGroups(object, groups)
Collision.GetHits(object)              -- The groups it hits
Collision.SetHits(object, groups)
```

`CollisionGroup.A` to `CollisionGroup.G` are the groups; add them up to name several. `CollisionGroup.Player` is for `SetHits` only.

```lua
function onCollision(self, other)
    if Collision.InGroup(other, CollisionGroup.B) then      -- a player's shot
        takeDamage(self)
    end
end
```

`IsTouching` only knows pairs where one hits a group of the other. An object without a Hit box is in no group and touches nothing.

`SetHits` decides what the object itself is told, `SetGroups` what others are told about it. Both forget what the object touches now, without an `onCollisionEnd`; from the next frame, what still matches is a new touch and calls `onCollision` again. An enemy that cannot be hurt for a while:

```lua
Collision.SetHits(enemy, 0)
-- later: a shot still inside it hits it now
Collision.SetHits(enemy, CollisionGroup.B)
```

Shots that react to the enemy still do. With `Collision.SetGroups(enemy, 0)` as well, they fly through it.

---

## Timer

Frame counting.

```lua
Timer.GetFrameCount()
```
Returns the number of frames since the current scene loaded. Resets to 0 on each scene load.

---

## PSXMath

Math on whole numbers and FixedPoints.

```lua
PSXMath.Clamp(value, min, max)     -- Clamp to range
PSXMath.Lerp(a, b, t)             -- Linear interpolation: a + (b-a)*t
PSXMath.Sign(value)                -- Returns -1, 0, or 1
PSXMath.Abs(value)                 -- Absolute value
PSXMath.Min(a, b)                  -- Minimum
PSXMath.Max(a, b)                  -- Maximum
```

With whole numbers only, the result is a whole number. With a FixedPoint among the arguments the result is a FixedPoint, except for `Sign`, which always gives a whole number. A fraction such as `t` in Lerp must be a FixedPoint: `PSXMath.Lerp(0, 10, FixedPoint.new(1) / 2)` is 5.

### Trigonometry

```lua
PSXMath.Cos(degrees)               -- Cosine, angle in DEGREES (0-360)
PSXMath.Sin(degrees)               -- Sine, angle in DEGREES (0-360)
```

These take the angle in **degrees** (a whole number or a FixedPoint, not pi-units) and return a fixed-point value using the PS1's hardware trig tables. Convenient for circular/oscillating motion:

```lua
-- Bob an object up and down
function onUpdate(self, dt)
    local t = Timer.GetFrameCount() * 4   -- degrees per frame
    local pos = Entity.GetPosition(self)
    Entity.SetPosition(self, Vec3.new(pos.x, PSXMath.Sin(t % 360), pos.z))
end
```

### Projection

```lua
PSXMath.Convert3DTo2D(vec3)        -- Returns screenX, screenY, visible
```
Project a 3D world position through the **current camera** to 2D screen coordinates, in pixels of the scene's video mode. `visible` is `false` when the point is behind the camera, and both numbers are 0 then; a point in front of the camera can still be outside the screen. Useful for pinning UI or [immediate-mode lines](#ui) onto a moving 3D object - for example, drawing a marker over an enemy's head.

```lua
local enemy = Entity.Find("Enemy")
local p = Entity.GetPosition(enemy)
local sx, sy, visible = PSXMath.Convert3DTo2D(p)
if visible then UI.DrawLine({sx - 4, sy}, {sx + 4, sy}, {255, 0, 0}) end
```

---

## Random

Accepts integers and generates random numbers for simulating dice, decks of cards, luck mechanics, etc. The functions Random.Number and Random.Range are generated based on the time. If you want to get the same sequence of numbers every time based on a seed use Random.GeneratorSeed, Random.GeneratorNumber, and Random.GeneratorRange.

```lua
Random.Number(max) 
```
Returns from 1 to max inclusive.
    
```lua
Random.Range(min,max) 
```
Returns from min inclusive to max inclusive 

```lua
Random.GeneratorSeed(newSeed) 
```
Sets the seed for the random number generator. 

```lua
Random.GeneratorNumber(max) 
```    
Returns from 1 to max inclusive

```lua
Random.GeneratorRange(min,max)
```
Returns from min inclusive to max inclusive

---

## FixedPoint

Create fixed-point numbers explicitly.

```lua
FixedPoint.new(integer)
```
Creates a fixed-point value from an integer. `FixedPoint.new(1)` = 1.0.

Useful for creating precise step sizes:

```lua
local one = FixedPoint.new(1)
local step = one / 64   -- Very small step (~0.015)
```

---

## Convert

Helper functions for working with fixed-point numbers. The raw integer of fixed point 1 equals 4096. 

```lua
Convert.FpToInt(fixedPoint)
```

Returns the raw integer representation of the passed fixed point value.

```lua
Convert.IntToFp(integer);
```

Returns the fixed point representation of the passed integer.

#### Expected Conversions
| Fixed Point | Raw Int |
|---|-----|
| 1.0 | 4096 |
| 0.5 | 2048 |
| 0.25 | 1024 |


---

## Debug

Development tools.

```lua
Debug.Log(message)
```
Print any value to the console. Visible in PCSX-Redux stdout when running on emulator.

```lua
Debug.DrawLine(fromVec3, toVec3 [, colorVec3])
Debug.DrawBox(centerVec3, sizeVec3 [, colorVec3])
```

!!! warning "The draw calls are accepted but nothing is drawn"
    Both functions return without queueing anything. They are safe to leave in a script - they simply have no visible effect yet.
    See [Known Issues](../reference/known-issues.md).

---

## Actor

An **actor** is a movable thing with a position and rotation: the player, or any
scene object you address by name. Actor handles are what `Input.BindToActor` and the camera follow functions take.

!!! warning "Actor handles are not Entity handles"
    `Entity.*` functions take an object handle from `Entity.Find`; `Actor.*`
    functions take an actor handle from `Actor.Find`. Calling `Entity.GetPosition`
    on an actor handle returns `nil` rather than raising, so the mistake shows up
    later as a nil-index error somewhere unrelated. Use `Actor.GetEntity(actor)`
    to cross over deliberately.

### Finding actors

```lua
Actor.GetPlayer()         -- the player's actor
Actor.Find(name)          -- by object name -> actor or nil
Actor.FindByIndex(index)  -- by actor id -> actor or nil
Actor.GetCount()          -- how many actors the scene has
Actor.IsPlayer(actor)     -- true if this is the player
Actor.GetName(actor)      -- object name -> string or nil
Actor.GetEntity(actor)    -- the matching Entity handle, for Entity.* calls
```

### Position and rotation

```lua
Actor.GetPosition(actor)          -- -> {x, y, z} of FixedPoint
Actor.SetPosition(actor, vec3)
Actor.GetRotation(actor)          -- -> {x, y, z}
Actor.SetRotation(actor, vec3)
```

```lua
local x, z = Actor.GetPositionXZ(actor)
```
The same position as **two plain integers**, in pixels, on the ground plane.

!!! tip "Prefer GetPositionXZ in per-frame code"
    `GetPosition` builds four Lua tables per call (the vector, plus a FixedPoint
    for each component). Called for every actor every frame that is thousands of
    short-lived tables a second for the collector to deal with on a 33MHz CPU.
    `GetPositionXZ` allocates nothing.

### Navigation

```lua
Actor.GetNavRegion(actor)         -- current nav region index, or nil
Actor.FindPath(actor, target)     -- path to a point or an actor, or nil
```

`target` is one table: a Vec3 or an actor handle. The path is a list of `{x, y, z}` points: the centre of each region the actor has to enter, then the target. It is `nil` when no way leads there, when the path crosses more than 32 regions, or when the scene has no navigation regions or more than 256.

---

## Agent

Agents are objects with an **Agent (NPC)** component (see [Agents](../editor/agents.md)): the engine walks them along the nav regions, patrols their waypoints and checks what they see and hear. Every function takes an **actor** handle: `self` in the agent's own script, or `Actor.Find(name)`. Positions are `{x, y, z}` tables in engine units (scene metres divided by the GTE scaling), Y down, like `Actor.GetPosition`. The engine runs agents only in a scene with nav regions.

### Enabling and moving

```lua
Agent.IsAgent(actor)  -- -> bool
```
True if the object has an Agent component, or was moved by `MoveTo` or `SetTarget`.

```lua
Agent.SetEnabled(actor, bool)
```
Turns the agent on or off. Off stops it where it is and drops its target.

```lua
Agent.IsEnabled(actor)  -- -> bool
```
Whether the agent is running.

```lua
Agent.MoveTo(actor, vec3)
```
Walks to a position along the nav regions; pass another actor instead of a position to follow it. Enables the agent first. In the Patrol state the next waypoint is picked again whenever a move ends.

```lua
Agent.SetTarget(actor, target)
```
Follows another actor (`Actor.GetPlayer()` for the player); it is also who the agent watches and listens for. Enables the agent first.

```lua
Agent.GetTarget(actor)  -- -> actor or nil
```
The actor it follows, or nil.

```lua
Agent.Stop(actor)
```
Stops moving and drops the target.

```lua
Agent.IsMoving(actor)  -- -> bool
```
Whether it is walking somewhere.

```lua
Agent.SetSpeed(actor, speed)
```
Walking speed per frame, in engine units (a FixedPoint).

```lua
Agent.GetSpeed(actor)  -- -> number
```
Walking speed per frame as a whole number of engine units: see the warning below.

### State machine

```lua
Agent.GetState(actor)  -- -> state
```
The state number: 0 Idle, 1 Patrol, 2 Seek, 3 Flee, 4 Attack, 5 Wander, 6 Investigate, 7 Custom. The same numbers are `Agent.IDLE`, `Agent.PATROL`, `Agent.SEEK`, `Agent.FLEE`, `Agent.ATTACK`, `Agent.WANDER`, `Agent.INVESTIGATE` and `Agent.CUSTOM`.

```lua
Agent.SetState(actor, state)
```
Changes the state: runs `onStateExit` and `onStateEnter` on the agent's script and plays the state's skin clip when one is set.

### Senses

```lua
Agent.CanSee(actor, target)  -- -> bool
```
True when `target` is inside the vision range and cone and within the region hops. Ranges are measured as the larger of the X and Z distances, so they are squares, not circles.

```lua
Agent.CanHear(actor, target)  -- -> bool
```
True when `target` is inside the hearing range (a square, like the vision range).

```lua
Agent.SetVisionRange(actor, range)
```
Vision range in engine units; 0 sees nothing.

```lua
Agent.GetVisionRange(actor)  -- -> number
```
Vision range as a whole number of engine units: see the warning below.

```lua
Agent.SetVisionAngle(actor, deg)
```
HALF the cone in degrees, 0 to 180 (the inspector's Field of view is the whole cone); 180 sees all around.

```lua
Agent.SetHearingRange(actor, range)
```
Hearing range in engine units; 0 hears nothing.

```lua
Agent.GetHearingRange(actor)  -- -> number
```
Hearing range as a whole number of engine units: see the warning below.

```lua
Agent.SetAlertTimeout(actor, frames)
```
Frames after it last sensed the target before `onTargetLost` runs. An agent made by a script starts with 90.

```lua
Agent.GetLastKnownPos(actor)  -- -> {x, y, z} or nil
```
Where it last saw or heard its target, or nil when it never did. A new target from `Agent.SetTarget` starts at nil again.

!!! warning "The getters return whole numbers"
    `GetSpeed`, `GetVisionRange` and `GetHearingRange` return a plain number, the engine value with its fraction dropped: at the default GTE scaling an 8 m vision range (0.08 engine units) reads back as 0. Keep your own copy of a value you set.

### Patrol

```lua
Agent.AddWaypoint(actor, vec3)
```
Appends a patrol waypoint and turns patrolling on; the engine holds 8 and ignores more.

```lua
Agent.ClearWaypoints(actor)
```
Removes every waypoint and turns patrolling off.

```lua
Agent.SetPatrolEnabled(actor, bool)
```
Turns patrolling on or off; on, an Idle agent with waypoints switches to Patrol.

Agent events (`onStateEnter`, `onTargetSeen`, `onPatrolPoint`, ...) are listed under [Events](events.md#agent-callbacks).

---

## Sprite

2D pictures cut from the scene's [sprite sheets](../editor/sprites.md). Sheets and animations are authored in the editor; sprites are made here, at run time. A sprite is a plain number, its slot in a pool of **128**: keep it in a variable or a table. Functions given an id that is not a live sprite do nothing (`IsVisible` returns false).

!!! warning "Pass names, not numbers"
    `Sprite.Create`, `Sprite.PlayAnim` and `Sprite.SetFacingFromYaw` take a sheet or animation name. They also mean to take an index, but the engine checks for a string first and Lua counts a number as a string, so `Sprite.Create(0)` looks for a sheet **named** "0" and returns -1. Always pass the name.

### Sheets and animations

```lua
Sprite.SheetIndex(name)  -- -> index or -1
```
The sheet's index in the scene, or -1 when no sheet has that name.

```lua
Sprite.AnimIndex(name)  -- -> index or -1
```
The animation's index, or -1 when none has that name. It searches every sheet and returns the first match, which is why the editor makes animation names unique across the scene.

### Creating and destroying

```lua
Sprite.Create(sheetName)  -- -> id or -1
```
Makes a sprite from a sheet and returns its id, 0 to 127. Returns -1 when the sheet does not exist or all 128 are in use. A new sprite is visible, on the screen plane at (0, 0), on layer 0, with a neutral tint, showing cell 0 and no animation.

```lua
Sprite.Destroy(id)
```
Frees the slot. The id may be handed out again by the next `Create`.

```lua
Sprite.Count()  -- -> number
```
How many sprites exist.

### Position

```lua
Sprite.SetPos(id, x, y)
```
Screen position of the sprite's top left corner, in whole pixels (-32768 to 32767).

```lua
Sprite.BindToActor(id, actor, plane, offsetX, offsetY)
```
Makes the sprite follow an object every frame. `actor` is an `Actor.Find` or `Entity.Find` handle; `nil` unbinds it. `plane` is 0 for the screen plane (the default) or 1 for the world plane; the offsets default to 0. On the screen plane the sprite's x is the object's X and its y the object's **Z**, in whole engine units, plus the offsets; the object's height is ignored. The bound position replaces whatever `SetPos` set.

```lua
Sprite.SetWorldPos(id, x, y, z)
```
Position on the world plane. The engine keeps it but does **not draw** world-plane sprites yet.

```lua
Sprite.SetViewOffset(x, y)
Sprite.GetViewOffset()  -- -> x, y
```
A scroll for every sprite at once, in pixels: each one is drawn at its position minus this offset. Starts at 0, 0.

```lua
Sprite.SetIgnoreViewOffset(id, bool)
```
True pins the sprite to the screen, ignoring the view offset (for a score or a cursor).

### Animation

```lua
Sprite.PlayAnim(id, animName, restart)
```
Plays an animation; the sprite switches to the animation's sheet. If the same animation is already playing it carries on, so calling this every frame is fine; pass `true` as `restart` to start it again from its first cell. An unknown name does nothing. Each cell shows for the animation's frame time in vsyncs, 60 a second of real time. A looping animation starts again after its last cell; otherwise it stops there.

```lua
Sprite.StopAnim(id)
```
Stops the animation on the cell it is showing.

```lua
Sprite.SetFrame(id, cell)
```
Shows one cell of the sprite's sheet, 0 to 255, counted row by row from the top left, and drops the animation. The cell is not checked against the sheet's size.

```lua
Sprite.SetFacingFromYaw(id, firstAnimName, directions, yaw)
```
For a character drawn from several directions: plays animation `firstAnimName` + n, where n (0 to `directions` - 1) is the direction nearest to `yaw`. The directional animations must follow one another in the sheet's list, starting with yaw 0 and going the way yaw increases. `yaw` is in pi-units like `Entity.SetRotationY` (1 = 180 degrees); yaw 0 is an object facing the same way as the camera, so pass the object's yaw minus `Camera.GetRotation().y`. The editor's **Add direction set** names them in this order, starting with `_n`. Changing direction keeps the cell and timing, so a walk cycle does not restart, and keeps whether it is playing: call `PlayAnim` first. `directions` of 0 does nothing.

### Look

```lua
Sprite.SetVisible(id, bool)
Sprite.IsVisible(id)  -- -> bool
```
Hides or shows the sprite.

```lua
Sprite.SetFlip(id, flipX, flipY)
```
Mirrors the picture left to right and/or top to bottom.

```lua
Sprite.SetColor(id, r, g, b)
```
Tints the sprite, each 0 to 255. 128, 128, 128 is the picture's own colours; higher brightens, up to double.

```lua
Sprite.SetSize(id, w, h)
```
Draws the cell stretched to `w` x `h` pixels. 0 for either keeps the cell's own width or height.

```lua
Sprite.SetLayer(id, layer)
```
Drawing order, 0 (front) to 11; a higher number is drawn as 11. All sprites are drawn in front of the 3D scene and behind UI canvases.

!!! tip "Unscaled sprites are cheapest"
    A sprite at its cell size and not flipped is drawn as a single GPU sprite. Flipping or a size other than the cell's makes it a textured quad.

---

## Path

Objects, agents and the camera on a [path](../editor/paths.md). A scene without a Path component doesn't have this table.

A path is named by its object's name, or given as the object (`self`, `Entity.Find("Mine track")`). Where it says `who`, the object of a follower also works, for that one alone, and the `Camera` table, for the camera's ride. Progress is a whole number of percent, from 0 to 100.

```lua
Path.Start(path)                    -- Starts its followers; nothing while they ride
Path.Stop(path)                     -- They stay where they are
Path.IsRunning(who)                 -- -> boolean
Path.GetProgress(who)               -- -> number, or nil for an unknown path or a camera that rides none
Path.SetProgress(who, percent)
Path.RideCamera(path, faceAlong)    -- The camera leaves the player and rides, looking along the path
Path.StopCamera()                   -- Back to the player
```

After `Stop`, `Start` sends objects back to their start offset; agents walk on from where they are. To go on from the same place, keep the progress:

```lua
local at = Path.GetProgress("Mine track")
Path.Stop("Mine track")
-- later
Path.SetProgress("Mine track", at)
Path.Start("Mine track")
```

`SetProgress` keeps the start offsets: with `50`, a follower with an offset of 0.25 goes to 75. Given a follower, it puts that one at `percent`, and the others of the same speed move with it. On a stopped path it sets where `Start` begins.

With `faceAlong` `false` the camera keeps the way it looks.

---

## Particles

Billboard particles from [particle emitters](../editor/particles.md), authored in the editor. Emitters are not made here: a script starts, stops and counts the ones the scene has. An emitter is named by its **object's name**, or by the number `Particles.Find` returned for it. Most emitters sit on objects with no mesh, which have no `Entity` handle to pass, so the name is the way in.

!!! note "Names and numbers"
    The engine reads an argument that is a real Lua string as a name, and anything else as a number. A number is truncated to a whole number and used as the emitter's index, from 0 in export order. A name or number that matches no emitter does nothing: the functions return `nil`, `false` or 0 as listed below and never raise an error. A `nil`, a table or a missing argument counts as no emitter.

```lua
Particles.Find(name)  -- -> number or nil
```
The emitter's number, or `nil` when no emitter has that name or `name` is not a string. When two objects share a name it returns the first.

```lua
Particles.Play(emitter)
```
Starts emitting from the beginning: the emitter's burst is spawned, the rate carries on (a one-shot emitter for its duration) and the random spread starts again from the emitter's seed, so every `Play` looks the same. Particles that are alive are kept.

```lua
Particles.Stop(emitter)
```
Stops spawning. The live particles finish their lives.

```lua
Particles.Clear(emitter)
```
Removes every live particle at once. A playing emitter keeps spawning.

```lua
Particles.Burst(emitter, count)
```
Spawns `count` particles at once, playing or not, as many as the pool has room for: it stops at a full pool, so a huge `count` costs nothing. A `count` that is not a number, or is 0 or negative, spawns nothing.

```lua
Particles.IsPlaying(emitter)  -- -> bool
```
True while the emitter spawns: after `Play` until `Stop`, or until a one-shot emitter's duration ends. False for an emitter that does not exist.

```lua
Particles.Count(emitter)  -- -> number
```
How many of the emitter's particles are alive. 0 for an emitter that does not exist.

In an engine built without the `particles` feature, any use of `Particles` raises an error saying the feature is not included in the build.

---

## Tile

Questions to the scene's [tilemap](../editor/tilemaps.md): what is walkable, and where its objects are. The map, its brushes and its objects are authored in the editor; Lua only reads them. Positions are whole pixels with the map's top left corner at 0, 0, x across the map and z down it: the same pixel space as the sprites, which a 2D game shares with the world X and Z of its actors. Off the map is not walkable.

Without a tilemap, `Tile.Walkable`, `Tile.RayClear` and `Tile.MoveActor` behave as if nothing were in the way, so movement written with them works in any scene.

### The map

```lua
Tile.Active()  -- -> bool
```
True when the scene has a tilemap.

```lua
Tile.MapSize()  -- -> width, height, tileW, tileH
```
The map's size in tiles and the tile size in pixels. All four are 0 without a map.

### Walls

```lua
Tile.Walkable(x, z)  -- -> bool
```
Whether the cell under pixel x, z is walkable. False off the map and on empty or hole cells; true when the scene has no tilemap.

```lua
Tile.RayClear(x0, z0, x1, z1)  -- -> bool
```
Whether the straight line between two pixels crosses only walkable cells, for line of sight. The first pixel's own cell is not tested; the last one's is, so a point inside a wall is not visible. The line is sampled every half tile (half the smaller tile side) and gives up after 128 samples: a longer line returns false. True without a tilemap.

```lua
Tile.MoveActor(actor, dx, dz, ignoreWalls)  -- -> x, z
```
Moves an actor (an `Actor.Find` or `Actor.GetPlayer` handle) by `dx`, `dz` pixels on its world X and Z, and returns where it ends up, in whole units. X is tried first, then Z, each on its own: a wall stops the move on that axis, so the actor slides along it. The actor's height is left alone. Pass `true` as `ignoreWalls` to move without looking at the map; without a tilemap the whole move is always made. Given something that is not an actor it returns `nil`.

### Objects

```lua
Tile.ObjectCount()  -- -> number
```
How many objects the map has, at most 128: one for each cell painted with a brush that has a kind, in reading order. 0 without a map.

```lua
Tile.ObjectAt(i)  -- -> kind, id, x, z
```
Object `i`, counted **from 1**: its kind, its id and the centre of its tile in pixels. Kinds and ids are the numbers set on the brush in the editor; the engine gives them no meaning.

It is `nil` for an index outside 1 to `Tile.ObjectCount()`.
