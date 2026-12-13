# JustIQ Installer Studio — Codex-first engineering and CI policy

Version 1.0 | 13 December 2026
Repository: `dw123-dev/JustIQ-Installer-Studio`
Scope: all coding agents, including normal ChatGPT conversations with GitHub access, Codex Cloud/CLI and scheduled agents.

## 1. Standing instructions

- Use Codex, an available local execution environment or an approved independent runner for development builds and tests. GitHub-hosted Actions is not the default debugging environment.
- Do not manually dispatch or rerun GitHub-hosted CI, or repeatedly push to trigger it, without the owner's explicit approval. Existing mandatory release checks must remain enforceable; if a paid check is needed, explain why and obtain approval unless it is already specifically authorized by the owner.
- Before any remote push, branch update, PR creation or merge, inspect workflow triggers (including draft PRs, push, schedules, merge queues and pull_request_target), required checks and automatic deployment settings. Local commits are preferred until ready. If triggers or access cannot be verified, report the limitation and avoid unnecessary remote operations.
- A chat with GitHub connector access is not necessarily a shell, browser or Codex execution environment. Do not claim to have run tests that were not executed. If independent execution is unavailable, provide exact commands or hand off to Codex and mark validation BLOCKED/NOT RUN. Do not substitute paid Actions automatically.
- Never use skip annotations, admin bypass, blanket workflow disabling, fake checks, ignored exit codes or weakened assertions to bypass required gates. No unverified release. Preserve reviews, protections, security, backups, financial controls and deployment authorization.
- Do not overwrite existing project or nested AGENTS.md rules. Apply stricter applicable constraints; identify conflicts and ask the owner to resolve them. Keep separate projects, branches and agents isolated. Never force-push shared branches.

## 2. Task discovery and execution

1. Verify repository, target branch, HEAD and working tree; inspect open PRs and concurrent work. Read root/nested AGENTS.md, AGENTS.override.md, contribution and release docs.
2. Inspect manifests, lockfiles, pinned runtimes, build scripts, tests, workflows, check identities, fixtures, migration folders, deployment configuration and automatic release triggers. Use the actual repository commands, not invented script names.
3. Install deterministic locked dependencies in an isolated environment. Configure approved network destinations, test database, browser binaries and least-privilege test credentials as applicable. Never embed secrets or live customer data; no production writes, live payments or deployments during development.
4. Run relevant lint, type, unit, integration, build and regression checks where applicable; test affected journeys in a real browser or platform environment. Fix underlying failures and rerun locally. Do not remove test assertions or hide runtime errors.
5. Before release, run the complete applicable mandatory suite on the exact candidate or tested merge result. Report missing coverage. A development pass is not release approval.

## 3. Project-specific validation

Use a suitable isolated Windows environment for real installer compilation and MSI/EXE install, upgrade, rollback and uninstall tests. Verify packaging, signatures, integrity, permissions and supported architectures. Linux-only checks do not replace Windows acceptance. Never release unsigned or unverified installers contrary to the existing policy.

For web changes test desktop/mobile, keyboard accessibility, loading/error/empty states, overflow and runtime errors. For authenticated browser tests use deterministic fixtures, route-readiness and bounded API settlement, preferably production-built applications. For databases validate ordered migrations, constraints, tenant isolation, rollback/forward-repair and verified backups before promotion. For money flows use sandbox tests for precision, reconciliation, replay/idempotency, entitlements and authorization. Only apply tests relevant to actual components; preserve all existing mandatory checks.

## 4. Reusable independent environment

Configure a private Codex environment or approved runner with repository-pinned runtime, locked dependencies, build prerequisites and documented service startup, readiness probes, fixtures and teardown. Discover commands from the repository. Document required environment variable names without values. Restrict network and credentials to approved non-production services. Validate reproducibility with real passing and failing tests. If Windows, containers, browsers or integration services are unavailable, use an approved capable runner or report the blocker.

## 5. CI cost optimisation (separate approved infrastructure task)

- Inventory workflow path, trigger, job/check name, runner, duration, required status, publisher, secrets/dependencies and deployment implications. Record actual costs if accessible; do not change budget limits.
- Reuse deterministic test entry points locally and in CI. Cache dependencies using lockfile/runtime/OS keys, not secrets. Remove duplicate triggers and cancel superseded development jobs only when safe; never cancel release-critical deployments or migrations merely to save money.
- Restrict expensive optional development workflows to targeted or explicit approved execution where safe. Retain full mandatory release suites and reliable required check emission, including merge queues when applicable. Path filters and skipped workflows may leave required checks pending.
- Until replacement validation and owner sign-off, retain existing required GitHub checks. To eliminate hosted runner charges, propose isolated self-hosted runners or trusted external CI with independent check publisher, exact commit identity, reproducible execution and genuine pass/fail evidence. Prove success/failure/cancellation/stale/missing result behavior, least privilege and rollback before switching. A self-attested success status is not an equivalent replacement.
- Do not alter workflow triggers, branch protection, billing, secrets, database or deployment settings merely by installing this file. Coordinate any migration through an approved isolated change.

## 6. Release and evidence

Verify the exact tested SHA/tree, current integration base, all required checks from approved sources, applicable review and migration/backup evidence, financial/security controls and deployment authorization. Revalidate affected checks after candidate changes. Confirm actual target environment and service identities; follow the existing deployment order and health checks, then verify deployed commits, user journeys and schema parity as applicable. Stop or roll back using the approved runbook if verification fails.

Report repository and branch, tested SHA/tree, actual commands/environment, exit codes/counts, sanitized evidence, failed/skipped/blocked tests, outstanding GitHub checks, paid runs (if any), and release status. Use DEVELOPMENT PASS, RELEASE CANDIDATE PASS, BLOCKED or DEPLOYED AND VERIFIED only when supported. Do not mark a task finished on unverified assertions.

## 7. Owner intent

Minimise GitHub-hosted compute, not engineering quality. A request to code is not blanket permission for paid CI or deployment. Apply this policy in normal ChatGPT coding conversations as well as Codex, and read it at the beginning of every task.

References:
- https://developers.openai.com/codex/guides/agents-md
- https://docs.github.com/en/actions/concepts/billing-and-usage
- https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks
