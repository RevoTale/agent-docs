---
name: init-project-from-agent-docs
description: Interview-first workflow for new or near-empty repositories. Learn what the app should do, select the matching agent-docs modules and awesome capabilities, propose the initial architecture and AGENTS.md, and wait for explicit Accept before writing files.
---

# Initialize A Project From agent-docs

Use this skill when the repository is empty or early-stage and the user wants the initial architecture and `AGENTS.md` generated from product intent instead of existing code signals.

## Workflow

1. Run a short architecture interview.
- Ask only the questions needed to choose architecture: app purpose, whether the repository is single-app or multi-app, user-facing surfaces, runtime shape (`web app`, `API`, `worker`, `CLI`), data and storage, auth and identity, key integrations, deployment constraints, and any mandated technologies.
- If an answer is missing but a safe default exists, state the assumption explicitly instead of blocking.
- If the repository already has substantial code or tooling, switch to `refresh-project-agents-from-agent-docs` or `refactor-project-to-agent-docs`.

2. Load the current policy source of truth.
- Read `doc.md` and `awesome/index.md` at one reviewed commit of `RevoTale/agent-docs`.
- Load always-on modules from `doc.md`.
- Detect meaningful subproject boundaries such as `frontend/`, `backend/`, `apps/*`, `services/*`, `packages/*`, or user-declared app and service directories.
- Load stack modules whose `load_when` conditions match the interview answers or the signals for each subproject boundary.
- Load matching awesome files by stack and capability for the root and each nested subproject.
- Do not hardcode technology names when the router or awesome registry can decide them.

3. Propose the initial architecture before writing.
- Summarize the project brief in 3-6 bullets.
- Show the proposed repository topology, including whether nested `AGENTS.md` files are needed.
- Show selected modules and why they match for the root and each nested subproject.
- Show selected awesome capabilities and the required libraries they imply for each boundary.
- Show the source commit, selected files and local links for the root and nested `AGENTS.md` files.
- Explain that the nearest `AGENTS.md` applies to a subtree while parent files stay additive for shared rules.
- Call out assumptions, open questions, and non-default choices.

4. Wait for explicit approval.
- Ask for explicit `Accept` before writing the snapshot or `AGENTS.md`, or suggesting code scaffolding.
- If the user changes scope, revise the proposal and ask again.

5. Write the initial `AGENTS.md` files.
- Create a repository-specific root `Overview`.
- Follow “Project snapshot” in `doc.md` to copy the selection and link it locally. Apply the selected rules from the first implementation.
- Keep shared constraints at the root and local decisions and exceptions in the relevant subtree.
- Do not inline module policy text when links are sufficient.
- Do not copy awesome registry tables into the target `AGENTS.md`.

6. Validate and report.
- Check local policy links against the exported files and compare the copy with the selected revision.
- Report which root and nested `AGENTS.md` files were created and why those boundaries were chosen.
- Report which router, module, and awesome files were selected for each boundary.
- Report any assumptions that still need user confirmation.
