# Project structure

A useful starting point is to organize scripts by who needs to run or read them.

| Service | Typical contents |
| --- | --- |
| Workspace | World geometry, characters and physical objects |
| ReplicatedStorage | Shared modules, public configuration and remotes |
| ServerScriptService | Authoritative game logic and server-only modules |
| ServerStorage | Server-only templates and assets |
| StarterPlayerScripts | Client controllers and input handling |
| StarterGui | Interface templates |

Keep server-only logic out of replicated containers. Never store API credentials inside a replicated script or object. Avoid treating folder names as a security boundary; the location of an object determines replication.

## Example layout

```text
ReplicatedStorage/
  Shared/
  Remotes/
ServerScriptService/
  Services/
StarterPlayer/
  StarterPlayerScripts/
    Controllers/
StarterGui/
  MainGui/
```

Use a consistent naming convention. Prefer a few clear modules over many tiny modules that exist only to wrap one call. Keep the startup sequence explicit so dependencies are initialized before events are connected.

Next: [Client and server](Client-and-Server.md).

Reference: [Roblox developer onboarding](https://create.roblox.com/docs/onboarding/developers).
