# Dungeon Duo Mobile — session roadmap and status

Each session targets about 30 minutes. The goal is to preserve the original game and add the smallest safe mobile layer possible.

| Session | Major milestone | Status |
|---|---|---|
| 1 | Inspect source, confirm input/network architecture, create separate project copy | Complete |
| 2 | Left movement joystick wired to existing movement key codes | Implemented; static checks passed |
| 3 | Right-side drag camera look and touch action buttons | Implemented; static checks passed |
| 4 | Landscape-only phone gate and native orientation-lock attempt | Implemented; static checks passed |
| 5 | Preserve multiplayer compatibility through existing key and pose relay | Source path inspected; no server changes |
| 6 | Syntax, configuration, source-preservation and packaging checks | Complete; device/browser QA remains |
| 7 | Separate Render Blueprint configuration and deployment instructions | Prepared; user must connect GitHub/Render and deploy |

## Important architecture notes

- `index.html` contains the Three.js game and the keyboard input map.
- The mobile joystick dispatches the same `KeyW`, `KeyS`, `KeyQ`, and `KeyE` inputs used by the existing game.
- Touch action buttons dispatch existing game inputs: `KeyF`, `KeyG`, `Space`, `KeyX`, `ShiftLeft`, `Mouse2`, `KeyR`, and `KeyV`. Context buttons cover chest/upgrade selection (`Digit1`–`Digit4`) and level-up navigation (`KeyA`, `KeyD`, `KeyF`).
- Camera dragging updates the same player yaw/pitch values used by mouse look. Online guest pose updates continue through the existing `pose` message.
- `server.js` and `package.json` are unchanged from the original project.
- The original desktop source remains untouched.

## QA findings and fixes

- Resting debris previously remained in the debris array indefinitely. It now has a lifetime and a hard cap, and is removed from the scene on expiry/reset.
- Short-lived effect objects and blood-pool resources now dispose their per-effect GPU resources; old crater resources are cleaned up when capped/reset.
- Simulated touch-input and debris-expiry tests pass. Syntax and HTTP-serving checks pass.
- Actual browser/device, WebSocket, multiplayer, and frame-rate benchmark tests could not run because external package/CDN DNS access was unavailable.

## Remaining release gate

Before sharing the mobile URL, test on real iOS and Android phones: rotate/portrait gate, joystick diagonals, camera drag, all action buttons, keyboard desktop behavior, host/guest multiplayer, reconnect/blur input release, and performance. Then deploy the new repository through the included `render.yaml` Blueprint.
