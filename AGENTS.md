# AGENTS.md — `interrogation`

Build brief for coding agents. Read fully before starting.

## Goal

A short, **beautiful** single-player noir detective game in the browser where the suspects are played
by an AI model running **locally in the player's browser**. Gameplay that could not exist without an LLM:
you question suspects in your own words, present evidence, read their stress, and accuse the culprit.

URL: `https://game.dominikadam.sk`. Static site; AI via WebLLM (WebGPU), fallback to `model-gateway`.

**Originality rule:** this is an original game. Do not reuse names, characters, cases, art, music or the
look of any existing game, film or series.

## Portfolio rules (shared by every repo)

This repo is one piece of Dominik Adam's AI-engineering portfolio (github.com/dominik-adam). The goal of
the whole portfolio is to get hired as an **AI engineer (applications)**: show that the author can build,
**measure** and ship AI systems. Repos are loosely connected: each one must build, run and be useful on
its own; integrations with sibling repos are optional and documented.

**Sibling repos:** `infra` (VPS, Caddy, deploy workflow, status page), `dominikadam.sk` (gallery),
`race-control` (RAG), `pit-wall` (agent, Java), `scrutineer` (eval tool), `model-gateway` (LLM gateway),
`suspect-lm` (fine-tuned model), `interrogation` (game), `llm-poh` (learning site), `dominik-adam` (profile).

### Hard constraints
- **0 EUR running cost.** Use open-source models, Ollama, or free API tiers (Gemini, Groq, Mistral
  "Experiment", GitHub Models, OpenRouter `:free` models). Never require a paid key. A Claude Pro
  subscription is **not** an API key and must never be wired into an app.
- **Runs locally without any API key** (Ollama or a local model), so a reviewer can clone and run it.
- Free-tier limits are real: cache responses, rate-limit public endpoints, degrade gracefully.
- Before relying on any external API, model licence or free tier, **verify its current terms, limits and
  licence at build time** and record what you found (with the date) in `docs/decisions/`.
- Local dev GPU is an RTX 3050 Ti laptop (4 GB VRAM). Heavy training goes to free Kaggle/Colab.
- Production host: a single VPS with **4 GB RAM**, apps on `*.dominikadam.sk`. Every container has a
  memory limit. No LLM inference on the VPS except the small quantized model served by `model-gateway`.
- Public demos call LLMs through `model-gateway` (OpenAI-compatible) when deployed; locally they call
  Ollama directly. The LLM base URL / model / key come from environment variables.

### Engineering standards
- **README sells the project:** problem, live link or GIF, architecture diagram (Mermaid), results with
  real numbers, trade-offs considered, how to run. Many reviewers only read the README. Keep it honest:
  never invent numbers; placeholders stay visibly marked `TBD` until measured.
- **Evals and tests are the differentiator.** Every AI behaviour has a measured metric. Unit tests for
  deterministic code. CI on GitHub Actions runs lint, type checks and tests on every push and PR.
- Python: 3.12+, `uv`, `ruff` (lint + format), `mypy --strict` or `pyright`, `pytest`.
  TypeScript: `strict`, ESLint, Prettier, Vitest. Java: Gradle, JUnit 5, Spotless.
- Config via environment variables; commit `.env.example`, never `.env` or secrets.
- Docker images are built in CI **for `linux/arm64` (the VPS is ARM)** and pushed to GHCR; the VPS never builds. Deployment goes through the
  reusable workflow in the `infra` repo.
- `portfolio.json` at the repo root stays up to date (feeds the gallery card; schema in the
  `dominikadam.sk` repo). Update `headline_metric` when real results exist.
- Architecture decisions go in `docs/decisions/NNNN-title.md` (short ADRs).
- Licence: MIT for code unless the brief says otherwise. Respect data/model licences and say so in the README.
- Commits: small, conventional-commit style messages. Never add `Co-Authored-By` or "Generated with" lines.

