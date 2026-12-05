# Data persistence

DataStoreService is for durable data and must be accessed on the server. Store a versioned schema and keep separate development and live data. Do not save on every UI update or input.

## Example: record a best score

This is a narrow, monotonic update example, not a general player profile system.

```lua
local DSS = game:GetService("DataStoreService")
local store = DSS:GetDataStore("TutorialBestScore_v1")

local function recordBest(userId: number, score: number): (boolean, any)
    assert(score >= 0 and score < math.huge and score % 1 == 0)
    return pcall(function()
        return store:UpdateAsync("player_" .. userId, function(old)
            local previous = if type(old) == "number" then old else 0
            return math.max(previous, score)
        end)
    end)
end
```

Call this from trusted server logic only. Check both return values and handle failures. The transform must not yield or perform irreversible side effects, because it may run more than once. In real systems, do not overwrite an unexpected schema without a deliberate migration strategy.

## Production concerns

Handle transient errors with bounded retry and backoff; monitor request budgets; save at controlled intervals and during shutdown when possible. Do not replace existing profiles with default data after failed reads. For mutable profiles, consider session ownership and concurrent servers; purchases require durable idempotency.

References: [Data stores](https://create.roblox.com/docs/cloud-services/data-stores), [best practices](https://create.roblox.com/docs/cloud-services/data-stores/best-practices).
