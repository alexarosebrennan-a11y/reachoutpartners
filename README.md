# ReachOut Corporate Sponsor Finder

A repeatable research agent that finds and tracks corporate sponsorship prospects for [ReachOut](https://www.reachoutuk.org/), a youth mentoring charity working in under-resourced areas of London and Manchester (also Liverpool, out of scope for this project).

It looks for two kinds of signal:
- **News**: recent announcements of increased charitable giving, new CSR budgets/foundations, or charity-partner selection processes at companies with a London/Manchester presence.
- **Directory**: companies — in the news or not — that already run CSR programmes focused on youth development, mentoring, or social mobility, and have an HQ or major office in London and/or Manchester.

## How it runs

**Manual trigger only, done here in Claude** — there's no automatic schedule and no separate infrastructure to run or pay for. Whenever you want fresh research, ask in this Claude Code session:

> "Find new sponsor prospects for ReachOut" / `/find-sponsors`

Each run reads `data/prospects.csv` first so it only adds genuinely new leads or new evidence, updates the CSV, commits and pushes it, and writes the new/changed rows directly into the Google Sheet (see [The Google Sheet](#the-google-sheet) below) — no copy-paste step needed.

## Repo structure

```
reachout-context.md                    Who ReachOut is, fit-scoring rubric, scope rules
.claude/skills/find-sponsors/SKILL.md  The agent's step-by-step research process
scripts/sync_to_sheet.py               Legacy/unused: service-account Sheets sync, superseded by direct writes
data/prospects.csv                     The running, de-duplicated prospect list (source of truth)
data/excluded.csv                      (create when needed) companies to skip, e.g. already approached/ruled out
```

## `data/prospects.csv` schema

| column | meaning |
|---|---|
| `company` | Company / organization name |
| `sector` | Industry |
| `location` | `London`, `Manchester`, `Both`, or a national-UK company with a London/Manchester office |
| `csr_focus_area` | What their giving/CSR is about |
| `evidence_summary` | What was found and why it's relevant |
| `source_url` | Where it came from — every row has one, nothing is included without a checkable source |
| `date_found` | When it was first logged |
| `fit_score` | 1–5, see rubric in `reachout-context.md` |
| `rationale` | One-line reason for the score |
| `suggested_next_step` | Concrete action for the partnerships team |
| `status` | `New Lead`, or updated manually as outreach progresses (e.g. `Contacted`, `In Discussion`, `Declined`) |

The first seeded run (2026-07-02) found 13 leads, including one time-sensitive one: **Société Générale UK is currently running an open selection process for its next 5-year charity partner (2026–2031)** — worth reviewing soon.

## The Google Sheet

**One sheet, permanently growing, never replaced.** [ReachOut Corporate Sponsor Prospects](https://docs.google.com/spreadsheets/d/1GxjJs3GxXpvWKnTGqPnVoCg4eFTi2HZVOnBJehfEAnc/edit) mirrors `data/prospects.csv` exactly — `data/prospects.csv` is the working copy the agent reads/writes each run; the Sheet is the durable, shareable copy for people who don't want to look at GitHub.

Claude now has direct read/write access to this Sheet via the Google Sheets connector, so syncing is fully automatic: each run reads the existing rows, appends anything new, and updates in place anything whose evidence changed — never a paste-in step, and never a new file. `scripts/sync_to_sheet.py` (the old service-account-based approach) is kept in the repo but is no longer used.

## Updating scope

- To stop re-surfacing companies you've already approached or ruled out, create `data/excluded.csv` (same `company` column) — the skill checks it before adding anything.
- To change geographic or sector scope, edit `reachout-context.md` — the skill reads it as its standing brief.
