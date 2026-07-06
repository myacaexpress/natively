# Claude Remote Handoff

This is the active project for the Natively/Cluely-style desktop AI assistant rewrite.

## Local project

- Folder: `/Users/shawnmilner/Documents/Codex/2026-07-06/can-you-create-a-folder-for/outputs/Natively-Cluely-AI-Assistant`
- Main local branch: `main`
- Remote repo: `https://github.com/myacaexpress/natively`
- SSH remote: `git@github.com:myacaexpress/natively.git`
- Current local work is committed and should be treated as the source of truth until it is pushed.

## Build context

- Electron + React + TypeScript desktop app.
- Local-first SQLite database through `better-sqlite3`; `sqlite-vec` loads opportunistically.
- Provider layer covers OpenAI-compatible providers, Anthropic, Gemini, Groq, Ollama, and custom gateways.
- Includes overlay/dashboard windows, screenshot capture, mic transcription/session mode, memory/RAG, provider settings, and a dev-only browser preview mock.
- Neon is scaffolded as optional sync metadata only. Do not require Neon for MVP local app behavior.

## Neon context

- Existing Neon project metadata:
  - Project name: `Pluely`
  - Project id: `wandering-frog-88271336`
  - Branch id: `br-tiny-bird-ajs1q9xj`
  - Database: `neondb`
  - Role: `neondb_owner`
  - Region: `aws-us-east-2`
- The connection string is in local `.env.local`.
- Do not paste, log, or commit `.env.local` or any database/API secrets.

## GitHub permission status

The GitHub repo exists, but local git push is currently blocked by account permissions:

```bash
git push -u origin main
# ERROR: Permission to myacaexpress/natively.git denied to smilner16735.
```

The local SSH identities authenticate as:

- `github.com` -> `smilner16735`
- `github.com-alynd` -> `shawn-alynd`
- `github.com-personal` -> `shawnmilner`

GitHub reports those accounts as read-only for `myacaexpress/natively`. The Codex GitHub connector has admin/write access and initialized the remote, but the machine SSH credentials cannot push yet.

To unblock normal push, grant write/admin access on `myacaexpress/natively` to the SSH-authenticated account Claude/Codex will use, or configure an HTTPS credential/token with repo write access. After permission is fixed, run:

```bash
cd /Users/shawnmilner/Documents/Codex/2026-07-06/can-you-create-a-folder-for/outputs/Natively-Cluely-AI-Assistant
git push -u origin main
```

## Claude/Fable instruction

Work from the local folder above. Do not reclone the remote as the canonical project until the full local tree has been pushed. Keep `.env.local` uncommitted. Use `npm run typecheck`, `npm run build`, and `npm run dev` for verification.
