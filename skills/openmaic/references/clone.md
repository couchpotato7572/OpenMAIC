# Clone Or Reuse Existing Repo

## Goal

Establish which OpenMAIC checkout will be used for setup and runtime actions.

## Procedure

1. Check whether OpenMAIC already exists locally.
2. Reuse the checkout selected by the user or the current OpenMAIC workspace; report its path. Ask only if multiple candidates make the choice ambiguous.
3. If no checkout exists and setup was requested, clone into the agreed workspace.
4. Install dependencies as part of authorized local setup.

## Recommended Path

- Recommended: reuse an existing checkout if it is already on the target branch.
- Otherwise: clone a fresh checkout from GitHub, then install dependencies.

## Commands

Clone:

```bash
git clone https://github.com/THU-MAIC/OpenMAIC.git
cd OpenMAIC
```

Install dependencies:

```bash
pnpm install
```

## Existing Work

Inspect the working tree before editing. Preserve unrelated changes; ask before overwriting files or switching branches in a way that would discard them. A dirty checkout alone does not require stopping.
