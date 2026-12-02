# Project Decisions

This document is the concise source of truth for durable project decisions.
When a chat produces a new architectural decision, update this file and commit
the change. Detailed learning material remains under
[`project_bootstrap/`](project_bootstrap/).

## Current constraints

- The target machine is a Windows workstation with a GTX 1080 (8 GB VRAM) and
  32 GB system RAM.
- The system should run unattended and recover predictably after failures.
- Reproducibility and industrial reliability are more important than rapid
  experimentation.
- The pipeline must remain useful without hosted APIs.

## Architecture decisions

| Decision | Status | Rationale |
| --- | --- | --- |
| Python 3.11+ orchestrator | Adopted | Provides explicit, testable control of the pipeline. |
| Pydantic configuration and schemas | Adopted | Rejects invalid configuration before jobs run. |
| SQLite job queue | Adopted | Sufficient for one workstation, persistent, and dependency-free. |
| Structured job logging | Adopted | Makes failures and reproduced outputs traceable. |
| Direct ComfyUI HTTP API integration | Adopted | Avoids dependency on a changing SDK. |
| Ollama for local planning and review | Adopted | Keeps the core workflow offline and free to run. |
| Hosted-model escalation | Optional | Allowed only through an explicit, cost-capped policy. |
| Blender and Rhino integration | Deferred | Build and verify the core pipeline first. |
| Rhino 9 integration through bundled RhinoAI | Adopted | Rhino 9 includes the MCP router; Rhino 8's Yak package is not the Rhino 9 installation path. |

## Non-negotiable runtime rules

1. Run one GPU-heavy job at a time.
2. Do not load an LLM and a diffusion or 3D model on the GPU simultaneously.
3. Unload or move the local LLM out of VRAM before starting a GPU render.
4. Persist job state transitions. The normal path is:
   `pending -> running -> done`; failures are explicitly recorded.
5. Use bounded retries for transient failures and preserve the final error.
6. Record at least the seed, prompt, workflow version, model version, timestamp,
   and output path for reproducible generation.
7. Unit tests must not require a GPU, ComfyUI, Ollama, Rhino, Blender, or an
   external API.

## Chat and knowledge persistence

- The VS Code/Copilot chat UI history is not a Git-tracked project artifact.
- GitHub repository content is the shared persistence layer for durable
  knowledge.
- Do not commit a raw transcript by default. Extract decisions, constraints,
  runbooks, prompts, and troubleshooting conclusions into reviewed Markdown.
- `CHAT_EXPORT.md` may be retained as an intentionally committed historical
  export, but it is not the authoritative source for architecture.
- See [`CHAT_PERSISTENCE.md`](CHAT_PERSISTENCE.md) for the workflow.

## ComfyUI workflow persistence

- Keep reusable workflow JSON under `comfy/workflows/`.
- Prefer API-exported workflow files for automation.
- Store a readable node map rather than relying on unstable positional
  assumptions.
- Record required models, custom nodes, and ComfyUI version alongside the
  workflow.
- Do not rely on a local output image or model file as the source of truth for
  a workflow.

## Decision update procedure

When a decision changes:

1. Add or amend the relevant row and explain the reason.
2. Mark superseded decisions explicitly; do not silently rewrite history.
3. Update Copilot instructions and operational documents if behavior changed.
4. Validate that examples and automation agree with the new decision.
5. Commit the documentation in the same change as the implementation when
   possible.

Last reviewed: 2026-12-02
