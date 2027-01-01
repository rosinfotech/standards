---
name: agents-update-dsh-preset
description: Maintains DSH presets - renders the persona prefix from the compose field (the included agent assets only, the prefix zeroed before every render), refreshes the composition from the standards repository, recomposes and initializes presets, moderates the patch file's leading comment block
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
      ...the rendered composition - the agent assets only...
    compose:
      include:
        - https://raw.githubusercontent.com/rosinfotech/standards/master/standards/ai-standard/assets/agents/BASE.md
        - https://raw.githubusercontent.com/rosinfotech/standards/master/standards/ai-standard/assets/agents/ENGINEER-PROJECT.md
```

- The `compose` field is the manifest of the composition: `include` - the raw URLs of the agent assets in composition order; the field is custom and inert to the DSH runtime (the Cordis config schema preserves unknown fields), it is read by this skill only; a legacy `header` key from the earlier model is removed on the next update and its text is never rendered;
- The `prefix` carries the composition only: the preamble line, then every included asset's de-markdowned content, the blocks separated by blank lines - no other text;
- The language rule: everything this skill renders and moderates - the preamble, the preset config's `description`, the composition summary - follows the language of the composed agent instructions (the language the role assets are written in);
- The preamble is rendered, not hand-written: one line naming the persona and binding it to the instructions (e.g. `You are a project engineer and you follow the instructions below`); the persona derives from the role assets of the composition: `BASE.md` is the core, not a persona; the first role asset of `compose.include` defines the primary persona; several role assets form the symbiosis - e.g. ENGINEER-PROJECT plus ENGINEER-JAVA renders as "project engineer and engineer (Java)";
- The preset identity lives in the preset config (`name`, `description`) and in the role asset itself; the config's `description` is moderated by this skill: on every render it is re-synthesized from the same persona definition (the role assets' scope sections) so the roster card matches the composition; the `name` and the other config fields stay untouched;
- The render is de-markdowned: the heading lines (`#` through `######`) lose their markers and become plain lines - the text carries the structure, not the markup;
- Zeroing is guaranteed: every render starts from an empty prefix - the previously existing prefix text is never an input; nothing of it survives, merges or gets preserved;
- The preset patch file is located by the preset id (the user-global convention: `~/presets/dsh-preset-<id>/cordis.patch.yml`) or by the path the user gives;
- The leading comment block of the patch file (the comment lines before the first YAML node) is owned by this skill: it carries the composition summary - one line per included asset, the asset name and its blob URL; the hand-written notes are replaced; the comments inside the YAML tree (the plugin rows' notes) are never touched;
- The skill itself is mounted into the preset through the `skill-filesystem` plugin row with `customSkillDirs` pointing at the skills directory of this repository's checkout on the host, plus the `tool-skill` row;
- The BASE core always wins over the included content (the precedence rule of the base).

The summary format:

```yaml
# Preset composition (maintained by the agents-update-dsh-preset skill):
# - BASE: https://github.com/rosinfotech/standards/blob/master/standards/ai-standard/assets/agents/BASE.md
# - ENGINEER-PROJECT: https://github.com/rosinfotech/standards/blob/master/standards/ai-standard/assets/agents/ENGINEER-PROJECT.md
```

## Update flow

- Locate the preset patch file; read the persona row's `compose` and `prefix`;
- A preset without a `compose` field - propose the initialization flow instead of guessing;
- Fetch every `include` URL; zero the prefix, then render: the preamble line, a blank line, then each asset's de-markdowned content separated by blank lines;
- Re-synthesize the preset config's `description` from the persona definition of the composition;
- Remove the legacy `header` key from `compose` when present;
- Rewrite the leading comment block with the composition summary;
- Never touch anything outside the persona row and the leading comment block - the plugin rows and their inline comments stay as they are;
- Acceptance: the prefix contains the preamble plus the asset contents and nothing else (no non-asset text), the `description` matches the persona of the composition, the file remains valid YAML (re-read it and verify the structure), `compose` is the include list only, the git state of the preset repository is untouched; report what changed in the render.

## Recompose flow

- Modify `compose.include` by the request: append an URL ("подключи роль в пресет"), remove an URL, change the order;
- On including a new role pick the asset semantically closest to the request (the listing below); several close candidates or an unclear choice - ask first;
- Re-render the zeroed prefix from the new `compose`, refresh the summary, re-synthesize the `description`; the update flow's acceptance applies.

## Initialization flow

- For a preset whose persona prefix is hand-written with no `compose` field:
  - show the current prefix to the user once - whatever does not become an agent asset is discarded, the identity stays in the preset config and the role asset;
  - propose the `include` list: `BASE.md` plus the role asset matching the preset's role; several close candidates - ask first;
  - write the `compose` field, zero and render the prefix (the preamble plus the assets), synthesize the `description`, write the summary;
- After the initialization the prefix is the render and nothing else.

## Sources

- The role assets: the directory `standards/ai-standard/assets/agents/`, the files `*.md` (the base is `BASE.md`);
- The listing: `https://api.github.com/repos/rosinfotech/standards/contents/standards/ai-standard/assets/agents`;
- The raw form: `https://raw.githubusercontent.com/rosinfotech/standards/master/standards/ai-standard/assets/agents/<FILE>`.
