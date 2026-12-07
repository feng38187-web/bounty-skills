---
name: dedup-check
description: >-
  Per-finding duplicate check before a finding is queued and again on
  submission day. Sweeps, in order: platform Known Issues and disclosed
  reports for the target, recent accepted submissions, vendor changelog /
  release notes / security advisories, the product repo's issues, PRs and
  fix commits, and the public CVE PoC indexes (index only, never run
  their code). Compares ROOT CAUSE, not titles: same endpoint, same
  parameter, same underlying flaw. Produces the distinction paragraph
  the report will carry. Verdict: clear / suspected-same-face
  (distinctions written, a reviewer decides) / duplicate (stop).
  Run at discovery time, before investing in full verification, and
  re-run on the day of submission.
---

# Dedup Check

Duplicate and same-face collisions are among the most common reasons
valid findings earn nothing. This gate exists so a collision is found
by you, not by a triager. It is per-finding and runs twice — at
discovery and on submission day.

## Sources, in order

1. **Platform**: the target's Known Issues list and disclosed reports
   for the program.
2. **Recent accepted submissions**: the program's accepted-submission
   stream (last 6 months): titles, classes, dates.
3. **Vendor**: changelog / release notes / security advisories since
   the version under test — a fix entry for the same face is a
   collision signal (and a "fix incomplete" lead for variant analysis).
4. **Product repo**: GitHub issues and PRs (search endpoint path,
   parameter name, error strings), and fix commits touching the
   relevant code.
5. **CVE indexes**: public PoC indexes (e.g. PoC-in-GitHub, trickest/cve)
   — read the index only. Never download or run PoC code from these
   indexes.

## Method

- Compare **root cause**, never titles. For each candidate collision
  record: same endpoint? same parameter/input? same underlying code
  flaw? same affected versions?
- Three outcomes per candidate: different root cause (write the
  distinction in one sentence), same root cause (collision), or
  unclear (treat as suspected, escalate).
- Secrecy: never search an unreleased finding by product name +
  specific details on public engines. Search by generic bug class and
  code identifiers (function names, endpoint paths) instead.

## Fingerprint + read rules + follow-up

The sweep above says WHERE to look; this section says how to compress,
judge, and what to do after a hit.

### 1. Fingerprint (fingerprint first, then multi-path search)

- Before sweeping, compress the finding into ONE fingerprint line:
  `bug class | component/endpoint | effect`
  (e.g. `stored-xss | support.example.com /api/v1/tickets subject | fires in admin queue`).
- Search the fingerprint on multiple paths, not one query: by bug
  class, by component, by endpoint, and with **synonym expansion**
  (XSS → cross-site scripting / script injection; IDOR → insecure
  direct object reference / broken access control / BOLA; SSRF →
  server-side request forgery …). A collision that one wording
  misses, another catches.
- Record the fingerprint in the finding's dedup note.

### 2. Read rules (how a hit is judged)

- **Same endpoint + same parameter/input = duplicate.** Stop (see
  Verdict below).
- **Same bug class, different endpoint = usually NOT a duplicate**
  (programs pay per location, unless the program policy says
  otherwise). Note it, write the distinction, proceed.
- **Same endpoint, different bug class = NOT a duplicate.** Proceed.
- **Same root cause across multiple endpoints = ONE finding** — merge
  into a single report framed as a structural issue; never split into
  several submissions (Intigriti's Triage Standards state this rule
  explicitly; other platforms judge the same way in practice).
- **Vaguely titled disclosed report** (e.g. "XSS in support portal")
  that might cover this face: treat as **possibly covering** — the
  finding may still be submitted, but the report must actively cite
  that disclosure and state the difference (see DIFFERENTIATE below).
- Risk grading shortcut: HIGH = same class + same endpoint, or same
  class + same service resolved within 6 months; MEDIUM = same class,
  different endpoint, same service, or same technical pattern on any
  endpoint; LOW = different class same endpoint, or same class
  different service.
- Warning sign: a similar disclosed report closed as Informative / N/A
  is a forecast, not just history — expect the same fate and
  re-validate the finding before proceeding.

### 3. Follow-up (after a duplicate verdict — do not just walk away)

- **Sibling-endpoint hunt (fixed 30 minutes)**: a disclosed IDOR means
  the same broken authorization pattern probably lives on sibling
  endpoints the original reporter never tested and the fix never
  covered. When a finding is killed as duplicate, spend 30 minutes
  hunting sibling endpoints of the same product for the same pattern
  before closing the target face. A hit there is a NEW finding — run
  it through this gate from the top.
- **DIFFERENTIATE exit**: if a similar disclosure exists but this
  finding has a genuinely distinct face (different parameter,
  different effect, fix bypass), the exit is not only submit /
  don't-submit — submit WITH the distinction written into the title
  and the dedup paragraph, citing the similar disclosure yourself
  before the triager finds it.
- **submissions.log**: every project keeps a `submissions.log` file
  (fingerprint + date + verdict) in the finding's working directory,
  so you never collide with your own earlier submissions; check it as
  source 0 before the sweep. And: verify → submit promptly; a finished
  finding left sitting is how simultaneous collisions happen.

## Verdict (written note, saved with the finding)

- **Clear**: no same-root-cause record found; list the sources
  actually checked with dates (an unchecked source is named as a gap,
  not silently skipped).
- **Suspected**: candidate(s) found; the distinction paragraph is
  drafted here and travels into the report; a reviewer decides
  go/no-go.
- **Duplicate**: same root cause already public or already submitted
  by you. Stop; do not verify further, do not draft. Record it so the
  face is not re-hunted.

## Timing

- **At discovery**: run before full verification investment — a
  duplicate killed here costs minutes, not days.
- **On submission day**: re-run sources 1–3 (platform state moves);
  a same-product verdict or acceptance since the first check can
  freeze the submission (same-product cooling rule).
