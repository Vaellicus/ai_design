# Architecture Diagrams & Decision Trees

This document visualizes the system design to help you understand data flow, decision points, and integration patterns.

---

## 1. System Overview: 24/7 Local Pipeline

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        USER INTERFACE LAYER                             │
│  Web Dashboard (Flask/FastAPI) | CLI Tool | Manual Trigger              │
└────────────────────┬────────────────────────────────────────────────────┘
                     │
                     │ (Job Request: goal, budget, model)
                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      ORCHESTRATOR LAYER                                 │
│  State Machine | Queue Manager | Scheduler | Health Checks             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ SQLite Queue: [PENDING → RUNNING → DONE/FAILED]               │  │
│  └─────────────────────────────────────────────────────────────────┘  │
└────┬──────────────┬──────────────┬────────────────────────────────────┘
     │              │              │
     │ (plan)       │ (render)     │ (review)
     ▼              ▼              ▼
  ┌──────────┐  ┌──────────┐  ┌──────────┐
  │  Ollama  │  │ ComfyUI  │  │ Claude   │
  │ (Local   │  │  (GPU    │  │ (Online  │
  │  LLM)    │  │ render)  │  │  LLM)    │
  └──────────┘  └────┬─────┘  └──────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
    ┌───▼────┐   ┌───▼────┐   ┌──▼──────┐
    │ Image  │   │ Img→3D │   │Animation│
    │  Node  │   │  Node  │   │ Node    │
    └────────┘   └────────┘   └─────────┘
        │            │            │
        └────────────┼────────────┘
                     │
                     ▼
        ┌────────────────────────┐
        │  Output Storage        │
        │  (images, 3D models)   │
        │  ./outputs/            │
        └────────────────────────┘
                     │
                     ▼
        ┌────────────────────────┐
        │  Logging & History     │
        │  (SQLite + Files)      │
        └────────────────────────┘
```

---

## 2. Job Lifecycle State Machine

```
                     ┌─────────────┐
                     │   NEW JOB   │
                     └──────┬──────┘
                            │
                       add_to_queue()
                            │
                            ▼
                     ┌─────────────┐
                     │   PENDING   │◄──────┐
                     └──────┬──────┘       │
                            │          retry on
                      poll_next_job()   transient error
                            │          (backoff)
                            ▼           │
                     ┌─────────────┐    │
                     │   RUNNING   ├────┘
                     └──────┬──────┘
                            │
                 ┌──────────┴──────────┐
                 │                    │
                 ▼ (success)          ▼ (fatal error)
           ┌──────────┐          ┌──────────┐
           │   DONE   │          │  FAILED  │
           └──────────┘          └──────────┘
                 │                    │
           store_output()       log_error()
           update_history()     notify_user()
                 │                    │
                 └────────┬───────────┘
                          │
                   ▼─────────────────▼
              Job archived in SQLite
              Retained for reproducibility
```

**Key Actions:**
- `add_to_queue()`: Insert into `jobs` table with PENDING status
- `poll_next_job()`: Query `WHERE status = PENDING ORDER BY created_at LIMIT 1`
- `submit_to_comfyui()`: POST to `/prompt`, save prompt_id
- `check_status()`: Poll `/history/{prompt_id}`
- `download_output()`: Fetch result via `/view`, store locally
- `update_status()`: Set DONE or FAILED, store result_file or error_message

---

## 3. Decision Tree: Local LLM vs. Claude

```
                       ┌──────────────────┐
                       │  Job Requested   │
                       │ (goal, budget)   │
                       └────────┬─────────┘
                                │
                       Need planning?
                                │
                    ┌───────────┴───────────┐
                    │                       │
                   NO                      YES
                    │                       │
                    │                       ▼
                    │              ┌────────────────┐
                    │              │  Call Ollama   │
                    │              │  (Qwen 7B)     │
                    │              └────────┬───────┘
                    │                       │
                    │                   ┌───┴──────┐
                    │                   │          │
                    │            High confidence?
                    │            (>0.7 for planning)
                    │                   │          │
                    │                  YES        NO
                    │                   │          │
                    │                   │    Budget OK?
                    │                   │          │
                    │                   │      ┌───┴──────┐
                    │                   │      │          │
                    │                   │     YES        NO
                    │                   │      │          │
                    │                   │      ▼          ▼
                    │          ┌────────┴──┐  ┌────────────────┐
                    │          │Use Ollama │  │Use Ollama best │
                    │          │plan       │  │estimate, skip  │
                    │          └────────┬──┘  │Claude call     │
                    │                   │     └────────┬───────┘
                    │                   │              │
                    └───────────────────┼──────────────┘
                                        │
                                   ┌────▼─────────┐
                              Proceed to render
                              with selected plan
                                   └─────────────┘
                                        │
                                        ▼
                              ┌──────────────────────┐
                              │ Submit to ComfyUI    │
                              │ /prompt endpoint     │
                              └──────────┬───────────┘
                                        │
                                   ┌────▼─────────┐
                                   │Poll /history/│
                                   │{prompt_id}   │
                                   └──────┬───────┘
                                          │
                                   ┌──────▼──────┐
                                   │  Complete?  │
                                   └──┬──────┬───┘
                                      │      │
                                     NO    YES
                                      │      │
                                   retry   store
                              (exponential  output
                               backoff)
                                      │
                                      ▼
                        ┌────────────────────────┐
                        │ Optional: Call Claude  │
                        │ to review output vs    │
                        │ original prompt        │
                        └────────────────────────┘
