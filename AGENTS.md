# AGENTS.md — XENOPHORA

Single source of truth for AI agents and human contributors working on `0thernes/xenophora`.

## Purpose
Zero-dependency bare-metal WebGL2 / GLSL ES 3.00 interactive 4D non-Euclidean piezo-optical manifold & operator-split Complex Ginzburg–Landau (CGLE) PDE engine, deployed live on GitHub Pages (`https://0thernes.github.io/xenophora/`).

## Hard Rules (Build Standard v1.2.0, R1–R8)
- **R1–R2:** Commit and push directly to `main`. No PRs, no feature branches, no GPG signing, no git hooks.
- **R3:** CI is informational only, never a merge gate.
- **R4:** Never add Dependabot, Renovate, CodeRabbit, PR templates, `.github/copilot-instructions.md`, or `FUNDING.yml`.
- **R6:** Never fabricate FPS numbers, shader checks, or test counts. Run `npm test` and report actual output.
- **Author / Legal Hygiene:** Alexander Stephen Donahue (`0_0@0thernes.art`, ORCID `0009-0006-8168-9648`, Independent Researcher, Spokane, WA, USA). Never assert `"0thernes LLC"`.

## Canonical Commands
```bash
npm test      # Zero-dependency Node.js shader, preset/math, and static server test suite
npm start     # Start zero-dependency local dev server on http://127.0.0.1:4173
```

## Key Invariants
1. Zero runtime dependencies (`0` npm packages, no bundler, no CDN scripts, no telemetry).
2. All shaders must preserve `#version 300 es`, ANGLE/D3D11 `ZERO` loop anti-unroll barriers, and ESSL struct-ternary safety (`tests/shaders.test.mjs`).
3. `server.mjs` must strictly reject path traversal (`tests/server.test.mjs`).
4. `VERSION`, `package.json`, `CITATION.cff`, and `CHANGELOG.md` must stay synchronized.
