# Getting Started: First Week Action Plan

This guide gets you coding by end of **Day 1**, ready for Phase 1 by **Day 2**.

---

## Hour 0–1: Environment Setup (Windows/MacOS/Linux)

### A. Clone or Create Your Repo

```bash
# If starting fresh:
mkdir ai_design && cd ai_design
git init
git config user.name "Your Name"
git config user.email "your.email@example.com"

# If cloning from GitHub:
git clone https://github.com/Vaellicus/ai_design.git
cd ai_design
```

### B. Python 3.11+ Setup

**Windows:**
```bash
# Install Python 3.11+ from python.org or Windows Store
python --version  # Should be 3.11+

# Create virtual environment
python -m venv venv
venv\Scripts\activate

# Verify pip
pip --version
```

**macOS/Linux:**
```bash
# Check Python version
python3 --version  # Should be 3.11+

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Verify pip
pip --version
```

### C. Install Core Dependencies (Phase 1)

```bash
# While activated (see above), install:
pip install --upgrade pip setuptools wheel

# Core dependencies (Phase 1)
pip install pydantic pytest pytest-asyncio pytest-mock structlog

# ComfyUI client & utilities (Phase 2)
pip install aiohttp requests pillow

# Claude & Anthropic (Phase 3)
pip install anthropic

# Config management
pip install python-dotenv

# Save requirements
pip freeze > requirements.txt
```

### D. Create `.env.example`

```bash
# .env.example (commit to repo, NO SECRETS)
ANTHROPIC_API_KEY=sk-ant-...
OLLAMA_SERVER_URL=http://localhost:11434
COMFYUI_SERVER_URL=http://localhost:8188
LOG_LEVEL=INFO
DATABASE_PATH=./jobs.db
```

Then:
```bash
# Create actual .env (DO NOT COMMIT)
cp .env.example .env
# Edit .env and add real secrets
# Add to .gitignore:
echo ".env" >> .gitignore
echo "venv/" >> .gitignore
echo "__pycache__/" >> .gitignore
echo "*.pyc" >> .gitignore
echo "jobs.db" >> .gitignore
```

---

## Hour 1–2: Scaffold Project Structure

```bash
# Create directories
mkdir -p orchestrator/{tests,workflows,scripts}
mkdir -p comfy/workflows
mkdir -p docs
mkdir -p design_integration

# Create placeholder files
touch orchestrator/__init__.py
touch orchestrator/config.py
touch orchestrator/queue_manager.py
touch orchestrator/logger_config.py
touch orchestrator/main.py
touch orchestrator/tests/__init__.py
touch orchestrator/tests/test_queue.py
touch README.md
touch CONSTRAINTS.md
```

**Tree should look like:**
```
ai_design/
  ├── orchestrator/
  │   ├── __init__.py
  │   ├── config.py
  │   ├── queue_manager.py
  │   ├── logger_config.py
  │   ├── main.py
  │   ├── tests/
  │   │   ├── __init__.py
  │   │   └── test_queue.py
  │   └── scripts/
  ├── comfy/
  │   └── workflows/
  ├── docs/
  ├── .env.example
  ├── .gitignore
  ├── requirements.txt
  ├── pytest.ini
  ├── README.md
  └── CONSTRAINTS.md
```

### Create pytest.ini

```ini
[pytest]
testpaths = orchestrator/tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
asyncio_mode = auto
```

---

## Hour 2–3: First Code — Config Management

Create `orchestrator/config.py`:

```python
"""
Configuration management with Pydantic.
Loads from environment variables, with sensible defaults.
"""

from pydantic import Field, field_validator
from pydantic_settings import BaseSettings
from pathlib import Path
from typing import Optional


class Settings(BaseSettings):
    """Global settings loaded from .env or environment."""

    # Paths
    database_path: Path = Field(default=Path("./jobs.db"), description="SQLite database")
    output_dir: Path = Field(default=Path("./outputs"), description="Render outputs")
    workflows_dir: Path = Field(default=Path("./comfy/workflows"), description="ComfyUI workflows")

    # Servers
    comfyui_url: str = Field(default="http://localhost:8188", description="ComfyUI server")
    ollama_url: str = Field(default="http://localhost:11434", description="Ollama server")
    
    # LLM models
    local_model: str = Field(default="qwen2.5:7b", description="Ollama model name")
    
    # Claude API
    anthropic_api_key: Optional[str] = Field(default=None, description="Anthropic API key")
    escalation_budget_usd: float = Field(default=5.0, description="Daily escalation budget")
    
    # Logging
    log_level: str = Field(default="INFO")
    log_file: Path = Field(default=Path("./logs/orchestrator.log"))

    # Scheduling
    queue_poll_interval: int = Field(default=30, description="Seconds between queue checks")
    max_retries: int = Field(default=3, description="Job retry limit")

    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
        case_sensitive = False

    @field_validator("output_dir", "log_file", mode="before")
    @classmethod
    def ensure_parent_dirs(cls, v):
        """Create parent directories if they don't exist."""
        if isinstance(v, str):
            v = Path(v)
        if isinstance(v, Path):
            v.parent.mkdir(parents=True, exist_ok=True)
        return v

    def model_dump_safe(self) -> dict:
        """Dump settings without secrets."""
        data = self.model_dump()
        data["anthropic_api_key"] = "***REDACTED***"
        return data


# Global instance
settings = Settings()
```

