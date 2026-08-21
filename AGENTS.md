# Overview

Reimplementation of [hkproj/torchfeather](https://github.com/hkproj/torchfeather) from first principles, following [Building a distributed training framework from first principles](https://www.youtube.com/watch?v=XoGvCBRnwLs). This repo also holds notes and blogs along the way. Use the original as a reference, not as code to copy.

## Key tools

- **Python:** `uv` only. Sync with `uv sync`, run with `uv run …`. Never `pip` or system `python`.
- **Env:** `.venv` at the repo root, created by `uv sync`. Pin the interpreter with `.python-version`.
- **GitHub CLI:** `gh` (this repo's `.envrc` points at the `garg-aayush` config).

## Runtime

Develop on a Mac. Default to CPU. MPS is fine for tiny local checks. Do not assume CUDA or multi-GPU. GPU / multi-node work will use [Modal](https://modal.com/) later; do not add Modal code or deps until then.

## Project structure

```
AGENTS.md
CLAUDE.md
Readme.md
pyproject.toml
uv.lock
docs/
  video_transcript.md
  notes/
  blogs/
```

## Commits

- Short present-tense messages that say why, not a file list.
- Never add `Co-Authored-By` or any trailer.

## Conventions

- Markdown for notes and blogs.
- Add deps to `pyproject.toml` when the code needs them, then `uv sync`.
- Keep secrets in `.env` (gitignored).
