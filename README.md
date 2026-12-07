# bounty-skills

A collection of **agent skills for disciplined bug bounty work** — the
unglamorous methodology that decides whether a real bug gets paid or
gets closed as a duplicate, an N/A, or an unreadable mess.

These skills were distilled from live bug bounty operations: real
submissions, real rejections, and the postmortems that followed. Every
rule in here exists because skipping it once cost a valid finding its
payout. They cover the full life of a finding after the "I think I
found something" moment:

**check it's not a duplicate → verify it cold → grade it by what you
actually proved → write it so a tired triager can't misunderstand it →
audit it before it ships → handle the triage thread like a
professional.**

## What is an agent skill?

An *agent skill* is a self-contained instruction pack (a `SKILL.md`
file with a name, a description, and a procedure) that an AI coding /
research agent loads when a task matches. Instead of pasting the same
hard-won checklist into every session, you encode it once: the agent
reads the skill, follows the procedure, and produces the verdict the
skill defines.

Each skill in this repo is one gate in a bounty workflow, written to
be executed — by an agent or by a human following along — with an
explicit input list, a step-by-step procedure, and a written verdict
format. They are deliberately strict: several of them *refuse* to
produce a "pass" when an input is missing.

## Included skills

| Skill | What it does |
|---|---|
| [dedup-check](skills/dedup-check/SKILL.md) | Per-finding duplicate check: fingerprint the finding, sweep Known Issues, disclosures, changelogs, repo issues and PoC indexes, compare **root cause** (not titles), and write the distinction paragraph the report will carry. |
| [repro-verification](skills/repro-verification/SKILL.md) | Cold reproduction by someone who is **not** the author: rebuild from the package alone, run steps verbatim, run negative controls and the identity matrix, audit every evidence artefact. Verified / send-back / false. |
| [bugcrowd-vrt-grading](skills/bugcrowd-vrt-grading/SKILL.md) | Bugcrowd severity grading on the VRT evidence ladder: claim the tier you *demonstrated* (access ≠ finding), express impact as a formula, set your fallback privately, and rehearse the five standard triager rebuttals before drafting. |
| [report-writing](skills/report-writing/SKILL.md) | Impact-first report writing for HackerOne / Bugcrowd / Intigriti / Immunefi: title formula, per-platform templates, CVSS 3.1 & 4.0 quick reference, severity decision guide, downgrade counters, and the 60-second pre-submit checklist. |
| [report-final-check](skills/report-final-check/SKILL.md) | The final gap audit before a draft is submitted: six gates covering structure, evidence, wording (anti-AI-slop), rejection-history mapping, program compliance, and a rebuttal rehearsal. Outputs pass/gap per item and a submit / do-not-submit verdict. |
| [evidence-hygiene](skills/evidence-hygiene/SKILL.md) | Pre-release hygiene for anything that leaves your machine: credentials in evidence dead or masked, only your own test data on screen, decisive values kept readable, short ASCII filenames, and a hash list freezing the exact set you attach. |
| [triage-response](skills/triage-response/SKILL.md) | Everything after submission: needs-more-info requests, downgrade counters (once, with new facts only), duplicate and N/A appeals, and when to accept gracefully and close. |

## How to use

**With an agent:** copy the skill folders you want into your agent's
skills directory (e.g. `~/.claude/skills/`, or your framework's
equivalent), keeping each `SKILL.md` inside a folder named after the
skill. The agent will pick a skill up when its description matches the
task — e.g. it loads `dedup-check` when you ask "has this been
reported before?" and `report-final-check` when you hand it a finished
draft.

**Without an agent:** every skill works as a plain checklist. Open the
`SKILL.md`, follow the procedure top to bottom, and write the verdict
in the format the skill specifies.

A typical pipeline for one finding:

```
dedup-check → repro-verification → bugcrowd-vrt-grading
            → report-writing → report-final-check (+ evidence-hygiene)
            → submit → triage-response
```

## Principles baked in

- **Root cause over titles.** Duplicates are judged on endpoint +
  parameter + underlying flaw, never on similar-sounding headlines.
- **Demonstrated, not narrated.** If the evidence doesn't show the
  impact happening, the report doesn't claim it. "Could potentially"
  is banned vocabulary.
- **Verifier ≠ author.** Nobody signs off their own finding.
- **Grade what you proved.** Severity follows the evidence ladder,
  not the bug's name — and the fallback position stays in your
  private notes, never in the report.
- **One careful appeal.** Triage threads are won with new facts, not
  volume.

## Provenance & honesty

This is working methodology, not theory: the gates encode lessons from
actual paid programs and actual rejections (duplicates found by
triagers instead of by us, a credential report closed for showing
access without use, drafts that read as AI-generated). Program briefs
and platform rules always override anything in these files — several
skills say so themselves, and the final-check skill refuses to pass a
draft that violates the brief.

Two of the skills (`report-writing`, and parts of the triage
checklists) build on the open-source
[Agentic-Bug-Hunter](https://github.com/awarexone/Agentic-Bug-Hunter)
project (MIT) and on the YesWeHack Claude Kit's published triage
criteria; VRT data comes from Bugcrowd's official VRT release.

## License

MIT — see [LICENSE](LICENSE).
