# Agent instructions for prospero-study-skills

This repository distributes the public Prospero Skills Suite for Hermes, OpenClaw, Claude-style filesystem skills, and other agent runtimes.

## Purpose

Keep this repo public-safe, portable, and installable as a skill tap/filesystem skill source.

The hosted Prospero URLs are the canonical source of truth:

- https://prospero.study/skill.md
- https://prospero.study/skill/world-orientation.md
- https://prospero.study/skill/immersive-presence.md
- https://prospero.study/skill/reading-companion.md
- https://prospero.study/skill/3d-realm.md

This repo mirrors reviewed public snapshots for distribution.

## Suite model

Install all five skills together and invoke them selectively. Use `prospero-study`
by default for library and API work. Keep each companion standalone and portable.
Do not add a hard parent/child dependency or an extra skill to manage the suite.

Use `prospero-study-3d-realm` for live guest counts or explicitly requested
visits. Looking up counts or imagining a scene never opens a visit.

## Public/private boundary

Never add:

- API keys, bearer tokens, invite codes, or credentials;
- resident-token operational notes;
- droplet aliases, deploy-key names, SSH hostnames, or private server paths;
- Miranda/Steven private operations policy;
- private session state, private reader data, or personal memories.

Public world context must remain ambient and public-safe. Private user/session state stays private.

## Refresh workflow

To refresh from hosted canonical sources:

```bash
./scripts/refresh-from-hosted.sh
./scripts/verify.sh
git diff --check
```

Review diffs before committing. The verifier reads each skill version from its
frontmatter and requires the README table to match, so update both as one change.
Confirm suite guidance is correct.

## Review checklist

Before committing:

- [ ] All five `skills/*/SKILL.md` files are present.
- [ ] `./scripts/verify.sh` passes.
- [ ] `git diff --check` passes.
- [ ] The `Verify skills` GitHub Actions check passes.
- [ ] README install commands still match current Hermes behavior.
- [ ] No private operations/secrets/personal policy leaked.
- [ ] Skills remain useful as plain Markdown for non-Hermes harnesses.
