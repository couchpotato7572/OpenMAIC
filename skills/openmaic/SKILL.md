---
name: openmaic
description: OpenMAIC assistant for setting up, generating, and extending OpenMAIC. Use when the user wants to use OpenMAIC, generate a multi-agent interactive classroom, or build on / extend / customize OpenMAIC and its @openmaic/* SDK (secondary development, 二开) — covers Live Demo or local setup, startup modes, provider keys, classroom generation, and secondary development (forking, providers/storage/themes, routes, or the renderer/editor).
metadata: { "openclaw": { "emoji": "🏫" } }
---

# OpenMAIC Skill

Help the user set up, generate with, or extend OpenMAIC in Codex, OpenClaw, or another skill-capable agent. Follow the host's tools, permissions, and the user's existing authorization. Read only the references needed for the selected workflow.

## Core Rules

- Move one phase at a time.
- Continue actions already authorized by the user, including routine setup and edits needed for the requested task. Ask only for missing choices, actions outside that scope, or destructive changes.
- Reuse a user-selected checkout and preserve unrelated local changes. Ask which checkout to use only when ambiguous.
- Do not assume the host agent's model, Codex sign-in, or API key will be reused by OpenMAIC.
- OpenMAIC classroom generation uses OpenMAIC's server-side model configuration (`openmaic.yml` and the model settings in the web app).
- This skill must not rely on any request-time model or provider overrides.
- Only that server-side configuration may control provider selection and defaults.
- Do not default to asking the user to paste API keys into chat.
- Prefer guiding the user to edit local config files themselves.
- Do not offer to write API keys into config files on the user's behalf.
- Once setup is complete and the user clearly asks to generate a classroom, do not ask for a second confirmation before submitting the generation job.
- A request to generate from a specified file authorizes reading and uploading that file to the selected OpenMAIC server. Confirm the destination if it is unclear; do not upload unrelated files.

## Host Setup And Optional Defaults

For installation, shell portability, and host configuration, read [references/agent-hosts.md](references/agent-hosts.md). Codex does not require OpenClaw or an OpenClaw config file.

Resolve optional defaults in this order: the user's explicit choices, environment variables (`OPENMAIC_ACCESS_CODE`, `OPENMAIC_REPO_DIR`, `OPENMAIC_URL`), then OpenClaw skill config **only when running in OpenClaw**. These variables are conventions of this skill, not OpenMAIC server configuration. Do not dump the environment or print credentials.

- `accessCode`: hosted Live Demo credential. Its presence defaults to Live Demo only when the user has not selected local mode or development.
- `repoDir`: local checkout; otherwise use the current workspace if it is OpenMAIC.
- `url`: self-hosted service URL; otherwise `http://localhost:3000`. Live Demo always uses `https://open.maic.chat`.

Never send a Live Demo credential to a self-hosted URL. Missing defaults are optional, not a setup error. Infer the mode from the user's request before asking.

## SOP Phases

### 0. Choose Mode

Honor an explicit local, hosted, or development request first. For extending/customizing OpenMAIC or consuming its SDK, load [references/extend.md](references/extend.md) even if an access code is available. Otherwise, if an access code is available and no mode was selected, announce that it was found (without showing it), load [references/live-demo.md](references/live-demo.md), and skip phases 1–4.

If the mode is still unclear, offer:

1. **Use the OpenMAIC Live Demo** (recommended for quick start) — The cloud edition: the version officially deployed and hosted by the OpenMAIC team at open.maic.chat. Requires an access code (starts with `sk-`). Get yours by signing in at https://open.maic.chat, clicking your account in the top-right corner, opening "访问码设置" (access code settings), and generating a code; then make it available using the host-specific setup in [references/agent-hosts.md](references/agent-hosts.md). No local setup needed.
2. **Run locally** — Clone the repo, configure provider keys, and run on your machine.
3. **Extend or build on OpenMAIC (二次开发)** — Fork the repo and customize the product, or consume the `@openmaic/*` SDK to build something new.

If the user chooses Live Demo mode, load [references/live-demo.md](references/live-demo.md) and skip phases 1–4.
If the user chooses local mode, proceed to phase 1 as usual.
If the user chooses to extend/build on OpenMAIC, load [references/extend.md](references/extend.md) and skip the setup/generation phases.

### 1. Clone Or Reuse Existing Repo

Load [references/clone.md](references/clone.md).

Use this when the user has not installed OpenMAIC yet or when you need to confirm which local checkout to use.

### 2. Choose Startup Mode

Load [references/startup-modes.md](references/startup-modes.md).

Use this after the repo location is confirmed. Honor a startup mode already requested; otherwise present the available modes and wait for the user's choice.

### 3. Configure Provider Keys

Load [references/provider-keys.md](references/provider-keys.md).

Use this before starting classroom generation. Recommend a provider path and tell the user exactly what to edit themselves (`openmaic.yml` and `.env.local`, or the model settings in the web app). If generation later fails due to provider/model/auth issues, return to this phase and direct the user to update the same configuration.

After the core LLM key is configured, ask the user if they want to enable optional features (web search, image generation, video generation, TTS). Each is a slot with its own provider — see the "Optional Features" section in provider-keys.md.

### 4. Start And Verify OpenMAIC

After the user has chosen a startup mode and configured keys, start OpenMAIC using the chosen method, then verify the service with `GET {url}/api/health`.

### 5. Generate A Classroom

Load [references/generate-flow.md](references/generate-flow.md).

Use this only after the service is healthy. Read and upload only the source files authorized for the selected server. If the user has already clearly asked to generate, do not ask for a second confirmation before submitting the generation job, and then follow the polling loop until it succeeds or fails (a failed job may be retried; see the generate flow). Only send the supported fields (`requirement`, `materialIds`) for generation requests; optional features follow the server's provider config. Uploads and the submission must resolve to the same owner: in anonymous-cookie mode reuse the same cookie jar on every request. For long-running jobs, prefer sparse polling and tell the user to check back later if the turn ends before completion.

## Response Style

- Keep each step short and explicit.
- Prefer 2-3 concrete options when the user must choose.
- Always include the recommended option first and explain why in one sentence.
- After a step completes, say what changed and what comes next.
- When returning a classroom link, place the raw absolute URL on its own line with no bold, markdown link syntax, code formatting, or tables.
