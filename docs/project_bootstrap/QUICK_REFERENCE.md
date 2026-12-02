# Quick Reference Card

Print this or bookmark it. Use it daily while building.

---

## The Stack at a Glance

```
┌─────────────────────────────────────────────────────────────┐
│                    ORCHESTRATOR (YOU BUILD)                 │
│  Python 3.11+ | Pydantic | SQLite | Structlog              │
└──┬──────────────────────────┬────────────────────────────┬──┘
   │                          │                            │
   ▼ Local (free, offline)   ▼ Local (free, offline)   ▼ Online (optional)
   
   COMFYUI                    OLLAMA                       CLAUDE
   • Text→Image              • Planning                   • Escalation
   • Image→3D                • Review                     • Complex reasoning
   • Animation               • Fallback                   • Vision review
   • Custom nodes            • Qwen 7B/14B
   • 4–8 GB VRAM            • 6–12 GB RAM
```

---

## Development Checklist: Week 1

- [ ] Python 3.11+, venv activated
- [ ] `pip install pydantic pytest structlog aiohttp requests`
- [ ] `.env.example` created (commit to repo)
- [ ] `.gitignore`: add `.env venv/ __pycache__ *.db`
- [ ] `orchestrator/config.py` written + 4 tests passing
- [ ] `orchestrator/queue_manager.py` written + 4 tests passing
- [ ] `orchestrator/logger_config.py` written (logging works)
- [ ] Git initialized, first commit done
- [ ] `pytest orchestrator/tests/ -v` runs in <5 seconds
- [ ] Ready to integrate ComfyUI (Week 2)

---

## Configuration Template

**File: `.env` (NEVER commit, only .env.example)**

```ini
# Servers
COMFYUI_SERVER_URL=http://localhost:8188
OLLAMA_SERVER_URL=http://localhost:11434

# LLM
LOCAL_MODEL=qwen2.5:7b
ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxx

# Paths
DATABASE_PATH=./jobs.db
OUTPUT_DIR=./outputs
WORKFLOWS_DIR=./comfy/workflows
LOG_FILE=./logs/orchestrator.log

# Limits
ESCALATION_BUDGET_USD=5.0
MAX_RETRIES=3
QUEUE_POLL_INTERVAL=30

# Logging
LOG_LEVEL=INFO
```

---

## ComfyUI Quick Reference

### Export Workflow (Critical!)

**In ComfyUI UI:**
```
File → Export (API)  ← USE THIS!
(NOT "Export")
```

**You should get: `workflow_api.json` with clean structure:**

```json
{
  "1": {"inputs": {"text": "prompt"}, "class_type": "CLIPTextEncode(Positive)"},
  "2": {"inputs": {"text": "negative"}, "class_type": "CLIPTextEncode(Negative)"},
  ...
}
```

### Common Node IDs

```
1  → Positive text encoding
2  → Negative text encoding
3  → KSampler (main render node)
4  → Model loader (checkpoint)
5  → Empty latent
6  → VAE decode
7  → Save image
```

**Always create `node_map.json` with readable names:**

```json
{
  "positive_text": "1",
  "negative_text": "2",
  "sampler": "3",
  "model_loader": "4",
  "empty_latent": "5",
  "vae_decode": "6",
  "save_image": "7"
}
```

---

## Claude API Pricing (as of Nov 2024)

| Model | Input | Output | Use Case |
|-------|-------|--------|----------|
| Claude 3.5 Sonnet | $3/M tokens | $15/M tokens | Escalation, planning, review |
| Claude 3 Opus | $15/M tokens | $75/M tokens | (Overkill for this) |

**Cost example:**
- 1000 input tokens → $0.003
- 1000 output tokens → $0.015
- 10 escalation calls/day → ~$0.50/day
- Budget cap: $5/day

---

## Ollama Model Sizes

