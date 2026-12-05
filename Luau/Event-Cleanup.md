# Event cleanup

Keep references to connections and disconnect them when the owning feature is no longer active. This matters for respawns, temporary interface screens and repeatedly created objects.

```lua
local connections: {RBXScriptConnection} = {}

local function track(connection: RBXScriptConnection)
    table.insert(connections, connection)
end

local function cleanup()
    for _, connection in connections do
        connection:Disconnect()
    end
    table.clear(connections)
end

-- Example: track(button.Activated:Connect(onActivated))
-- Call cleanup() when the feature closes or is destroyed.
```

Also stop owned loops and delayed tasks when appropriate. Do not register a new listener every time an existing screen is opened without removing the previous listener.

Test by opening and closing a feature several times; each input should still produce exactly one response.

Reference: [Events](https://create.roblox.com/docs/scripting/events).