```

**Parameters:**
- Local confidence threshold: 0.7 (adjust per task)
- Budget cap: `$5.00/day` (set in config)
- Retry backoff: `2^attempt * base_delay` (max 5 retries)

---

## 4. ComfyUI Workflow Data Flow

```
                  ┌─────────────────────────┐
                  │  Workflow Template JSON │
                  │  (api format)           │
                  │  comfy/workflows/       │
                  │  image_api.json         │
                  └────────────┬────────────┘
                               │
                 ┌─────────────┴────────────┐
                 │   Load & Validate       │
                 │   ✓ Node IDs exist      │
                 │   ✓ Models loaded       │
                 │   ✓ VRAM available      │
                 └────────────┬────────────┘
                              │
                 ┌────────────▼─────────────┐
                 │  Apply Patches (Python) │
                 │                         │
                 │ For each node_id:       │
                 │  workflow[nid]          │
                 │   ["inputs"][key]       │
                 │  = new_value            │
                 │                         │
                 │ Examples:               │
                 │  - seed = 42            │
                 │  - positive prompt      │
                 │  - negative prompt      │
                 │  - model checkpoint     │
                 │  - image input path     │
                 └────────────┬─────────────┘
                              │
                 ┌────────────▼─────────────┐
                 │  Serialize to JSON      │
                 │  (patch preserved)      │
                 └────────────┬─────────────┘
                              │
                   ┌──────────▼──────────┐
                   │  POST /prompt       │
                   │  with workflow dict │
                   └──────────┬──────────┘
                              │
                   ┌──────────▼──────────┐
                   │ Response:           │
                   │ {prompt_id: "abc"}  │
                   └──────────┬──────────┘
                              │
                 ┌────────────▼─────────────┐
                 │ Store prompt_id in DB   │
                 │ Set status = RUNNING    │
                 └────────────┬─────────────┘
                              │
              ┌───────────────┴────────────────┐
              │                                │
              ▼                                │
         Poll loop                        (repeat
         GET /history/abc                 every 5-30s)
         until status = complete               │
              │                                │
              └────────────┬────────────────────┘
                           │
              ┌────────────▼─────────────┐
              │ Parse output paths from  │
              │ /history response        │
              │                          │
              │ Expected structure:      │
              │ outputs[node_id]         │
              │  [item_index]["filename"]│
              │  [item_index]["subfolder"]
              │  [item_index]["type"]    │
              └────────────┬─────────────┘
                           │
              ┌────────────▼─────────────┐
              │ GET /view?filename=...   │
              │   &subfolder=...         │
              │   &type=output           │
              └────────────┬─────────────┘
                           │
              ┌────────────▼─────────────┐
              │ Save to ./outputs/       │
              │ Store path in DB         │
              │ Set status = DONE        │
              └────────────┬─────────────┘
                           │
                       ✅ Done
```

**Common node IDs in workflows:**
```
{
  "1": "CLIPTextEncode(Positive)",     → positive_text
  "2": "CLIPTextEncode(Negative)",     → negative_text
  "3": "KSampler",                     → sampler
  "4": "CheckpointLoaderSimple",       → model_loader
  "5": "EmptyLatentImage",             → empty_latent
  "6": "VAEDecode",                    → vae_decode
  "7": "SaveImage"                     → save_image
}
```

---

## 5. VRAM & Resource Lifecycle

```
Time ──────────────────────────────────────────────────────────────►