### How to work in this repo
1. Read this whole file first. Work milestone by milestone, in order.
2. A milestone is done only when **all** its acceptance criteria pass and CI is green.
3. When a decision is not covered here, pick the simplest option that keeps the constraints above,
   write a short ADR, and continue. Ask the owner only for things that are genuinely theirs to decide
   (accounts, secrets, spending, public posting).
4. Keep the README in sync with what actually exists.

## Gameplay (v1 = one complete case, 15–25 minutes)

- One scene: a noir interrogation room (desk, lamp, one-way mirror, rain on the window, evidence board).
- 3–4 suspects, brought in one at a time. Free-text questioning (typed; voice input optional later).
- **Evidence board:** collect evidence from documents and answers; drag or click to present evidence.
- Suspect state: stress meter and emotion drive animation, lighting and audio (lamp flicker, rain,
  music intensity).
- **Notebook:** auto-logged revealed facts; the player builds the case.
- **Accusation:** pick culprit + motive + key evidence → ending screen with score and what you missed.
- Case data (`cases/<id>.json`) follows the `suspect-lm` schema. Hand-write the v1 case; more later.

## AI integration

- Model: `suspect-lm` (WebLLM/MLC build, q4f16). Download once with a progress screen ("Preparing the
  interrogation room…"), cached via the browser cache; show the size up front.
- **Capability detection:** WebGPU + enough memory → local model; otherwise → `model-gateway` alias
  `suspect` (rate-limited; show a small "running on server" note). If both fail → friendly message.
- **Game logic is deterministic code.** The model returns JSON `{reply, emotion, stress_delta,
  revealed_fact_ids}`; the game validates it with the shared schema and **re-checks the unlock rules** —
  an invalid reveal is dropped, invalid JSON gets one retry, then a scripted in-character fallback line.
- Run inference in a Web Worker so the UI never freezes; stream tokens into the dialogue box.
- Anti-cheat is not a goal, but prompt-injection attempts must not break the game (they are part of
  what suspect-lm is trained against — show it off).

## Visuals and audio ("really good graphics", solo scope)

- Three.js via **React Three Fiber** + drei; one scene, stylized realism.
- **Assets: CC0 only** (Poly Haven HDRIs/textures/models, Kenney, Quaternius) or self-made; list every
  asset with source and licence in `ASSETS.md`.
- Lighting is the art direction: one hard key light (desk lamp), volumetric fog/god rays, rain on glass,
  post-processing (bloom, vignette, film grain, chromatic aberration subtle, depth of field on dialogue).
- Suspect characters: stylized low-poly or silhouette-forward figures with simple idle/emotion
  animations — readable through lighting and posture rather than detailed faces.
- UI: typewriter-style dialogue, paper/case-file textures, keyboard-friendly.
- Performance budget: 60 fps on a mid laptop iGPU at 1080p with a quality toggle; initial load (excluding
  model) < 5 MB; respects `prefers-reduced-motion`.
- Audio: CC0 rain/ambience, subtle music; mute toggle.

## Stack

TypeScript strict, Vite, React, React Three Fiber, Zustand for state, `@mlc-ai/web-llm`, Zod (shared
schema from suspect-lm), Vitest, Playwright (smoke test: start game, ask one question with a mocked
model, present evidence, accuse).

## Milestones

1. **Graybox scene + game loop with a mocked model** (scripted replies). *Acceptance:* the full case is
   playable start → ending with the mock.
2. **Art pass:** lighting, assets, post-processing, audio, UI styling; performance budget met.
3. **AI integration:** WebLLM worker, download screen, validation, retries, fallback to gateway.
   (Until suspect-lm exists, use a base Qwen model with a prompt — swap later.)
4. **Polish:** onboarding, accessibility, mobile "not supported / gateway mode" handling, OG image,
   trailer GIF for the README.
5. **Deploy** as static site via `infra` (long cache headers for model shards), `portfolio.json`.
