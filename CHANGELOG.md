# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.14] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.13] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.12] - 2026-11-22

- Consume the verified upstream security releases from the weekly dependency rollout; retain existing runtime contracts.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.11] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.10] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.9] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.8] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.7] - 2026-09-28

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-28). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - Added a deterministic, immutable model-search assurance resolver that preserves calibrated scores while applying hard-constraint, evidence-mode, and ranker-declared ceilings.
  - Added stable fail-closed reason codes, exact-identifier handling, runtime input validation, and the inherited `asset.pipeline.unified-ai-assets.enabled` rollout flag contract.

- **Changed**
  - Reused the canonical model-match thresholds, assurance bands, evidence modes, ceiling reason codes, and TypeScript types from `@plasius/asset-contracts` instead of maintaining an independent copy.
  - Restored exact-main npm publication on a GitHub-hosted runner through
    short-lived OIDC, with an enforced Node/npm runtime and no long-lived
    write-token fallback.
  - Routed same-repository package CI through an exact-revision hosted reusable
    workflow with package-manager caching disabled, duplicate fork guards, and
    a public-package integrity check. Fork pull requests remain excluded.
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - Refreshed the lockfile and pinned `esbuild` to a patched release for the development toolchain.
  - Fail closed to `escalate` when an enabled direct redaction decision has confidence below `0.35`, preventing unreliable redaction evidence from becoming an allowed, non-enforcing `audit-only` outcome.
  - Documented the compatibility distinction between explicit or rollout-disabled `audit-only` decisions and enforced redaction outcomes without changing public signatures or the existing outcome-allowance helper.

## [0.1.6] - 2026-06-27

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed development dependency baselines to the latest stable published versions and regenerated the npm lockfile from a clean install.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.5] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.4] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.3] - 2026-05-20

- **Added**
  - Added policy outcome constants and decision-resolution contracts for governance allow/deny/escalate/redact/audit-only flows.

- **Changed**
- Expanded governance feature flag contracts with audit metadata, confidence thresholds, and escalation fallback behavior.

- **Fixed**
  - Release automation now prepares version/changelog updates on a release PR before publishing from protected `main`.
  - Removed an unused outcome index so the lint gate stays clean.

- **Security**
  - (placeholder)

## [0.1.2] - 2026-05-13

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed dependencies to the latest stable published versions.
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.1] - 2026-05-13

- Added initial public package scaffold with governance, legal, docs, build, test, and pack-check baselines.


[0.1.1]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.1
[0.1.2]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.2
[0.1.3]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.3
[0.1.4]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.4
[0.1.5]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.5
[0.1.6]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.6
[0.1.7]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.7
[0.1.8]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.8
[0.1.9]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.9
[0.1.10]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.10
[0.1.11]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.11
[0.1.12]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.12
[0.1.13]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.13
[0.1.14]: https://github.com/Plasius-LTD/ai-governance/releases/tag/v0.1.14
