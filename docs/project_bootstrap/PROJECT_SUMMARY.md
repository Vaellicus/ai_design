# Project Summary: AI Design Pipeline

## Your Goal

Build a **local-first, 24/7 generative media pipeline** that:
- Uses **ComfyUI** as the visual programming engine
- Orchestrates **local LLMs** (Ollama) for planning & review
- Optionally **escalates to Claude** for complex tasks
- Integrates with **design software** (Blender/Rhino) via MCP (later)
- Supports **web search**, **text→image**, **image→3D**, **batch automation**
- Runs fully **offline** with optional online enhancements

---

## Why This Architecture?

### Your Constraints (from copilot-instructions.md)
✅ GTX 1080 (8 GB VRAM, tight but doable)
✅ 32 GB system RAM (enough for LLMs + OS)
✅ Run 24/7 unattended (requires reliability)
✅ Reproducibility essential (design workflows need consistency)
✅ Industrial quality, not hack solutions

### The Solution
- **ComfyUI** = proven, extensible, visual node system
- **Python orchestrator** = testable, explainable, controllable
- **Local LLM** (Qwen 7B) = fast, free, offline planning
- **Claude escalation** = optional, explicit, cost-capped
- **SQLite queue** = crash-proof, queryable, versioned
- **Structured logging** = reproducible (seed → same output)

---

## Learning Path: 4 Weeks to MVP

### Week 1: Foundations (Config → Queue)
**Goal:** Build orchestrator skeleton, no GPU needed.

| Day | What | Why |
|-----|------|-----|
| 1 | Config (Pydantic), Logging (structlog), Queue (SQLite) | Foundation for everything else |
| 2-3 | Test framework (pytest, mocks, fixtures) | Confidence before scaling |
| 4-5 | First integration: Job queue ↔ SQLite ↔ Logging | Verify state machine works |
| 6-7 | Commit, review, refactor. Prepare for ComfyUI. | Solid ground for phase 2 |

**Success Metric:** Run `pytest orchestrator/tests/ -v` → all pass, no GPU needed.

---

### Week 2: ComfyUI Integration
**Goal:** Load, patch, submit workflows; handle output.

| Day | What | Why |
|-----|------|-----|
| 1-2 | Export real workflow in API format, build node map | Understand ComfyUI data model |
| 3-4 | Build HTTP client wrapper (`comfy_client.py`) | Automate workflow submission |
| 5 | Workflow patching (prompt, seed, model) | Dynamic prompt injection |
| 6-7 | Test with real ComfyUI instance, mock in tests | E2E works, unit tests fast |

**Success Metric:** Submit a real job → ComfyUI renders → output saved → test mocks pass.

---

### Week 3: Local LLM & Escalation
**Goal:** Integrate Ollama & Claude, implement escalation policy.

| Day | What | Why |
|-----|------|-----|
| 1-2 | Install Ollama, run Qwen 7B locally | Planning agent ready |
| 3-4 | Build escalation client: Ollama → Claude (conditional) | Smart routing |
| 5 | Cost tracking & budget caps | Don't overspend |
| 6-7 | Test escalation logic (mock Claude responses) | Explicit policy |

**Success Metric:** Local LLM plans job → Claude optionally refines → pipeline uses plan.

---

### Week 4: Ops & Polish
**Goal:** 24/7 readiness.

| Day | What | Why |
|-----|------|-----|
| 1-2 | Health checks (Ollama, ComfyUI, disk, queue depth) | Early detection |
| 3 | Watchdog & auto-restart | Recovery without manual intervention |
| 4 | Monitoring & alerting (email/Discord on failure) | Awareness at scale |
| 5 | Docker Compose (optional but recommended) | Reproducible env |
| 6-7 | 24-hour stability test, refine retention policy | Real-world ready |

**Success Metric:** Run unattended for 24 hours, 10+ jobs, 0 manual restarts.

---

## Project Structure (Ready to Create)