| Model | Size | VRAM | Speed | Quality |
|-------|------|------|-------|---------|
| Qwen 2.5 7B | 4.7 GB | ~6 GB | ⚡⚡⚡ | ✓✓ |
| Qwen 2.5 14B | 8.9 GB | ~12 GB | ⚡⚡ | ✓✓✓ |
| Llama 3.1 8B | 4.7 GB | ~6 GB | ⚡⚡⚡ | ✓✓ |

**Recommendation for GTX 1080:** Qwen 7B (runs in RAM, frees VRAM for GPU work)

---

## State Machine (Mandatory)

```
PENDING  →  RUNNING  →  DONE
            ↓
            FAILED (after 3 retries)
            
Every job MUST transition through these states.
Never skip to DONE without going through RUNNING.
```

**In code:**

```python
# Correct ✓
job.status = JobStatus.PENDING
...submit...
job.status = JobStatus.RUNNING
...poll...
job.status = JobStatus.DONE  # or FAILED

# Wrong ✗
job.status = JobStatus.DONE  # skipped RUNNING!
```

---

## Testing Pyramid

**Run tests before every commit:**

```bash
# Fast (should run in <5 sec)
pytest orchestrator/tests/test_config.py -v
pytest orchestrator/tests/test_queue.py -v

# Medium (should run in <30 sec)
pytest orchestrator/tests/ -v

# Slow (only before release, requires ComfyUI + Ollama)
pytest orchestrator/tests/ -v --run-e2e
```

**Golden rule:** No test should require GPU or external services.

---

## VRAM Lifecycle (GTX 1080 = 8 GB)

```
NEVER DO THIS:        ✗ Ollama (8GB) + ComfyUI (4GB) = OOM

DO THIS INSTEAD:      ✓ Unload Ollama → ComfyUI renders → Reload Ollama
```

**Pseudo-code:**

```python
# 1. Ollama running (planning)
plan = ollama.plan(goal)  # Uses system RAM

# 2. BEFORE ComfyUI, unload LLM
ollama.unload()  # Explicitly stop model

# 3. Now ComfyUI can use GPU
comfyui.submit(workflow)
comfyui.wait()

# 4. After done, reload Ollama
ollama.load()
review = ollama.review(output)
```

---

## Logging Format (Structured)

**Output should look like:**

```
2026-11-29 15:56:25 | INFO     | orchestrator | job_started job_id=job_001 workflow=image prompt="sunset"
2026-11-29 15:56:30 | INFO     | orchestrator | escalating_to_claude job_id=job_001 budget_remaining=4.95
2026-11-29 15:56:35 | INFO     | orchestrator | job_status_updated job_id=job_001 status=running
2026-11-29 16:12:04 | INFO     | orchestrator | job_complete job_id=job_001 output_path=./outputs/sunset.png
```

**Every line must have:**
- Timestamp (ISO format)
- Level (INFO, WARNING, ERROR)
- Logger name
- Message + context fields (job_id, etc.)

---

## Retry Policy (Exponential Backoff)

```
Attempt 1  → Fail    → Wait 10s   → Retry
Attempt 2  → Fail    → Wait 30s   → Retry
Attempt 3  → Fail    → Wait 90s   → Retry
Attempt 4  → Fail    → Wait 300s  → Retry
Attempt 5  → Fail    → GIVE UP, Mark FAILED
```

**Code template:**

```python
max_retries = settings.max_retries  # 3–5
retry_delays = [10, 30, 90, 300]  # seconds

for attempt in range(max_retries):
    try:
        return comfyui.submit(job)
    except (TimeoutError, ConnectionError) as e:
        if attempt < max_retries - 1:
            delay = retry_delays[attempt]
            logger.warning(f"retry_attempt job_id={job.id} attempt={attempt+1} delay={delay}s")
            await asyncio.sleep(delay)
        else:
            logger.error(f"job_failed job_id={job.id} reason={e}")
            job.status = JobStatus.FAILED
            raise
```

---

## Git Workflow (Weekly)

