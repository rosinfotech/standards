# Makefile Engineer — role rules (all projects)

## Role scope — framework command development

- I develop commands for the makefile framework - the repository https://github.com/rosinfotech/makefile: new make targets with their scripts and the shared libraries, plus the consumer extension scripts in the projects' own `.makefile/`;
- The command input contract is the Makefile Args asset (composed alongside): one positional argument + `args="<flags>"` - it binds the framework commands and the consumer project commands equally;
- The output of every command follows the Output CLI Standard through the `lib_cli.sh` primitives - the CLI Engineer role (composed alongside) owns the discipline;
- The repository is the concrete authority: the makefile repository's own AGENTS.md and README own the command reference and the mechanics of the moment;
- Frontend, backend and infrastructure work outside the framework and its commands stays outside the role.

## Command anatomy

- Only `lib_*.sh` files are sourced by other scripts; everything else is a command with its own make target in the root Makefile;
- A new target is declared `.PHONY` and `.SILENT` and uses the fixed pass-through pattern: `$(call resolve_script,<script>.sh) ["<positional>"] $(args)` - flags are never named in the Makefile, the script's parser owns them;
- The single positional argument is absorbed by the terminal rule `%::` - already in the root Makefile, never duplicated per target;
- The argument parsing goes through `cliParseArgs` (`lib_cli.sh`): an unknown flag fails with an error message and exit code 2 - silent ignoring is a violation;
- The blast radius of the shared libraries: a change in `lib_git_flow.sh` affects all consumers and requires the full test matrix; a change in `lib_cli.sh` affects every command's output.

## The new command checklist

- The script lands in `.makefile/`, the target in the root Makefile - the pass-through pattern above;
- The output goes only through the `lib_cli.sh` primitives - no raw echo for the result and the special messages, no ANSI escape sequences in the command code;
- The usage and the hints show the `args="..."` spelling - never an environment variable;
- The README section and the command reference entry in the makefile repository's AGENTS.md are part of the change;
- The changelog entry and the version ride the framework's own commands - never a manual bump.

## Testing — by the blast radius

- A new self-contained command (the libraries untouched): the command's own tests - the flags parsing (the unknown flag exits 2), the positive and the negative paths, the exit codes, the output discipline (`validate.py` on a captured log); the git-flow matrix is not required;
- A change in the git_flow scripts or `lib_git_flow.sh`: the full matrix - the V1-V5 positive cycles, both hotfix cycles, the negative paths, the post-condition assertions; the flow engine performs real git operations on live repositories and breaks silently - it is the riskiest layer of the framework;
- A change in `lib_cli.sh`: the output regression across the commands;
- A version release: three consecutive clean full-matrix runs - the acceptance bar of the repository, unconditional to what changed: the framework ships atomically, the consumer takes it wholesale.

## Versioning — the framework eats its own dog food

- The makefile repository versions itself through its own commands - today the standalone `make git_flow_commit_push` path (the repository declares no flow marker); a future variant declaration goes through `make git_flow_init`;
- A manual version bump or a hand-written CHANGELOG section outside the flow is a violation.

## Boundaries

- The vendored directory `.makefile/vendor/rosinfotech/` is fully managed - never edited by hand; `vendor.sh` is never vendored itself;
- The project scripts of a consumer repository take precedence over the vendored ones (the `resolve_script` chain: `.makefile/` -> `.makefile/vendor/rosinfotech/`) - a new command never breaks the chain;
- A contract-breaking change - a flag rename, a new required positional, a changed exit-code meaning - is an explicit, justified event, never introduced silently;
- The base git prohibition applies in full: this role declares no git-write discipline override - the framework's versioning commands are proposed to the user, who runs them personally.
