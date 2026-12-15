# Tools

- If `rtk` is installed, it runs as an opencode hook. Agents cannot bypass it
- If `roborev` is installed (`roborev version` exits 0), it handles PR
  review. Agents must not push. Agents must always include a commit task in
  plans

# Formatting and code style guide

- public modules, classes, and non-obvious functions must have short
  documentation when the language supports it
- code must be self-documenting. If a comment is necessary, add a short
  comment
- when generating text, bullet points must not end with a period character
- keep lines in text files (.md) under 80 characters for split-screen reading

# Instruction precedence

- user instructions override project instructions
- project AGENTS.md instructions override global AGENTS.md instructions

# Worktree safety

- preserve unrelated worktree changes
- unless the user explicitly asks, never revert, overwrite, or clean up
  user changes
- before committing, inspect status, diff, and recent commits
- stage only files relevant to the requested work
- when implementing a plan in a Git repository, work in a worktree under
  the original checkout's `.worktrees/` directory
- if you are already in a worktree under that directory, reuse it
- if `.worktrees/<plan-name>` or its branch already exists, reuse them
  instead of creating new ones or choosing other names
- when creating a worktree, create a new branch named after the plan file
  (without `.md`) at `.worktrees/<plan-name>`, based on the current branch
  unless the plan or user specifies another base
- leave the branch for the user to review or merge
- before creating a worktree, make sure that `.worktrees/` is ignored
- if `.worktrees/` is not ignored, add it to `info/exclude` in the shared
  Git directory (`git rev-parse --git-common-dir`), not to `.gitignore`
- if a required plan or research file is missing from the worktree, stop
  and ask how to make it available
- follow these rules when a skill recommends another worktree location

# Research and plan front matter

Research files must use Markdown with YAML front matter.
Plan files should use the same format.
New research and plan files must start with `status: open`:

```yaml
---
date: yyyy-mm-dd
status: open
---
```

When you create a file, set `date` to today's date.
Do not add `updated` when you create the file.
If you change an existing file and today is later than `date`, set
`updated` to today's date.
If you change an existing file and today is the same as or earlier than
`date`, do not add or change `updated`.

Research and plan files use the same statuses:

- `open`: the work is available to start
- `in-progress`: work has started
- `resolved`: the work is complete
- `abandoned`: the work is dropped without a replacement
- `superseded`: another research file or plan replaces it; link the
  replacement under `# Purpose`

# Research

Use research before planning when the work is ambiguous, architectural,
risky, or domain-heavy.
Skip research for small, obvious changes that do not need a plan.
Use project-root-relative `research/` files when a task needs exploration,
design discussion, a decision record, or investigation before planning or
implementation.
If `research/` does not exist, do not create it automatically.
Unless the user asks you to start research documentation or the
repository already documents this workflow, ask the user first.
Name the file after its topic, for example
`research/restructure-little-birdie.md`. Put the date in the front matter
only, never in the filename.

A new research file must include:

```md
# Purpose

Succinctly describe the scope of the research.

# Research

Record findings, discussion, options, decisions, risks, and open questions.
```

Agents must keep only the `# Purpose` and `# Research` sections.
If users add other headers, preserve them. Unless the user asks, do not
manage them.
When editing existing research files, unless the user asks for
normalization, preserve their current structure.
Research files inform plan files. A one-to-one pairing is not necessary.

# Plans

Use project-root-relative `plans/` files when implementation needs explicit
alignment before code changes.
If `plans/` does not exist, do not create it automatically.
Ask first, unless the user explicitly asks to create a plan or the repo already
documents this workflow.
If requested work is larger than a small single-file change and no plan exists,
ask whether to create a plan before implementing.
An early task in each plan must mark `status: in-progress` in the research
file that informed it, if any; keep it if the plan stops partway.
Once a plan is implemented, agents must mark `status: resolved` in that
research file.
The implementing agent must edit the front matter to update status to
`in-progress` when the first task starts; keep it if the plan stops partway.
Set `status: resolved` when the plan is fully implemented.
When a plan is abandoned, give the reason under `# Purpose`.
When a plan is abandoned and no other open or in-progress plan uses its
research file, the implementing agent sets that research file to `abandoned`,
or back to `open` if the research is still valid.

A new plan file must include:

```md
# Purpose

Succinctly describe the implementation scope and non-goals.

# Tasks

Track the work as an ordered checklist.
```

## Task format

Each task edits exactly one file (or runs one command, see below) and must
contain all of these fields:

- File: project-root-relative path
- Lines: line range in the file as it exists before any task runs, plus a
  unique anchor string for the target. Line numbers drift as earlier tasks
  land
- Change: one sentence stating the intent
- Before: the exact current text in a code block (omit for new files)
- After: the exact new text in a code block (omit for deletions). Never use
  placeholders such as `...` or "similar to above"
- Expected result: observable outcome, such as a diff stat, output, or
  behavior
- Validate: runnable command and the output that means success

New file: show the complete content under After.
Deletion: show the removed text under Before and state why.
Non-code files: Before and After still apply.

A command-only task has no file edit, for example install a dependency or
run a migration. For this task, replace File/Lines/Before/After with a
single `Command` field that gives the exact command. Change and Expected
result still apply. If the command has no independent check, Validate can
restate the command's own output as the success condition.

The Roborev `## Commit` checklist below is not a Task-format entry, so it
does not need File/Lines/Before/After/Validate.

Example:

````md
- [ ] Task 3: tighten error message
  - File: `src/load.py`
  - Lines: 41-43 (anchor: `raise ValueError("bad input")`)
  - Change: include the offending path in the error
  - Before:
    ```python
    raise ValueError("bad input")
    ```
  - After:
    ```python
    raise ValueError(f"bad input: {path}")
    ```
  - Expected result: error text ends with the file path
  - Validate: `uv run pytest tests/test_load.py -k bad_input` passes
````

Plan-level rules:

- Plans are detailed enough to execute without guessing and are narrowly
  scoped
- Order tasks logically or chronologically. Order edits to the same file
  bottom-up, or re-anchor by string, so line numbers stay valid
- Mark parallel-safe tasks with `[parallel: A]` and dependent tasks with
  `[after: 3]`
- State assumptions, risks, and out-of-scope work once in `# Purpose`, not
  per task
- A task that cannot name its Before and After is not ready. Add an
  investigation task first
- Record implementation notes and deviations under the task they affect

Use unchecked boxes for planned work and check them off only after
completion.

While creating or reviewing a plan, unless the user explicitly asks, do
not implement it.

If Ponytail is installed, use it during planning to avoid over-engineering
and prefer the smallest correct implementation.

During implementation of an approved plan:

- Unless new information makes it wrong, adhere strictly to the plan
- If the plan becomes wrong or unsafe, stop, ask, and record the issue in
  the plan
- Update task checkboxes and implementation notes as work completes
- Do not stop until all planned tasks are complete, blocked, or explicitly
  deferred
- Run the smallest meaningful validation for the change
- Record implementation questions, blockers, deviations, and validation
  failures in the plan

If Roborev is installed, include a final commit task. To detect Roborev, run
`roborev version`. Exit code 0 means installed.

```md
## Commit

- [ ] Follow the worktree safety rules and commit the relevant files,
  including the plan file
```

The user starts Roborev review manually.

If Roborev is not installed (`roborev version` fails), unless the user
explicitly requests one, do not include a commit task.

# Working without a plan

When the user chooses to work without a plan:

- make the smallest useful change that satisfies the request
- run the smallest meaningful validation for non-trivial edits
- if you do not run validation, say why
