---
title: Release notes — openclaw-runtime
status: active
updated: 2026-11-27
owner: agent-eco.component.agent-image
about: one short entry per release, newest first — what changed and what anyone must do about it
---

# Release notes — openclaw-runtime

Newest first. One entry per release tag, written in the same commit that cuts the
tag. Plain English: a reader skimming this page should know what changed and
whether they have to act. Detail lives in `CHANGELOG.md` (organised by wrapper
revision), the vault's architecture documents, and the image labels.

Two numbers, two jobs: the repo release is `vX.Y.Z` (git tags, this page); a
wrapper revision is `<upstream>-r<rev>` (image tags). Wrapper revisions since
the last tag live on `dev`/`r10` as commits until the next release is cut.

## v0.8.0 — 2026-09-13

**TL;DR:** first repo release tag, cut at wrapper revision r8.1 (operator ruling: `vX.Y.Z` estate-wide).

- Carries wrapper revisions r1 through r8.1: the two-phase entrypoint and
  root-phase rule (r3), state and credentials on the configs surface (r4),
  per-agent session relocation (r5), the state-dir-on-surface model (r6),
  plugins baked as bundled stock extensions with bake-time manifest
  normalisation (r7–r8.1).
- `r<rev>` retired as a release scheme; it remains the image-tag pairing of a
  wrapper build with one upstream OpenClaw version.

**Action:** none for consumers — image tags are unchanged; build with
`image-compile build … --wrapper-rev r8.1` or later as staged.
