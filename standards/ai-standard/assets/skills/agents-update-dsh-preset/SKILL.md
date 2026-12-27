---
name: agents-update-dsh-preset
description: Maintains DSH presets - renders the persona prefix from the compose field (the header plus the included assets), refreshes the composition from the standards repository, recomposes and initializes presets
---

## Triggers

- The user asks to update a preset: "обнови пресет", "обнови пресет <id>", "update the preset", "refresh the preset rules" and close phrasings;
- The user asks to recompose or extend a preset: "перекомпозируй пресет", "подключи роль в пресет", "add a role to the preset", "recompose the preset" and close phrasings;
- The user asks to initialize the composition of a preset: "инициализируй композицию пресета", "initialize the preset composition" and close phrasings;
- Without an explicit user request the skill does not activate.

## Principle

- The executor is the LLM itself: the flows are intent plus acceptance criteria, not rigid algorithms - a shifted URL, a drifted indentation or a missing field is resolved by inspection, never by failure;
- The skill changes files on disk only: the preset repository's git state (staging, commits, branches) stays untouched - the git discipline of the BASE core applies in full;
- The single source of truth is the standards repository `rosinfotech/standards` (branch `master`).

## Self-refresh

- On every activation, before serving the request, the skill refreshes itself from the repository: the raw URL of this skill's `SKILL.md`;
- Compare the local `SKILL.md` with the fetched source; when they differ, rewrite the local copy, re-read it and follow the fresh text from that point;
- A source that is unreachable - report it and continue with the local text.

## The preset composition model

- A DSH preset is a Cordis patch file `cordis.patch.yml` with a `@deepseek-ai/dsh-agent-preset` declaration; the persona row carries the baked prompt and the composition manifest:

```yaml
- id: persona
  name: '@deepseek-ai/dsh-persona'
  config:
    prefix: |
      ...the rendered composition...
    compose:
      header: |
        ...the hand-written identity text...
      include:
        - https://raw.githubusercontent.com/rosinfotech/standards/master/standards/ai-standard/assets/agents/BASE.md
        - https://raw.githubusercontent.com/rosinfotech/standards/master/standards/ai-standard/assets/agents/PROJECT-ENGINEER.md
```

- The `compose` field is the manifest of the composition: `header` - the hand-written identity, `include` - the raw URLs of the assets in composition order; the field is custom and inert to the DSH runtime (the Cordis config schema preserves unknown fields), it is read by this skill only;
- The `prefix` is a pure render of `compose`: the header, then every included asset's content, the blocks separated by blank lines; the render is de-markdowned - the heading lines (`#` through `######`) lose their markers and become plain lines, the text carries the structure, not the markup; the prefix carries no markers - the compose field is the single manifest;
- The previously existing prefix text is never an input: an update or a re-render replaces the prefix with the fresh render entirely - nothing of the old text survives, merges or gets preserved; the composition alone is the source of truth;
- The preset patch file is located by the preset id (the user-global convention: `~/presets/dsh-preset-<id>/cordis.patch.yml`) or by the path the user gives;
- The skill itself is mounted into the preset through the `skill-filesystem` plugin row with `customSkillDirs` pointing at the skills directory of this repository's checkout on the host, plus the `tool-skill` row;
- The BASE core always wins over the included content (the precedence rule of the base).

## Update flow

- Locate the preset patch file; read the persona row's `compose` and `prefix`;
- A preset without a `compose` field - propose the initialization flow instead of guessing;
- Fetch every `include` URL; re-render the prefix from `compose` alone: the header, a blank line, then each asset's de-markdowned content separated by a blank line - the render replaces the whole previous prefix, the old text is not an input;
- Write the render into `prefix: |` preserving the block-scalar indentation of the file;
- Never touch anything outside the persona row - the other plugin rows stay as they are;
- Acceptance: the file remains valid YAML (re-read it and verify the structure), `compose` is unchanged, the git state of the preset repository is untouched; report what changed in the render.

## Recompose flow

- Modify `compose` by the request: append an URL ("подключи роль в пресет"), remove an URL, change the order;
- On including a new role pick the asset semantically closest to the request (the listing below); several close candidates or an unclear choice - ask first;
- Re-render the prefix from the new `compose`; the update flow's acceptance applies.

## Initialization flow

- For a preset whose persona prefix is hand-written with no `compose` field:
  - propose the `header`: the identity part of the current prefix (the role definition prose); the user confirms or corrects it;
  - propose the `include` list: `BASE.md` plus the role asset matching the preset's role; several close candidates - ask first;
  - write the `compose` field and render the prefix from it;
- The previous prefix text is shown once, for the header decision only; whatever the user does not confirm into the `header` is discarded - after the initialization the prefix is the render and nothing else.

## Sources

- The role assets: the directory `standards/ai-standard/assets/agents/`, the files `*.md` (the base is `BASE.md`);
- The listing: `https://api.github.com/repos/rosinfotech/standards/contents/standards/ai-standard/assets/agents`;
- The raw form: `https://raw.githubusercontent.com/rosinfotech/standards/master/standards/ai-standard/assets/agents/<FILE>`.
