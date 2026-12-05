# Debugging

1. Reproduce the problem with the fewest possible steps.
2. Determine whether it occurs on the client, server or both.
3. Read the first relevant error and inspect its call stack.
4. Check assumptions about object lifetime, types and timing.
5. Change one suspected cause and rerun the reproduction.
6. Add a regression test or a documented manual test case.

Use `FindFirstChild` when absence is expected and handle a nil result. Use `WaitForChild` when an object is expected to arrive asynchronously, with a suitable timeout and failure handling if it may never appear. Do not hide errors by surrounding an entire feature in `pcall` without reporting failures.

When debugging repeated events, log a short action identifier and the state transition, not private player data or secrets. Remove noisy diagnostics before release.
