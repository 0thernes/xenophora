# Limitations & Real-vs-Metaphor (`LIMITATIONS.md`)

1. **Generative Mathematical Artwork (Real vs. Metaphor):** Phrases such as *"Living 4D Manifold"*, *"Artificial Life"*, *"Quantum-Chimera"*, and *"Organoid"* describe a real-time 2D Complex Ginzburg–Landau PDE (`256×256` `RGBA16F`) mapped onto 4D Clifford-rotated Signed Distance Fields for interactive visual and modal-audio synthesis. XENOPHORA does **not** simulate biological organisms, consciousness, or physical quantum mechanics.
2. **Hardware-Dependent Frame Rates:** The `160–192 FPS` figure noted in `README.md` reflects discrete desktop GPU performance in interactive mode; integrated or software WebGL2 renderers automatically scale down internal resolution and run slower.
3. **Headless CI Scope:** `npm test` validates GLSL ES 3.00 source structure, mathematical invariants (`OrbitalCamera`, presets, mutations), and HTTP static-server security in Node.js without invoking a physical WebGL2 GPU driver.
4. **Reference Imagery:** The 15 images in `assets/references/` are documented artistic design inspirations only and are never sampled as GPU textures or neural training weights.
