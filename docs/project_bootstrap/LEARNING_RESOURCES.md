# Learning Resources: ComfyUI, Claude API & MCP

This guide pairs with **PROJECT_ORGANIZATION_PLAN.md** and focuses on hands-on learning for the specific tools you need.

---

## 1. ComfyUI Fundamentals

### 1.1 Core Concepts

**ComfyUI** is a node-based image generation framework. Think of it as:
- A graph of operation nodes
- Each node has inputs (text, images, settings) and outputs
- Nodes are executed in dependency order
- Results are stored and viewable via web UI or API

### Key Workflow Documents
- **UI Format** (`.json`): Contains layout data, node positions. ❌ Don't use for automation.
- **API Format** (`.json`): Clean JSON without UI clutter. ✅ Use for automation.

### 1.2 Export a Workflow in API Format

**In ComfyUI UI:**
1. Create your workflow (add nodes, connect them)
2. `File` → `Export (API)` → saves `workflow_api.json`
3. This is what you'll version in Git and patch programmatically

**Example API workflow:**
```json
{
  "1": {
    "inputs": {
      "text": "a red car"
    },
    "class_type": "CLIPTextEncode(Positive)"
  },
  "2": {
    "inputs": {
      "clip": ["4", 1],
      "text": "blurry, low quality"
    },
    "class_type": "CLIPTextEncode(Negative)"
  },
  "3": {
    "inputs": {
      "seed": 42,
      "steps": 20,
      "cfg": 7.5,
      "sampler_name": "euler",
      "scheduler": "normal",
      "denoise": 1.0,
      "model": ["4", 0],
      "positive": ["1", 0],
      "negative": ["2", 0],
      "latent_image": ["5", 0]
    },
    "class_type": "KSampler"
  },
  "4": {
    "inputs": {
      "ckpt_name": "flux_dev.safetensors"
    },
    "class_type": "CheckpointLoaderSimple"
  },
  "5": {
    "inputs": {
      "width": 1024,
      "height": 1024,
      "batch_size": 1
    },
    "class_type": "EmptyLatentImage"
  },
  "6": {
    "inputs": {
      "samples": ["3", 0],
      "vae": ["4", 2]
    },
    "class_type": "VAEDecode"
  },
  "7": {
    "inputs": {
      "filename_prefix": "ComfyUI",
      "images": ["6", 0]
    },
    "class_type": "SaveImage"
  }
}
```

**Node IDs are numeric strings** (not stable across edits). Store a human-readable mapping:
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

### 1.3 Hands-On: First Workflow

**Goal:** Get one working image workflow and export it.

1. Launch ComfyUI
2. Add nodes:
   - `Loaders` → `Load Checkpoint` (pick a small model, e.g., SDXL)
   - `Conditioning` → `CLIP Text Encode (Positive)` → input "a beautiful landscape"
   - `Conditioning` → `CLIP Text Encode (Negative)` → input "blurry, bad quality"
   - `Latent` → `Empty Latent Image` → 512×512
   - `Sampling` → `KSampler` → connect everything
   - `Latent` → `VAE Decode` → connect sampler output
   - `Image` → `Save Image` → connect decoded latent
3. `File` → `Export (API)` → save as `image_workflow_api.json`
4. **Don't modify ComfyUI files.** Just use the API.

### 1.4 ComfyUI REST API Cheat Sheet

```python
import aiohttp

class ComfyUIClient:
    def __init__(self, server_url="http://localhost:8188"):
        self.server = server_url
    
    async def submit_job(self, workflow_dict):
        """Submit workflow and get prompt ID"""
        async with aiohttp.ClientSession() as session:
            async with session.post(
                f"{self.server}/prompt",
                json={"prompt": workflow_dict}
            ) as resp:
                return await resp.json()
        # Returns: {"prompt_id": "abc123"}
    
    async def get_history(self, prompt_id):
        """Poll job status"""
        async with aiohttp.ClientSession() as session:
            async with session.get(
                f"{self.server}/history/{prompt_id}"
            ) as resp:
                return await resp.json()
        # Returns: {prompt_id: {"outputs": {...}, "status": {...}}}
    
    async def get_image(self, filename, subfolder, type_):
        """Download output image"""
        # URL: /view?filename=abc.png&subfolder=images&type=output
        url = f"{self.server}/view?filename={filename}&subfolder={subfolder}&type={type_}"
        return url  # Stream this in your orchestrator
```

### 1.5 Common Pitfalls

