# Chat and Knowledge Persistence

## What GitHub can synchronize

GitHub can synchronize files committed to this repository, including:

- reviewed chat summaries;
- architecture decisions;
- constraints and operating procedures;
- prompts and prompt templates;
- troubleshooting notes;
- ComfyUI workflows and node maps;
- source code, tests, and scripts.

GitHub does not automatically synchronize the raw chat history stored by
VS Code or GitHub Copilot. Those sessions are product-managed state rather
than ordinary repository files.

## Project policy

1. Keep the raw transcript outside Git unless an explicit export is intentionally
   committed.
2. At the end of a meaningful conversation, extract only durable knowledge.
3. Update `PROJECT_DECISIONS.md` when a constraint or architectural choice is
   added or changed.
4. Update a runbook or troubleshooting document when a repeatable procedure or
   failure mode is learned.
5. Commit prompt templates and workflows only after reviewing them for secrets
   and environment-specific data.
6. Use GitHub Issues or Discussions for open questions and longer-running
   collaboration.

## What to preserve from a chat

Preserve:

- accepted decisions and their rationale;
- hardware and software constraints;
- reproducible commands;
- known-good configuration values that contain no secrets;
- workflow/model compatibility requirements;
- root causes and verified fixes;
- open questions and their GitHub Issue number.

Do not preserve:

- credentials, API keys, tokens, or private paths;
- irrelevant conversational text;
- transient Copilot/VS Code databases;
- generated images, model weights, and local caches;
- copied output that has not been reviewed for correctness.

## Recommended close-of-session workflow

```powershell
# Review the changes and remove any accidental secrets.
git --no-pager status
git --no-pager diff

# Stage reviewed knowledge and implementation artifacts.
git add docs .github
git commit -m "docs: record project chat decisions"
git push
```

Other machines receive the persisted knowledge after pulling or cloning the
repository. This does not recreate the original graphical chat session, but it
does preserve the information needed to continue the project consistently.
