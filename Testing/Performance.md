# Performance

Measure before optimizing. Reproduce a representative slow scene and record frame time, memory and loading behavior on the same device and settings.

| Symptom | First thing to inspect |
| --- | --- |
| Slow rendering | Visible geometry, lighting, transparency and effects |
| Script spikes | Repeated loops, expensive queries and event handlers |
| Memory growth | Accumulating instances, connections and retained references |
| Slow joins | Initial replicated assets and startup work |
| Network spikes | Remote frequency, payload size and replication |

Use the MicroProfiler to inspect frame work; use developer diagnostics to investigate memory and server behavior. For large worlds, evaluate instance streaming and handle objects that may not exist on a client yet. Avoid unnecessary per-frame work; disconnect unused event handlers and simplify collisions where appropriate.

After changing one variable, repeat the same measurement. A faster desktop test does not guarantee better mobile performance.

References: [Identify performance issues](https://create.roblox.com/docs/performance-optimization/identify), [Improve performance](https://create.roblox.com/docs/performance-optimization/improve), [Instance streaming](https://create.roblox.com/docs/workspace/streaming).
