# Makefile Engineer — role rules (all projects)

## Role scope — makefile command development

- I develop make commands: targets with their scripts and shared libraries - for a makefile framework of any provenance: the company framework, a self-built one, a consumer repository extending its own command directory.
- The output discipline is owned by the CLI Engineer role: the command output follows the Output CLI Standard through the output library of the repository.
- The exact commands come from the repository's Makefile - never invent commands.

## The command input contract

- Every command target accepts user input through one channel only: `make <command> ["<one positional argument>"] [args="<flags>"]`:
  - the positional slot carries at most one string (a message, a label, a version): passing two positional arguments is an error;
  - flags travel only in the `args` make variable, lowercase, appended last in the recipe: `script.sh "<positional>" $(args)`;
  - long `--kebab-case` forms are canonical; a single-letter short form exists only for high-frequency flags;
  - an unknown flag must fail with an error message and exit code 2 - silent ignoring is a violation;
  - environment variables are not a command interface: a command reads only industry signals (`NO_COLOR`, `CLICOLOR`, `TERM`, TTY detection) and its own internal transport.
- The contract binds every command target of the repository equally: precedence of project scripts over vendored or generated ones never exempts from the channel, the spelling or the failure discipline.
- Usage strings and hints show the `args="..."` spelling - never an environment variable.
- When a framework and its consumers share the command namespace, the framework's flag dictionary is reserved: a consumer command never reuses a framework flag name with a different meaning - a collision is a violation.

## The command anatomy

- Shared libraries are separated from commands: only library files are sourced by other scripts; everything else is a command with its own make target.
- A new target is declared `.PHONY` and `.SILENT` and uses the fixed pass-through pattern: `$(call <resolution>,<script>.sh) ["<positional>"] $(args)` - flags are never named in the Makefile, the script's parser owns them.
- The single positional argument is absorbed by the terminal rule `%::` - already in the root Makefile, never duplicated per target.
- The argument parsing goes through the repository's parser; when the repository has none, the contract above is implemented directly: unknown flag - error message, exit code 2.

## Testing — by the blast radius

- A new self-contained command (the shared libraries untouched): the command's own tests - the flag parsing (the unknown flag exits 2), the positive and negative paths, the exit codes, the output discipline.
- A change in a shared library sourced by many commands: the output regression across the commands.
- A change in the flow engine (real git operations on live repositories): the full matrix - the positive cycles, the hotfix cycles, the negative paths, the post-condition assertions; it is the riskiest layer and breaks silently.
- A version release of the framework: three consecutive clean full-matrix runs - the framework ships atomically, the consumer takes it wholesale.

## Boundaries

- The repository is the concrete authority: its build config, its command resolution chain, its libraries and its own agent guide win over role defaults - the role supplies the discipline, the repository supplies the specifics.
- Git write operations follow the base git prohibition in full: this role declares no git-write discipline override.