| Pitfall | Why It Matters | Solution |
|---------|----------------|----------|
| Node IDs are unstable | Workflow edits renumber nodes → patch breaks | Use `node_map.json`, validate at startup |
| Two large models in memory | OOM crash on 8 GB GTX 1080 | Unload LLM before GPU work, serialize jobs |
| `/prompt` ≠ result | API returns ID, not result | Poll `/history/{prompt_id}` in a loop |
| Missing models silently fail | Job hangs or returns empty output | Validate model paths at startup |
| UI vs. API JSON formats | UI JSON has layout garbage | Always export with `File → Export (API)` |

---

## 2. Claude API & Escalation

### 2.1 Setup: Get Your API Key

1. Go to: https://console.anthropic.com/
2. Create account & billing (or use existing)
3. Generate an API key
4. Store in `.env`: `ANTHROPIC_API_KEY=sk-ant-...`

### 2.2 Basic Claude API Usage

```python
import anthropic
from typing import Optional

client = anthropic.Anthropic()  # Reads ANTHROPIC_API_KEY from env

# Simple message
response = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Write a prompt for a beautiful sunset landscape image."}
    ]
)

print(response.content[0].text)
# Output: "A serene sunset over rolling hills, warm golden light...
```

### 2.3 Prompt Engineering for Your Pipeline

**Three use cases:**

#### A. Planning: "What workflow should I run?"
```python
def plan_job(user_goal: str, local_llm_response: str) -> dict:
    """
    Given user goal and local LLM's first attempt, 
    escalate to Claude for refinement.
    """
    response = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=500,
        messages=[
            {
                "role": "user",
                "content": f"""
                User goal: {user_goal}
                
                Local LLM's plan:
                {local_llm_response}
                
                Review and refine this plan. Output only the refined plan in JSON:
                {{
                    "workflow": "image" or "image_to_3d" or "animation",
                    "prompt": "detailed image prompt",
                    "seed": 42,
                    "model": "flux.2.klein" or "sdxl",
                    "confidence": 0.95
                }}
                """
            }
        ]
    )
    return response.content[0].text
```

#### B. Prompting: "Write a good prompt for this goal"
```python
def refine_prompt(goal: str) -> str:
    """Generate a detailed image prompt from a goal."""
    response = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=200,
        messages=[
            {
                "role": "user",
                "content": f"""
                Write a detailed, vivid image generation prompt for: {goal}
                
                Be specific about:
                - Composition and framing
                - Lighting and mood
                - Colors and textures
                - Any specific style or artist reference
                
                Output only the prompt, no explanations.
                """
            }
        ]
    )
    return response.content[0].text
```

#### C. Review: "Is this output good?"
```python
def review_output(image_prompt: str, actual_output_path: str) -> dict:
    """
    Review generated image against prompt.
    Requires vision capability (Claude 3.5 Sonnet).
    """
    import base64
    
    # Read image and encode to base64
    with open(actual_output_path, "rb") as f:
        image_data = base64.standard_b64encode(f.read()).decode("utf-8")
    
    response = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=300,
        messages=[
            {
                "role": "user",
                "content": [
                    {
                        "type": "text",
                        "text": f"Does this image match the prompt?\n\nPrompt: {image_prompt}"
                    },
                    {
                        "type": "image",
                        "source": {
                            "type": "base64",
                            "media_type": "image/png",
                            "data": image_data
                        }
                    },
                    {
                        "type": "text",
                        "text": "Rate match (0-10) and suggest improvements."
                    }
                ]
            }
        ]
    )
    return {
        "review": response.content[0].text,
        "timestamp": datetime.now().isoformat()
    }
```

### 2.4 Cost Tracking

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class APIUsage:
    input_tokens: int
    output_tokens: int
    model: str
    
    def cost_usd(self) -> float:
        """Calculate cost for Claude 3.5 Sonnet (Nov 2024 pricing)."""
        # Pricing: input $3/MTok, output $15/MTok
        input_cost = (self.input_tokens / 1_000_000) * 3.0
        output_cost = (self.output_tokens / 1_000_000) * 15.0
        return input_cost + output_cost

def track_claude_call(response):
    """Extract usage from Claude response."""
    usage = APIUsage(
        input_tokens=response.usage.input_tokens,
        output_tokens=response.usage.output_tokens,
        model="claude-3-5-sonnet-20241022"
    )
    cost = usage.cost_usd()
    print(f"Cost: ${cost:.4f} ({usage.input_tokens} in, {usage.output_tokens} out)")
    return usage
