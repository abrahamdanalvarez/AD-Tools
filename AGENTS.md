# Privora — project rules

Shared instructions for every AI coding agent (Claude Code, Codex, Cursor, Copilot, Gemini and others). `CLAUDE.md` imports this file; edit only this one.

Start every session by reading `docs/PROJECT_STATUS.md`. Detailed specs live in `docs/` and are read only when needed. These rules override all later instructions. **Privacy overrides features.**

## Project

Privora (by Abraham Dan Alvarez) is a free, no-account, privacy-first suite of PDF, image, AI, audio, video, document, developer, text, file and productivity tools.
Domain: https://tools.abrahamdan.com (never change it) · Parent: https://abrahamdan.com · Repo: `privora`
Taglines: "Powerful tools. Private by design." · "Your files. Your device. Your privacy." · "All the tools. None of the uploads."

**Naming:** the old names "AD Tools", "Abraham Dan Tools" and `ad-tools` always mean Privora / `privora`. Never reintroduce them.

## Architecture (non-negotiable)

- Fully static app. All file processing runs in the user's browser, on their CPU, GPU and RAM.
- No runtime backend, database, server-side processing, remote AI inference, paid or external processing APIs, or accounts. The production server needs no Node, Python, PHP, Docker, Redis, Express or FastAPI.
- `npm run build` → `dist/`. The contents of `dist/` must work when uploaded directly to `public_html/` (Ubuntu, Virtualmin, Apache, Cloudflare DNS, HTTPS).
- Node and build tools are for local development only.
- A tool that can't run fully in the browser is not published. Never present a placeholder as a working tool.

## Privacy (summary, full rules in `docs/PRIVACY.md`)

- Never transmit or persist user files, outputs, file names, paths, or hashes, content, media, extracted text or OCR output, passwords, API keys, clipboard contents, or other sensitive input.
- Memory and in-memory WASM file systems are OK. Public assets, models, fonts and WASM may be cached.
- Local storage is only for theme, language and favourite tool IDs.
- Analytics is off by default. It may only send approved events, never content.

## Stack

React, TypeScript, Vite, Tailwind, shadcn/ui, Lucide, WASM, Web Workers, WebGPU, ONNX Runtime Web, browser APIs. Tests: Vitest, Playwright. Keep an adopted upstream's architecture where practical.

## Working rules

- Inspect before modifying. Preserve user changes and unrelated files.
- Reuse proven open source. Verify licences and AI model redistribution rights. Keep upstream notices (`docs/LICENCES.md`).
- No unnecessary dependencies. Must stay maintainable by one developer.
- Never fabricate test results. Record real output in `PROJECT_STATUS.md`.
- No destructive git operations. Never push, deploy, or rename the repo without permission.
- Log decisions in `docs/DECISIONS.md`. Update `PROJECT_STATUS.md` at the end of each session.
- Finish the current phase, report, and stop. Never start the next phase automatically.

## Git hygiene (local)

- `AGENTS.md` (shared rules) and `CLAUDE.md` (imports it) are tracked so any machine or agent gets the same context. Keep project knowledge in them or in `docs/`, never only in a tool's private memory.
- Other AI and agent tooling (`.claude/`, `vault/`, `.mcp.json`, `graphify-out/`, …) is excluded via `.git/info/exclude`. Never stage it.
- Commit messages: a plain, human sentence-case subject, with no `feat:`/`chore:` prefixes and no AI trailers. Commit only when asked.

## SOP: change summary (every update)

After every update or change, end the reply with a change summary inside one fenced `markdown` code block, so it can be copied as is. Use this shape:

~~~markdown
## <Short title of the update>

**What changed**
- <file or area>: <what changed>

**Why**
<one or two sentences>

**Checks**
- <command run and its real result, or "Not run">

**Commit message**
<plain sentence-case subject>
~~~

Cover only tracked files. Report real check results only; say "Not run" when nothing was run.

## Docs map

`PROJECT_STATUS.md` status · `ROADMAP.md` phases · `ARCHITECTURE.md` design and hosting · `PRIVACY.md` privacy and analytics · `LICENCES.md` licences · `DECISIONS.md` decision log · `BRANDING.md` identity, tokens, copy, SEO
