### BP_Enemy_AIController (Blueprint Class)

Open `BP_Enemy_AIController` and change its class defaults and components:

| Setting | Before | After |
|---|---|---|
| AI Perception › Senses Config | (AISenseConfig_Sight) | (AISenseConfig_Sight,AISenseConfig_Hearing) |
| AI Perception › Senses Config › AI Hearing config › Detect Neutrals | False | True |
| AI Perception › Senses Config › AI Hearing config › Detect Friendlies | False | True |
