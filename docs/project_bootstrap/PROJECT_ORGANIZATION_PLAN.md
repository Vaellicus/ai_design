# AI Design Pipeline - Project Organization & Learning Plan

## 1. Project Architecture Overview

### Core Components

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER INTERFACE LAYER                         │
│           (Optional: Web dashboard, CLI, or manual)             │
└────────────────────┬────────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────────┐
│                   ORCHESTRATOR LAYER                            │
│  • Job scheduling & state machine                              │
│  • Queue management (SQLite-backed)                            │
│  • Health checks & watchdog                                    │
│  • Escalation policy (local → online)                          │
│  • Logging & reproducibility tracking                          │
└────────┬──────────────┬──────────────┬────────────────────────────┘
         │              │              │
    ┌────▼────┐    ┌────▼────┐    ┌────▼──────────┐
    │ Ollama   │    │ ComfyUI │    │ External APIs │
    │ (Local   │    │ (GPU    │    │ (Claude,      │
    │  LLM)    │    │ render) │    │  online AI)   │
    └──────────┘    └────┬────┘    └───────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
    ┌───▼────┐      ┌───▼────┐      ┌───▼─────┐
    │ Image   │      │ Img→3D │      │Animation│
    │ Workflow│      │Workflow│      │Workflow │
    └─────────┘      └────────┘      └─────────┘
