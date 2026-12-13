# Repository Status: Retired

This repository is a historical source snapshot and retirement marker. Its active implementation was consolidated into `cvsz/zytgen`.

## Authority and scope

- Canonical implementation: `cvsz/zytgen/packages/ads-intelligence`.
- Consolidation commit: `f9058c5b021c6602a6819844f69623acc165b0d6`.
- Consolidation PR: `cvsz/zytgen#10`.
- Historical source snapshot: `14879cd164a1fd3b5bc124fd99d7315e41f314c7`.
- `README.md` is the repository retirement record.

Do not develop features, run advertising workflows, create customer deliverables, or add integrations in this repository. All active implementation work must be proposed in `cvsz/zytgen` and follow that repository's current `AGENTS.md`.

## Permitted maintenance

Only changes necessary to preserve repository integrity and retirement status are permitted, including:
- correcting retirement metadata and links;
- documenting provenance or security findings;
- removing accidentally committed secrets through an approved, non-destructive remediation;
- preparing an administrator-reviewed archival or deletion decision.

Do not delete this repository, rewrite history, remove tags, or alter access settings as part of routine maintenance. Repository deletion remains an explicit administrator action.

## Security and operational constraints

- Never add API keys, tokens, credentials, customer data, or runtime secret files.
- Do not connect advertising accounts, launch campaigns, change budgets, or perform ad spend.
- Do not deploy this historical snapshot or treat it as a production service.
- Do not claim live analytics, CTR, ROAS, or campaign performance without source-backed evidence.
- Preserve historical commits and provenance; do not force-push.
- Any security remediation must use a reviewed branch and preserve auditability.

## Validation and reporting

For documentation-only maintenance, verify the diff and links. For any code or configuration change, follow the canonical repository's validation and security requirements instead of inventing a local release process.

Report the exact base/head SHAs, changed paths, checks actually run, and any unresolved security or governance issue. Retirement does not imply that historical credentials, integrations, or data have been independently audited.
