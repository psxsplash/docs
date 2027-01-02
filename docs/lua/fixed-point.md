---
description: "Fixed-point math in psxsplash Lua: the PS1 has no floating point, so here is how to write fractions, rotations and vector math."
---

# Fixed-Point Math

The PS1 has no floating-point unit. psxsplash's Lua has two kinds of numbers instead:

| You write | You get |
|-----------|---------|
| `1`, `42`, `-7` | A **whole number**, from -2147483648 to 2147483647 |
| `0.5`, `1.25`, `1.0`, `-.75` | A **FixedPoint**: a number with a fraction, in steps of 1/4096, from -524288 to just under 524288 |

## The Rules

1. **Write the point when you want a fraction.** `0.5` is a half.
2. **Two whole numbers divide to a whole number.** `1/2` equals `0`. Write `1.0 / 2` or `0.5`.
3. **All API functions take both**, unless their description says otherwise. Positions, rotations and distances come back as FixedPoints.

!!! danger "Common Mistake"
    ```lua
    -- WRONG: two whole numbers
    local half = 1/2          -- 0
    local frac = 5/4          -- 1
    local tiny = 1/64         -- 0

    -- CORRECT
    local half = 0.5
    local frac = 1.25
    local tiny = 1.0/64       -- 0.015625
    ```
    There is no error and no warning for `1/2`: the script runs with a 0 in it.

## How It Works

A FixedPoint is a 32-bit integer that counts 1/4096ths: 20 bits for the whole part and 12 for the fraction. `1.0` is 4096 of them. What you write is rounded to the nearest one, so `0.1` is 410/4096, about 0.1001.

Printing one shows three decimals, or none when it has no fraction: `print(1.0)` shows `1`.

A point is all there is: `1.5e3` and `0x1.8` are errors ("malformed number"), and so is `600000.5`, which is too large.

## Mixing the Two

A whole number can stand on either side of a FixedPoint, in arithmetic and in comparisons:

```lua
local half = 0.5

local a = 1 - half        -- 0.5
local b = 3 * half        -- 1.5
if 0 < half then end      -- true
```

!!! warning "`==` never matches a whole number"
    `half == 0` is false for every FixedPoint, also for one that is zero. Write `half == 0.0`.

Two functions turn a FixedPoint back into a whole number:

| Call | Result | For 1.75 |
|------|--------|----------|
| `x:toNumber()` | The nearest whole number | `2` |
| `x:raw()` | The value in 1/4096ths | `7168` |

The other way, `n + 0.0` makes a FixedPoint of a whole number, and `FixedPoint.newFromRaw(n)` one of 1/4096ths.

A `for i = first, last, step` loop counts in whole numbers only.

A FixedPoint is a value, like a whole number: `y = x` copies it. Scripts for an older psxsplash could write to its `_raw` field. That is an error now, so write `x = FixedPoint.newFromRaw(n)` where it says `x._raw = n`. Reading `x._raw` still works, and is the same as `x:raw()`.

## Rotation Values

Rotations use **pi-units**: 1024 internal units = pi radians = 180 degrees.

| Angle | How to Write |
|-------|-------------|
| 0 | `0` |
| 45 degrees | `0.25` |
| 90 degrees | `0.5` |
| 180 degrees | `1` |
| 270 degrees | `1.5` |
| 360 degrees | `2` |

```lua
-- Rotate 90 degrees
Entity.SetRotationY(self, 0.5)

-- Add 180 degrees to the current rotation
local rot = Entity.GetRotationY(self)
Entity.SetRotationY(self, rot + 1)

-- Small rotation
Entity.SetRotationY(self, rot + 0.015)
```

## Math Functions

Math functions work with whole numbers and with FixedPoints:

```lua
-- PSXMath utilities
local clamped = PSXMath.Clamp(value, 0, 100)
local lerped = PSXMath.Lerp(0, 10, 0.5)       -- Interpolate halfway: a FixedPoint of 5
local sign = PSXMath.Sign(-42)                  -- Result: -1
local abs = PSXMath.Abs(-7)                     -- Result: 7
```

## Vec3 Operations

Vectors are tables with `x`, `y`, `z` fields. Each can be a whole number or a FixedPoint:

```lua
local pos = Vec3.new(10, 0, 5)
local dir = Vec3.new(0.5, 0, 0.5)

local sum = Vec3.add(pos, dir)
local dist = Vec3.distance(pos, Vec3.new(0, 0, 0))
```

## String Concatenation

FixedPoint values work with the `..` string operator:

```lua
local pos = self.position
Debug.Log("Position: " .. pos.x .. ", " .. pos.y .. ", " .. pos.z)
```

## Common Gotchas

!!! tip "onUpdate dt is fixed-point"
    The `dt` parameter passed to `onUpdate(self, dt)` is a 4.12 fixed-point value where 4096 = one 30fps frame. To scale a movement by dt: `local scaled = step * dt / 4096`.

!!! warning "Integer overflow"
    Very large multiplications can overflow the 32-bit fixed-point range. Keep intermediate values reasonable.