```

### Three Pillars

1. **Local Pipeline** (fully offline, reproducible)
   - Orchestrator (Python/n8n)
   - ComfyUI + custom nodes
   - Ollama (local LLM)
   - Queue & logging

2. **External Escalation** (optional, for complex tasks)
   - Claude API (planning, review, complex reasoning)
   - Specialized online services (if needed)
   - Cost-capped, explicit triggering

3. **Design Software Integration** (future)
   - Blender via Python API
   - Rhino via RhinoCompute or Python API
   - MCP (Model Context Protocol) for agentic control

---

## 2. Technology Stack & Why

### Core Stack
| Component | Technology | Why This? | Learning Priority |
|-----------|-----------|----------|-------------------|
| Orchestrator | Python 3.11+ | Type-safe, testable, good for async. | 1 (Start here) |
| Config Mgmt | Pydantic | Strong validation, IDE support. | 1 |
| Task Queue | SQLite + APScheduler | Simple, local, no external deps. | 1 |
| ComfyUI Client | Python `requests` + AsyncIO | Direct API, full control. | 2 |
| Logging | `structlog` or `logging.Handler` | Structured, reproducible. | 2 |
| Testing | `pytest` + mocks | GPU-free testing. | 2 |

### Render Engines
| Engine | Use Case | VRAM Cost | Local? | Learning |
|--------|----------|-----------|--------|----------|
| **ComfyUI** | Image gen, img→3D, animation | 4–8 GB | ✅ Yes | 3 (after orchestrator) |
| **FLUX.2 klein** | High-quality images | 4 GB GGUF | ✅ Yes | 3 |
| **SDXL** | Fallback, fast images | 6 GB | ✅ Yes | 3 (optional) |
| **HY 3D** | Image to 3D mesh | 6–8 GB | ✅ Yes | 4 (advanced) |

### AI Models
| Model | Role | Local Size | Deployment | Learning |
|-------|------|-----------|------------|----------|
| **Qwen 2.5 7B** | Planning, prompting, review | 7 GB GGUF | Ollama | 2 (with orchestrator) |
| **Claude 3.5 Sonnet** | Complex reasoning, escalation | Cloud API | Anthropic | 3 (after local works) |
| **Llama 3.1** | Alternative if offline LLM needed | 8 GB+ GGUF | Ollama | Optional |

### Design Integration (Future)
| Tool | Integration Type | Use Case | Learning |
|------|-----------------|----------|----------|
| **Blender** | Python API | 3D modeling, rendering | 5 (later phase) |
| **Rhino** | RhinoCompute or gRPC | CAD, parametric design | 5 (later phase) |
| **MCP** | Protocol for Claude | Agentic tool use | 5 (after orchestrator works) |

---

## 3. Project Structure

```
ai_design/
│
├── orchestrator/
│   ├── __init__.py
│   ├── main.py                    # Entry point
│   ├── config.py                  # Pydantic settings
│   ├── job_definitions.py         # Job types & schemas
│   ├── queue_manager.py           # SQLite queue
│   ├── scheduler.py               # APScheduler integration
│   ├── comfy_client.py            # ComfyUI API client
│   ├── escalation.py              # Claude API calls
│   ├── health_check.py            # Watchdog & monitoring
│   └── logger_config.py           # Structured logging
│
├── comfy/
│   ├── __init__.py
│   ├── workflows/
│   │   ├── image_api.json         # Text→Image (versioned)
│   │   ├── image_to_3d_api.json   # Img→3D (versioned)
│   │   └── README.md              # Workflow documentation
│   ├── node_map.json              # Node ID → readable name mapping
│   └── custom_nodes/              # (If needed)
│       └── project_nodes/
│           ├── __init__.py
│           └── nodes.py
│
├── design_integration/            # Future: Blender/Rhino/MCP
│   ├── blender_client.py
│   ├── rhino_client.py
│   └── mcp_server.py
│
├── tests/
│   ├── __init__.py
│   ├── test_config.py             # Settings validation
│   ├── test_job_queue.py          # Queue state machine (no GPU)
│   ├── test_comfy_client.py       # Mock ComfyUI responses
│   ├── test_workflow_patching.py  # Prompt building (no GPU)
│   ├── test_escalation.py         # Mock Claude API
│   └── fixtures.py                # Shared test data
│
├── scripts/
│   ├── setup_ollama.sh            # Install & configure Ollama
│   ├── setup_comfyui.sh           # Install & pin ComfyUI
│   ├── validate_workflow.py       # Check workflow JSON at startup
│   └── health_check.py            # Manual health probe
│
├── docker/
│   ├── Dockerfile.orchestrator    # Lightweight Python container
│   ├── Dockerfile.comfyui         # ComfyUI with pinned versions
│   └── docker-compose.yml         # Orchestrate services
│
├── docs/
│   ├── ARCHITECTURE.md            # This project's design decisions
│   ├── COMFYUI_GUIDE.md           # ComfyUI basics for this project
│   ├── CLAUDE_API.md              # Claude integration guide
│   ├── MCP_PLAN.md                # MCP & agentic control (future)
│   ├── RUNBOOK.md                 # Operating procedures
│   └── TROUBLESHOOTING.md         # Common issues & fixes
│
├── .env.example                   # Template for secrets
├── requirements.txt               # Pinned Python deps
├── pyproject.toml                 # Project metadata
├── pytest.ini                     # Test configuration
├── README.md                      # Quick start
└── CONSTRAINTS.md                 # Copy of project constraints (this file)
```

---

## 4. Learning Path (Recommended Sequence)

### Phase 1: Foundation (Weeks 1–2) — *Learn the Orchestrator*

**Goal:** Build a minimal job scheduler that can queue tasks and log them.

**Topics:**
1. Python 3.11 async patterns (`asyncio`, `typing`)
2. Pydantic for config and schema validation
3. SQLite basics (queues, state storage)
4. Structured logging with `structlog`
5. Unit testing without external services (mocks)

**Hands-on:**
- [ ] Create a simple job queue in SQLite
- [ ] Write a Pydantic model for a "RenderJob" (image, seed, model)
- [ ] Implement state transitions: `pending` → `running` → `done`
- [ ] Add structured logging with job IDs
- [ ] Write 5+ unit tests (no GPU, all mocked)

**Output:** `orchestrator/queue_manager.py` + tests

**Resources:**
- Pydantic docs: https://docs.pydantic.dev/
- SQLite3 Python: https://docs.python.org/3/library/sqlite3.html
- structlog: https://www.structlog.org/

---

### Phase 2: ComfyUI Integration (Weeks 3–4) — *Learn ComfyUI's API*

**Goal:** Build a client that loads, patches, and submits workflows to ComfyUI.

**Topics:**
1. ComfyUI API (`/prompt`, `/history`, `/view`)
2. JSON workflow format (API vs. UI mode)
3. Node ID mapping & validation
4. Output file handling
5. Error recovery & retries

**Hands-on:**
- [ ] Export a ComfyUI workflow in API format
- [ ] Build a JSON patcher that modifies inputs by node ID
- [ ] Write a ComfyUI client: `submit_job()`, `poll_status()`, `download_output()`
- [ ] Create a `node_map.json` for your workflows
- [ ] Test with a real ComfyUI instance (or Docker mock)
- [ ] Write tests that mock HTTP responses (no real ComfyUI needed)

**Output:** `orchestrator/comfy_client.py` + workflows + tests

**Resources:**
- ComfyUI API docs (in repo): `ComfyUI/server.py`
- ComfyUI workflows: https://github.com/comfyanonymous/ComfyUI
- API example: https://github.com/comfyanonymous/ComfyUI/wiki/API

---

### Phase 3: Local LLM & Escalation (Weeks 5–6) — *Learn Claude & Ollama*

**Goal:** Integrate Ollama (local) and Claude API (escalation).

**Topics:**
1. Ollama setup & model management
2. Claude API (Anthropic SDK)
3. Prompt engineering for planning & review
4. Cost tracking & rate limits
5. Fallback logic when escalation fails

**Hands-on:**
- [ ] Install Ollama locally
- [ ] Prompt Qwen 2.5 7B to plan a render job
- [ ] Create Claude API client with cost tracking
- [ ] Implement escalation policy: local LLM → Claude (if confidence < threshold)
- [ ] Mock Claude responses in tests
- [ ] Log all LLM calls for reproducibility

**Output:** `orchestrator/escalation.py` + tests + docs

**Resources:**
- Ollama: https://ollama.ai/
- Claude API: https://docs.anthropic.com/en/api/getting-started
- Anthropic Python SDK: https://github.com/anthropics/anthropic-sdk-python

---

### Phase 4: Health & 24/7 Operation (Week 7) — *Learn Monitoring*

**Goal:** Build watchdog, health checks, and graceful failure handling.

**Topics:**
1. Health checks (HTTP, process, queue depth)
2. Automatic restarts & bounded retries
3. Disk space monitoring & cleanup
4. Deadlock detection (queue stalls)
5. Rotating logs & retention

**Hands-on:**
- [ ] Write a health check that tests Ollama, ComfyUI, and disk space
- [ ] Implement a watchdog that restarts services if unhealthy
- [ ] Add a job retry policy (exponential backoff, max retries)
- [ ] Implement log rotation
- [ ] Test that the system recovers from a ComfyUI crash

**Output:** `orchestrator/health_check.py` + watchdog logic

**Resources:**
- Python `logging.handlers.RotatingFileHandler`
- APScheduler for scheduled health checks

---

### Phase 5: Integration & Testing (Week 8) — *Build End-to-End*

**Goal:** Connect all layers and test a full job flow.

**Topics:**
1. Docker Compose for reproducible environment
2. Integration testing (with real ComfyUI & Ollama)
3. Seed reproducibility & output validation
4. Performance profiling (VRAM, time)
5. Documentation & runbooks

**Hands-on:**
- [ ] Write `docker-compose.yml` to spin up Ollama + ComfyUI + orchestrator
- [ ] Run a full E2E test: schedule → orchestrator → ComfyUI → output
- [ ] Validate that the output is reproducible (same seed → same image)
- [ ] Profile VRAM usage; verify no parallel GPU jobs
- [ ] Write a runbook for 24/7 operation
- [ ] Create troubleshooting guide

**Output:** Docker setup + E2E tests + docs

---

### Phase 6: Design Software Integration (Weeks 9–10) — *Optional: Blender/Rhino*

**Goal:** Add agentic control via MCP and design software APIs.

**Topics:**
1. Blender Python API & RenderMan
2. Rhino RhinoCompute or Python-RhinoInside
3. MCP (Model Context Protocol) basics
4. Claude tool use & function calling
5. Pipeline orchestration (render → model → design)

**Hands-on:**
- [ ] (Optional) Build a Blender client to load & render 3D models
- [ ] (Optional) Build a Rhino client for parametric updates
- [ ] (Optional) Implement MCP server so Claude can use Blender as a tool
- [ ] Connect: `Orchestrator → 3D output → Blender/Rhino → Claude feedback`

**Output:** `design_integration/` module + MCP docs

**Resources:**
- Blender Python API: https://docs.blender.org/api/
- Rhino RhinoCompute: https://github.com/mcneel/compute.rhino3d
- MCP Spec: https://modelcontextprotocol.io/

---

## 5. Quick Start Checklist

### Before You Code
- [ ] Read the constraints file (you have it)
- [ ] Understand VRAM limits on your GTX 1080 (8 GB)
- [ ] Set up a local Git repo
- [ ] Create a `.env.example` file
- [ ] Install Python 3.11+

### Week 1 Minimal Viable Setup
```bash
# Create project
mkdir ai_design && cd ai_design
python3.11 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install pydantic pytest structlog aiohttp