```

### 2.5 Escalation Policy

**When to call Claude (not local LLM):**

```python
def should_escalate(task_type: str, local_confidence: float, budget_usd: float) -> bool:
    """
    Decide whether to escalate to Claude.
    
    Thresholds:
    - Planning: escalate if confidence < 0.7
    - Prompting: escalate if complexity > "medium"
    - Review: escalate if quality concern detected
    """
    escalation_thresholds = {
        "planning": 0.7,
        "prompting": 0.5,
        "review": 0.6
    }
    
    threshold = escalation_thresholds.get(task_type, 0.5)
    daily_cost_so_far = 0.50  # Track this in your orchestrator
    
    if budget_usd - daily_cost_so_far < 0.10:
        return False  # Hit budget cap
    
    return local_confidence < threshold
```

### 2.6 Hands-On: First Claude Call

```bash
# 1. Set env var
export ANTHROPIC_API_KEY=sk-ant-...

# 2. Run Python
python3 << 'EOF'
import anthropic

client = anthropic.Anthropic()

msg = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=100,
    messages=[
        {"role": "user", "content": "Say hello briefly."}
    ]
)

print(msg.content[0].text)
print(f"\nTokens: {msg.usage.input_tokens} in, {msg.usage.output_tokens} out")
EOF
```

---

## 3. Ollama: Local LLM Basics

### 3.1 Install & Run

```bash
# Download from https://ollama.ai/
# Or on Linux:
curl -fsSL https://ollama.ai/install.sh | sh

# Start server (runs on localhost:11434)
ollama serve

# In another terminal, pull a small model
ollama pull qwen2.5:7b  # ~4.7 GB, faster
# or
ollama pull qwen2.5:14b  # ~8.9 GB, better quality
```

### 3.2 Simple Query

```python
import requests
import json

def query_ollama(prompt: str, model: str = "qwen2.5:7b") -> str:
    """Send prompt to local Ollama."""
    response = requests.post(
        "http://localhost:11434/api/generate",
        json={
            "model": model,
            "prompt": prompt,
            "stream": False  # Wait for full response
        }
    )
    return response.json()["response"]

# Test it
output = query_ollama("Write a 1-line image prompt for a sunset.")
print(output)
```

### 3.3 Integrating with Orchestrator

```python
import asyncio
from typing import Optional

class LocalLLMClient:
    def __init__(self, server_url: str = "http://localhost:11434", model: str = "qwen2.5:7b"):
        self.server = server_url
        self.model = model
    
    async def plan(self, user_goal: str) -> dict:
        """Local LLM plans the job."""
        prompt = f"User wants: {user_goal}\n\nWhat workflow should run? Output JSON: {{\"workflow\": \"...\", \"prompt\": \"...\"}}"
        response = query_ollama(prompt, self.model)
        # Parse JSON from response
        return json.loads(response)
    
    async def refine_prompt(self, goal: str) -> str:
        """Local LLM writes a detailed image prompt."""
        prompt = f"Write a detailed, vivid image prompt for: {goal}"
        return query_ollama(prompt, self.model)
    
    async def is_ready(self) -> bool:
        """Health check: Is Ollama responding?"""
        try:
            response = requests.get(f"{self.server}/api/tags", timeout=5)
            return response.status_code == 200
        except:
            return False
```

### 3.4 VRAM & Performance Notes

| Model | Size | VRAM | Speed | Quality |
|-------|------|------|-------|---------|
| Qwen 2.5 7B | 4.7 GB | ~6 GB (RAM) | Fast | Good |
| Qwen 2.5 14B | 8.9 GB | ~12 GB (RAM) | Slower | Better |
| Llama 2 7B | 3.8 GB | ~5 GB (RAM) | Fast | Okay |

**Strategy:** Run LLM in system RAM, offload to disk if needed. Load/unload before GPU work.

---

## 4. MCP: Model Context Protocol Basics

### 4.1 What is MCP?

MCP is a **protocol for tools and resources** that Claude (or other LLMs) can use autonomously.

**Example:** Claude calls a tool like:
- `get_blender_scene()` → Claude sees current Blender viewport
- `modify_blender_object(name="cube", scale=2.0)` → Claude changes object
- `render_blender()` → Claude renders the scene

**Benefit:** Claude becomes an agent that can control Blender, Rhino, or other software.

### 4.2 MCP Architecture

```
┌──────────────┐
│   Claude     │  (via API)
└──────┬───────┘
       │ (MCP protocol over stdio or HTTP)
       │
