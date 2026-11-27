# Environment & Configuration (`A33`)

`xenophora` requires **zero environment variables, secrets, build steps, or third-party dependencies**.

## Optional Local Server Configuration
- `PORT`: Listening port for `node server.mjs` (default: `4173`, bound to `127.0.0.1`).
- WebGL2 hardware acceleration is recommended in browser; software renderers are detected automatically at runtime (`src/engine/renderer.js`).
