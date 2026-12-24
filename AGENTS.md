# Rubedo development standard — AGENTS.md

Applies to all contributors and coding agents in this Rubedo repository. Use this same baseline for every new Rubedo app; append additional project-specific rules without weakening the baseline.

## Scope and evidence
- Inspect the real current repository/branch, local workspace, existing tests and deployed revision before editing. Work from verified source, never an old archive or a guessed version. Respect concurrent changes: use non-force updates, inspect diffs, and do not overwrite unrelated work.
- Preserve existing functionality, user data, identity boundaries, migrations, secrets, environment variables, authentication and integrations. Keep credentials and customer records out of Git, logs, fixtures, screenshots and public documentation.
- Confirm requirements and acceptance criteria; make small, coherent batches. Distinguish implemented, locally tested, CI-tested, deployed and user/device-verified. Never report invented work, coverage, test passes, deployment or status.

## Local-first development and testing
- Identify the actual stack, pinned dependencies, existing test commands and release requirements. Run inexpensive local syntax, lint, unit, integration, contract and shared UI tests first. Run focused regressions and full suites as applicable before a release. Record command, commit, test result and remaining blockers.
- Make tests reproducible from a clean checkout: version sanitized/synthetic fixtures and expected results, pin dependencies, and isolate real provider/live checks from deterministic tests. Do not mark missing fixtures, blocked network, mock-only checks or skipped tests as complete.
- Prefer synthetic accounts, read-only smoke tests and mocks. Never alter live customer data, send real messages, charge customers or use sensitive external APIs just to test. No unauthorized external access or bypass of access controls.

## CI, cost and releases
- Avoid repetitive paid CI, duplicate platform builds and reruns of unchanged failures. Read failed steps and logs first, address root cause locally, then rerun only the needed checks. Use path filtering, concurrency/cancellation, timeouts, appropriate runner and dependency caches when useful. Retain required security/test gates.
- Batch unrelated minor improvements into coherent release candidates; use Linux/local verification for shared web/backend assets. Reserve macOS/Xcode, signing, TestFlight and native-device testing for consolidated native changes or an intentional release. Server-only content/data fixes should not require rebuilding clients where architecture permits.
- Keep publishing and deployment explicit and separate from development. Verify target branch/environment, current production revision, backward compatibility, data migrations, backup/rollback and relevant release checks before deployment. Never redeploy an older snapshot over later production changes.
- For documentation-only updates, avoid triggering unnecessary CI or deploys; use the supported skip directives only if no required check is being bypassed. Do not skip required checks for functional changes. Do not change CI protections, budget, billing, subscriptions, external publishing or secrets without appropriate authorization.
- No new paid service, budget increase or unnecessary billed job. Review actual usage/cost and identify savings separately from projections.

## Architecture and maintainability
- Maintain canonical tracked source (avoid ZIP-only source as a long-term strategy), one shared API/data contract and common domain logic across clients. Avoid copying provider parsing/business rules into multiple clients/workflows. Prefer stable identifiers, documented schemas, backward-compatible migrations and versioned interfaces.
- Keep deployment configuration, tests, project-specific commands and operational notes in the repository. Add this standard at new project/repository creation and preserve project-specific AGENTS.md requirements.
- Never weaken authentication, authorization, privacy, release checks or validation as a shortcut. Keep explicit known limitations and remaining risks.
