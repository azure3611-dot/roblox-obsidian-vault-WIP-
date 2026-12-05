# Types and modules

Use Luau type annotations to make function boundaries clear and catch mistakes early. Put `--!strict` at the top of modules where practical.

```lua
--!strict
local Score = {}

export type State = { points: number }

function Score.new(): State
    return { points = 0 }
end

function Score.add(state: State, amount: number): ()
    assert(amount >= 0 and amount < math.huge and amount % 1 == 0)
    state.points += amount
end

return Score
```

Store this example in a ModuleScript. Require the module from a script and call `new()` to create an independent state. Types help during development but do not validate network input at runtime; use explicit checks for untrusted data.

Avoid accidental globals, circular module dependencies, and mutable module-level state that should be scoped to a player or object.

Reference: [Luau type checking](https://luau.org/typecheck).
