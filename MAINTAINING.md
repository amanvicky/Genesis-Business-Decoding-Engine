# Maintaining Genesis

This document describes how Genesis is maintained, so contributors and
users know what to expect. Genesis is a free, open-source, keyless
venture-intelligence tool; keeping it free and actively maintained is the
point of the project.

## Maintainer

- Primary maintainer: [@amanvicky](https://github.com/amanvicky)
- Security reports: private vulnerability reporting only — see
  [SECURITY.md](SECURITY.md). Never open a public issue for a vulnerability.
- General help: see [SUPPORT.md](SUPPORT.md).

## Issue triage

- Bugs and feature requests arrive through the structured issue templates
  in `.github/ISSUE_TEMPLATE/`, which ask for reproduction steps, version,
  and environment up front.
- Triage is best-effort for a maintainer-run project: issues are labelled,
  reproduced where possible, and either scheduled, answered, or closed with
  a reason. There is no guaranteed response time.
- Duplicate or out-of-scope issues are closed with a pointer to the
  relevant discussion or documentation.

## Pull requests

- Every pull request runs CI: the offline backend test suite and a strict
  TypeScript production build. Both must pass before merge.
- Changes should be scoped to one concern, with documentation updated where
  behaviour changes.
- No change may introduce a paid service, a required API key, or an account
  requirement. Genesis is keyless by design.
- The pull request template checklist is the review baseline.

## Dependencies

- Dependabot checks GitHub Actions, the Python backend (`/backend`), and the
  frontend (`/frontend`) weekly.
- Patch and minor updates with green CI are merged after review.
- Major-version updates are evaluated individually: they are merged only
  when CI passes and the breaking changes have been checked against how
  Genesis uses the dependency. Failing or risky majors are deferred with a
  note rather than merged blindly.

## Releases

- Releases are published on GitHub with version tags (for example
  `v1.14.0`) and release notes describing what changed.
- The Windows installer attached to a release is the recommended install
  path for non-developer users; running from source is documented in the
  README.
- Security fixes go into the latest release line; older versions do not
  receive separate backports (see [SECURITY.md](SECURITY.md)).

## Roadmap direction

Near-term maintenance priorities, in order:

1. Keep dependencies current and CI green.
2. Improve decode accuracy and source citation quality.
3. Harden handling of untrusted public data sources.
4. Keep the zero-key, local-first promise intact as features are added.

Feature work that conflicts with the keyless, local-first, sourced-claims
principles will not be merged, however useful it might otherwise be.
