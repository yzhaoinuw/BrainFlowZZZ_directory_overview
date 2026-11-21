# Project Overview

This document orients a new agent (or human collaborator) to the repo. Keep it
current — when the auto-update mechanism or the index structure changes, update
the relevant sections here.

## What This Repo Is

`BrainFlowZZZ_directory_overview` is a **documentation-only** repository: a
natural-language index of the Nedergaard lab's shared sleep-neuroscience archive
at `/gpfs/fs3/archive/dkell12_lab/BrainFlowZZZ/` (rodent EEG/EMG, LFP, fiber
photometry, two-photon imaging, CSD). Its purpose is to let a person or an agent
locate data or code in that large archive without crawling it.

The product is `README.md` (titled `DATA_OVERVIEW.md`): a lookup index with an
at-a-glance table, a topic→folder quick-lookup, folder-by-folder descriptions,
and a Viewpoint file-format reference. It is published to GitHub as
`yzhaoinuw/BrainFlowZZZ_directory_overview`.

The repo is kept current **automatically**: a weekly SLURM job diffs the archive
against a saved structural snapshot and, when something changed, asks Claude
Haiku to surgically rewrite only the affected `README.md` sections, then commits
and pushes. There is no application, build, or test suite — the "runtime" is that
external job.

## Active Runtime Path

The path here is not "user invokes an app" but "scheduled job keeps the index in
sync." The job script itself lives **outside this repo**, in `$HOME`.

### 1. Scheduler entrypoint

`~/weekly_brainflow_update.sh` (on the cluster — not checked into this repo)

- SLURM batch script on the `interactive` partition. No crontab on this cluster
  (PAM policy), so it self-resubmits a fresh job 7 days out at the end of each
  run.
