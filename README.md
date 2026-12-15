# Vardx 0.1.0 (Forge 1.20.1 / 47.3.0)

Realistic flight, superhero flight pose (Mixin), dynamic camera and a sonic boom.

## Controls
| Key | Action |
|---|---|
| R | Toggle flight |
| W / S | Accelerate / brake |
| A / D | Strafe |
| Space / Shift | Up / down |
| Left Alt or double-tap W | Dash |

Supersonic threshold: 2.5 blocks/tick (50 b/s). Tune everything in `flight/VardxConstants.java`.

## Build
Push to GitHub: Actions builds and uploads `vardx-0.1.0.jar` (Actions tab -> run -> Artifacts).
Locally (Java 17 + Gradle 8.1.1): `gradle build` -> `build/libs/vardx-0.1.0.jar`
