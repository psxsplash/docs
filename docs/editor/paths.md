---
description: "Paths in psxsplash: draw a curve in the Scene view and let platforms, characters, the camera or a cutscene track move along it."
---

# Paths

A **Path** is a curve you draw in the Scene view. Objects, [agents](agents.md) and the camera can ride it: a minecart, a guard on patrol, a camera on rails.

![A closed path with six numbered points in the Scene view, and its points in the inspector](../assets/images/paths.png)

## Draw the curve

Add one with **Add object > Path**, or put a **Path** component on an object you have. It starts as a line of 4 metres with two points. The curve runs through every point in order. Drag the numbered dots in the Scene view, or type the positions in the inspector; the **+** beside a point inserts one after it. The points belong to the object, so moving or turning it takes the whole curve along.

| Field | Meaning |
|-------|---------|
| **Closed** | Joins the last point back to the first. |
| **Speed** | Metres per second for everything that rides it, unless the follower has its own. |
| **Mode** | **Once** stops at the end. **Loop** starts over; on a path that isn't closed it jumps back to the first point. **Ping-pong** turns round at each end. |
| **Autostart** | The followers ride from the start of the scene. Off, they wait for [`Path.Start`](../lua/api-reference.md#path). |
| **Points** | At least 2. |

Give each path object a name of its own: followers and scripts find a path by its name.

## Put an object on it

Add a **Follow path** component to the object and pick the **Path**.

| Field | Meaning |
|-------|---------|
| **Speed** | Metres per second. 0 takes the path's speed. |
| **Start offset** | Where it starts, from 0 (the first point) to 1 (the end). Use it to spread several objects over one path. |
| **Face along** | Turns the object the way it rides, left and right only. |

- The object needs a mesh, and its children stay where they are on the console.
- Don't move the same object with an animation or a cutscene as well.
- To let the player ride on it, give it a **Static** collider with the [**Platform** switch](navigation-rooms.md#platforms-that-move) on.

On the console the object is moved by an [animation](timeline.md) that the export makes, with up to 64 keys for one lap. Four objects can share one. A scene holds 16 animations and plays 8 at once, yours included, and the export warns when the paths need more.

### Agents

An object with an **Agent** component walks: it goes from point to point along the curve on the [navigation regions](navigation-rooms.md), so keep the path on walkable ground. It uses the agent's own speed unless **Follow path** has one. Leave its **Waypoints** empty, or the two fight over where it goes.

## Camera and cutscenes

`Path.RideCamera("Rail")` takes the camera off the player and moves it along the path, and `Path.StopCamera()` gives it back.

In a [cutscene](timeline.md), add a **Follow Path** track for the camera or an object and pick the path. Its keys say how far along it is at each frame.

## From scripts

```lua
function onInteract(self)
    if Path.IsRunning("Mine track") then
        Path.Stop("Mine track")
    else
        Path.Start("Mine track")
    end
end
```

All the functions are in the [`Path` API](../lua/api-reference.md#path).
