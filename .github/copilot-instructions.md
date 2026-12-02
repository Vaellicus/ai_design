# Repository instructions for ai_design

## Purpose

This project is a local-first AI design pipeline using ComfyUI, a Python
orchestrator, local LLMs, and future Blender/Rhino integration.

## Critical constraints

- Target workstation: Windows, NVIDIA GTX 1080 with 8 GB VRAM, and 32 GB RAM.
- Serialize GPU workloads. Never run an LLM and a diffusion or 3D generation
  model on the GPU at the same time.
- Keep the core pipeline usable offline. External models and services are
  optional, explicit escalations.
- Prefer reproducible workflows: record seeds, prompts, model versions,
  workflow versions, and relevant output metadata.
- Use a durable state machine for jobs. Do not mark work complete without
  passing through its running state.
- Tests for orchestrator logic must not require a GPU or external services.

## Architecture

- Use Python 3.11+ for the orchestrator.
- Use Pydantic for validated configuration and job schemas.
- Use SQLite for the local, single-workstation job queue.
- Use structured logging with job IDs and reproducibility metadata.
- Integrate with ComfyUI through its HTTP API.
- Use Ollama for local planning and review; escalate to a hosted model only
  according to an explicit policy and budget.
- Treat Blender and Rhino integrations as later phases. Rhino 9 already ships
  with RhinoAI; do not install the Rhino 8-only Yak package into Rhino 9.

## Repository persistence

- GitHub stores reviewed project artifacts, not the raw Copilot chat database.
- Record durable conclusions in `docs/PROJECT_DECISIONS.md`.
- Keep intentionally summarized chat context in `docs/CHAT_PERSISTENCE.md` or
  another reviewed project document.
- Do not commit VS Code state, Copilot session storage, secrets, generated
  outputs, model weights, or local databases.
- Version ComfyUI workflows under `comfy/workflows/`; include node mappings and
  model/custom-node requirements when they are needed to reproduce a workflow.

## Authoritative documentation

Read `docs/PROJECT_DECISIONS.md` before proposing architecture changes and read
`docs/CHAT_PERSISTENCE.md` before attempting to export or synchronize chat
history.
