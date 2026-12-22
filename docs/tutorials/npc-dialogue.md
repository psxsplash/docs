---
description: "A psxsplash tutorial on NPC dialogue for PS1 games: talk to a character with a button, page through its lines, and hold the player still."
---

# Tutorial: NPC Dialogue

A character the player talks to with a button, with a box of text to page through.

You will use an **Interactable**, `onInteract`, `onButtonPress`, `UI.SetText`, `UI.SetCanvasVisible` and `Controls.SetEnabledPlayer1`.

![The villager's second line in the dialogue box](../assets/images/dialogue.png)

## 1. The dialogue box

1. Open the **UI** tab. In the canvas picker choose **New canvas** and name it `dialogue`. Turn its **Visible** off.
2. **+** a **Box** and place it along the bottom of the screen, in a dark colour.
3. **+** a **Text**, name it `line` and place it on the box. With a font of your own, keep it below the box in the element list: lower rows draw in front.

## 2. The prompt

Make a second canvas named `talk`, also not visible, with a Text such as `X  Talk`. The engine shows it when the player is close enough.

## 3. The scene script

Select nothing and **New Lua** under **Script**. Paste:

```lua
local dialogue = -1
local line = -1

function onSceneCreationEnd()
    dialogue = UI.FindCanvas("dialogue")
    line = UI.FindElement(dialogue, "line")
end

function showDialogue(text)
    UI.SetText(line, text)
    UI.SetCanvasVisible(dialogue, true)
end

function hideDialogue()
    UI.SetCanvasVisible(dialogue, false)
end

_G.showDialogue = showDialogue
_G.hideDialogue = hideDialogue
```

## 4. The character

1. Add a **Mesh** object, or a [skinned character](../editor/skinned-animation.md), and give it a **Collider** with shape **Static** so the player cannot walk through it.
2. **Add component > Interactable**. Set **Radius** to about 2, leave **Button** on Cross, turn **Repeatable** and **Show prompt** on, and pick `talk` as the **Prompt**.
3. **New Lua** on its Script component, and paste:

```lua
local lines = {
    "Hello, traveler!",
    "The gate is locked.",
    "Look behind the crates."
}
local current = 0       -- the line on screen, 0 when not talking
local pressed = false   -- a press waiting for onUpdate

function onInteract(self)
    Interact.SetEnabled(self, false)       -- hides the prompt too
    Controls.SetEnabledPlayer1(false)
    pressed = true
end

function onButtonPress(self, button)
    if current > 0 and button == Input.CROSS then pressed = true end
end

function onUpdate(self, dt)
    if not pressed then return end
    pressed = false
    current = current + 1
    if current <= #lines then
        showDialogue(lines[current])
        return
    end
    current = 0
    lines = {"Still here? Behind the crates."}
    hideDialogue()
    Controls.SetEnabledPlayer1(true)
    Interact.SetEnabled(self, true)
end
```

## 5. Play

Walk up to the character: the prompt shows. Press Cross to talk, and again for each line. After the last one the box closes and you can walk. Talk again and it says something else.

## How it works

1. Pressing the button near the character runs `onInteract`. It hides the prompt and holds the player still.
2. `onInteract` and `onButtonPress` only note that there was a press. `onUpdate` takes the step on the next frame.
3. That matters because both run on the **same** press: Cross starts the talk and is also a button press. If each of them moved to the next line, the first line would never be seen. In the same way, giving the controls back inside `onButtonPress` makes the player jump when Cross is also the jump button.
4. `lines` is local to the script, and each character has its own copy. Give every character its own script, or copies of this one with other lines.

## Ideas

- Remember that you have met in [`Persist`](../lua/api-reference.md#persist), so it still counts after a scene change.
- Play a sound with `Audio.Play` for each line.
- Make the character an [Agent](../editor/agents.md) that patrols, and stop it with `Agent.SetEnabled(self, false)` while it talks.