### Test config.py

Create `orchestrator/tests/test_config.py`:

```python
"""Test configuration loading and validation."""

import pytest
from pathlib import Path
from orchestrator.config import Settings


def test_default_settings():
    """Test that defaults load."""
    settings = Settings()
    assert settings.database_path == Path("./jobs.db")
    assert settings.local_model == "qwen2.5:7b"
    assert settings.max_retries == 3


def test_env_override(monkeypatch):
    """Test that environment variables override defaults."""
    monkeypatch.setenv("DATABASE_PATH", "/tmp/test.db")
    monkeypatch.setenv("MAX_RETRIES", "5")
    
    settings = Settings()
    assert settings.database_path == Path("/tmp/test.db")
    assert settings.max_retries == 5


def test_model_dump_safe():
    """Test that secrets are redacted in dump."""
    settings = Settings(anthropic_api_key="sk-ant-secret123")
    safe = settings.model_dump_safe()
    assert safe["anthropic_api_key"] == "***REDACTED***"
    assert safe["local_model"] == "qwen2.5:7b"


def test_paths_created(tmp_path, monkeypatch):
    """Test that parent directories are created."""
    test_log = tmp_path / "logs" / "subdir" / "test.log"
    monkeypatch.setenv("LOG_FILE", str(test_log))
    
    settings = Settings()
    assert settings.log_file.parent.exists()
```

### Run the test

```bash
pytest orchestrator/tests/test_config.py -v
```

**Expected output:**
```
test_config.py::test_default_settings PASSED
test_config.py::test_env_override PASSED
test_config.py::test_model_dump_safe PASSED
test_config.py::test_paths_created PASSED
```

✅ You've written and passed your first tests!

---

## Hour 3–4: Logger Setup

Create `orchestrator/logger_config.py`:

```python
"""Structured logging configuration."""

import logging
import logging.handlers
from pathlib import Path
from typing import Optional
import structlog
from orchestrator.config import settings


def setup_logging() -> logging.Logger:
    """Configure structured logging with rotating file handler."""
    
    # Ensure log directory exists
    settings.log_file.parent.mkdir(parents=True, exist_ok=True)
    
    # Root logger
    logger = logging.getLogger("orchestrator")
    logger.setLevel(settings.log_level)
    
    # File handler with rotation
    file_handler = logging.handlers.RotatingFileHandler(
        settings.log_file,
        maxBytes=10 * 1024 * 1024,  # 10 MB
        backupCount=5
    )
    file_handler.setLevel(settings.log_level)
    
    # Console handler
    console_handler = logging.StreamHandler()
    console_handler.setLevel(settings.log_level)
    
    # Format: timestamp | level | logger | message | job_id
    formatter = logging.Formatter(
        "%(asctime)s | %(levelname)-8s | %(name)s | %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S"
    )
    file_handler.setFormatter(formatter)
    console_handler.setFormatter(formatter)
    
    logger.addHandler(file_handler)
    logger.addHandler(console_handler)
    
    # Structlog config
    structlog.configure(
        processors=[
            structlog.stdlib.filter_by_level,
            structlog.stdlib.add_logger_name,
            structlog.stdlib.add_log_level,
            structlog.stdlib.PositionalArgumentsFormatter(),
            structlog.processors.TimeStamper(fmt="iso"),
            structlog.processors.StackInfoRenderer(),
            structlog.processors.format_exc_info,
            structlog.dev.ConsoleRenderer()  # or JSONRenderer for production
        ],
        context_class=dict,
        logger_factory=structlog.stdlib.LoggerFactory(),
        cache_logger_on_first_use=True,
    )
    
    return logger


# Convenience function
def get_logger(name: str) -> structlog.BoundLogger:
    """Get a logger with bound context."""
    return structlog.get_logger(name)
```

**Use it in code:**