- Resubmits itself via the absolute path in `$SELF`, never `"$0"` (SLURM's
  frozen spool copy) — see [Lessons Learned](#lessons-learned). Time limit 1 h;
  a run takes ~15–20 min, mostly the `du` over the archive.
- **Termination:** `END_DATE=2027-08-31`. A run does not resubmit when the next
  slot would fall after it, so the last run is 2027-08-27 and the chain then
  stops. After that, the index is no longer auto-updated unless someone extends
  `END_DATE` and restarts the chain.
- Slurm logs: `~/logs/brainflow_update_%j.{out,err}`; on error it also copies
  Claude's raw output to `~/logs/brainflow_claude_<jobid>.txt`.

### 2. Structural diff

`/gpfs/fs3/archive/dkell12_lab/BrainFlowZZZ/Yue/.brainflow_snapshot`

- Tracks directories at depth 1–2 plus root files, **sizes stripped** before
  diffing. Only structural adds/removes/renames register; content edits do not.
- If the snapshot is missing (first run), the job writes it and exits without
  calling Claude — the bootstrap fast path. If no diff, it exits at zero cost.
- For each newly added folder, the job scans file count, top-5 extensions,
  size, and immediate subfolders (each scan capped at 120 s) and passes these
  facts to Haiku.

### 3. Surgical README update (the only Claude call)

- On a real structural diff, the job sends the diff to `claude-haiku-4-5-20251001`
  in headless mode and asks it to rewrite only the changed sections of
  `README.md`, identified by `<!-- BEGIN:tag --> / <!-- END:tag -->` markers.
- If no section needs editing, Haiku is told to emit the literal token
  `NO_UPDATES_NEEDED` and the apply step short-circuits.
- The prompt forbids clarifying questions: an unclear folder gets a conservative
  "purpose not yet documented" entry built from the scanned facts. (Before
  2026-11-21 Haiku got no facts and asked questions instead, logged as errors
  on 2026-10-23 and 2026-11-13.)

### 4. Deterministic logs + publish

- `CHANGELOG.md` — prepended deterministically from the diff (no Claude tokens),
  attributing changes to experimenter folders by name, shared data as
  *shared data*.
- `ERROR_LOG.md` — prepended and pushed on failure so problems are visible
  without logging into the cluster. The error commit also stages
  `CHANGELOG.md`, so the week's changelog entry isn't stranded. Errors are
  additionally appended to the parent `Yue/WORK_LOG.md` as a local fallback.
- Commit + push to `yzhaoinuw/BrainFlowZZZ_directory_overview`.

## Repo Structure Map

```text
BrainFlowZZZ_directory_overview/
|- AGENTS.md            # treaty: read first
|- project_overview.md  # this file
|- agent_worklog/       # treaty working docs
|  |- README.md            # what the folder holds (upstream-maintained)
|  |- treaty_conventions.md # treaty mechanics, maintained upstream — don't edit
|  |- next_steps.md        # in-flight threads
|  |- work_log.md          # session history
|  |- work_log_archive/    # rotated work-log chunks
|- README.md            # THE PRODUCT: the data overview / index (== DATA_OVERVIEW.md)
|- CHANGELOG.md         # machine-prepended weekly change attribution
|- ERROR_LOG.md         # machine-prepended weekly job errors
|- .copier-answers.yml  # treaty (copier) template state
|- .claude/             # local Claude Code settings

# Lives OUTSIDE this repo (in $HOME / parent dir), but drives it:
~/weekly_brainflow_update.sh                 # the weekly job
~/.claude_env                                # API key (chmod 600)
~/logs/brainflow_*                           # per-run logs
.../Yue/.brainflow_snapshot                  # structural snapshot
.../Yue/WORK_LOG.md, CLAUDE.md               # broader Yue-dir history & guidance
```

## What Looks Active vs. Legacy

This section and the next are the two maps that keep an agent from editing the wrong file.

### Active / relevant now

- [`README.md`](README.md) — the live index; hand-edit this, preserving markers.
- [`CHANGELOG.md`](CHANGELOG.md) / [`ERROR_LOG.md`](ERROR_LOG.md) — owned by the
  weekly job; treat as append-only machine output.
- `~/weekly_brainflow_update.sh` — the automation (outside the repo).

### Likely older or secondary

- Nothing legacy *inside* this repo — it's young and small. For broader history,
  the parent `Yue/WORK_LOG.md` records how the index and weekly job were built;
  `Yue/CLAUDE.md` holds cluster/environment guidance. These are reference, not
  edited as part of normal work here.

## Authored vs. Derived

The other axis: which files are written by hand, and which are regenerated from something else. Editing a derived file is worse than editing a legacy one — the change looks like it worked, then silently disappears the next time the generator runs.

Applies to any repo with codegen, migrations, lockfiles, compiled assets, extracted state, or build output.

### Authored — hand-edit these

- [`README.md`](README.md) — the index. Text outside the marked sections is
  never touched by the weekly job; text *inside* a `BEGIN:`/`END:` pair can be
  rewritten by Haiku whenever that section is affected by a diff. Keep the
  markers intact.
- `AGENTS.md`, `project_overview.md`, `agent_worklog/next_steps.md`, `agent_worklog/work_log.md` — treaty
  docs, authored by agents/humans.

### Derived — never hand-edit; regenerate instead

- [`CHANGELOG.md`](CHANGELOG.md), [`ERROR_LOG.md`](ERROR_LOG.md) — prepended by
  `~/weekly_brainflow_update.sh` from the structural diff; source of truth is
  the archive itself vs. `Yue/.brainflow_snapshot`.
- [`agent_worklog/treaty_conventions.md`](agent_worklog/treaty_conventions.md) — owned by the upstream
  treaty template; refreshed by `treaty update`.
- [`.copier-answers.yml`](.copier-answers.yml) — Copier's record of the treaty
  answers and pinned version; changed by `treaty update`, never by hand.

## Tests And Fixtures

There is no test suite and no fixtures. Verification of a docs change is:
Markdown renders, links resolve, and the `BEGIN:`/`END:` markers stay balanced
(`rg -n '<!-- (BEGIN|END):' README.md`). The closest thing to an integration
test is forcing a weekly run (delete `.brainflow_snapshot`, `sbatch` the job)
and confirming it updates `README.md`/`CHANGELOG.md` and pushes.

## User Data Expectations

This repo does not consume user-supplied data files. Its *input* is the directory
structure of `/gpfs/fs3/archive/dkell12_lab/BrainFlowZZZ/` itself, summarized in
`.brainflow_snapshot`. The documented Viewpoint recording formats (`.exp`,
`.xls`, `.bin`, `.H`, `.act`, `.avi`) are described in the file-format reference
section of `README.md` for the benefit of readers, not parsed by anything here.

## Practical Mental Model

To understand this repo, read in this order:

1. [`README.md`](README.md) — what the index actually documents.
2. [`AGENTS.md`](AGENTS.md) — how to work here and the gotchas.
3. This file — the auto-update mechanism.
4. `~/weekly_brainflow_update.sh` — the job, if you need to change its behavior.
5. [`agent_worklog/next_steps.md`](agent_worklog/next_steps.md) — what's currently in flight.

## Lessons Learned

### A self-resubmitting SLURM job runs a frozen copy of itself (found 2026-11-21)

**Symptom.** Fixes made to `~/weekly_brainflow_update.sh` on 2026-05-08 (the
bootstrap fast path and the `NO_UPDATES_NEEDED` signal) never took effect.
Months of `ERROR_LOG.md` entries kept the *pre-fix* error wording, which was the
tell.

**Cause.** The job reschedules itself with `sbatch --begin="$next" "$0"`. Inside
a SLURM batch job, `$0` is not the path you submitted — it is SLURM's spooled
copy of the script, `/var/spool/slurm/job<id>/slurm_script`, snapshotted at
submit time. Each run resubmits that snapshot, so the chain keeps running
whatever version existed when it was last started by hand, regardless of later
edits to the file on disk. (`BASH_SOURCE[0]` and `$(realpath "$0")` have the
same problem.)

**How it was confirmed.** Dump the script the next queued run will execute and
compare it with the file on disk:

```bash
squeue -u $USER -o '%i %j %S %o'                  # find the pending job id
scontrol write batch_script <jobid> - | diff - ~/weekly_brainflow_update.sh
```

**Fix.** Resubmit by absolute path, never `"$0"`:

```bash
SELF=/home/yzhao38/weekly_brainflow_update.sh
sbatch --begin="$next" "$SELF"
```

Then `scancel` the pending job and `sbatch` the script once by hand so the new
chain starts from the current file. (Applied 2026-11-21: chain restarted, and
again the same day after adding `END_DATE` — job 2528037; queued script
verified identical to the file on disk.)

**General rule.** For any self-resubmitting SLURM job: after editing the script,
check `scontrol write batch_script` on the pending job before assuming the edit
is live. A test run started by hand with `sbatch ~/script.sh` runs the new code
and so passes, while the chain keeps running the old copy.

## Questions Worth Clarifying Later

- Whether the scanned-facts + "never ask questions" prompt holds up across
  real weekly diffs, or whether the apply step also needs a fallback (see
  `agent_worklog/next_steps.md`).
- Whether the self-resubmitting SLURM chain is the long-term plan, or whether a
  more durable scheduler should replace it if cluster policy ever allows.
