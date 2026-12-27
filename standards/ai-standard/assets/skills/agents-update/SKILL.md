---
name: agents-update
description: Maintains composed AGENTS.md files - refreshes the BASE core and the role inclusions from the standards repository, includes new roles, keeps the composition manifest current
---

## Triggers

- The user asks to update the rules: "обнови AGENTS.md", "обнови свои правила", "обнови правила", "обнови включения", "update your AGENTS.md", "update your rules", "update inclusions", "refresh the standards" and close phrasings;
- The user asks to include a role: "подключи роль", "включи агентов", "include agents", "include a role" and close phrasings;
- Without an explicit user request the skill does not activate.

## Principle

- The executor is the LLM itself: the flows below are stated as intent plus acceptance criteria, not as rigid algorithms - a shifted URL or a drifted format is resolved by inspection, never by failure;
- The skill changes files on disk only: git state (staging, commits, branches) stays untouched - the git discipline of the BASE core applies in full;
- The single source of truth is the standards repository `rosinfotech/standards` (branch `master`).

## Self-refresh

- On every activation, before serving the request, the skill refreshes itself from the repository: the raw URL of this skill's `SKILL.md`;
- Compare the local `SKILL.md` with the current source; when they differ, rewrite the local copy, re-read it and follow the fresh text from that point;
- The self-refresh never touches `manifest.yml` - it is the local registry, not the skill body;
- A source that is unreachable - report it and continue with the local text.

## Sources

- The role assets: the directory `standards/ai-standard/assets/agents/`, the files `*.md` (the base is `BASE.md`);
- The listing: `https://api.github.com/repos/rosinfotech/standards/contents/standards/ai-standard/assets/agents`;
- The raw form: `https://raw.githubusercontent.com/rosinfotech/standards/master/standards/ai-standard/assets/agents/<FILE>`.

## Manifest

- The manifest of the composed AGENTS.md files lives in `manifest.yml` next to this skill in the runtime directory (the harness skills root, e.g. `~/.kilo/skills/agents-update/`); the repository copy is the seed only;
- Every entry carries the `path` to an AGENTS.md file and its `includes` - the raw URLs of the included assets in composition order;
- The manifest is the registry of the known compositions; the skill updates it on every composition change; it is the registry data of the machine, not a published rule.

## Update flow

- Read `manifest.yml`; the target is the entry the user means, every entry when unspecified;
- For every target:
  - fetch the current `BASE.md` and every included asset by its raw URL;
  - rewrite the core zone - everything from the file start to the first inclusion marker, the whole file when no inclusions exist - with the base content;
  - replace each marked block with the current content of its asset; keep the marker lines carrying their URLs;
  - never touch the content outside the core zone and the marked blocks;
  - a file that does not start with `# Global rules (all projects)` is not a composed base - report it and leave it untouched;
- Acceptance: the marker lines stay in place, the heading is present, the file remains readable markdown; report a per-file summary of what changed;
- Legacy URL migration: markers with the former flat layout `assets/AGENTS-STANDARD-<NAME>.md` map to `assets/agents/<NAME>.md` - rewrite them during the update.

## Inclusion flow

- Refresh the listing, filter the role assets;
- Pick the asset semantically closest to the user's request (the file name and the role it encodes); several close candidates or an unclear choice - ask first (button choice);
- Fetch the selected asset; append it as a marked block at the end of the target AGENTS.md - the manifest entry the user means, or the AGENTS.md of the current project when the user means this project;
- Add the entry (or the include line) to `manifest.yml`;
- The BASE core always wins over the included content (the precedence rule of the base).

## The marked-block format

- The manifest and the markers coexist by design: the manifest is the registry of the compositions (which AGENTS.md files exist and what each includes), the markers are the in-file anchors that keep the non-composed local content safe during a rewrite;
- A block opens with the marker line carrying the full source URL; the included asset keeps its own heading - the block is self-contained and needs no wrapping;
- The block runs to the closing marker line when present, otherwise to the next marker line or the end of the file;

```text
<!-- AGENTS-INCLUDE: https://raw.githubusercontent.com/rosinfotech/standards/master/standards/ai-standard/assets/agents/FRONTEND-REACT.md -->
...the full content of the asset...
<!-- /AGENTS-INCLUDE: https://raw.githubusercontent.com/rosinfotech/standards/master/standards/ai-standard/assets/agents/FRONTEND-REACT.md -->
```
