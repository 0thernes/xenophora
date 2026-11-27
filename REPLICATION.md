# Replication Protocol (`REPLICATION.md`)

## Clean-Clone Verification (Zero Dependencies)

Requires **Node.js 18+** (tested on Node.js 22 in CI). Zero `npm install` needed.

```bash
git clone https://github.com/0thernes/xenophora.git
cd xenophora
npm test
```

## Live Interactive Verification
```bash
npm start
# Open http://127.0.0.1:4173 in any WebGL2-capable browser
```

## Replication Log

| Date | Environment | Version | Result |
|---|---|---|---|
| 2026-11-27 | Windows 11, Node.js (local clean verification) | `v1.0.0` | `npm test` PASS (all shader, preset/math, and server tests) |
