# Client and server

The client owns presentation and local input. The server owns the authoritative shared game state, including rewards, inventories and permission checks.

For a generic interaction, the client requests an action, the server checks whether the action is permitted, and the server changes the state. The client then displays the result. The client should not tell the server how large a reward is or whether a purchase succeeded.

- Use RemoteEvents for messages that do not require an immediate return value.
- Use RemoteFunctions when a response is necessary, remembering that invocation yields.
- Keep local effects local where other players do not need to see them.
- Validate permissions, object identity and plausible state before mutating server state.

Test with separate clients: a local play session alone may conceal replication mistakes.

Next: [Remote security](../Systems/Remote-Security.md).

Reference: [Remote events and callbacks](https://create.roblox.com/docs/scripting/events/remote).
