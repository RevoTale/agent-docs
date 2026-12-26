# Overview
This module defines baseline rules that apply to every repository regardless of stack.

# Project structure
```text
<repo-root>/
  AGENTS.md
  renovate.json
```

# Strict rules
- MUST apply the selected rules from the start of a new project and to new code in existing projects. Preserve existing behavior outside the agreed scope.
- MUST apply compatible rules together. A more specific rule takes precedence over a general default.
- MUST check the [library registry](../../awesome/index.md) and matching entries before choosing an architecture or changing dependencies. If a matching file is missing, propose adding it from the pinned commit before making that decision.
- MUST reuse Taskfile workflow rules for all projects: [../taskfile/doc.md](../taskfile/doc.md).
- MUST follow the organization-wide OS and base image selection policy: [shared/os-and-base-images.md](../../shared/os-and-base-images.md).
- MUST follow the organization-wide dependency and Renovate policy: [shared/dependency-management.md](../../shared/dependency-management.md).
- MUST use Taskfile as the default workflow runner across modules.
- MUST keep this module scoped to repository-wide baseline rules only; stack-specific rules belong in stack modules.
- MUST require `task validate` to pass before merge.
- MUST require `task test` to pass when the project defines `task test`.
- SHOULD add rules incrementally, and each new rule SHOULD be concrete, testable, and scoped.

# Working Agreements
- MUST follow the project's working agreements and obtain explicit `Accept` before finalizing policy changes.
- MUST ask the user to resolve conflicting requirements of equal scope.
- MUST explain any gap that requires a wider migration and agree on its scope before proceeding.
- MUST ask user to move stack-specific requests into the matching stack module instead of common.
