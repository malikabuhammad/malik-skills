# malik-skills

Based on 22 skills from michael-denyer/pstack-claude (release 0.9.142, commit 3d9cc3f),
a port of Lauren Tan's pstack. MIT license, see LICENSE. Keep it with the files.

Install (user level, Claude Code):

    cp -r skills/* ~/.claude/skills/

Or per project: copy into <repo>/.claude/skills/

## Changes from upstream

- arena, interrogate: two models (opus, sonnet) instead of four.
- correct: leaves changes uncommitted; never commits, pushes or opens a PR.
- create-verification-skill: never starts or stops the app; the user runs it.
- maintain-verification-skill: same house rules, corrections left uncommitted.
- maintain-verification-skill-pr: new, the upstream version that ships one PR.
  Runs only when invoked as /maintain-verification-skill-pr.
- fable-advisor: new, consults Fable as a second-opinion advisor (or the native advisor tool when present).

## Known loose ends

- Links to ../poteto-mode/references/*-tools.md sit under "On Codex/Copilot/Muse/Antigravity" lines. Not needed on Claude Code.
- arena mentions the "Subagents" section of poteto-mode. poteto-mode is not included.
- principle-type-system-discipline mentions typescript-best-practices. Not included.
