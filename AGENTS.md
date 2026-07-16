# OpenMontage

**MANDATORY: Read `AGENT_GUIDE.md` before responding to ANY user message.**

Do not act on the user's request until you have read AGENT_GUIDE.md.
It contains routing rules that determine your first action based on what the user asked.
Skipping it WILL cause you to take the wrong action.

There are no instructions in this file. All instructions are in AGENT_GUIDE.md.

## Cursor Cloud specific instructions

Environment/run notes for cloud agents (the update script already installed dependencies on startup). For product behavior, still read `AGENT_GUIDE.md` first.

- **Python runs from `.venv`.** Use `.venv/bin/python` (or activate with `source .venv/bin/activate`). The `Makefile` auto-detects `.venv`, so `make lint`, `make test`, `make test-contracts`, `make preflight`, and `make demo` work as documented once `.venv` exists.
- **No API keys required for core dev.** `.env` is created from `.env.example` with empty keys. All three composition runtimes (FFmpeg, Remotion, HyperFrames) and the zero-key demo path work without any keys. Add keys to `.env` only to unlock cloud providers.
- **Hello-world / smoke render:** `.venv/bin/python render_demo.py world-in-numbers` renders a real MP4 to `projects/demos/renders/` via the Remotion engine (Remotion downloads its own headless Chromium on first render — allow ~30-60s). `render_demo.py --list` shows all zero-key demos. `projects/` is gitignored.
- **HyperFrames `/dev/shm` caveat:** `make hyperframes-doctor` reports the runtime available, but flags `/dev/shm` at 64 MB (Chrome wants ≥256 MB). Remotion demos render fine regardless; if a HyperFrames (HTML/GSAP) render fails with a Chrome crash, the small shared-memory segment is the likely cause.
- **Tests:** `.venv/bin/python -m pytest tests/` runs the full suite (contract + tool + qa) with no keys; a handful skip when optional/GPU deps are absent. `make test-contracts` runs only the schema/contract tests.
