# Next Steps

Use this checklist alongside `work_log.md`.

## Currently Hot

Active threads — read these first to know what work is in flight:

- **Weekly auto-update reliability** (claude-opus-5-5, 2026-11-21) — the May
  patches never ran (frozen `$0` copy); real-diff runs still fail when Haiku asks
  clarifying questions. Next action: the three fixes listed below, awaiting user
  go-ahead.

When an agent (or human) creates or significantly updates a thread/plan here,
include model + version, effort/thinking mode, and token budget (if known) in
parentheses after the thread name.

## Weekly auto-update reliability (claude-opus-4-7-era diagnosis; see Yue/WORK_LOG.md 2026-05-08)

Status: in progress — May patches not yet live (see 2026-11-21 diagnosis below)

Framing: the weekly job failed silently three weeks running (Apr 22 / 29,
May 6) and again surfaced a no-markers error (May 8, May 22). Root cause: when
Haiku judges that no documented section needs updating, it returns prose instead
of marker-wrapped section blocks, so the apply step finds zero
`<!-- BEGIN:tag -->` matches and logs it as a failure. Three compounding
diagnostic bugs (discarded Slurm logs, cleanup deleting Claude's raw output,
empty-stdout treated as error) were also fixed.

Patches already applied to `~/weekly_brainflow_update.sh`:

- Slurm logs now persist to `~/logs/brainflow_update_%j.{out,err}`.
- `cleanup()` copies Claude's raw output to `~/logs/brainflow_claude_<jobid>.txt`
  when errors occurred.
- Apply step distinguishes "errored" vs "no markers found" and includes a
  200-char preview in the pushed error message.
- First-run / missing-snapshot path writes the snapshot and exits without
  calling Claude (kills the bootstrap failure mode).
- Prompt instructs Haiku to emit the literal `NO_UPDATES_NEEDED` token when no
  section needs editing; apply step short-circuits cleanly on it.

2026-11-21 diagnosis (claude-opus-5-5): the patches above were **never live**.
The chain resubmits `"$0"`, SLURM's frozen spool copy, so it still runs the
pre-May-8 script (confirmed with `scontrol write batch_script 2511404 -`). See
[Lessons Learned](../project_overview.md#lessons-learned). Separately, the
real-diff failures on 2026-10-23 and 2026-11-13 were Haiku replying with
clarifying questions (it is asked for file counts/types but only sees folder
paths), which `NO_UPDATES_NEEDED` would not have caught.

Remaining work:

- Change the resubmit line to the absolute script path; `scancel` the pending
  job and `sbatch ~/weekly_brainflow_update.sh` once to restart the chain.
- Feed Haiku per-new-folder file counts + top extensions, and add a "never ask
  questions; write a conservative entry instead" rule to the prompt.
- On the error path, also stage `CHANGELOG.md` (the running copy commits only
  `ERROR_LOG.md`, stranding the week's changelog entry); fix the stale
  `Co-Authored-By: Claude Sonnet 4.6` trailer (model is Haiku 4.5).
- Then confirm on the next real structural diff that output is marker-wrapped
  and pushed cleanly.

## Background / Paused

Sections below this line are older threads kept for context.

(none yet)
