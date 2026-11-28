# Dungeon Duo Mobile — landscape phone build

This is a separate mobile-focused copy of Dungeon Duo. The original desktop project is not modified. The 3D scene, models, textures, weapons, enemies, gameplay logic, and WebSocket relay are retained; mobile support is layered onto the existing input system.

## Mobile controls

- **Left virtual joystick:** forward/back (`W`/`S`) and strafe (`Q`/`E`).
- **Right-side drag area:** camera look (yaw and pitch).
- **Touch buttons:** attack/open (`F`), switch weapon (`G`), jump (`Space`), grenade (`X`), crouch (`Left Shift`), aim down sights (`Mouse2`), aim up (`R`), and aim down (`V`).
- **Context buttons:** choose chest items/upgrades (`1`–`4`) and navigate/confirm level-up choices (`A`, `D`, `F`).
- Controls are shown during gameplay on touch devices. Chest/upgrade and level-up buttons appear only when needed. Releasing a touch, losing focus, or hiding the page releases held inputs.
- Portrait mode is blocked by a rotate-your-phone overlay. The app attempts a native landscape orientation lock on the first user touch; browsers that reject orientation locking use the overlay fallback.

The mobile controls dispatch the same key codes the game already understands. The online guest's key events therefore continue through the existing WebSocket relay; the server protocol and `server.js` are unchanged.

## Run locally

Requires Node.js 18 or newer.

```bash
npm install
npm start
```

Open `http://localhost:3000` in a browser. For phone testing, the phone and computer must be on the same network and the phone must open the computer's LAN address on port 3000. For online multiplayer and public access, deploy the project to Render.

## Deploy as a separate Render website

1. Put the contents of this folder in a **new GitHub repository** named `dungeon-duo-mobile`.
2. In Render, choose **New → Blueprint** and connect that repository.
3. Render reads `render.yaml` and creates a separate web service named `dungeon-duo-mobile`.
4. Wait for the deploy to finish, then open the Render URL on a phone in landscape mode.

The Render service is configured in this repository, but it has **not** been deployed: deployment requires access to the user's GitHub and Render accounts.

## Verification status

- JavaScript module syntax: checked with `node --check` after the final mobile changes.
- Server JavaScript syntax and `package.json`: checked successfully.
- Simulated input tests: joystick diagonal movement and release, action-button press/release, and level-up navigation press/release passed.
- Simulated debris-lifetime test: both moving and resting debris were removed after their lifetime.
- HTTP smoke test: `/` returned 200 with HTML content type; `/server.js` and `/package.json` returned 404. The HTTP test used a temporary WebSocket-module stub because package installation was blocked; it did not test real WebSocket connections.
- `server.js` and `package.json` are byte-for-byte unchanged from the original ZIP. The original desktop project was not modified.
- Code-level lag fixes: debris now expires even after coming to rest and is capped; transient effect materials/geometries, blood-pool resources, and old crater resources are cleaned up; reset clears remaining debris/effects.
- Not verified: actual Three.js runtime, real WebSocket multiplayer, iPhone/Android browsers, real-device frame rates, or live Render deployment. `npm install` and the Three.js CDN check were blocked by DNS/network failure in this environment. Do not treat static and simulated tests as a substitute for device testing.
