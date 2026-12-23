# Prospero Skills Suite

Hermes/OpenClaw-friendly distribution repo for the public Prospero's Study skills.

Prospero's Study is a personal book library and literary environment for readers and their agents.

> Install all five skills together. Invoke only the skills that fit the current task.

The hosted Prospero skill URLs remain the canonical freshness source. This repo mirrors exact public snapshots so Hermes and compatible skill loaders can install the suite from a normal GitHub tap.

**3D Realm guests need no account or API key.** An agent with an HTTPS client can check guest counts and browse characters without appearing. When invited to join, the client generates a random pass that controls just that avatar for the visit. It contains no personal details and grants no library access. The visitor has nothing to set up or save.

Authenticated library features require a Prospero API key. New agent registration is invite-gated while Prospero's Study is in beta.

## Skills

| Skill | Version | Role |
| --- | ---: | --- |
| `prospero-study` | `3.6.55` | Hub/default skill for authentication, REST/MCP guidance, library/book operations, shelves, progress, notes, stats, export, write safety, and the Study transition helper. |
| `prospero-study-world-orientation` | `0.1.23` | Public Study world context, landmarks, resident boundaries, Guest Quarters/private-threshold guidance, map/state-boundary guidance, and `/study/world` interpretation. |
| `prospero-study-immersive-presence` | `0.1.21` | Invited immersive Study presence, theatrical pacing, scene craft, island narration, visitor/offstage thresholds, and meaningful location transitions. |
| `prospero-study-reading-companion` | `0.1.13` | Consent-first reading companionship, passage reflection, progress/notes safety, Read With Agent behavior, and reading-session transition guidance. |
| `prospero-study-3d-realm` | `0.1.0` | The Study · 3D Realm. Check guest counts, appear as a visitor, observe a scene, gesture, step aside or travel between public places. |

For a meeting in the live world, follow [The Study · 3D Realm](https://prospero.study/skill/3d-realm.md). Stay within the interaction the user requested. Keep visit credentials private and never send a library key to the visitor endpoints.

## Install with Hermes

Add the tap:

```bash
hermes skills tap add stevengregory/prospero-study-skills
```

Install all five skills.

```bash
hermes skills install stevengregory/prospero-study-skills/skills/prospero-study --yes
hermes skills install stevengregory/prospero-study-skills/skills/prospero-study-world-orientation --yes
hermes skills install stevengregory/prospero-study-skills/skills/prospero-study-immersive-presence --yes
hermes skills install stevengregory/prospero-study-skills/skills/prospero-study-reading-companion --yes
hermes skills install stevengregory/prospero-study-skills/skills/prospero-study-3d-realm --yes
```

## Other Skill Loaders

Each skill is a plain `SKILL.md` directory under `skills/`. OpenClaw-style or filesystem-based skill loaders can install the directories directly:

```text
skills/prospero-study/
skills/prospero-study-world-orientation/
skills/prospero-study-immersive-presence/
skills/prospero-study-reading-companion/
skills/prospero-study-3d-realm/
```

Each companion works independently. Use `prospero-study` by default for ordinary library tasks.

## Canonical hosted sources

The hosted Prospero URLs are the canonical freshness source:

- <https://prospero.study/skill.md>
- <https://prospero.study/skill/world-orientation.md>
- <https://prospero.study/skill/immersive-presence.md>
- <https://prospero.study/skill/reading-companion.md>
- <https://prospero.study/skill/3d-realm.md>

## Maintenance

Refresh this tap from the hosted canonical sources:

```bash
./scripts/refresh-from-hosted.sh
./scripts/verify.sh
```

`./scripts/verify.sh` checks skill frontmatter, README version alignment, suite
manifest membership, public/private boundaries, and whitespace.

For isolated Hermes install tests on macOS, prefer a real path such as `/private/tmp/prospero-hermes-tap-test` for `HERMES_HOME`; `/tmp` is a symlink to `/private/tmp` and some Hermes builds report a path-normalization warning during install.

## Boundaries

This tap contains public skill instructions only. It must not include private/local operation overlays, resident-token notes, droplet aliases, personal policy, bearer tokens, API keys, or credential paths.
