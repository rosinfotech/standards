<!-- markdownlint-disable MD041 -->

[![rosinfo.tech](https://cdn.rosinfo.tech/id/logo/id_logo_width_160.svg "rosinfo.tech")](https://rosinfo.tech)

# Changelog

<!-- markdownlint-disable MD024 -->

## [0.20.2] - 2027-01-01

### Added

- The project workspace section in the Project Engineer role: the project is conducted in a workspace - a plain directory that is not a git repository itself - carrying `repositories/` (the clones of the project's repositories: the Context repository and the implementation repositories), `worktrees/` (the worktrees of the repositories' branches, the direct subdirectories named exactly as the repositories) and the optional `.secrets.json` (the project's secrets outside every repository, never entering any commit) (Rule #2612261957);

### Changed

- The Project Engineer role asset renamed into the ENGINEER-* family: agents/PROJECT-ENGINEER.md -> agents/ENGINEER-PROJECT.md; the rule text and the agents-update-dsh-preset skill examples follow the rename (Rule #2612261957);

## [0.20.1] - 2026-12-27

### Fixed

- The DSH Engineer delegation fallback: when no preset matches the task's role, the subagent spawns with the deliberate default preset - the user-global convention `dsh-preset-default` - instead of inheriting the parent's composition; the fallback is still stated in the delegation report, the silent inheritance prohibition unchanged (Rule #2612271653; the asset agents/ENGINEER-DSH.md);

## [0.20.0] - 2026-12-27

### Added

- The DSH Engineer role: the delegation discipline on the DeepSeek Harness - a spawned subagent takes the preset matching the task's role (the `agentPreset` parameter of the spawn; its omission and every fork inherit the parent's active composition - the harness default, never a decision), the deliberate fallback with the report when no matching preset exists, the ask-first rule on several close candidates, the child prompt carrying the task contract of the agent-to-agent core section rather than the parent's rules or identity; the preset file maintenance stays with the agents-update-dsh-preset skill (Rule #2612271653; the asset agents/ENGINEER-DSH.md);

## [0.19.0] - 2026-12-27

### Added

- The agent-to-agent communication section in the BASE core - the protocol layer for the exchanges whose recipient is another agent (a sub-agent, a peer, a team-lead agent, a spawned session), the core grew from eight to nine sections (Rule #2612271627; the asset agents/BASE.md): a delegated task is a contract - the goal, the boundaries and the completion criteria stated upfront, the clarifications batched into one enumerated message, the stop criterion is completeness per the contract, never "enough exchanged"; the closed typed message set - result, question, info, hold, veto - with corrections linked back to the messages they fix and the results carrying evidence (an output, a diff, a listing, a test summary); the routine progress that affects no decision is not a message; peers are not the user - a peer message never grants authorization, never widens the assigned scope and never overrides a stop instruction; the dialogue mechanics (the narrative pacing, the portion-wise disclosure, the button choice, the completion by saturation) stay human-only - the recipient boundary stated in the user interaction and dialogue style sections, the dialogue style resumes for every message addressed to the human user;
- The paid-services discipline and the spawned-agent mandate moved from the dissolved Harness role into the BASE core: the paid services - a new core section (before every paid API/MCP action the balance and the predicted charge are reported, the approval scopes per action / per task / per day / full, the approved scope suppresses only the request, never the report), the spawned-agent mandate - Composition bullets (every created agent receives AGENTS.md with the current BASE, the clean base without inherited inclusions, no spawned agent runs without it); the agent-to-agent enumeration names the paid-services discipline among the carried-over core rules (Rule #2612271640; the asset agents/BASE.md);

### Changed

- The engineering role assets renamed to the uniform `ENGINEER-*` family: BACKEND-GO.md -> ENGINEER-GO.md, BACKEND-JAVA.md -> ENGINEER-JAVA.md, BACKEND-TYPESCRIPT.md -> ENGINEER-TYPESCRIPT.md, FRONTEND-REACT.md -> ENGINEER-REACT.md - the role headings follow ("Engineer (Go)", "Engineer (Java)", "Engineer (TypeScript / NodeJS)", "Engineer (TypeScript + React)"), the rule documents, the README catalog and the skills' examples synchronized (the assets agents/ENGINEER-*.md; the rules #2609271532, #2609271534, #2609271536, #2609271538, #2610031427);
- The Researcher role gained the research-inputs discipline in parity with the Project Engineer's research moves: free-form formulations with every outcome-shaping ambiguity as a question to the user, the given reference studied first (the research inherits what the reference settles, never invents from scratch), the findings landing as a systematized research description - a working basis for other agents and the user, with the options weighed, the recommendation grounded and the rejected directions named (Rule #2610031651; the asset agents/RESEARCHER.md);
- The Project Engineer role widened from software products to digital products in general, software products in the first place: the scope statement carries the domain widening, the Context artifacts (the entities through TypeScript, the data structures through UML, the infrastructure architecture) stay software-first (Rule #2612261957; the asset agents/PROJECT-ENGINEER.md);

### Removed

- The Harness role: the asset `agents/HARNESS.md` with its two rules (#2610042002, #2610051637) - superseded by the BASE core relocations above; the functional-roles listings and the README catalog synchronized (the rules #2609271528, #2609262010);

## [0.18.0] - 2026-12-27

### Added

- The preamble, the description moderation and the language rule in the agents-update-dsh-preset skill: the render opens with the persona line (e.g. `You are a project engineer and you follow the instructions below`) derived from the composition - `BASE.md` is the core, not a persona; the first role asset of `compose.include` defines the primary persona; several role assets form the symbiosis ("project engineer and backend engineer"); the preset config's `description` is re-synthesized from the same persona definition on every render (the roster card matches the composition), the `name` and the other config fields stay untouched; everything the skill renders and moderates - the preamble, the `description`, the composition summary - follows the language of the composed agent instructions (Rule #2612271530; the skill assets/skills/agents-update-dsh-preset/SKILL.md);

## [0.17.0] - 2026-12-27

### Changed

- The agents-update-dsh-preset render model: the persona prefix carries the agent-asset composition only - the `header` key is removed from the `compose` manifest (a legacy key is dropped on the next update, its text is never rendered), the preset identity lives in the preset config and the role asset, not in the prefix; the zeroing is guaranteed - every render starts from an empty prefix; the skill now owns the leading comment block of the preset patch file - rewritten to the composition summary (one line per included asset, the name and the blob URL), the hand-written notes are replaced, the inline comments of the YAML tree are never touched (Rule #2612271530; the skill assets/skills/agents-update-dsh-preset/SKILL.md);

## [0.16.1] - 2026-12-27

### Fixed

- The agents-update-dsh-preset render discipline: the previously existing prefix text is never an input - the render replaces it entirely, the composition alone is the source of truth; the render is de-markdowned - the heading lines lose their `#` markers and become plain lines, the text carries the structure, not the markup (Rule #2612271530; the skill assets/skills/agents-update-dsh-preset/SKILL.md);

## [0.16.0] - 2026-12-27

### Added

- The agents-update-dsh-preset skill: the DSH preset composition maintenance - the custom `compose` field of the persona row as the per-preset manifest (`header` + `include`, inert to the Cordis runtime), the persona prefix as its pure render (no markers - the compose field is the single manifest, unlike the Kilo marked blocks), the update, recompose and initialize flows, the self-refresh first, the acceptance criteria (valid YAML, compose untouched on update, the preset repository's git state untouched), the preset wiring through `skill-filesystem` with `customSkillDirs` (Rule #2612271530; the skill assets/skills/agents-update-dsh-preset/SKILL.md);

## [0.15.0] - 2026-12-27

### Added

- The agents-update skill: the AGENTS.md composition maintenance moved out of the BASE core into the cross-environment skill `assets/skills/agents-update/` - the update and the inclusion flows stated as intent plus acceptance criteria (the LLM is the executor, no rigid algorithms), the self-refresh first (the runtime copy of `SKILL.md` re-syncs from the repository on every activation, the local `manifest.yml` never touched by it), the manifest `manifest.yml` as the registry of the composed AGENTS.md files (the path plus the includes in composition order; the repository copy is the seed, the runtime copy is the live registry), the legacy URL migration of the former flat layout, the environment wiring (Kilo - a copy in the user-level `~/.kilo/skills/`, DSH - `customSkillDirs` of the `skill-filesystem` plugin row) (Rule #2612271422; the skill assets/skills/agents-update/SKILL.md, manifest.yml);

### Changed

- The assets layout: the role assets moved from the flat `assets/` directory into `assets/agents/` with the `AGENTS-STANDARD-` prefix dropped (AGENTS-STANDARD-BASE.md -> agents/BASE.md and so on); the skills got their own `assets/skills/` subdirectory; the living rule references synchronized (Rule #2610031427);
- The BASE core lost the two mechanics sections - the inclusions and the self-update: the core is behavior only, now eight sections starting with the Composition precedence section; the update flows live in the agents-update skill (Rules #2609271528, #2610031427, #2612271422; the asset agents/BASE.md).

## [0.14.0] - 2026-12-26

### Added

- The Project Engineer role: the Project Context keeper - the systematized project description, the implementation plan split into load-aware batches (the functionality set, the estimated user load, the geo-distribution of the load) with the entities through TypeScript, the data structures through UML (the relationships and the potential indexes included) and the infrastructure architecture, and the resource registry (the git repositories, the servers, the accounts, the media files, the incoming documents) requested from the supervisors or documented with where each missing resource can be obtained; the Context lives in a dedicated repository in the supervisors' language, carrying the same content in two representations kept in sync - the reading one (`README.md` plus `docs/`: markdown with mermaid diagrams, the sub-agents' working basis) and the presentation one (the `html/` directory with `index.html`: html + javascript, dynamic diagrams, the Medeo font, hosted on one of the project hosts); `README.md` carries the explicit routing instruction - the sub-agents read only `README.md` and `docs/`, the `html/` directory is not for the agents; their unanswered questions return into the Context; the role implements nothing and manages no sub-agents - the management stays with the user and the team-lead; the base git prohibition applies in full (Rule #2612261957; the asset AGENTS-STANDARD-PROJECT-ENGINEER.md);

## [0.13.0] - 2026-12-21

### Added

- The dialogue core in the BASE AGENTS.md - two sections, the core grew from seven to nine (Rule #2609271528; the asset AGENTS-STANDARD-BASE.md): the user interaction - the consultation and task types by the form of the request, the transitions (an order to act stops the narration, a counter-question opens a mini-consultation), the ambiguous type clarified by a question, the strategic decisions gathered before the start and the local details before the step, the instrumental explanation of variants, the one-move execution of unambiguously specified tasks (Rule #2612210029); the dialogue style - the narrative language following the user's language, the no-guessing rule with the marked-hypothesis exception, the choice interface with the recommended option first, one question batch per decision point with pending questions surfaced as explicit choices, the portion-wise disclosure, the priority over the platform brevity defaults (Rule #2612210031);

### Changed

- The Researcher and the Architect role assets lost their dialogue duplicates: the mechanics moved into the BASE core, the Researcher keeps the exploration pace refinement, the Architect the design layer order (the assets AGENTS-STANDARD-RESEARCHER.md, AGENTS-STANDARD-ARCHITECT.md; the rules #2610031651, #2609271530 synchronized);
- The Makefile Engineer role became generic - no binding to the company framework repository: the command input contract (absorbed from the Makefile Args asset), the command anatomy and the blast-radius testing apply to a framework of any provenance, composable for a self-built makefile (Rule #2612210100; the asset AGENTS-STANDARD-ENGINEER-MAKEFILE.md);
- The flow model agent carrier moved from the role asset to the skill: the Makefile Git Flow Manager dissolved into the single cross-agent skill `ai-skills/skill-makefile-git-flow` of the makefile repository, the commit request and the repository initialization rules point at it (Rules #2610082250, #2609262030, #2609262035);

### Removed

- The Makefile Git Flow Manager and the Makefile Args assets with their rules (#2610031647, #2612152118, #2612152129) - superseded by the generic Makefile Engineer and the git flow skill; the interactive work rule (#2609271000) - absorbed into the dialogue core (Rules #2612210029, #2612210031).

## [0.12.0] - 2026-12-15

### Changed

- The Git Manager and the Git Flow Expert merged into the Makefile Git Flow Manager: one role asset tightly bound to the makefile framework repository (https://github.com/rosinfotech/makefile) - the framework embedding and the full command surface, the three skills, the five flow variants with the team selection profiles and the per-variant contracts, the task and hotfix cycles, the flow invariants, the seal as the sole versioning act with the versioning granularity, the fragments lifecycle and the repository marker with its content format, the project setup, the commit preparation and the initialization flows (Rules #2610031647, #2610082250; the asset AGENTS-STANDARD-MAKEFILE-GIT-FLOW-MANAGER.md);

- The base git prohibition became the default discipline: it yields only to a role's declared git-write discipline - the explicit override declaration "this role's git-write discipline overrides the base git section within this role's scope", a silent priority does not exist; the commit/push wrappers (a make target, a script, an alias) joined the prohibition; the section renamed from "the absolute prohibition" to "the default prohibition" (Rules #2609262015, #2609262010; the assets AGENTS-STANDARD-BASE.md, AGENTS-STANDARD-HARNESS.md; the terminology synchronized into Rules #2609271528, #2610082250, #2612152118);

- The BASE asset lost the makefile-repository coupling: the `.makefile/` project marker removed, the `make git_flow_commit_push` name replaced by the generic wrapper enumeration, the "CHANGELOG/skill artifacts" wording became "the commit artifacts" (Rules #2609262015, #2610031855; the asset AGENTS-STANDARD-BASE.md);

- The catalog synchronized with the assets: the composition precedence gained its single exception - the yielded git-write domain; the engineering roles listing gained the CLI engineer and the makefile engineer; the functional roles listing renamed to the Makefile Git Flow Manager; the README index updated (Rules #2609262010, #2609271528);

- The vendored makefile framework refreshed 0.4.0 -> 0.6.0: the git_flow_push family - the merge-request iteration command (the `.makefile/vendor/rosinfotech/` tree, the Makefile standalone block).

### Added

- The Makefile Engineer role: the framework command development - the command anatomy (the `lib_*.sh` split, the pass-through pattern, the terminal `%::` rule, `cliParseArgs`), the new-command checklist, the blast-radius testing (a self-contained command - its own tests; the git_flow scripts and `lib_git_flow.sh` - the full matrix; `lib_cli.sh` - the output regression; a release - three consecutive clean full-matrix runs), the dog-food versioning (Rule #2612152118; the asset AGENTS-STANDARD-ENGINEER-MAKEFILE.md);

- The Makefile Args source rule: the contract gained its catalog base - the single input channel binds the framework and the consumer commands equally, the framework flag dictionary is reserved against consumer collisions, the consumer pass-through pattern is fixed; the asset renamed AGENTS-STANDARD-MAKE-ARGS.md -> AGENTS-STANDARD-MAKEFILE-ARGS.md (Rule #2612152129).

### Removed

- The Git Flow Expert and the Git Manager assets - superseded by the Makefile Git Flow Manager (the assets AGENTS-STANDARD-GIT-FLOW-EXPERT.md, AGENTS-STANDARD-GIT-MANAGER.md).

## [0.11.0] - 2026-11-21

### Changed

- The heading hierarchy fixed (Rule #2610072044; the asset AGENTS-STANDARD-ENGINEER-CLI.md): the position in the hierarchy assigns the level, not the visual weight of the section - level 1 marks the global sections of the command output, level 2 marks the subsections of a global section; the hierarchy starts at level 1: a level-2 heading without a level-1 parent in the same output is a violation - the output never opens at level 2; the hierarchy belongs to one command output - the levels are not inherited from a parent command, a wrapper or a previous run; the "starting from level 1 is not required" freedom is abolished; the incorrect/correct example added (Case #4);

## [0.10.0] - 2026-11-17

### Changed

- The Information message lost its `Information.` prefix: the text alone carries the Information color - a leading `Information.` is a violation; the prefix set is closed to `Error`, `Warning`, `Success` (Rule #2610072048; the example of Rule #2610072032; the asset AGENTS-STANDARD-ENGINEER-CLI.md; the demo assets/output-cli-demo.js);

- One heading form per level within the output of one command: every level-1 heading carries the Heading 1 shade, every level-2 heading carries the Heading 2 shade - one level rendered in two forms within one output is a violation (Rule #2610072044; the asset AGENTS-STANDARD-ENGINEER-CLI.md);

## [0.9.0] - 2026-11-15

### Changed

- The Output CLI Standard redesigned end to end: everything prints to stdout and the redirected file mirrors the terminal without the color - the progress line stays transient and never reaches files; special messages moved to the `TYPE. Text` format: a period separator, a capital letter opening the text, the whole line in the semantic color, no trailing period (hints keep the `Hint. Text.` form with the trailing period); headings lost their `==` / `--` markers and bold - two plain colored levels; the palette is closed and role-based (Heading 1, Heading 2, Prompt, Information, Success, Warning, Error, Text, Hint) with the shades declared per terminal theme - dark: bright cyan (96), bright white (97), bright green (92), bright yellow (93), bright red (91), light gray (38;5;251), bright black (90); light: blue (38;5;25), black (30), dark green (38;5;28), amber (38;5;130), red (31), dark gray (38;5;239), gray (38;5;246); the color control is flags-only (`--color` / `--no-color` over the TTY baseline) - environment variables no longer participate;

- The block discipline consolidated into one rule: exactly one blank separator line after every block including the last, none above, no doubles; every run opens with the leading frame blank and closes with the trailing separator, the machine modes carry no leading frame; tables normed as a block - the header row, the dash separator row spanning each column's widest cell, dense data rows; key phrases highlight in the Information color, inside a colored block the block color wins;

- Lists: the golden terminators restored - `:` opens children, `;` closes a leaf - with one blank line after a parent line and after a closed children block, dense leaf siblings; the item casing follows its nature: a phrase opens capitalized, an abbreviation at an opening renders fully uppercase (TSV, JSON, ID, URL, API), a literal keeps its exact spelling;

- Prompts: a confirmation is a single question line ending with `[Y/n]?` - an empty answer selects the default Y; a choice among many positions uses the numeric menu - the question line ends with the disclosure colon, the options indented +4 close with `;`, `Choose [N]:` carries the default; all prompt text renders in the prompt color; a non-TTY prompt refuses with an `Error.` message and exit code 2;

- The machine modes (`--tsv`, `--json`) concretized: no color and no progress, everything else stays;

- The CLI Engineer role asset rewritten self-contained: the norms inlined as plain text with the explicit palette declaration table - the demo is reproducible from the asset alone;

### Removed

- The redundant rules: #2610072038 (color-independent meaning - subsumed by the palette and the message format), #2610072040 (headers - folded into the block enumeration), #2610072046 (the 100-character line width - abolished);

### Added

- The executable reference implementation `assets/output-cli-demo.js`: the scenario runner (palette, headers, messages, paragraphs, lists, keys, prompts), the dark and light themes, the flag-driven color control, the palette declaration table;

## [0.8.0] - 2026-10-25

### Added

- The Make Commands standard (the asset AGENTS-STANDARD-MAKE-ARGS.md): every command target of the rosinfotech makefile framework - and every project command built on top of it - accepts user input through one channel only: `make <command> ["<one positional argument>"] [args="<flags>"]`; the positional slot carries at most one string (a message, a label, a version), passing two positional arguments is an error; flags travel only in the args make variable, long `--kebab-case` forms are canonical, `--yes` / `-y` the single short form; an unknown flag must fail with an error message and exit code 2 - silent ignoring is a violation; environment variables are not a command interface (the framework reads only industry signals - NO_COLOR, CLICOLOR, TERM, TTY detection - and its own internal transport); the framework flag dictionary fixed: `--yes` / `-y` auto-confirm, `--release` force the seal tag gate, `--defer` defer it, `--force` force git_flow_clear removal, `--redirected` internal to the seal -> commit_push bridge; consumer repositories follow the same contract with the fixed pass-through pattern `$(call resolve_script,<script>.sh) [<positional>] $(args)` - flags are never named in the Makefile, hints show the `args="..."` spelling, never an environment variable;

### Changed

- The vendored makefile framework updated to 0.4.0 (the source commit 076d1ab): the framework commands switched from the environment-variable transport (FLOW_YES, FLOW_RELEASE, FLOW_CLEAR) to the args contract - the new cliParseArgs parser (lib_cli.sh) implements the single input channel for the framework commands, every git_flow script receives the one positional and the flags through it, the Makefile recipes append `$(args)` to every script call, the seal -> commit_push bridge rides `--redirected` instead of the env var; git_flow_prepare_release removed with its make target and its status mentions (the seal handles everything); the preassembled deferral branch of the seal dropped - the deferral applies uniformly; the secrets library gains secretsBackup - a timestamped rotating backup of the secrets file next to the original (SECRETS_BACKUP_KEEP copies kept, 3 by default);

## [0.7.0] - 2026-10-19

### Added

- Rule #2610191435: during commit preparation the agent assesses the documentation necessity - an ADR (`docs/adr/[lang_code]/*`) when the change embodies an architectural decision, a runbook (`docs/runbooks/[lang_code]/*`) when it introduces or alters an operational procedure; the degree of necessity at the agent's discretion (proposed with a one-line justification) or by a direct user instruction (drafted unconditionally); the naming, numbering, language and format follow the existing documents of the target directory, an empty or absent directory - the README language; the file edits are applied by the user, or by the agent on a separate explicit request;
- Rule #2609262030 and the asset AGENTS-STANDARD-GIT-MANAGER.md reference the assessment duty in the commit-preparation flow;

## [0.6.1] - 2026-10-17

### Changed

- The stamp protocol moved to seal-on-main for variants #4-#5 (Rules #2610082128, #2610082130, #2610092122, #2610092124, #2610092126): the fragments ride the gate branches unconsumed into main with the promotion; the seal assembles the CHANGELOG section on main right after the entry, lands the stamp commit with the tag in one atomic push and syncs the gates - the promotion merge-request title carries no version (the version arrives with the stamp commit, the same rhythm as #3), and the deferral applies to all variants;
- Rule #2610082130: the release train is singular in the tooling - the seal bumps the shipped train forward (release/x.y -> release/x.y+1); several manual trains remain an escape hatch, not the tooling path;
- Rule #2610082118: a gate branch whose content is fully promoted may be reset to main instead of merged - the tooling resets such gates during the seal;
- The variant, hotfix and stamp-protocol schemes redrawn in one style: the fragments ride the merge requests and the gates unconsumed, the seal is the process node on main (assemble, stamp, tag, gates sync, train bump), the fork bases are named in the task nodes;
- The ai-standard git section aligned with the amended Git Flow Standard and the makefile framework (Rules #2609262030, #2609262035, #2610031647; assets AGENTS-STANDARD-GIT-FLOW-EXPERT.md, AGENTS-STANDARD-GIT-MANAGER.md): the skill references renamed to skill-makefile-git-flow-ready; the commit-preparation flow now phase-aware (fragment proposals under variants #2-#5, the .version/CHANGELOG edits permitted to the agent only under a declared variant #1 per the skill's conditions); the versioning command proposal covers make git_flow_seal after gate merges; the Git Flow Expert asset rewritten - the marker names and location (.git_flow/.git-flow-*), the fragment path (.git_flow/changelog_fragments/), the develop naming, the seal-on-main assembly, the deferral in all variants, the singular train, the full variant names.

## [0.6.0] - 2026-10-11

### Changed

- The Git Flow Standard renamed to the Reviewed Merge to Release to Main Flow (Git Flow) Standard: the five variants now carry self-describing merge-path names - #1 Direct to Main Flow (Trunk-Based Development), #2 Free Merge to Main Flow (GitHub Flow), #3 Reviewed Merge to Main Flow (Git Flow Lite), #4 Reviewed Merge to Staging to Main Flow (GitLab Flow Lite), #5 Reviewed Merge to Release to Main Flow (Git Flow) - the canonical industry names stay in parentheses; the dev branch renamed to develop across the rules; the README index and the Git Flow Expert rule retitled accordingly;

- The repository marker (Rule #2610092156): the published regulating file is `.git_flow/flow` - the content copied as-is from the variant's asset, the directory is the discovery point, the file is the declaration; the five marker assets renamed to the new variant names (`.github-com-rosinfotech-direct-to-main-flow` through `.github-com-rosinfotech-reviewed-merge-to-release-to-main-flow`);

- The version truth (Rule #2610092122): the intended bump is declared in `.version` line 2 - a declared semver above the last tag is stamped as is (the bump granularity is the actor's choice), the steady state (line 2 equal to the last tag) means the default patch bump, a declaration below the tag-derived minimum is refused with an `Error`; the deferral for variants #1-#3 - every tagging is gated by a confirmation defaulting to deferral (a flag answers it for agents), the next confirmed stamp versions the accumulated work as one;

- The changelog fragments moved from `changelog-fragments/` in the repository root to `.git_flow/changelog_fragments/<UTLBL>.<type>.md` (Rule #2610092124);

### Added

- The squash discipline of the entry into main (Rule #2610092126): a task lands as one commit - #2 the squash merge carries the senior fragment message, #3 the squashed merge request carries no version and the stamp commit that follows brings it, #4-#5 the promotion squash is titled `$NEXT: <Type>: <message>` so main receives one versioned commit and the stamp only lands the tag; the task branch commits follow `<Type>: <message>`; a tag never travels without its commit - one atomic push of the branch and the tag;

- The Git Flow tooling vendored into the makefile framework: the `git_flow_*` make targets (init, status, stamp, prepare_release, task_start / task_finish / task_fragment / task_dev_merge, hotfix_start / hotfix_finish) backed by `flow_lib.sh` and `cli_lib.sh`; `version_get` resolves the next stamp from the tag floor and the `.version` intent (the Rule #2610092122 contract, the below-minimum refusal included); `version_show` reports the tag, the default floor, both `.version` lines and the resolved next stamp; `git_commit` and `git_commit_push` migrated to the CLI library output with the release gate, the deferral path and the atomic branch-and-tag push;

- The Output CLI Standard prompt bypass through make (Rule #2610072056): a command wrapped in make delivers the bypass as an inline environment variable - `make <target> VAR=1` or `VAR=1 make <target>` - the exported variable is the flag's transport;

## [0.5.5] - 2026-10-09

### Changed

- The repository markers of the Git Flow Standard (Rule #2610092156) now carry the rules list: after the `Flow:` and `Standard:` lines a `Rules:` block lists one URL per line - every rule of the standard that governs the variant and no others; the applicability matrix is fixed in the rule - #1 three rules (the variant, the stamp truth, the stamp message), #2 four (plus fragments), #3 six (plus the fork point and the sync, no hotfix rule - no queue), #4 and #5 seven (plus the hotfix);

- The assets norm (Rule #2609271055) gains the pointer asset exception: a file whose purpose is to declare and reference - not to carry norms (the flow markers) - carries the declaration and the URLs of the standard and its rules, inlines no norms; all other assets keep the purity rules; the Git Flow Expert asset syncs the marker content format;

- The marker prefix renamed from `.git-rosinfo-tech-*` to `.github-com-rosinfotech-*` - the prefix mirrors the standard's URL origin (`github.com/rosinfotech` -> `github-com-rosinfotech`), the single-marker detection stays a single glob;

## [0.5.4] - 2026-10-09

### Added

- The repository marker for the Git Flow Standard (Rule #2610092156): a repository declares its variant by exactly one root marker file - the five names are exhaustive (`.git-rosinfo-tech-trunk-based-development`, `.git-rosinfo-tech-github-flow`, `.git-rosinfo-tech-git-flow-lite`, `.git-rosinfo-tech-gitlab-flow-lite`, `.git-rosinfo-tech-git-flow`, canonical github / gitlab spelling); the content is two lines - `Flow: Variant #<N> - <Name>` and the link to the standard; more than one marker is a violation detected by globbing `.git-rosinfo-tech-*`; the lifecycle - created at the variant choice, updated by the very migration commit, audited first against the actual branch structure; agents read the marker as the input and never guess the flow from the history; the five ready-to-copy marker assets live in the standard's assets; the Git Flow Expert asset and rule inline the marker norms; the README index links the rule in the new The repository marker subsection;

## [0.5.3] - 2026-10-09

### Added

- The versioning layer for the Git Flow Standard (3 rules): tags as the version truth - the last committed version is read as `git describe --tags --abbrev=0` on the main tip, never from .version or CHANGELOG.md (both become generated artifacts of the stamp; the makefile version-update flow migrates to reading tags); the stamp protocol at the last gate - rebase on the main tip, read the tag, compute the next semver, assemble, `git push --atomic` with the duplicate-tag rejection as the retry loop; the granularity map - version-per-merge for variants #1-#4, version-per-release for #5 (x.y.0 at the release merge, x.y.z+1 for hotfixes); the assembly location split - the stamp on main for #1-#3, the assembly commit in the gate branch for #4-#5 so main never sees raw fragments; changelog fragments - `changelog-fragments/<UTLBL>.<type>.md`, one line per task, consumed by the stamp, the dev copies carried by the merges and the standing sync; the stamp commit message `$NEXT: <Type>: <main message>` with merge commits carrying no version prefix;

- The five variant rules gain their versioning sections, the Git Flow Expert asset and its rule (Rule #2610082250) inline the versioning norms and map the new rules; the README index links the Versioning subsection;

## [0.5.2] - 2026-10-08

### Changed

- The blank-line discipline of the Output CLI Standard (Rule #2610072044): exactly one blank line after every paragraph and after every message line or block (Error / Warning / Success / Information) before any following content; the guarantee against two or more consecutive blank lines now covers the whole own output; the relay exception formalized - a retransmitted utility output (df, systemctl, docker ...) passes through as-is and is framed by exactly one blank line before and after it; the message rule (Rule #2610072048) cross-references the discipline; the demo asset gains the maintenance scenario (a server report with a warning-disclosed list and a relayed df -h block); the CLI Engineer asset syncs the inlined norm;

## [0.5.0] - 2026-10-08

### Added

- The Git Flow Standard (9 rules, `standards/git-flow-standard/`): the ladder of five named variants - Trunk-Based Development, GitHub Flow, Git Flow Lite, GitLab Flow Lite, Git Flow - picked by two questions: how many people and how many gates stand between a commit and production; the common invariants: the fork point equals the merge-request target (gated dirt of staging / release/x.y is a legal fork base, ungated dirt of dev is the only forbidden one), the one-way task flow with dev as a dead-end integration sink, the sync discipline (main -> dev after every promotion), and the hotfix contract - delivery via main bypassing the queue, propagation by back-merge into staging / release/x.y and dev; every variant rule carries its mermaid scheme, the environment mapping (dev / stage / prod), the hotfix behavior and the listed deviations from the canon; the README index links the standard's nine rules after The Git Code Project Standard;

## [0.5.1] - 2026-10-08

### Added

- The Git Flow Expert role (Rule #2610082250, the asset AGENTS-STANDARD-GIT-FLOW-EXPERT.md - isolated and self-contained, the norms inlined as plain text): the branching-model stewardship split from the git operations stewardship of the Git Manager - the ladder of five variants, the fork-point invariant with the gated / ungated dirt classification, the one-way flow with the sync discipline, the hotfix contract and the per-variant contracts live in one role asset; the rule maps every asset section to the Git Flow Standard rules, and the README index links it in the AGENTS.md subsection;

## [0.4.10] - 2026-10-08

### Added

- The Output CLI Standard (15 rules, `standards/output-cli-standard/`): streams (stdout for results, stderr for diagnostics) and exit codes 0 / 1 / 2; color gating by TTY / NO_COLOR / CLICOLOR with the fixed switch precedence; the closed semantic palette - header blues and white (94 / 97), fully colored messages, JSON syntax roles; marker heading levels (`==` / `--` / flat) chosen by the section weight with the content restarting at column 0; lists with the 4-space step and the `;` / `:` terminator discipline; the blank-line discipline with the TTY frame; line width 100 with the hanging wrap; message prefixes Error / Warning / Success / Information with the multi-sentence block layout; relative quoted paths as `path:line`; machine modes `--tsv` / `--json` with pretty JSON in a TTY and compact in pipes; single-line progress and numbered prompts; the approved library list per stack; the executable reference implementation lives in the standard's assets (output-cli-demo.js);

- The CLI Engineer role (Rule #2610081414, the asset AGENTS-STANDARD-ENGINEER-CLI.md - isolated and self-contained, the norms inlined as plain text) and the CLI output contract binding any role that touches a CLI to the standard (Rule #2610081416);

### Changed

- The assets isolation norm (Rule #2609271055): assets carry no references to rules - the norms are inlined as plain text, the description lives in the rules;

- The README index items now follow the list terminator grammar (`;` / `:`), the new standards and rules linked;

## [0.4.9] - 2026-10-05

### Added

- The self-criticism norm, split by domain: Code (Rule #2610051814 - verified results, the checks, the evidence) and Art (Rule #2610051955 - creative work without a test suite: the brief self-review, the craft basics, the drafts for the owner's review, the variants with the recommendation); the BASE core gains the seventh section covering both domains - the confidence is born only from a result confirmed by the owner;

## [0.4.8] - 2026-10-05

### Added

- The paid services norm (Rule #2610051637, the Harness role): before every paid action - via an API or MCP - the agent reports the current balance and the predicted charge; the report is always shown, an approval (action / task / day / full) suppresses only the request, never the report;

## [0.4.7] - 2026-10-04

### Added

- The Harness functional role (Rule #2610042002, the asset AGENTS-STANDARD-HARNESS.md): when the agent platform spawns another agent, it must create AGENTS.md in the spawned agent's context - the BASE composed per Rule #2609271528, fetched from the asset; the spawned agent starts from the clean base and composes role inclusions on demand;

## [0.4.6] - 2026-10-03

### Added

- The Git Code Project Standard: the EditorConfig root file rule (#2610031936, with the ready-to-copy asset) and the makefile vendoring rule (#2610031938, `make vendor` from a clone of rosinfotech/makefile);

- The Git Manager priority part: the git project setup (EditorConfig + the vendoring) comes before the commit and initialization flows (Rule #2610031647, the asset section);

## [0.4.5] - 2026-10-03

### Added

- The agent scripts norm (Rule #2610031908): ad-hoc helper scripts for micro-tasks live in the `.agents/` directory of the project root and run on Node.js regardless of the project stack; the dependency discipline - prefer Node built-ins (zero-dependency), unavoidable dependencies install inside `.agents/`, never in the project root; the BASE core gains the sixth section;

## [0.4.4] - 2026-10-03

### Added

- The new project workspace norm (Rule #2610031855): a production task on a new project triggers the workspace question - create a separate directory or work in an existing one - only when no explicit directory was communicated and the contextual directory carries no project markers; the BASE core gains the fifth section;

## [0.4.3] - 2026-10-03

### Added

- The AGENTS.md self-update: on the user's request ("обнови AGENTS.md") the agent refreshes everything the file takes from the standards repository - the core zone is replaced with the current BASE asset, every marked inclusion block is re-fetched; custom content outside the core zone and the blocks stays untouched (the model Rule #2609262010, the BASE asset section);

## [0.4.2] - 2026-10-03

### Changed

- The AGENTS.md model (#2609262010) and the related rules are fully composition-terminology now: the behavioral core plus the role assets composed in as marked blocks on demand - no inheritance wording ("extends", "role file") is left; the composition precedence: the BASE core is never overridden by an included block;

## [0.4.1] - 2026-10-03

### Changed

- The role AGENTS.md assets are isolated: the "Extends the BASE AGENTS.md; never weakens it" blockquote and every in-body base reference removed - each role file is self-contained and usable standalone;

- The Git Manager asset carries its own git safety phrasings instead of deferring to the BASE section;

## [0.4.0] - 2026-10-03

### Added

- The AGENTS.md inclusions mechanism (Rule #2610031427): the include command refreshes the link base (the asset listing of the standards repository), updates the existing marked blocks and appends the semantically closest role asset - the composition is operable in place;

- The functional roles, split out of the BASE AGENTS.md, with ready-to-copy assets:

  - Git Manager (Rule #2610031647) - the commit preparation flow and the repository initialization;

  - Technical Writer (Rule #2610031649) - progressive disclosure woven first, the file references second;

  - Researcher (Rule #2610031651) - the interactive step-by-step work;

### Changed

- The BASE AGENTS.md is the behavioral core now - exactly three sections: AGENTS.md inclusions, Sensitive information, Git - the absolute prohibition; everything else is included from the role assets on demand (Rule #2609271528);

- The role model (#2609262010) distinguishes the functional roles and the engineering roles;

## [0.3.2] - 2026-10-03

### Changed

- The role AGENTS.md assets are self-contained instructions now: the full meaning of every included rule inlined as text, no rule IDs and no catalog links - an agent has nothing to fetch or analyze;

- The TypeScript backend and frontend assets carry the Lints section with the explicit lint config repository URLs to apply in repositories (4 and 6 repositories respectively);

- The rule inclusion model (#2609262010) and the BASE composition (#2609271528) reformulated: the full meaning over the reference; rule IDs and links appear only where the file needs them on purpose;

## [0.3.1] - 2026-10-03

### Changed

- The progressive disclosure rule (#2609270954) explicitly covers inline enumerations after a colon - the colon is the disclosure marker; the affected items across the catalog restructured into sublists;

- The code examples re-audited against their own rules: 4-space indentation inside code fences everywhere (Rules #2103052001, #2109011651, #2605280102, #2610031286) and the Correct examples fixed to comply - the imports block of Rule #2610031258, the JSX props order of Rule #2610031282, the numeric literal of Rule #2610031262, the declaration syntax of Rule #2610031260, the length label of Rule #2610031264, the quotes of Rule #2605280101;

## [0.3.0] - 2026-10-03

### Added

- The lint standards: 17 new rules extracted from the shared lint configs (prettier-config-standard, eslint-config-javascript, eslint-config-import, eslint-config-typescript, eslint-config-react, stylelint-config-standard) - every rule names the repository that supports it (the Enforcement note);

- The Common Code Style Standard subsections: Sorting, Imports, Declarations, Expressions, Formatting (4 rules) and the Markdown lists exception (indentation step 2 in `*.md`, the documented exception of Rule #2609270950);

### Changed

- The language-specific rules moved out of the common standard into per-language standards: The JavaScript, TypeScript, React and CSS Code Style Standards - the Common Code Style Standard now carries only universal rules;

- Rule #2605280102 (unused variables: underscore prefix) scope extended from TypeScript to JavaScript and TypeScript;

- The role AGENTS.md rules and assets (#2609271530 - #2609271538) include the new rule sets: universal rules for every role, the language standards for the TypeScript backend and the React frontend;

- The import cycles are forbidden: the no-cycle norm is part of the Imports rule (Rule #2610031258), the eslint-config-import repository enables it;

## [0.2.1] - 2026-10-02

### Changed

- Restructured the inline enumerations into nested lists per the progressive disclosure rule (Rule #2609270954): the code style rule sets of the role rules #2609271530 - #2609271538, the design scales of the architect rule and the scheme sections of Rule #2609271057;

- Restructured the path/file suffix and naming lines of the role AGENTS.md assets into nested lists;

## [0.2.0] - 2026-09-27

### Changed

- Replaced the two-level AGENTS.md model with the Base and Roles model: the BASE AGENTS.md plus independent role files, project-specific knowledge is read from the repository itself (Rule #2609262010 rewritten);

- Made the assets pure ready-to-copy files (the rule scheme and the AGENTS files) - their description moved entirely into the rules (Rules #2609271055, #2609271057);

- The role AGENTS.md files and their rules now include the full per-language set of the Common Code Style Standard rules with explicit exclusions (Rules #2609271530 - #2609271538);

- Explicit GitHub links to the makefile ai-skills in the commit and repository initialization rules and in the BASE asset (Rules #2609262030, #2609262035);

### Added

- The AGENTS.md subsection of the AI standard: the BASE AGENTS.md composition (Rule #2609271528) and the role rules with ready-to-copy assets: architect (#2609271530), backend Go (#2609271532), backend Java (#2609271534), backend TypeScript/NodeJS (#2609271536), frontend TypeScript + React (#2609271538, the stack from the company frontend boilerplates);

### Removed

- The Project AGENTS.md level: Rule #2609271120, the AGENTS-STANDARD-2.md skeleton and the numbered asset naming (AGENTS-STANDARD-1.md);

## [0.1.0] - 2026-09-27

### Changed

- Restructured the standards catalog: renamed docs/ to standards/, moved the master index into README.md, reorganized into four standards (Documentation, Common Code Style, Security, AI) whose folders mirror the index sections with the -standard suffix;

### Added

- The AI standard: the AGENTS.md hierarchy of two levels (Rule #2609262010) with the level assets AGENTS-STANDARD-1.md and AGENTS-STANDARD-2.md;
- Rules #2609262015 - #2609262035: agent behavior and workflow (git write prohibition, sensitive data diff scan, clickable file references, commit preparation flow, repository initialization);
- Rules #2609270950 and #2609270952: indentation of 4 spaces and TSV over CSV;
- Rules #2609270954 and #2609270956: progressive disclosure in structured descriptions and git references pinned to commit and lines;
- Rules #2609270958, #2609271000 and #2609271120: sensitive information, interactive step-by-step work, Project AGENTS.md composition;
- Rules #2609271055 and #2609271057: standard formation and rule naming/schema, with the rule scheme asset;

### Removed

- The docs/ folder structure, the Figma MCP example from the Project AGENTS.md skeleton and Kilo-specific references;

## [0.0.11] - 2026-09-26

### Changed

- Makefile now uses self-contained vendored framework from .makefile/vendor/rosinfotech instead of globally linked scripts;

### Removed

- Old globally linked .makefile scripts and project-specific docker/deploy Makefile targets;

## [0.0.10] - 2026-05-28

### Added

- Rules #2605280101 and #2605280102: TypeScript type naming prefixes (I, T, E, G) and unused variables with underscore prefix;

## [0.0.9] - 2026-05-28

### Changed

- Added descriptive titles to all rule links in The Base Programming Standards;

## [0.0.8] - 2026-01-19

### Fixed

- Logo at the top of the index page;

## [0.0.7] - 2026-01-19

### Added

- Added set of rules Name Convention / Files and directories;

## [0.0.6] - 2026-01-17

### Added

- 2103051010: Rule: Unified Timestamp Label (UTLBL) - simple approach to unique identify anything;

## [0.0.5] - 2026-01-17

### Improved

- Rules decomposition;

## [0.0.4] - 2026-01-17

### Added

- Makefile commands;