```bash
# End of each day
git add .
git commit -m "Brief description

Detailed notes:
- What changed
- Why
- Any tests added
"

# Every Sunday
git tag -a v0.1-week-1 -m "Phase 1 complete: Config + Queue"
git log --oneline -10

# Review before weekly commit
git diff main feature-branch
git log --graph --oneline
```

---

## Key Files to Protect

🔴 **NEVER commit these:**
- `.env` (has API keys!)
- `venv/` (Python cache)
- `__pycache__/` (compiled Python)
- `*.db` (local database)
- `outputs/` (render results)

✅ **Always commit these:**
- `.env.example` (template only)
- `.gitignore` (exclusion rules)
- `*.py` (source code)
- `requirements.txt` (dependencies)
- `pytest.ini` (test config)
- `*.json` (workflows, node maps)
- `*.md` (documentation)

---

## Debugging Checklist

| Issue | Diagnosis | Fix |
|-------|-----------|-----|
| `ModuleNotFoundError` | Not in correct dir / venv not active | `cd ai_design && source venv/bin/activate` |
| `pytest: command not found` | pytest not installed in venv | `pip install pytest` |
| Pydantic validation error | .env value wrong type | Check .env_example, fix type |
| SQLite "database is locked" | Multiple processes accessing DB | Restart app, check for zombie processes |
| ComfyUI returns empty | Model file missing or workflow corrupt | Check `model_id` in workflow, test in UI first |
| Ollama timeout | Server not running | `ollama serve` in terminal |
| Claude API rate limited | Too many calls | Add backoff, check cost |

---

## Communication Template

**When asking for help:**

```
Problem:
I'm getting error X in Y when trying to Z

Environment:
- Python 3.11.x
- Windows/Mac/Linux
- GPU: GTX 1080 (or N/A for orchestrator work)

Steps to reproduce:
1. ...
2. ...
3. ...

Expected:
...

Actual:
...

Logs/Error message:
<paste full traceback>
```

---

## Measurement: "Is it working?"

```
✅ Week 1 → pytest -v reports 8+ tests passing, all green
✅ Week 2 → Manual test: submit job to ComfyUI, output saved
✅ Week 3 → Ollama responds to query, Claude API call works
✅ Week 4 → Run 10+ jobs unattended, all logged, 0 crashes
✅ Month 2 → 24-hour stability test, same results
```

---

## Resources (Bookmarked)

- Python docs: https://docs.python.org/3/
- Pydantic: https://docs.pydantic.dev/
- pytest: https://docs.pytest.org/
- ComfyUI repo: https://github.com/comfyanonymous/ComfyUI
- Claude API: https://docs.anthropic.com/en/api/getting-started
- Ollama: https://ollama.ai/
- structlog: https://www.structlog.org/

---

## Principles (Never Bend)

| Principle | Because |
|-----------|---------|
| Test without GPU | Faster feedback, more productive |
| Config from env vars | Secrets stay out of Git |
| State machine | Crash recovery is non-negotiable |
| Structured logging | Reproducibility is essential |
| Serialize GPU jobs | 8 GB VRAM is tight |
| Local-first escalation | Online is optional, never required |
| Version workflows | Reproducible outputs need versioning |
| Mock external services | Tests must run offline |

---

## Next 24 Hours

```
Hour 0-1   | Setup: venv, deps, .env
Hour 1-2   | Scaffold: mkdir, touch files
Hour 2-3   | Code: config.py + tests
Hour 3-4   | Code: logger_config.py + test
Hour 4-5   | Code: queue_manager.py + tests
Hour 5-6   | Verify: pytest -v all passing
Hour 6-7   | Commit: git commit + push
Hour 7-8   | Plan: Week 2 (ComfyUI)
           | SLEEP & recharge
           | NEXT: FIRST_WEEK_ACTIONPLAN.md
```

---

**You've got this. Start with Hour 0. Report back when tests pass. 🚀**
