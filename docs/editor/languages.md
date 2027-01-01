---
description: "How to translate a psxsplash PS1 game: the string table, keyed UI texts, the Strings library in Lua, and remembering the language on the memory card."
---

# Languages

A game can show its texts in several languages. They are in one table for the whole project, and each text has a **key**. UI texts and scripts name the key, and the console shows the text of the language the player chose.

## The string table

Open **View > Strings**. **Add language** makes a column and **Add key** a row. The first language is the default: a key with an empty text in another language shows the default's.

Each edit is saved to `strings.json` in the project at once. **Export CSV** writes the table for a translator or a spreadsheet, and **Import CSV** replaces the table with such a file.

## UI texts

Pick a **Text key** on a Text element of a [UI canvas](ui-canvas.md). The element then shows that key's text, and changes with the language.

- A UI text shows 63 characters at most. The Strings window and the export warn about longer ones.
- The fonts have the characters from space to `~`. Anything else, such as an accented letter, shows as `?`, and the export warns about it.
- Give the element room for its longest translation.

## In Lua

```lua
Strings.Get(key)            -- the text in the current language; an unknown key comes back as it is
Strings.SetLanguage("it")   -- by id, or by its place in the table from 1; false when there is no such language
Strings.Language()          -- the id of the current language
Strings.Languages()         -- all ids, the default first
Strings.Save()              -- writes the language to the memory card; takes 2 to 3 seconds
```

`Strings.SetLanguage` changes the UI texts of the scene right away, and the language stays through `Scene.Load`. It uses one of the 16 [`Persist`](../lua/api-reference.md#persist) keys.

A scene carries only the keys it names: those of its UI texts, and the ones written out in `Strings.Get("...")`. When a script puts a key together, as in `Strings.Get("line." .. n)`, add `line.` to the scene's **Prefixes** in the Strings window. Every text a scene carries takes RAM, about 70 bytes more than its length.

## Remembering the language

**Remember language on memory card** in the Strings window makes the game read at boot what `Strings.Save()` wrote. That takes about half a second on a card without the save.

## Loading screens

A [loading screen](scene-settings.md#loading-screen) shows its keyed texts in the current language too. The first one after power-on is always in the default language, because it is on screen before the game has read the memory card.
