# RevoTale Agent Docs

[RevoTale](https://revotale.com) projects [keep the rules they use](#use-the-standard-in-a-project)
in Git. People and coding agents follow the same local links from the project's
`AGENTS.md`. Changes here take effect in a project only when it updates its copy.

## Repository Layout

- `AGENTS.md`: repository-level policy contract.
- `doc.md`: canonical module registry, routing logic, and merge contract.
- `awesome/index.md`: entrypoint for enforced utility/library choices by stack or capability.
- `awesome/<name>.md`: stack-specific or capability-specific enforced utility/library lists.
- `shared/<rule-name>.md`: reusable cross-stack rulesets referenced by modules.
- `modules/common/doc.md`: always-loaded baseline module.
- `modules/backups/doc.md`: conditional encrypted backup and recovery policy for persistent services.
- `modules/<stack>/doc.md`: stack-specific modules.
- [Docker Compose examples](examples/compose/index.md) include the preferred imgproxy configurations for Dev Containers.
- `skills/<skill-name>/SKILL.md`: operational skills for greenfield init, AGENTS refresh, and guided refactors.

## Nested AGENTS.md

Target repositories may use a root `AGENTS.md` plus nested `AGENTS.md` files when different subprojects need more specific stack rules.

Example:

```text
<repo-root>/
  AGENTS.md
  frontend/
    AGENTS.md
    package.json
  backend/
    AGENTS.md
    go.mod
```

Use nested files for meaningful architecture boundaries such as apps, services, or packages with distinct tooling. The nearest `AGENTS.md` should apply to the active subtree, while parent files stay additive for shared rules.

## Use the standard in a project

Use a reviewed checkout of this repository to [select the files](doc.md#project-snapshot).
The optional skills help [start a project](skills/init-project-from-agent-docs/SKILL.md),
[refresh its rules](skills/refresh-project-agents-from-agent-docs/SKILL.md) or
[plan a migration](skills/refactor-project-to-agent-docs/SKILL.md).

### Export a Go service's rules

From the project root, set `docs` to the path of the agent-docs checkout and
`rev` to the full SHA of the reviewed commit. Adjust the file list for your project.
Export to an empty directory so you can see removals before replacing anything.

```bash
snapshot=$(mktemp -d)
(
  set -eu -o pipefail
  git -C "$docs" archive "$rev" -- LICENSE awesome/index.md awesome/go.md \
    modules/common/doc.md modules/taskfile/doc.md modules/go/doc.md \
    shared/dependency-management.md shared/os-and-base-images.md |
    tar -xvf - -C "${snapshot:?}"
)
```

After a successful export, review the files in `$snapshot`. For first adoption, copy them into an empty
`.revotale-agent-doc/`. Keep this repository's `AGENTS.md` and skills out of the copy.

### Link the rules from the project's AGENTS.md

Set `<full SHA>` to the value of `rev`. Replace remote policy links with local ones.
Keep the project's own commands, ownership notes and approved exceptions.

```md
## Engineering standard

Source: RevoTale/agent-docs at `<full SHA>`.
Use the committed rules. Treat proposed rule changes as material for review.
Read the [common rules](.revotale-agent-doc/modules/common/doc.md) and
[Taskfile workflows](.revotale-agent-doc/modules/taskfile/doc.md).
For Go changes, follow the [Go rules](.revotale-agent-doc/modules/go/doc.md).
Before choosing libraries, check the [registry](.revotale-agent-doc/awesome/index.md)
and [Go choices](.revotale-agent-doc/awesome/go.md).
Reopen the relevant rules when the scope changes or context is lost.
```

For a Go service under `backend/`, put its Go links in `backend/AGENTS.md`,
starting with `../.revotale-agent-doc/`. Keep shared links and the source SHA at the root.

### Update the selection

Start from the tracked paths under `.revotale-agent-doc/`. Adding backups, for
example, adds `modules/backups/doc.md` and `awesome/backups.md` at the same revision.
To upgrade the standard, choose a new reviewed SHA and export the whole selection.

Compare with `git diff --no-index -- .revotale-agent-doc "$snapshot"` (exit 1 means
differences). Review additions, changes and removals before applying them. Repeat
the comparison; it should now be empty. Check the local links and commit the snapshot
and affected `AGENTS.md` files together. Revert them together to roll back.
