# Guidelines and Tips for Agents

This file is the first thing any agent (Claude, Codex, or other) should read when joining a session on this repo. It defines the runtime, the common tasks, the conventions, and the project-specific reminders.

**Keep this file lean — aim for under 150 lines.** It is a quick-reference map, not a manual: when a topic needs more than a few tight lines, put the detail in the doc it points to and link there instead of growing this file. Generic treaty mechanics already live in [`agent_worklog/treaty_conventions.md`](agent_worklog/treaty_conventions.md); keep this file for the answers specific to *this* project.

## Startup Rule

At the beginning of a new chat or agent session for this project, read this file first and do not automatically read every markdown file in the repository. Use the [Documentation](#documentation) map below to decide which other files are relevant to the current task.

## Runtime Environment

This project deliberately has **no** managed environment. Run tools with the system interpreter / globally installed toolchain. Do not create a virtualenv, conda env, or lockfile-managed environment for it, and do not add dependencies that would require one.

The repository is **documentation-only** — no application to launch, no build step, no test suite. The "code" is Markdown: a natural-language index of the lab archive plus auto-maintained change/error logs. Plain text tools (an editor, `rg`, `git`) are all that's needed.

The one piece of automation that *acts on* this repo runs **outside** it: a SLURM batch script at `~/weekly_brainflow_update.sh` on the cluster. See Common Tasks below and [`project_overview.md`](project_overview.md#active-runtime-path).

## Common Tasks

Short recipes for the things you'll usually do in a session.

Edit the data index — almost all work is hand-editing `README.md` (the data
overview). Keep the `<!-- BEGIN:tag --> / <!-- END:tag -->` section markers
intact: the weekly auto-update relies on them to do surgical, token-efficient
section rewrites.

Inspect or exercise the weekly auto-update job (runs on the cluster, not here):

```
# View the script and its current state
cat ~/weekly_brainflow_update.sh

# Force a run for testing: deleting the snapshot makes the next run treat the
# whole archive as "new", then submit the batch job BY ITS REAL PATH
rm -f /gpfs/fs3/archive/dkell12_lab/BrainFlowZZZ/Yue/.brainflow_snapshot
sbatch ~/weekly_brainflow_update.sh

# Full per-run output lands here (see ERROR_LOG.md):
#   ~/logs/brainflow_update_<jobid>.out
#   ~/logs/brainflow_claude_<jobid>.txt   (Claude raw output, kept only on error)
```

Verify the repo is in good shape — the CI-equivalent check (every `BEGIN` must have its `END`; there is no test runner):

```
rg -n '<!-- (BEGIN|END):' README.md
```

Pre-flight checklist before committing:

- Verification is green: `rg -n '<!-- (BEGIN|END):' README.md` shows balanced markers.
- Internal links and folder paths referenced in the docs still resolve.
- A new `agent_worklog/work_log.md` entry records the decisions made and the verification commands actually run — see [When To Update Treaty Docs](#when-to-update-treaty-docs).

## When To Update Treaty Docs

At the end of any substantive work session, prepend an entry to `agent_worklog/work_log.md` and bring `agent_worklog/next_steps.md` in line with it — unless the user asks you not to document it, says it is off the book, or the exchange was clearly trivial.

The rule that decides what goes in: **the work log records decisions about the project, not the content of the work produced.** The work itself is already in version control; the reasoning behind it is not. See [Work Log Discipline](agent_worklog/treaty_conventions.md#work-log-discipline) for what counts as substantive, what to skip, and how an entry is structured.

## Branch Handoff Discipline

Before switching away from an experimental or feature branch, fully resolve the work on that branch: confirm it holds all intended changes, that they are committed, and whether the user expects them merged, pushed, or intentionally parked.

Do not switch to the integration branch (`main`) or start new work elsewhere while important experimental-branch changes are only local, unmerged, or unverified. Pre-switch checks and the recovery procedure: [Branch Handoff](agent_worklog/treaty_conventions.md#branch-handoff).

## Updating The Treaty

Pulling upstream treaty refinements into this project is a maintainer's call — only do it when asked, and note it is distinct from updating `agent_worklog/work_log.md` / `agent_worklog/next_steps.md` content (above).

`treaty diff` shows this project's section-level drift from the template version it is pinned to; `treaty update --dry-run` previews the merge; `treaty update` applies it as a three-way merge and can leave conflict markers to resolve. Procedure: [Updating The Treaty](agent_worklog/treaty_conventions.md#updating-the-treaty).

## Documentation

Read these documents only as needed. The map below names each file and when it's worth opening.

- `agent_worklog/treaty_conventions.md` — the generic treaty mechanics: work-log criteria and structure, dated-entry and rotation rules, branch handoff, and how `treaty update` behaves. Maintained upstream — prefer not to edit it.
- `agent_worklog/work_log.md` and `agent_worklog/work_log_archive/` — recent implementation history, decisions, experiment outcomes, and verification breadcrumbs. Default to reading the two most recent dated entries; find anchors with `rg -n '^## [0-9]{4}-[0-9]{2}-[0-9]{2}' agent_worklog/work_log.md`.
- `agent_worklog/next_steps.md` — unfinished work from previous sessions. The "Currently Hot" pointer at the top names the active threads; read it first.
- `project_overview.md` — codebase structure, for onboarding or when a task touches an unfamiliar area. "What Looks Active vs. Legacy" and "Authored vs. Derived" are the two maps to check before editing anything.
- `README.md` — user-facing setup, packaging, usage, and input-file expectations.
- `CONTRIBUTING.md` (if present) — collaboration workflow, branch/test expectations, documentation conventions.
- Treaty badge (in your README) — an opt-in visibility signal linking back to the treaty repo. No asset files are added to your project, and the image updates automatically if the design improves later. The tri-color SVG is the primary recommendation (its text is outlined to vector paths, so it renders identically on GitHub everywhere); the shields.io variant is a fallback for READMEs that also render outside GitHub, where raw SVG may be blocked.

The same anchor-grep pattern works for any structured Markdown doc in the repo — `grep -n '^## ' <file>` for the section map, then a targeted slice read rather than loading the whole file.

## Commit Message Guidelines

- A short title line.
- A short body with flat bullet points when a commit bundles several user-requested changes.
- Bullets describe high-level added or changed behavior, not implementation details. For feature commits, mention only the user-facing behavior.
- Do not mention tests, docs, project memory updates, or behind-the-scenes implementation in a feature commit message unless that internal work is itself the commit's main purpose.

## Git Ownership Note

If Git reports a "detected dubious ownership" warning for this repo, mark the repository as safe rather than changing OS-level ownership:

```
git config --global --add safe.directory <absolute path to this repo>
```

Use forward slashes on Windows (`C:/path/to/repo`); quote the path on macOS / Linux (`"$HOME/path/to/repo"`).

## Project-Specific Reminders

Add domain-specific gotchas here. These are the things that aren't obvious from reading the code and that an agent would otherwise have to learn the hard way. This section, plus Runtime Environment and Common Tasks above, is where your project's own conventions belong — adding sections here always merges cleanly on `treaty update`.

- This repo is a *public mirror* of an index, pushed to GitHub (`yzhaoinuw/BrainFlowZZZ_directory_overview`) by the weekly job. Nothing goes in `README.md`, `CHANGELOG.md`, or `ERROR_LOG.md` that shouldn't be public.
- `README.md` is titled `DATA_OVERVIEW.md` and *is* the product. The `<!-- BEGIN:tag --> / <!-- END:tag -->` markers are load-bearing: the weekly Haiku update edits only the section between a matching pair. Never delete or rename a marker, and never let them get unbalanced.
- `CHANGELOG.md` and `ERROR_LOG.md` are **machine-prepended** by the weekly job (newest on top). Change their format only together with `~/weekly_brainflow_update.sh`.
- The structural snapshot (`Yue/.brainflow_snapshot`) tracks only directories at depth 1–2 and root files, sizes stripped. Content edits or growing recordings do **not** trigger a Claude update — only structural adds/removes/renames do.
- The update script, snapshot, API key (`~/.claude_env`), and run logs live in `$HOME` (`/gpfs/fs1/home/yzhao38/`), **not** in this repo.
- No crontab on this cluster (PAM policy) — the weekly job self-resubmits a SLURM job 7 days out. If the chain dies, restart it with `sbatch ~/weekly_brainflow_update.sh`.
- The chain **ends on its own after 2027-08-31** (`END_DATE` in the script; last run 2027-08-27). To extend it, change `END_DATE`, then restart the chain (see next bullet) — editing alone does not reach the pending job.
- The job must resubmit itself via `$SELF` (absolute path), **never `"$0"`** — SLURM's `$0` is a frozen spool copy, which silently kept the May 2026 fixes from running until 2026-11-21. After editing the script, confirm the pending job runs the new code: `scontrol write batch_script <jobid> - | diff - ~/weekly_brainflow_update.sh`. Details: [Lessons Learned](project_overview.md#lessons-learned).
- Haiku sees only the directory diff plus the job's scanned facts (file count, top extensions, size, subfolders) for each new folder. Before 2026-11-21 it got no facts and replied with clarifying questions instead of marked sections. Keep the "never ask questions" prompt rule if you edit the prompt.
