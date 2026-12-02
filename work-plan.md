# Prepare Aurex GitHub baseline

**Date:** December 2, 2026  
**Repository:** `aurex-energy/ems`  
**Status:** Closed — [PR #2](https://github.com/aurex-energy/ems/pull/2) merged into `main`

## Goal

Adapt the imported OpenEMS GitHub configuration for Aurex and leave the
repository safe to use before importing the build foundation.

## Completed

- Imported the upstream `.github` snapshot from OpenEMS `develop` at
  `6352527cd770d063fb6dee335a75ac82d47e1dc1`; merged the import separately as
  [PR #1](https://github.com/aurex-energy/ems/pull/1).
- Gated build, release, Docker, and docs workflows to manual runs until their
  build inputs are imported. Kept the stale-issue workflow active.
- Pointed Docker publishing at `aurexcv/<image>` and
  `ghcr.io/aurex-energy/<image>`, and docs publishing at
  `aurex-energy/docs` on `main`.
- Limited active Dependabot updates to GitHub Actions; preserved the Maven,
  npm, and pip configurations for the next pull.
- Updated issue and community-health guidance for Aurex, added PR and security
  guidance, and removed the upstream Hacktoberfest template.
- Adapted the review, test, and formatting skills for the current partial
  checkout, including Bash commands and notes about missing Next Pull files.
- Recorded imported-file customizations in `UPSTREAM.md`.
- Protected `main` with PR-only changes and no force-pushes; enabled Dependabot
  security updates. Configured the organization-level Codecov and Docker Hub
  secrets for `ems`, added the `type/bug` and `type/enhancement` labels, and
  gave `@aurex-energy/maintainers` repository access.

## Skills used

- Git and GitHub branching, pull requests, and upstream provenance tracking.
- GitHub Actions configuration, workflow gating, and full-SHA action pinning.
- Dependabot ecosystem configuration.
- Docker Hub and GitHub Container Registry publishing setup.
- Repository security and governance: branch protection, CODEOWNERS, and
  private vulnerability reporting.
- Markdown and YAML documentation and validation.

## Day closed with

- The upstream import and Aurex baseline are both merged into `main`.
- Actionlint and YAML validation passed; no workflows ran for the baseline PR.
- Build, release, Docker, and docs workflows remain manual-only; the current
  workflow action references are pinned to full commit SHAs.
- Aurex currently has no `develop` branch, so `main` is the integration target.
- The portfolio root is the personal work log; `openems/` remains a separate,
  excluded repository.

## Next day's starting point

Create branch `import/gradle-cnf` and import the repository instructions and
build foundation from upstream: `AGENTS.md`, the Gradle wrapper/build files,
and `cnf/`. Review upstream publishing settings before re-enabling the Maven
Dependabot block and Java build job.

**NEXT: Gradle, cnf/ and AGENTS pull**