Ollama (LLM)  [████████]              [        ]  [████████]
              Active:                 Idle:      Active:
              Planning                GPU work   Review
              (8GB RAM)               (no VRAM)  (8GB RAM)
                │                        │          │
                └────► Unload LLM ───────┴──────────┘
                       (before GPU)
                              │
ComfyUI (GPU)       [        ] [████████████████] [        ]
                    Idle      Rendering       Idle
                              (4-8 GB VRAM)
                                     │
                              Store output
                                     │
                    ┌────────────────┘
                    │
Claude (API)   [        ] [█] [        ] [█] [        ]
               Idle    Planning  Idle   Review Idle
                       (brief)         (brief)
               (online, no local resources)

Queue Worker   [█████████████████████████████████████████████]
(Polling)      Always running, low CPU
```

**Critical Rule:** Ollama + ComfyUI models **must not be in VRAM simultaneously**.

```python
# In orchestrator:
if job.workflow == "image":
    # 1. Query local LLM
    llm_plan = ollama.plan(job.goal)  # Loads Ollama
    
    # 2. BEFORE ComfyUI, unload LLM
    ollama.unload()  # or restart: subprocess.run(["ollama", "stop"])
    
    # 3. Now ComfyUI has space
    prompt_id = comfyui.submit(workflow)
    
    # 4. While ComfyUI renders, Ollama is unloaded
    
    # 5. After job done, reload Ollama for review
    ollama.load()
    review = ollama.review(prompt, output_path)
```

---

## 6. Learning Path: Which Component First?

```
                    ┌─────────────┐
                    │  Start Here │
                    │  (Day 1-2)  │
                    └──────┬──────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   ┌─────────┐        ┌──────────┐    ┌────────────┐
   │ Config  │        │  Logger  │    │   Queue    │
   │ (easy)  │        │ (simple) │    │  (useful)  │
   └────┬────┘        └────┬─────┘    └────┬───────┘
        │                  │               │
        └──────────────────┼───────────────┘
                           │
                      (Day 3-4)
                           ▼
                    ┌─────────────────┐
                    │ ComfyUI Client  │
                    │ (most rewarding)│
                    └────────┬────────┘
                             │
                        (Day 5-6)
                             ▼
                    ┌──────────────────┐
                    │  Ollama Local    │
                    │  LLM Integration │
                    └────────┬─────────┘
                             │
                        (Day 7-8)
                             ▼
                    ┌──────────────────┐
                    │  Claude API &    │
                    │  Escalation      │
                    └────────┬─────────┘
                             │
                       (Week 2)
                             ▼
                    ┌──────────────────┐
                    │  Health Checks & │
                    │  24/7 Ops        │
                    └────────┬─────────┘
                             │
                       (Week 3)
                             ▼
                    ┌──────────────────┐
                    │  E2E Testing &   │
                    │  Docker          │
                    └────────┬─────────┘
                             │
                      (Week 4+)
                             ▼
                    ┌──────────────────┐
                    │  Blender/Rhino  │
                    │  & MCP (later)   │
                    └──────────────────┘
```

**Why this order?**
- Config + Logger: Foundations (no external dependencies)
- Queue: Core state machine (testable without ComfyUI)
- ComfyUI: See results immediately (motivating!)
- Ollama: Local reasoning (closes the loop)
- Claude: Escalation (optional power-up)
- Ops: Long-term reliability (after MVP)
- Design tools: Advanced features (Phase 6)

---

## 7. Error Handling & Recovery

```
                    ┌──────────────┐
                    │ Job Submitted │
                    └────────┬──────┘
                             │
                 ┌───────────▼────────────┐
                 │ Wait for /history      │
                 │ (timeout: 30 min)      │
                 └───────────┬────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
       YES                  NO                  TIMEOUT
        │                    │                    │
        ▼                    ▼                    ▼
   ┌────────┐          ┌────────────┐      ┌──────────────┐
   │ Output │          │   Error    │      │  ComfyUI     │
   │ Ready  │          │  Message   │      │  Stalled?    │
   └───┬────┘          └────┬───────┘      └──────┬───────┘
       │                    │                     │
       ▼                    ▼                     ▼
   Download          Retry if:            Restart ComfyUI
   & verify          • CUDA OOM      +    Retry job
       │             • Network          
       │             • Rate limit
       │                    │
       │                    ├─► retry_count++
       │                    │   (max 3)
       │                    │
       │                    ├─► If retry_count >= 3
       │                    │   Set FAILED
       │                    │   Log error
       │                    │   Notify user
       │                    │
       ▼                    ▼
   ┌─────────────────────────────┐
   │  Store result or error msg  │
   │  Set status = DONE/FAILED   │
   └─────────────────────────────┘
