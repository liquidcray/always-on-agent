# Release notes

One Markdown file per release: `release-notes/<service>-<version>.md`.

Pushing a new or changed note to `main` triggers the **Release-note fix reconciler** agent. It reads the note,
re-evaluates every open incident in `issues/`, and opens a PR that marks the issues the release fixes as
`"status": "fixed"`, with its reasoning and confidence recorded in each issue's `comments`.

## Format

```markdown
# <service> <version>

- **Released:** YYYY-MM-DDTHH:MM:SSZ
- **Released by:** someone@example

## Fixes
- Plain-language description of what was fixed (issue IDs optional — the agent matches by meaning).

## Changes
- Other changes in this release.
```

This README is ignored by the agent.
