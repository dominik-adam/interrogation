# Interrogation 🌧️

**A noir detective game where the suspects are played by an AI running entirely in your browser.**

Question suspects in your own words, present the right evidence, watch them crack, and name the culprit. The suspects run on [suspect-lm](https://github.com/dominik-adam/suspect-lm), a small model I fine-tuned to keep secrets under pressure. It runs locally on your GPU through WebGPU, so there's no server and no account.

> **Status:** planned. See [AGENTS.md](AGENTS.md) for the build brief.

**Play:** [game.dominikadam.sk](https://game.dominikadam.sk)

## How it works

- **3D scene:** Three.js and React Three Fiber, with CC0 assets and post-processing.
- **The AI never decides the rules.** The model writes the dialogue and proposes state changes. The game code validates them and enforces which evidence unlocks which secret.
- **No WebGPU?** The game falls back to the same model served on CPU by [model-gateway](https://github.com/dominik-adam/model-gateway).

`TBD`: trailer GIF, screenshots.
