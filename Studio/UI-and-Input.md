# UI and input

Build interfaces that remain readable with different screen sizes and input devices. Use layout objects to arrange repeated elements and constraints to prevent extreme scaling.

- Use `GuiButton.Activated` for ordinary button activation across supported input types.
- Provide visible focus and selection states for keyboard and gamepad users.
- Avoid placing important controls near screen edges without checking inset and safe-area behavior.
- Do not rely on hover to reveal a required action.
- Keep status text separate from action labels; disabled actions should explain why where practical.

Test small phone and tablet layouts, desktop window resizing, touch targets, and controller navigation. Check what happens when the UI is opened during respawn or when the backing state changes.

Reference: [Roblox Creator Hub](https://create.roblox.com/docs).
