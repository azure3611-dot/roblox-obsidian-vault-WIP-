# Remote security

Treat each client request as untrusted. Validate the shape of arguments, check permission and relevant server state, and enforce server-side rate limits. A local cooldown only improves presentation.

## Example: request a console interaction

Create a BasePart named `DemoConsole` in Workspace and a RemoteEvent named `UseConsole` in ReplicatedStorage. Put the following Script in ServerScriptService. It only logs an accepted request; it does not award items or currency.

```lua
local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local remote = RS:WaitForChild("UseConsole") :: RemoteEvent
local console = workspace:WaitForChild("DemoConsole") :: BasePart
local nextAllowed: {[Player]: number} = {}

remote.OnServerEvent:Connect(function(player)
    local now = os.clock()
    if now < (nextAllowed[player] or 0) then return end
    nextAllowed[player] = now + 0.5

    local character = player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not root or not root:IsA("BasePart") then return end
    if not humanoid or humanoid.Health <= 0 then return end
    if (root.Position - console.Position).Magnitude > 12 then return end

    print("Accepted console request", player.UserId)
end)

Players.PlayerRemoving:Connect(function(player)
    nextAllowed[player] = nil
end)
```

A LocalScript can send `remote:FireServer()` after the user interacts. The server calculates distance itself. Distance is only one check: network ownership, teleport exploits and feature-specific permissions may require additional validation. Production interactions should also consider whether the console is enabled and whether the action may be repeated.

Test with repeated requests, distant characters, missing characters and two simultaneous clients.

Reference: [Client-server boundary security](https://create.roblox.com/docs/scripting/security/client-server-boundary).
