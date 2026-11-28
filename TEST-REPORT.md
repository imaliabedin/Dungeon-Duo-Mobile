# Dungeon Duo Mobile — QA and performance report

## Scope
Audited the mobile copy against the uploaded desktop source. The original desktop archive was not edited. `server.js` and `package.json` remain byte-for-byte identical to the original.

## Checks passed
- `node --check` passed for the mobile HTML's JavaScript module and `server.js`.
- `package.json` parsed successfully.
- Simulated pointer-input tests passed: joystick diagonal movement emits the expected movement keys; pointer release emits key-up events; action buttons press/release correctly; level-up navigation buttons emit the expected controls.
- Simulated debris cleanup passed for both resting and moving debris.
- HTTP smoke test passed: `/` returned `200` and `text/html`; `/server.js` and `/package.json` returned `404`. This test used a temporary local WebSocket module stub solely to boot the HTTP server.
- Static checks confirmed landscape gate, movement joystick, camera drag region, ADS/action buttons, contextual item buttons, level-up controls, and blur/hidden-tab input release.

## Bugs and performance risks found and fixed
1. **Unbounded resting debris:** `updateDebris` previously skipped debris marked `rest` before decrementing its timer. Those objects remained in the array and scene indefinitely. Timers now continue while resting; expired objects are removed; the debris list is capped at 180.
2. **Transient GPU resource retention:** short-lived explosion/flash effects were removed from the scene but their unique materials/geometries were not disposed. They are now disposed when expired and when a new game resets.
3. **Blood-pool resource retention:** the rolling blood-pool cap previously removed old meshes without disposing their unique geometry/material. Cleanup now disposes them, including on reset.
4. **Crater resource retention:** capped/reset crater groups now dispose unique geometry/material resources while preserving shared materials/textures.
5. **Mobile gameplay gaps:** added touch controls for ADS, chest/upgrade selection, and level-up navigation; these were not covered by the initial touch layout.

## Remaining likely performance pressure
- Medium/high quality enables a 512×512 dynamic shadow map, refreshed every other frame at medium and every frame at high. This can cause GPU frame-time spikes on weaker devices.
- Medium quality renders about 1,600 dust points; high quality renders about 2,600. The existing Low setting disables shadows and reduces particle count to about 600.
- Enemy AI and collision work vary with the number of active enemies and effects. The flow-field pathfinding grid is 90×20 cells and recalculates every 0.3 seconds; this looks less concerning than shadow rendering and accumulated debris/effects.

## Not tested / cannot claim complete
- Real iPhone or Android gameplay and touch ergonomics.
- Actual Three.js/WebGL runtime in a browser.
- Real WebSocket handshake, online host/guest session, reconnect behavior, or multiplayer latency.
- Real frame-rate/long-session memory benchmark.
- Live Render deployment.

`npm install` failed because `registry.npmjs.org` could not be resolved (`EAI_AGAIN`), and the Three.js CDN host could not be resolved either. Consequently the browser could not load the actual game engine in this environment. The report therefore distinguishes code-level/simulated tests from real runtime tests.
