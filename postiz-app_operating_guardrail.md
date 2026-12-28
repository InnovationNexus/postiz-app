---
title: postiz-app operating guardrail
status: canonical
owner_of: [postiz-app-repo-conventions]
updated: 2026-12-28
verified_on: 2026-12-28
supersedes: []
---

# postiz-app operating guardrail

Rules for the InnovationNexus fork of Postiz. Precedence: this file, then `INNEXUS.md`
for the patch list and rebase steps, then upstream's `CLAUDE.md` for code style.

This repo is public. Never put an internal address, path, name or credential in it.

## Verified specifics (2026-12-28)

- **Default branch** is `innexus/main`: upstream tag `v2.26.0` plus the patches listed in
  `INNEXUS.md`. `main` belongs to upstream; do not open pull requests against it.
- **Node** 22.23.4 from `.nvmrc`. Package manager: pnpm only.
- **CI.** `.github/workflows/innexus-ci.yml`: unit tests for the fork's patches, a full
  production image build, then the required check `CI success`.
- **Protection.** `innexus/main` requires `CI success`, up to date, administrators included.
- **Image.** `ghcr.io/innovationnexus/postiz-app`, tagged with the commit SHA and `latest`.
- **Deploy.** A merge here only builds an image. It goes live when a pull request in the
  infrastructure repo changes the image SHA. Rollback is that change reversed.
- **Actions** are pinned to commit SHAs.

## Rules

- Keep the patch set small. Every patch is listed in `INNEXUS.md` with its reason, in the
  same pull request.
- Patch logic goes in `linkedin.innexus.ts` or a file like it, free of framework imports,
  with a test beside it.
- Do not bring upstream's workflows back. They publish to upstream's registry.
- `gh` can pick upstream as the default repo in a clone. Always pass
  `-R InnovationNexus/postiz-app`.

## Change log

- 2026-12-28: created (infrastructure remediation tracker, item 30).
