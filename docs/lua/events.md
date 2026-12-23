---
description: "Which Lua event callbacks psxsplash calls in a PS1 game, for objects, scenes, triggers, agents and multiplayer, and in what order."
---

# Event Callbacks

All game logic is **event-driven**. You define callback functions in your Lua scripts, and the engine calls them when events happen.

The same events drive both kinds of script. In the [block editor](../editor/block-editor.md) each event is a hat block; in Lua it is a function with the name below.

!!! tip "No game loop needed"
    You can build complex gameplay (dialogue, combat, puzzles, scene transitions) without ever using `onUpdate`. See [Patterns](patterns.md) for examples.

## Object Callbacks

Defined in the script of an object's **Script** component. All receive `self` (the object) as the first argument.

### Lifecycle

```lua
function onCreate(self)
    -- Called once after the scene finishes loading and all objects are registered.
    -- Use for initialization. Entity.Find() works here for any object.
end

function onEnable(self)
    -- Called when Entity.SetActive(self, true) activates the object.
end

function onDisable(self)
    -- Called when Entity.SetActive(self, false) deactivates the object.
end

function onDestroy(self)
    -- Registered, but the engine never calls it.
end
```

!!! warning "onDestroy never runs"
    No Lua function destroys an object, and clearing a scene calls no callback. Use `onDisable` instead. See [Known Issues](../reference/known-issues.md#the-engine-never-calls-ondestroy).

### Per-Frame

```lua
function onUpdate(self, dt)
    -- Called every frame. dt is a 4.12 fixed-point delta time value.
    -- 4096 = one 30fps frame (normal speed). Higher values mean the
    -- previous frame took longer (lag compensation). Capped at 4096*4.
    --
    -- Use sparingly. Every object with onUpdate runs this every frame.
    -- Prefer event-driven patterns instead.
end
```

### Player Interaction

```lua
function onCollideWithPlayer(self)
    -- Called when the player's collision capsule overlaps this object.
    -- Fires every frame while overlapping. Use a flag for one-time actions.
end

function onInteract(self)
    -- Called when the player presses the interact button while near this object.
    -- Needs an Interactable component on the same object.
end

function onInteractEnter(self)
    -- Called when the player comes within the Interactable's radius, whichever way they face.
end

function onInteractExit(self)
    -- Called when the player leaves the radius, or the object is switched off with them in it.
end
```

### Touching other objects

Both objects need a [Hit box](../editor/objects.md#hit-box). `self` is the one that **hits** a group the `other` one is in.

```lua
function onCollision(self, other)
    -- Called once when the two start to touch.
end

function onCollisionEnd(self, other)
    -- Called once when they no longer touch, or other was switched off.
end

function onLeaveWalkable(self)
    -- Called once when the object moves to where no walkable floor is under it:
    -- into a wall, or past a ledge. Works without a Hit box.
end
```

With **Player** among the groups it hits, a Hit box calls `onCollideWithPlayer(self)` too, once when it starts to touch the player.

When two objects hit each other, both are called before any other pair, so a shot that switches itself off in its own `onCollision` still reaches the enemy's. After that it touches nothing else.

`onLeaveWalkable` uses the baked [navigation](../editor/navigation-rooms.md), whose floors end a player's radius before each wall. Any walkable floor below the object counts, however far down.

### Input

```lua
function onButtonPress(self, button, player)
    -- Called on the frame a controller button is pressed (edge trigger).
    -- button is a number matching Input constants, player is 1-8.
    -- Example: if button == Input.CROSS and player == 1 then ...
end

function onButtonRelease(self, button, player)
    -- Called on the frame a button is released.
end
```

!!! note "Several players"
    These callbacks fire for presses on **any** controller. `player` says which one, so check it to handle players separately.

## Scene Callbacks

Defined in the scene's own script (**Script > File** in the [scene settings](../editor/scene-settings.md#scene-script)). No `self` argument.

```lua
function onSceneCreationStart()
    -- Called early in scene initialization, BEFORE objects are created.
    -- Good for: loading persistent data, initializing variables.
end

function onSceneCreationEnd()
    -- Called AFTER all objects are created and their onCreate() has fired.
    -- Good for: UI setup, starting ambient effects, initial game state.
end

function onRoomChange(oldRoom, newRoom)
    -- Called when the camera moves from one room to another.
    -- Either argument is nil for no room (outside every Room box).
end
```

`onRoomChange` only runs in a scene with [rooms](../editor/navigation-rooms.md#rooms-and-portals). It is called as the frame is drawn, once per change, with the room numbers [`Room`](api-reference.md#room) uses. On the first frame it runs if the camera is not in the room the player started in.

### Timeline events

A [Lua Event track](../editor/timeline.md#room-and-lua-event-tracks) in a cutscene or animation calls the scene script when playback reaches each of its keys:

```lua
function onTimelineEvent(id, arg)
    -- id: the key's event; compare it with TimelineEvents.<name>.
    -- arg: the key's number, -32768 to 32767.
    if id == TimelineEvents.Door then
        Debug.Log("door " .. arg)
    end
end
```

`TimelineEvents` is a table of the scene's event names and their ids, made by the export and set before any script runs. It runs after the sequence has moved on for the frame and before its `onComplete`; see [Timeline events in scripts](../editor/timeline.md#timeline-events-in-scripts).

### Multiplayer

In a [multiplayer](../editor/multiplayer.md) session the scene script also receives the reliable messages the other consoles send with [`Net`](api-reference.md#messages):

```lua
function onNetEvent(id, arg)
    -- Another console called Net.Send(id, arg): two integers.
end

function onNetData(str)
    -- Another console called Net.SendData(str): the string as sent.
end
```

Messages that arrived since the last frame are delivered at the start of the frame, before any game logic.

## Agent Callbacks

Defined in the script of an object with an **Agent (NPC)** component (see [Agents](../editor/agents.md)). States are the numbers `Agent.GetState` returns, named `Agent.IDLE` to `Agent.CUSTOM`.

```lua
function onStateEnter(self, newState, oldState)
    -- Called after the agent's state changes (Agent.SetState, or Idle -> Patrol on its own).
end

function onStateExit(self, state)
    -- Called just before it leaves `state`.
end

function onTargetSeen(self, target)
    -- Called when it starts seeing its target (the player unless Agent.SetTarget set another).
    -- target is nil for the player. When it heard the target first, this runs once it sees it.
end

function onTargetLost(self, target)
    -- Called once the alert timeout runs out after it last saw or heard the target.
end

function onTargetReached(self)
    -- Called when it arrives at a position (Agent.MoveTo, Seek, Wander, Investigate),
    -- or comes within its stop distance of the actor it follows (Agent.SetTarget):
    -- once per catch, and again only after that actor got more than twice the stop
    -- distance away. Never in Patrol (onPatrolPoint) or Flee.
end

function onPatrolPoint(self, index)
    -- Called at each patrol waypoint, index counting from 0.
end

function onPathBlocked(self)
    -- Registered, but the engine never calls it yet.
end
```

## Trigger Callbacks

Defined in the script of a **Trigger box** component. **No `self` argument**: the one argument is `index`, the trigger's index in the scene. Compare it with [`TriggerBoxes.<object name>`](api-reference.md#trigger) when several boxes share a script.

```lua
function onTriggerEnter(index)
    -- Called when the player enters the trigger volume.
end

function onTriggerExit(index)
    -- Called when the player leaves the trigger volume.
end
```

[`Trigger.SetEnabled`](api-reference.md#trigger) turns a box off and on, and can call these as it does.

## Callback Execution Order

On scene load, callbacks fire in this order:

1. Scene Lua file executes (top-level code runs)
2. `onSceneCreationStart()` (scene script)
3. `onCreate(self)` for all objects (after ALL objects are registered, so `Entity.Find` works)
4. `onSceneCreationEnd()` (scene script)

During gameplay, per frame:

1. Network messages received -> `onNetEvent`, `onNetData` (scene script, multiplayer only)
2. Cutscenes, animations and skinned meshes tick -> `onTimelineEvent` (scene script), then `onComplete` callbacks
3. The scene is drawn -> `onRoomChange` (scene script, scenes with rooms only)
4. Player movement and collision -> `onCollideWithPlayer`, `onTriggerEnter` / `onTriggerExit`, then `onCollision` / `onCollisionEnd` and the `onCollideWithPlayer` of Hit boxes, then `onLeaveWalkable`
5. `onUpdate(self, dt)` for each active object with the callback
6. Enable/disable events batched and fired -> `onEnable`, `onDisable`
7. Controller state updated -> `onInteract`, then `onButtonPress` / `onButtonRelease`
8. Navigation mesh update

!!! note "Collision runs before onUpdate, not after"
    A position you write in `onUpdate` is not collision-checked until the *next*
    frame.

## Event Optimization

The engine scans each script for which callbacks are defined and sets a **bitmask**. Scripts that don't define a callback never get checked for that event. This means:

- An object without `onUpdate` has **zero per-frame cost**
- An object without `onCollideWithPlayer` is never collision-checked
- Only define the callbacks you actually need