```
ai_design/
│
├── orchestrator/                 ← Your Python code
│   ├── config.py                (Settings from env)
│   ├── logger_config.py          (Structured logging)
│   ├── queue_manager.py          (SQLite job queue)
│   ├── comfy_client.py           (ComfyUI API wrapper)
│   ├── escalation.py             (Ollama + Claude)
│   ├── health_check.py           (Watchdog)
│   ├── main.py                   (Orchestrator loop)
│   └── tests/
│       ├── test_config.py        (Settings validation)
│       ├── test_queue.py         (State machine)
│       ├── test_comfy_client.py  (Mocked API)
│       ├── test_escalation.py    (Mocked LLM)
│       └── fixtures.py           (Shared test data)
│
├── comfy/
│   ├── workflows/
│   │   ├── image_api.json        (Text→Image, versioned)
│   │   ├── image_to_3d_api.json  (Img→3D, versioned)
│   │   └── README.md             (How to export workflows)
│   └── node_map.json             (Stable node IDs)
│
├── design_integration/           ← Future (Phase 6)
│   ├── blender_client.py
│   ├── rhino_client.py
│   └── mcp_server.py
│
├── docs/
│   ├── ARCHITECTURE.md           (Design decisions)
│   ├── COMFYUI_GUIDE.md          (How to use ComfyUI with this)
│   ├── CLAUDE_API.md             (Escalation rules)
│   ├── MCP_PLAN.md               (Future agentic control)
│   ├── RUNBOOK.md                (How to operate 24/7)
│   └── TROUBLESHOOTING.md        (Known issues & fixes)
│
├── docker/                       ← Optional (Phase 5)
│   ├── Dockerfile.orchestrator
│   ├── Dockerfile.comfyui
│   └── docker-compose.yml
│
├── .env.example                  (Template, commit this)
├── requirements.txt              (Pinned deps)
├── pytest.ini                    (Test config)
├── README.md                     (Quick start)
├── CONSTRAINTS.md                (Copy of your requirements)
└── .gitignore                    (Never commit .env, venv, DB)
```

---

## Critical Decisions Made

| Decision | Trade-off | Why This Choice |
|----------|-----------|-----------------|
| **SQLite for queue** | No distributed scaling | Simple, local, crash-proof, good enough for 1 workstation |
| **Pydantic for config** | Extra dependency | Type safety + IDE support > manual parsing |
| **structlog for logging** | Learning curve | Structured, queryable, reproducible |
| **pytest + mocks** | Need to learn mocking | Test without GPU/services, fast feedback |
| **ComfyUI API not SDK** | Manual patching | Full control, no dependency on SDK changes |
| **Ollama local LLM** | Model selection limited | Simple, isolated, free, fast |
| **Claude escalation** | Online dependency | Optional, never required, explicit |
| **Phase 6 for MCP** | Later capability | Focus on core pipeline first |

---

## Three Documents to Read First

1. **[PROJECT_ORGANIZATION_PLAN.md](./PROJECT_ORGANIZATION_PLAN.md)** (THIS SESSION)
   - Full learning path with milestones
   - Technology stack rationale
   - Success metrics per phase
   - 10 references & resources

2. **[LEARNING_RESOURCES.md](./LEARNING_RESOURCES.md)** (THIS SESSION)
   - Hands-on tutorials
   - ComfyUI cheat sheet
   - Claude API examples
   - MCP basics
   - Mini-projects (3 practical builds)

3. **[FIRST_WEEK_ACTIONPLAN.md](./FIRST_WEEK_ACTIONPLAN.md)** (THIS SESSION)
   - Hour-by-hour setup
   - Copy-paste code (config, logger, queue)
   - Tests that pass immediately
   - Git commit template
   - Troubleshooting

---

## Three Documents in Your Repo (LATER)

After you create the GitHub repo, copy these into `docs/`:

1. **ARCHITECTURE.md** (copy sections from ARCHITECTURE_DIAGRAMS.md)
   - State machine diagram
   - VRAM lifecycle
   - Error handling flow

2. **COMFYUI_GUIDE.md** (copy from LEARNING_RESOURCES.md section 1)
   - Export workflows step-by-step
   - Node ID mapping
   - Common pitfalls

3. **CLAUDE_API.md** (copy from LEARNING_RESOURCES.md section 2)
   - API setup
   - Escalation policy
   - Cost tracking example

---

## Quickstart Commands (Do This Today)

```bash
# 1. Create project structure
mkdir ai_design && cd ai_design
git init

# 2. Python venv
python3.11 -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows

# 3. Install deps
pip install pydantic pytest structlog aiohttp requests
pip freeze > requirements.txt

# 4. Create .env template
cat > .env.example << 'EOF'
ANTHROPIC_API_KEY=sk-ant-...
OLLAMA_SERVER_URL=http://localhost:11434
COMFYUI_SERVER_URL=http://localhost:8188
LOG_LEVEL=INFO
EOF

# 5. Start Week 1 (see FIRST_WEEK_ACTIONPLAN.md)
mkdir -p orchestrator/tests comfy/workflows docs

# 6. Create config.py (from FIRST_WEEK_ACTIONPLAN.md, Hour 3–4)
# Create queue_manager.py (from FIRST_WEEK_ACTIONPLAN.md, Hour 4–5)
# Create tests/test_config.py + test_queue.py
# Run: pytest -v
```

