### BP_Enemy_Base (Blueprint Class)

Open `BP_Enemy_Base` and change its functions, class defaults and components:

| Setting | Before | After |
|---|---|---|
| Add Function | — | `Sense Triggered` |
| Sense Triggered › Add Input | — | Actor (Actor Object Reference) |
| Sense Triggered › Add Input | — | Stimulus (AIStimulus Structure) |
| Sense Triggered › Add Local Variable | — | Sense (AISense Class Reference) |
| Add Function | — | `Set Hero Heard` |
| Set Hero Heard › Add Input | — | Hero (BP Hero Object Reference) |
| Set Hero Heard › Add Input | — | Heard (Boolean) |
| Add Function | — | `Get Or Create Ghost` |
| Get Or Create Ghost › Add Input | — | NewTransform (Transform (by ref)) |
| Get Or Create Ghost › Add Input | — | Move Forward (Boolean) |
| Get Or Create Ghost › Add Output | — | Ghost (BP Ghost Object Reference) |