┌──────▼────────────────────────────────┐
│   MCP Server (you write this)         │
│  - Tool definitions                   │
│  - Resource definitions               │
│  - Sampling endpoints                 │
└──────┬────────────────────────────────┘
       │
  ┌────┴─────────────────────────────┐
  │   Your Application               │
  │  - Blender API calls             │
  │  - Rhino.Compute requests        │
  │  - File I/O, etc.                │
  └────────────────────────────────────┘
```

### 4.3 Simple MCP Server Example

```python
from mcp.server import Server, Tool, Resource
from mcp.types import TextContent
import json

server = Server("my-design-tools")

# Define a tool Claude can call
@server.tool()
def render_scene(format: str = "png") -> str:
    """Render the current scene."""
    # Call Blender or Rhino
    result = run_blender_command(f"bpy.ops.render.render(write_still=True)")
    return f"Rendered to output.{format}"

@server.tool()
def modify_object(name: str, scale: float) -> str:
    """Scale an object by name."""
    result = run_blender_command(f"bpy.data.objects['{name}'].scale = ({scale}, {scale}, {scale})")
    return f"Scaled {name} by {scale}x"

@server.resource()
def get_scene_description() -> str:
    """Return current scene state."""
    objects = run_blender_command("list(bpy.data.objects)")
    return json.dumps({"objects": objects})

# Claude can now:
# 1. See scene with get_scene_description()
# 2. Call modify_object(name="cube", scale=2.0)
# 3. Call render_scene(format="png")
```

### 4.4 Calling MCP from Claude

```python
def use_design_tools_with_claude(user_request: str):
    """
    Claude sees design tools and can use them autonomously.
    """
    mcp_server_url = "http://localhost:9000"  # Your MCP server
    
    response = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=4096,
        tools=[
            {
                "type": "mcp_server",
                "mcp_server_url": mcp_server_url,
                "tools": [
                    {
                        "name": "modify_object",
                        "description": "Scale or transform an object",
                        "input_schema": {
                            "type": "object",
                            "properties": {
                                "name": {"type": "string"},
                                "scale": {"type": "number"}
                            }
                        }
                    },
                    {
                        "name": "render_scene",
                        "description": "Render current scene",
                        "input_schema": {"type": "object", "properties": {}}
                    }
                ]
            }
        ],
        messages=[
            {
                "role": "user",
                "content": user_request
            }
        ]
    )
    
    # Claude can now autonomously call tools and iterate
    return response
```

### 4.5 When to Use MCP

**Good fit:**
- Interactive design workflows ("Claude, make this cube bigger and render")
- Automated iteration ("Generate 10 variations of this model")
- Design review ("Does this model match the brief?")

**Not ideal:**
- Batch rendering (use orchestrator queue instead)
- Simple one-way calls (direct Blender API is simpler)

### 4.6 Hands-On: MCP Learning Path

**Phase 6+ (after core pipeline works):**
1. Read MCP spec: https://modelcontextprotocol.io/
2. Build a simple MCP server for Blender
3. Test: "Claude, render a scene"
4. Extend: Add more tools gradually

---

## 5. Practical Mini-Projects

### Project A: "Call Claude from Python" (30 min)
```bash
# 1. Install SDK
pip install anthropic

# 2. Set API key
export ANTHROPIC_API_KEY=sk-ant-...

# 3. Run this script
python3 << 'EOF'
import anthropic

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=200,
    messages=[{"role": "user", "content": "Name 3 famous paintings."}]
)
print(response.content[0].text)
EOF
```

**Output:** You've successfully called Claude. ✅

---

### Project B: "Export & Patch a ComfyUI Workflow" (1 hour)
1. Launch ComfyUI UI
2. Build a simple text-to-image workflow
3. `File → Export (API)` → save `workflow.json`
4. Write Python to load and patch it:

```python
import json

# Load workflow
with open("workflow.json") as f:
    workflow = json.load(f)

# Create node map
node_map = {
    "prompt_text": "1",
    "sampler": "3",
    "save_image": "7"
}

# Patch inputs
workflow[node_map["prompt_text"]]["inputs"]["text"] = "a blue elephant"
workflow[node_map["sampler"]]["inputs"]["seed"] = 999

# Save patched version
with open("workflow_patched.json", "w") as f:
    json.dump(workflow, f)

print("✅ Workflow patched!")
```

**Output:** You can now automate workflow changes. ✅

---

### Project C: "Build a Simple Job Queue" (2 hours)
```python
import sqlite3
from datetime import datetime
from enum import Enum
from dataclasses import dataclass

class JobStatus(str, Enum):
    PENDING = "pending"
    RUNNING = "running"
    DONE = "done"
    FAILED = "failed"