---

## What You'll Have After 4 Weeks

✅ Fully functional orchestrator (Python)
✅ SQLite job queue with state machine
✅ ComfyUI integration (load, patch, submit, download)
✅ Local LLM (Qwen 7B via Ollama) for planning
✅ Claude API integration with cost tracking
✅ Escalation policy (local → online, conditional)
✅ Health checks & watchdog for 24/7 operation
✅ Structured logging with full reproducibility
✅ 50+ unit tests (all passing, no GPU)
✅ Docker Compose (optional, recommended)
✅ Comprehensive documentation

**NOT included yet (Phase 6+):**
- Blender integration
- Rhino integration
- MCP server
- Web UI dashboard (but orchestrator is API-ready)

---

## Next Steps: YOU CHOOSE

### Option A: Get Started Now (Recommended)
1. Read [FIRST_WEEK_ACTIONPLAN.md](./FIRST_WEEK_ACTIONPLAN.md)
2. Run the code (Hour 0–6 today)
3. Commit to GitHub
4. Reply: "Starting Week 1, check my progress."

### Option B: Ask Questions First
Reply with questions about:
- Architecture (why X over Y?)
- Learning path (too fast/slow?)
- Technology stack (Python vs. Node? ComfyUI vs. other?)
- Your specific constraints (budget, timeline, hardware)

### Option C: Customize
If your use case differs:
- Different design software? (not Blender/Rhino)
- Different LLMs? (not Ollama)
- Different render engine? (not ComfyUI)
- **Ask and I'll adapt the plan.**

---

## Success Looks Like

**Month 1 (MVP):**
```
$ python orchestrator/main.py
INFO  Orchestrator started, polling queue every 30s
INFO  Job pending: job_001 (goal="sunset landscape")
INFO  Escalating to Claude for prompt refinement...
INFO  Claude response: "A serene sunset over hills, golden light..."
INFO  Submitting to ComfyUI...
INFO  Polling ComfyUI (prompt_id=abc123)...
INFO  Job complete! Output: ./outputs/job_001.png
INFO  Optional: Claude review: "High quality match, 9/10"
```

**Month 2 (Hardened):**
- Run 50+ jobs unattended
- Zero manual restarts
- All failures logged & recoverable
- 24/7 test passed

**Month 3+ (Extensions):**
- Add Blender rendering
- Build web dashboard
- Integrate with Rhino
- Batch workflows

---

## Support & Questions

**If stuck on:**
- **Python basics:** Python.org docs, Real Python
- **ComfyUI:** GitHub wiki, Discord community
- **Claude API:** Anthropic docs, examples
- **This architecture:** Reply here, I'll clarify

**Key principles (never change):**
1. VRAM is tight → serialize jobs
2. Reproducibility first → log seeds & versions
3. Local-first → online only as escalation
4. Testable → mock external services
5. Durable → crash-proof queue

---

## Files in This Session

📄 **PROJECT_ORGANIZATION_PLAN.md** (16.8 KB)
   Overview of architecture, tech stack, 6-week learning path, structure

📄 **LEARNING_RESOURCES.md** (24.3 KB)
   ComfyUI, Claude API, Ollama, MCP tutorials + mini-projects

📄 **FIRST_WEEK_ACTIONPLAN.md** (18.9 KB)
   Hour-by-hour setup, copy-paste code, tests, git workflow

📄 **ARCHITECTURE_DIAGRAMS.md** (23.0 KB)
   10 visual flowcharts: job lifecycle, VRAM, decision trees, error handling

📄 **THIS FILE: PROJECT_SUMMARY.md** (This)
   High-level overview, quick navigation, next steps

---

## Recommended Next Action

**→ Open [FIRST_WEEK_ACTIONPLAN.md](./FIRST_WEEK_ACTIONPLAN.md) and start Hour 0: Environment Setup**

You'll have a working queue by end of day. Promise.

---

**Let's build something awesome. Ready to start?**

*Last updated: 2026-11-29*
*Repository: Vaellicus/ai_design*
*Architecture: Local-first, 24/7, reproducible*
