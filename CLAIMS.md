# Claims Ledger (`CLAIMS.md`)

Every technical claim made by `0thernes/xenophora` (`v1.0.0`), mapped strictly to its automated test verification and explicit refutation criterion (Build Standard `B04`, `B05`, `B42`).

| ID | Claim | Verification Command | What Would Prove Us Wrong (Falsification) |
|---|---|---|---|
| C1 | All 6 specimen regimes (`src/shaders/regimes.glsl.js`) and PDE/optics/post-processing shaders conform to `#version 300 es`, maintain balanced delimiters, preserve ANGLE `ZERO` loop anti-unroll guards, and avoid ESSL struct-ternary bugs. | `npm test` (`tests/shaders.test.mjs`) | Any shader failing syntax/guard assertions or missing required GLSL ES 3.00 invariants. |
| C2 | All 6 specimen presets, `OrbitalCamera` basis orthonormality/bounds, and 50-iteration `mutateState()` remain finite and bounded without `NaN`/`Infinity`. | `npm test` (`tests/presets-and-math.test.mjs`) | Any non-orthonormal camera frame, out-of-range preset parameter, or divergent mutation state. |
| C3 | The zero-dependency static server (`server.mjs`) serves assets with correct MIME types, returns `404` for missing files, and rejects directory traversal attempts. | `npm test` (`tests/server.test.mjs`) | Any traversal request returning `200` or leaking files outside repository root. |
| C4 | Runtime executes with zero npm runtime dependencies, zero bundler, and zero external CDN fetches. | `package.json` inspection + `npm test` | Presence of external runtime `dependencies` or remote script URLs in `index.html`. |

## Explicit Non-Claims
- XENOPHORA is an interactive generative WebGL2 mathematical-physics artwork and PDE visualizer; it is **not** a formal theorem prover, physical quantum hardware simulator, or peer-reviewed paper (`0/2,000` open problems in `unsolved-problems-mega-atlas`).