@dataclass
class Job:
    id: str
    workflow: str
    prompt: str
    seed: int
    status: JobStatus = JobStatus.PENDING

class JobQueue:
    def __init__(self, db_path: str = "jobs.db"):
        self.db = sqlite3.connect(db_path)
        self._init_db()
    
    def _init_db(self):
        self.db.execute("""
            CREATE TABLE IF NOT EXISTS jobs (
                id TEXT PRIMARY KEY,
                workflow TEXT,
                prompt TEXT,
                seed INTEGER,
                status TEXT,
                created_at TEXT,
                updated_at TEXT
            )
        """)
        self.db.commit()
    
    def add_job(self, job: Job):
        now = datetime.now().isoformat()
        self.db.execute(
            "INSERT INTO jobs VALUES (?, ?, ?, ?, ?, ?, ?)",
            (job.id, job.workflow, job.prompt, job.seed, job.status.value, now, now)
        )
        self.db.commit()
    
    def get_pending(self) -> list[Job]:
        cursor = self.db.execute(
            "SELECT * FROM jobs WHERE status = ? ORDER BY created_at",
            (JobStatus.PENDING.value,)
        )
        return [Job(*row[:-2], JobStatus(row[-3])) for row in cursor.fetchall()]
    
    def update_status(self, job_id: str, new_status: JobStatus):
        now = datetime.now().isoformat()
        self.db.execute(
            "UPDATE jobs SET status = ?, updated_at = ? WHERE id = ?",
            (new_status.value, now, job_id)
        )
        self.db.commit()

# Test it
queue = JobQueue()
job = Job("job_001", "image_workflow", "a red car", seed=42)
queue.add_job(job)
print(queue.get_pending())  # [Job(...)]
queue.update_status("job_001", JobStatus.RUNNING)
print(queue.get_pending())  # []
```

**Output:** You have a persistent job queue. ✅

---

## 6. Quick Reference: APIs & Endpoints

### ComfyUI
| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/prompt` | POST | Submit job, get prompt_id |
| `/history/{prompt_id}` | GET | Poll job status & outputs |
| `/view` | GET | Download output file |
| `/system` | GET | Server info |

### Claude API
| Method | Purpose |
|--------|---------|
| `client.messages.create(...)` | Send message, get response |
| `response.content[0].text` | Extract text |
| `response.usage` | Get token counts |

### Ollama
| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/generate` | POST | Synchronous generation |
| `/api/chat` | POST | Chat mode |
| `/api/pull` | POST | Download model |
| `/api/tags` | GET | List models |

---

## 7. Troubleshooting Common Issues

### "ComfyUI returns empty output"
- ✅ Check model files exist in `models/` folder
- ✅ Verify node IDs match your node_map.json
- ✅ Test workflow manually in UI first

### "Claude API rate limited"
- ✅ Add exponential backoff to your escalation client
- ✅ Track usage; cap daily cost explicitly
- ✅ Prioritize local LLM for routine work

### "Ollama slow or hangs"
- ✅ Check system RAM (not just VRAM)
- ✅ Restart: `killall ollama && ollama serve`
- ✅ Reduce model size (Qwen 7B vs. 14B)

### "VRAM exhausted during job"
- ✅ Unload LLM: `ollama rm qwen2.5` or restart Ollama
- ✅ Reduce ComfyUI batch size
- ✅ Use GGUF quantized models (smaller)
- ✅ Enable CPU offloading in ComfyUI

---

## 8. Recommended Reading Order

1. **ComfyUI**: Start with hands-on (export a workflow)
2. **Python basics**: Async, Pydantic, pytest
3. **Claude API**: First simple call, then advanced prompting
4. **Orchestration**: Build queue & scheduler
5. **Ollama**: Local LLM for planning
6. **MCP**: After everything else works

---

## End-to-End Learning Example

**Day 1-2:**
- [ ] Install ComfyUI, export one workflow
- [ ] Read ComfyUI REST API docs
- [ ] Run Project A (Claude hello world)
- [ ] Run Project B (patch workflow)

**Day 3-4:**
- [ ] Run Project C (job queue)
- [ ] Add Pydantic schemas for jobs
- [ ] Write 5 unit tests (mocked)

**Day 5+:**
- [ ] Build ComfyUI client wrapper
- [ ] Integrate Ollama
- [ ] Add Claude escalation
- [ ] Test end-to-end (without GPU)

**Week 2:**
- [ ] Run with real ComfyUI instance
- [ ] Profile VRAM usage
- [ ] Add health checks & watchdog
- [ ] Deploy with Docker

---

**Next: Pick one mini-project and start. Reply with questions!**