```python
from orchestrator.logger_config import setup_logging, get_logger

# In main.py:
logger = setup_logging()

log = get_logger("job_handler")
log.info("job_started", job_id="job_001", workflow="image")
log.warning("retry_attempt", job_id="job_001", attempt=2)
log.error("job_failed", job_id="job_001", reason="timeout")
```

---

## Hour 4–5: Job Queue

Create `orchestrator/queue_manager.py`:

```python
"""SQLite-based job queue with state management."""

import sqlite3
from dataclasses import dataclass, asdict
from datetime import datetime
from enum import Enum
from pathlib import Path
from typing import Optional, List
from orchestrator.config import settings
from orchestrator.logger_config import get_logger

log = get_logger("queue")


class JobStatus(str, Enum):
    """Job lifecycle states."""
    PENDING = "pending"
    RUNNING = "running"
    DONE = "done"
    FAILED = "failed"


@dataclass
class Job:
    """A single render job."""
    id: str
    workflow: str  # "image", "image_to_3d", "animation"
    prompt: str
    seed: int
    status: JobStatus = JobStatus.PENDING
    result_file: Optional[str] = None
    error_message: Optional[str] = None
    retry_count: int = 0
    created_at: Optional[str] = None
    updated_at: Optional[str] = None


class JobQueue:
    """Persistent job queue in SQLite."""

    def __init__(self, db_path: Path = settings.database_path):
        self.db_path = db_path
        self.db = sqlite3.connect(str(db_path), check_same_thread=False)
        self._init_db()

    def _init_db(self):
        """Create tables if they don't exist."""
        self.db.execute("""
            CREATE TABLE IF NOT EXISTS jobs (
                id TEXT PRIMARY KEY,
                workflow TEXT NOT NULL,
                prompt TEXT NOT NULL,
                seed INTEGER NOT NULL,
                status TEXT NOT NULL,
                result_file TEXT,
                error_message TEXT,
                retry_count INTEGER DEFAULT 0,
                created_at TEXT NOT NULL,
                updated_at TEXT NOT NULL
            )
        """)
        self.db.commit()

    def add_job(self, job: Job) -> None:
        """Add a new job to the queue."""
        now = datetime.now().isoformat()
        job.created_at = job.created_at or now
        job.updated_at = now
        
        self.db.execute("""
            INSERT INTO jobs VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """, (
            job.id, job.workflow, job.prompt, job.seed,
            job.status.value, job.result_file, job.error_message,
            job.retry_count, job.created_at, job.updated_at
        ))
        self.db.commit()
        log.info("job_added", job_id=job.id, workflow=job.workflow)

    def get_pending_jobs(self, limit: int = 10) -> List[Job]:
        """Get jobs ready to run."""
        rows = self.db.execute("""
            SELECT * FROM jobs 
            WHERE status = ? 
            ORDER BY created_at ASC 
            LIMIT ?
        """, (JobStatus.PENDING.value, limit)).fetchall()
        
        return [self._row_to_job(row) for row in rows]

    def update_status(self, job_id: str, new_status: JobStatus, 
                     error_msg: Optional[str] = None) -> None:
        """Update job status."""
        now = datetime.now().isoformat()
        self.db.execute("""
            UPDATE jobs 
            SET status = ?, updated_at = ?, error_message = ?
            WHERE id = ?
        """, (new_status.value, now, error_msg, job_id))
        self.db.commit()
        log.info("job_status_updated", job_id=job_id, status=new_status.value)

    def increment_retry(self, job_id: str) -> int:
        """Increment retry count, return new count."""
        row = self.db.execute("SELECT retry_count FROM jobs WHERE id = ?", (job_id,)).fetchone()
        if not row:
            return 0
        new_count = row[0] + 1
        self.db.execute("UPDATE jobs SET retry_count = ? WHERE id = ?", (new_count, job_id))
        self.db.commit()
        return new_count

    def _row_to_job(self, row) -> Job:
        """Convert database row to Job."""
        return Job(
            id=row[0],
            workflow=row[1],
            prompt=row[2],
            seed=row[3],
            status=JobStatus(row[4]),
            result_file=row[5],
            error_message=row[6],
            retry_count=row[7],
            created_at=row[8],
            updated_at=row[9]
        )

    def close(self):
        """Close database connection."""
        self.db.close()
```

### Test queue

Create `orchestrator/tests/test_queue.py`:

