---
name: refresh-project-agents-from-agent-docs
description: Refresh or create AGENTS.md for an existing repository by reading concrete repository signals, selecting the matching agent-docs modules and awesome files, proposing the AGENTS diff, and waiting for explicit Accept before writing.
---

# Refresh AGENTS.md From agent-docs

Use this skill when the codebase already exists and the goal is to create or sync `AGENTS.md` without refactoring the application itself.

## Workflow

1. Load the current `agent-docs` source of truth.
- Read `doc.md` and `awesome/index.md` at the project's pinned commit of `RevoTale/agent-docs`. Use a reviewed commit for first adoption or a requested update.
- Load always-on modules from `doc.md`.
- Fetch only the module docs and awesome files needed for matching and validation.
- Never use deprecated router aliases; resolve the canonical router file from `doc.md`.

2. Detect repository signals.
- Inspect concrete signals such as manifests, lockfiles, source extensions, framework folders, task runners, lint configs, and runtime or deploy configs.
- Detect app and service boundaries such as `frontend/`, `backend/`, `apps/*`, `services/*`, `packages/*`, or equivalent user-declared subprojects.
- Evaluate `load_when` conditions from `doc.md` against those signals for the root and each boundary.
- Resolve conflicting runtime signals using the routing rules in `doc.md`.
- If the repository is empty or signals are too weak to infer intent, switch to `init-project-from-agent-docs` and interview the user.
- If the user requests code or tooling changes beyond `AGENTS.md`, switch to `refactor-project-to-agent-docs`.

3. Propose the `AGENTS.md` selection.
- List the repository signals that justified each selected module for the root and each nested boundary.
- List selected awesome files by stack and capability for each boundary.
- Show the source commit, changes to the selected files and root and nested `AGENTS.md` links. Report migration gaps separately. Leave code, tooling and runtime unchanged.
- Explain that the nearest `AGENTS.md` applies to the active subtree while parent files stay additive.
- Preserve a repository-specific root `Overview` and valid `Local Details`.

4. Wait for explicit approval.
- Ask for explicit `Accept` before writing the snapshot or `AGENTS.md`.

5. Apply the refresh.
- Create the root or nested `AGENTS.md` files if they are missing.
- Follow “Project snapshot” in `doc.md`. Replace remote policy links with local paths relative to each `AGENTS.md`.
- Preserve shared constraints at the root and local commands, ownership notes and approved exceptions in the relevant subtree.
- Remove stale policy links that no longer match the repository or the current router.

6. Validate and report.
- Check local policy links against the exported files and compare the copy with the selected revision.
- Report the selected modules, awesome files, and repository signals used to choose them for the root and each nested boundary.
- Report which nested `AGENTS.md` files were created or updated and why.
- Report assumptions or ambiguities that still need user confirmation.