# Create skeleton
mkdir -p orchestrator tests comfy/workflows docs

# Start with queue manager
touch orchestrator/queue_manager.py orchestrator/config.py
```

### Critical Decision Points
1. **SQLite vs. Redis for queue?**
   - Recommendation: SQLite (simpler, local, no extra service)
   
2. **APScheduler vs. custom polling loop?**
   - Recommendation: APScheduler (battle-tested, flexible)

3. **Docker from day one or later?**
   - Recommendation: Later (after Phase 3). Start with local venv.

4. **Blender/Rhino now or later?**
   - Recommendation: Later (Phase 6). Master the core pipeline first.

---

## 6. Testing Strategy (GPU-Free)

**Principle:** Every orchestrator component must work without a GPU or running services.

```python
# Example: Mock ComfyUI response
@pytest.fixture
def mock_comfy_client(mocker):
    mock_resp = {"prompt_id": "abc123"}
    mocker.patch("aiohttp.ClientSession.post", return_value=mock_resp)
    return mock_resp

def test_job_submission(mock_comfy_client):
    client = ComfyUIClient("http://localhost:8188")
    result = client.submit_job({"node_1": {"inputs": {...}}})
    assert result["prompt_id"] == "abc123"
```

---

## 7. Documentation You'll Write

| Document | Purpose | Write in Phase |
|----------|---------|----------------|
| `ARCHITECTURE.md` | Design decisions & tradeoffs | 1 |
| `COMFYUI_GUIDE.md` | How to export, patch, and validate workflows | 2 |
| `CLAUDE_API.md` | Escalation policy & cost tracking | 3 |
| `MCP_PLAN.md` | Future agentic control design | Before Phase 6 |
| `RUNBOOK.md` | How to operate the system 24/7 | 5 |
| `TROUBLESHOOTING.md` | Known issues & fixes | Ongoing |

---

## 8. Success Metrics

### End of Phase 1
✅ SQLite queue persists & recovers jobs after restart
✅ All orchestrator logic tested without external services
✅ Structured logging with job IDs

### End of Phase 2
✅ ComfyUI workflows loaded, patched, submitted, and outputs downloaded
✅ Node ID mapping validated at startup
✅ Retries work on transient failures

### End of Phase 3
✅ Ollama running locally, responding to prompts
✅ Claude API calls logged and cost-tracked
✅ Escalation decision is explicit & reproducible

### End of Phase 4
✅ System detects and recovers from service crashes
✅ 24-hour test run without manual intervention

### End of Phase 5
✅ Full E2E test: job in → image out, reproducible by seed
✅ VRAM profile shows no parallel GPU jobs

---

## 9. High-Level Implementation Order

```
1. config.py              (Pydantic settings)
2. queue_manager.py       (SQLite queue & state)
3. logger_config.py       (Structured logging)
4. Test infrastructure    (pytest + fixtures)
5. comfy_client.py        (ComfyUI API wrapper)
6. job_definitions.py     (Job schemas)
7. escalation.py          (Claude API)
8. health_check.py        (Watchdog)
9. main.py                (Orchestrator loop)
10. docker-compose.yml    (Service orchestration)
```

Each builds on the previous. Don't skip ahead.

---

## 10. References & Resources

### Official Docs
- Python asyncio: https://docs.python.org/3/library/asyncio.html
- Pydantic: https://docs.pydantic.dev/
- pytest: https://docs.pytest.org/
- ComfyUI: https://github.com/comfyanonymous/ComfyUI
- Claude API: https://docs.anthropic.com/

### Tutorials & Guides
- FastAPI (async + validation patterns): https://fastapi.tiangolo.com/
- Real Python (structured logging): https://realpython.com/python-logging/
- ComfyUI custom nodes: https://github.com/comfyanonymous/ComfyUI/wiki/Custom-Nodes

### Community
- ComfyUI Discord: https://discord.gg/comfyui
- Anthropic Discord: https://discord.gg/anthropic

---

## Next Steps

1. **Review this plan with your constraints file side-by-side**
2. **Decide: Start with Phase 1 (queue) or Phase 2 (ComfyUI)?**
   - Recommendation: Phase 1 (simpler, buildable in isolation)
3. **Create the GitHub repo and initial structure**
4. **Ask me to help with Phase 1 scaffold or any specific component**

---

*Last updated: 2026-11-29*