```python
"""Test job queue functionality."""

import pytest
import tempfile
from pathlib import Path
from orchestrator.queue_manager import JobQueue, Job, JobStatus


@pytest.fixture
def temp_db():
    """Temporary database for testing."""
    with tempfile.TemporaryDirectory() as tmpdir:
        db_path = Path(tmpdir) / "test.db"
        queue = JobQueue(db_path)
        yield queue
        queue.close()


def test_add_and_retrieve_job(temp_db):
    """Test adding and retrieving a job."""
    job = Job(id="test_001", workflow="image", prompt="a red car", seed=42)
    temp_db.add_job(job)
    
    pending = temp_db.get_pending_jobs()
    assert len(pending) == 1
    assert pending[0].id == "test_001"
    assert pending[0].status == JobStatus.PENDING


def test_job_status_update(temp_db):
    """Test updating job status."""
    job = Job(id="test_002", workflow="image", prompt="blue sky", seed=99)
    temp_db.add_job(job)
    
    temp_db.update_status("test_002", JobStatus.RUNNING)
    pending = temp_db.get_pending_jobs()
    assert len(pending) == 0  # No longer pending
    
    all_jobs = temp_db.db.execute("SELECT * FROM jobs").fetchall()
    assert all_jobs[0][4] == JobStatus.RUNNING.value


def test_retry_increment(temp_db):
    """Test retry counter."""
    job = Job(id="test_003", workflow="image", prompt="green", seed=1)
    temp_db.add_job(job)
    
    retry_count = temp_db.increment_retry("test_003")
    assert retry_count == 1
    
    retry_count = temp_db.increment_retry("test_003")
    assert retry_count == 2


def test_error_message_on_failure(temp_db):
    """Test storing error messages."""
    job = Job(id="test_004", workflow="image", prompt="test", seed=1)
    temp_db.add_job(job)
    
    error = "CUDA out of memory"
    temp_db.update_status("test_004", JobStatus.FAILED, error)
    
    all_jobs = temp_db.db.execute("SELECT error_message FROM jobs WHERE id = ?", 
                                   ("test_004",)).fetchone()
    assert all_jobs[0] == error
```

### Run tests

```bash
pytest orchestrator/tests/test_queue.py -v
```

**Expected:**
```
test_queue.py::test_add_and_retrieve_job PASSED
test_queue.py::test_job_status_update PASSED
test_queue.py::test_retry_increment PASSED
test_queue.py::test_error_message_on_failure PASSED
```

✅ You have a working job queue!

---

## Hour 5–6: First Commit

```bash
# Check what we've created
git status

# Add files
git add orchestrator/ .env.example requirements.txt pytest.ini README.md .gitignore

# Review
git diff --cached

# Commit
git commit -m "Phase 1: Config, logging, and job queue

- Pydantic config management with environment override
- Structured logging with rotation
- SQLite-backed job queue with state machine
- Full test coverage (no GPU required)
"
```

---

## Hour 6: Next Steps & Decisions

You've completed **Phase 1 foundation** (config → logging → queue).

### Before Day 2, Decide:

**A. Continue on your machine (recommended for learning)**
```bash
# Already done, keep going!
```

**B. Use Docker (if you want reproducible environment)**
```bash
# Optional; we'll add this in Phase 5
```

---

## End-of-Day Checklist

- [ ] Python 3.11+ installed and venv activated
- [ ] `requirements.txt` created with core dependencies
- [ ] `.env.example` and `.gitignore` set up
- [ ] `config.py` written and 4 tests passing
- [ ] `queue_manager.py` written and 4 tests passing
- [ ] `logger_config.py` written (logging works)
- [ ] Git initialized and first commit done
- [ ] Can run `pytest orchestrator/tests/ -v` ✅

---

## Hour 7–8 (Tomorrow): Phase 2 Kickoff

Once config + queue work, start Phase 2: **ComfyUI Client**

Tasks:
1. Export a real ComfyUI workflow in API format
2. Write workflow loader & patcher
3. Build ComfyUI HTTP client wrapper
4. Test with mocked responses

---

## Troubleshooting First Week

### "ModuleNotFoundError: No module named 'orchestrator'"

**Fix:** Make sure you're in the `ai_design/` directory and venv is activated.

```bash
cd ai_design
source venv/bin/activate  # or venv\Scripts\activate on Windows
python -c "import orchestrator; print('OK')"
```

### "pytest: command not found"

**Fix:** Install in venv and use the full path.

```bash
# Make sure venv is active
pip install pytest

# Run pytest
python -m pytest orchestrator/tests/ -v
```

### ".env file not found"

**Fix:** Create it from the example.

```bash
cp .env.example .env
# Edit .env with real values
```

---

**You're on track! Complete this by end of Day 1 and you'll be ready to build the orchestrator client on Day 2.**

Need help? Reply with any questions.