```

**Backoff strategy:**
```
Attempt 1: Retry after 10s
Attempt 2: Retry after 30s
Attempt 3: Retry after 90s
Attempt 4: Retry after 300s (5 min)
Attempt 5: GIVE UP → Mark FAILED
```

---

## 8. Testing Pyramid (No GPU Required)

```
                       ▲
                      / \
                     /   \  E2E Tests (1-2)
                    /     \ • With real ComfyUI
                   /       \ • With real Ollama
                  ┌─────────┐
                 /           \  Integration Tests (5-10)
                /             \ • Mock ComfyUI & Ollama
               /               \ • Real DB, queue logic
              ┌───────────────┐
             /                 \  Unit Tests (30-50)
            /                   \ • Pure functions
           /                     \ • Config validation
          /                       \ • State transitions
         ┌─────────────────────────┐
         
         All unit tests run in < 5 seconds
         All in-process, no external services
         Using pytest + fixtures
```

**Example test hierarchy:**

```python
# Level 1: Unit (fastest, most)
def test_config_loading():
    # No I/O, pure data

# Level 2: Integration (slower, some)
def test_job_queue_state_transitions():
    # SQLite, in-memory or temp file

# Level 3: E2E (slowest, least)
def test_full_render_pipeline():
    # Real ComfyUI, real Ollama
    # Only run before commit
```

---

## 9. How to Add a New Workflow Type

```
Current workflows: "image", "image_to_3d", "animation"
Let's add: "animation_to_video"

Step 1: Create workflow file
  comfy/workflows/
  ├── image_api.json
  ├── image_to_3d_api.json
  ├── animation_api.json
  └── animation_to_video_api.json  ← NEW

Step 2: Create node map
  {
    "positive_text": "1",
    "negative_text": "2",
    "sampler": "3",
    "video_encoder": "4",
    "save_video": "5"
  }

Step 3: Add to job definitions
  class Job(BaseModel):
      workflow: Literal["image", "image_to_3d", "animation", "animation_to_video"]

Step 4: Add handler in orchestrator
  async def handle_animation_to_video_job(job: Job):
      workflow = load_workflow("animation_to_video")
      patched = patch_workflow(workflow, {
          "1": {"inputs": {"text": job.prompt}},
          "4": {"inputs": {"codec": "h264"}},
      })
      return await comfyui.submit(patched)

Step 5: Update config if new VRAM/time constraints
  animation_to_video_max_time: 3600  # 1 hour
  animation_to_video_vram: 7_000_000_000  # 7GB

Step 6: Test
  def test_animation_to_video_workflow():
      job = Job(..., workflow="animation_to_video")
      # Mock test
```

---

## 10. Deployment: Local → Docker → Cloud (Future)

```
Phase 1-2 (Dev)         Phase 3-4 (Hardened)      Phase 5+ (Scalable)
┌──────────────┐        ┌──────────────┐          ┌──────────────┐
│   Laptop     │        │   Workstation│          │  Cloud Infra │
│              │        │  + Docker    │          │  + API       │
│ Single       │   →    │              │     →    │              │
│ Python venv  │        │ Persistent   │          │ Auto-scale   │
│              │        │ volumes      │          │ Kubernetes   │
│ SQLite DB    │        │ Health logs  │          │ Managed DB   │
│              │        │ Monitoring   │          │ Cost tracking│
└──────────────┘        └──────────────┘          └──────────────┘
  │                       │                         │
  └─ Current ─────────────┴─────────────────────────┘
              (not needed yet)
```

**For now:** Keep it simple on your machine.
**After MVP:** Docker for reproducibility.
**Way later:** Only if you scale.

---

## Summary: Key Concepts

| Concept | Why It Matters | File/Component |
|---------|----------------|-----------------|
| **State Machine** | Jobs must be recoverable after crashes | `queue_manager.py` |
| **API Format JSON** | Automation requires clean data | `comfy/workflows/` |
| **Node Mapping** | ComfyUI IDs are unstable | `node_map.json` |
| **VRAM Lifecycle** | 8GB GTX 1080 is tight | `orchestrator/main.py` |
| **Backoff Strategy** | Transient errors need retries | `queue_manager.py` |
| **Structured Logging** | Reproduce any job from logs | `logger_config.py` |
| **Local-First Escalation** | Optional cloud, never required | `escalation.py` |
| **Seed Reproducibility** | Same inputs → same output | Workflow versioning |

---

**Next: Pick a component and start building!**
