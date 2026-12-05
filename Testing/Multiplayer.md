# Multiplayer testing

Run a local server with at least two clients using Studio's multiplayer testing tools. Keep the server and client outputs separate when diagnosing failures.

| Case | Expected result |
| --- | --- |
| Two users interact at once | Shared state remains consistent |
| One user leaves mid-action | Temporary state is cleaned up |
| Character respawns | Controls and UI recover without duplicate listeners |
| Late join | Client receives the current state |
| Invalid request | Server rejects it without changing protected state |
| Network delay | UI recovers without granting duplicate rewards |

Test in an isolated place when exercising destructive actions or persistence. Record the exact steps, expected behavior and actual behavior. See [Bug report](../Templates/Bug-Report.md).

Reference: [Roblox Creator Hub](https://create.roblox.com/docs).
