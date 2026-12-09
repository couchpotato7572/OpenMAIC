# Agent Hosts

## Codex Installation

Copy the entire `skills/openmaic` folder, including `references` and `agents`, into a Codex skill directory. For personal use, use `~/.agents/skills/openmaic`; for a single repository, use `<repo>/.agents/skills/openmaic`. The source folder alone is not automatically discovered in this repository's `skills/` directory.

From the OpenMAIC checkout, install for your user with either shell:

```bash
mkdir -p "$HOME/.agents/skills"
if [ -e "$HOME/.agents/skills/openmaic" ]; then
  echo 'OpenMAIC skill already exists; review it before replacing.' >&2
  exit 1
fi
cp -R skills/openmaic "$HOME/.agents/skills/openmaic"
```

```powershell
$skillParent = Join-Path $HOME '.agents/skills'
$skillTarget = Join-Path $skillParent 'openmaic'
if (Test-Path -LiteralPath $skillTarget) {
    throw 'OpenMAIC skill already exists; review it before replacing.'
}
New-Item -ItemType Directory -Force -Path $skillParent | Out-Null
Copy-Item -LiteralPath './skills/openmaic' -Destination $skillTarget -Recurse
```

Invoke it with `$openmaic`, for example: `Use $openmaic to set up this checkout locally.` Restart Codex if the skill does not appear. No MCP server or OpenClaw installation is required; the agent needs filesystem, shell, and HTTP access for the selected workflow. See the [Codex skill documentation](https://developers.openai.com/codex/skills/) for discovery locations.

## Codex Defaults And Credentials

Use the user's request and current workspace first. Optional environment variables inherited by the agent are:

| Variable | Meaning |
| --- | --- |
| `OPENMAIC_REPO_DIR` | Local OpenMAIC checkout |
| `OPENMAIC_URL` | Self-hosted server URL; defaults to `http://localhost:3000` |
| `OPENMAIC_ACCESS_CODE` | Hosted Live Demo bearer credential; sent only to `https://open.maic.chat` |

These are skill conventions, not new server environment variables. Do not add them to Codex's `config.toml` or interpret them as provider configuration. Codex authentication does not configure OpenMAIC's LLM provider.

For the hosted credential, use a secret-input tool if the host exposes one. Otherwise have the user set `OPENMAIC_ACCESS_CODE` privately in the environment before launching Codex, using their local secret manager or a hidden-input shell prompt. Do not ask for a literal key in chat, print it, or commit it. Do not assume a running desktop app inherits changes made in another terminal; restart it from the configured environment if needed. If the credential remains unavailable, stop authenticated requests and explain what is missing.

Local provider keys still belong in OpenMAIC's `.env.local` and `openmaic.yml`, as described in [provider-keys.md](provider-keys.md). A self-hosted `ACCESS_CODE` is a different credential: authenticate through the cookie flow in [generate-flow.md](generate-flow.md), rather than sending the Live Demo bearer token.

## OpenClaw Compatibility

When running in OpenClaw, retain support for `~/.openclaw/openclaw.json` at `skills.entries.openmaic.config`:

```json
{
  "accessCode": "<hosted-access-code>",
  "repoDir": "/path/to/OpenMAIC",
  "url": "http://localhost:3000"
}
```

Explicit user choices take priority, then the environment defaults above, then this host-specific config. Codex must not require, create, or search this file. Access codes remain secrets regardless of host.

## Shell And HTTP Portability

The reference commands use POSIX shell syntax. Adapt them to the active shell instead of assuming Bash is installed. On Windows PowerShell use `curl.exe` for curl flags (the `curl` alias can mean `Invoke-WebRequest`), or use `Invoke-RestMethod`. Replace backslash continuations and inline environment assignments with the shell's native forms. Preserve the same HTTP fields, authentication, and owner session when translating examples.

For anonymous/self-hosted generation, reuse one cookie jar with curl or one `WebRequestSession` with PowerShell across verification, upload, submission, polling, and cleanup. Keep credential headers in memory, use temporary cookie files outside the repository, and remove them after the flow. Never log access codes or cookie contents.
