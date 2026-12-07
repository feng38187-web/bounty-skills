---
name: bugcrowd-vrt-grading
description: "Bugcrowd severity grading by the VRT evidence ladder: the grade is decided by the tier you actually demonstrated, not by the name of the bug; access is not a finding and reachability is not a finding; claim the tier you demonstrated, work out your fallback position in internal notes (never in the report), express impact as a formula, check root-cause uniqueness for race/logic findings, and rehearse the by-design rebuttals. Use when grading a Bugcrowd finding before drafting, when deciding what severity to claim, when judging whether the demonstrated evidence reaches the next VRT tier, or when pre-running triager rebuttals."
---

# Bugcrowd VRT Grading — Severity by Demonstrated Evidence

> Grading is not naming dishes off a menu. The VRT baseline is an
> evidence ladder: for the same bug class, whichever rung your
> evidence chain actually reaches is the grade you get. A demo that
> stops at "triggerable, no impact shown" lands on the bottom rung
> every time.

---

## 1. The VRT ladder (v1.19.1, core categories)

### IDOR / Broken Access Control

| What you demonstrated | Baseline |
|---|---|
| Iterable IDs, modify + view sensitive information | **P1** |
| Iterable IDs, modify sensitive information only | **P2** |
| Iterable IDs, view sensitive information only | **P3** |
| Complex identifiers (GUID/UUID), modify/view sensitive information | **P4** |
| View non-sensitive information only | **P5** |

Note: the Privilege Escalation subcategory has no official baseline
(priority = null); it floats with actual impact — check it per-report
in the submission form.

### SSRF (Server Security Misconfiguration > SSRF)

| What you demonstrated | Baseline |
|---|---|
| Read internal secrets (Internal Secrets Exposure) | **P2** |
| Read internal data (Internal Data Exposure) | **P3** |
| Internal port/service scanning | **P3** |
| Only proved internal data/secrets exist | **P4** |
| Port scanning only | **P4** |
| DNS callback only (External – DNS Query Only) | **P5** |
| External, low impact | **P5** |

### XSS (Cross-Site Scripting)

| What you demonstrated | Baseline |
|---|---|
| Stored, non-privileged user hits anyone | **P2** |
| Stored, privileged user → privilege escalation | **P3** |
| Stored, URL-based | **P3** |
| Reflected, non-self | **P3** |
| Stored, privileged user → no privilege escalation | **P4** |
| Self-XSS (reflected or stored) | **P5** |
| Cookie-based | **P5** |

### Injection and authentication classes

| Entry | Baseline |
|---|---|
| SQL Injection | **P1** |
| RCE | **P1** |
| XXE | **P1** |
| Local File Inclusion (LFI) | **P1** |
| Authentication Bypass | **P1** |
| Using Default Credentials | **P1** |
| SSTI (Basic) | **P4** |
| Most session-invalidation variants (not invalidated on logout / password change, etc.) | **P4–P5** |

### Business logic

VRT v1.19.1 has **no standalone business-logic category** (the Race
Condition subcategory is priority = null, no baseline). These findings
must hang on the closest functional node — check the actual node in
the submission form's VRT dropdown per report; never infer a grade
from this table.

### P5 leaves added in v1.19 (missing-control / informational shapes — not money targets)

v1.19 explicitly grades a batch of "missing-control / informational"
findings as P5. Expect P5 at screening and classification time instead
of guessing per report: Excessive JWT Lifetime, Secret Questions Used
for Account Verification, No 2FA Implementation, No Account Lockout,
Weak JWT Hashing Algorithm, sensitive information disclosure in a JWT,
secret disclosure in robots.txt, insecure CSP, version disclosure in
response headers, unpatched JS libraries, Self Email HTML Injection —
all **P5**.

### Picking the VRT node: five-level search order

Search the form's VRT dropdown in this order, narrowing level by
level: **bug class → class of data exposed → the control that was
bypassed → endpoint type → the generic parent node (Other)**. Pick
the most accurate node, then correct with the severity-request
paragraph. Never mis-pick a category for a higher default grade —
category anchoring is a known triage complaint; the claimed tier must
be carried by impact evidence.

> A baseline is not a guarantee. In Bugcrowd's own words: "The
> severity rating suggested by VRT is not guaranteed to be the
> severity rating applied to your submission once impact is
> considered." A program brief can override the baseline — the brief
> wins, per program.

## 2. The acceptance line: access ≠ finding

- **Access ≠ finding, reachability ≠ finding.** Being able to reach
  an endpoint, read a value out, or trigger a callback is only
  "arrival" — it is not a finding. Inside the target you must
  **complete an action with consequences, and read the result back**.
- Learned the hard way: a credential report that only proved a token
  could be *read* was closed Not Applicable; the resubmission that
  actually *used* the token to open a private resource (200 +
  contents) with a no-token control returning 404 got a completely
  different reception. Credential / API-key findings without
  use-proof die.
- Blind injection is the same: proving a delay is not enough —
  extracting the database name / data is the bar.
- Stop when you have enough: read impact back only as far as the
  grade needs. Data minimisation — take no more than the proof
  requires, never touch real user data (prefer your own test assets).

## 3. Claiming discipline: claim the tier you demonstrated

- [ ] Claimed grade = the tier the evidence actually demonstrates,
      checked rung by rung against §1. No claiming by bug name.
- [ ] Want to claim one tier higher? First ask: can the missing step
      of evidence (read the content back / change the state / cross
      into a second system) be produced? If yes, produce it before
      submitting. If no, submit at the current tier or not at all —
      never paper over the gap with adjectives.
- [ ] If an upgrade argument is real (e.g. a credential used across
      systems, or the brief's Focus Areas list the consequence
      first), write it into the report's severity-justification
      section. The reasons must be facts, not rhetoric.
- [ ] **Fallback position** (e.g. claim P2, fall back to P3): work it
      out in internal notes, with the conditions under which it
      holds. **Never write it in the report** — the report does not
      argue against itself; the fallback is your plan for when
      triage pushes down.
- [ ] **Credential-disclosure findings: pre-set the fallback one tier
      lower.** Bugcrowd's VRT Council has stated on record that
      credential disclosure is the most-downgraded category on the
      platform. When drafting one, set the fallback a tier down and
      price the finding at the downgraded tier before deciding it is
      worth submitting.
- [ ] **Never write bounty amounts in the report body.** No reward
      figures in the text — compensation is set by triage, and
      writing amounts reads as haggling. Do the value math in
      internal notes only.
- [ ] If you include a CVSS vector, justify every metric in writing,
      and make sure it does not contradict the VRT claim.

## 4. Impact as a formula

- Write impact as a formula, not adjectives: **volume × consequence**
  — record count × per-record sensitivity, privilege span (from
  which role to which role), affected surface (how many users /
  organisations / projects).
- Logic / rebate-style findings must state the **realisability
  discount**: how much of the theoretical impact actually converts,
  and what later conditions it depends on (a loop that minted
  thousands of dollars of credit may pay out at a small fraction of
  face value; a coupon trick whose value depends on later real
  purchases gets discounted the same way). Put the discount inside
  the formula; never quote only the theoretical ceiling.
- One-sentence test: can the impact be said in one sentence, with
  evidence pointing at it? If not, the impact gate fails. (A report
  whose requests all returned 404 and never touched real data has no
  statable impact — it will be closed N/A.)

## 5. Race / logic findings: root-cause uniqueness check

- [ ] Before submitting, check **root-cause uniqueness**: could this
      root cause already have been reported? Search Known Issues,
      public disclosures, and accepted records on the same surface;
      write the distinction for each.
- [ ] A root cause that collides with an earlier report gets linked
      as a **duplicate** — even when your instance is real. If the
      same product just had a duplicate verdict or has a submission
      in review, do not submit a second same-root-cause report in
      the short term.
- [ ] Race evidence form: send the same request in parallel, show
      the result booked multiple times — before/after readings, not
      a single-point assertion.

## 6. By-design rebuttal rehearsal (run before drafting)

Whatever excuse triage can reach for, block it with evidence in the
draft. If you cannot block it cleanly, do not submit:

- [ ] **"By design / the vendor docs call it a known limitation"**:
      a documented mechanism ≠ authorisation. Counter: show the two
      permission subjects are independent decisions (e.g. page
      permissions vs repository permissions); the vendor's own
      mitigation advice proves the boundary failed; if the brief's
      Focus Areas list the consequence, cite the brief against the
      docs.
- [ ] **"It's only your own instance / your own data"**: the demo
      assets are yours *by choice*, as safe proof; the mechanism
      hands over a permission scope independent of who owns the
      assets. State the asset ownership and the reason for the
      choice in the report.
- [ ] **"Read-only, limited scope"**: the scope is the
      demonstrator's chosen minimum; the mechanism grants the
      credential's/entry point's full permission. Write the full
      permission's consequence as a formula.
- [ ] **"Theoretically possible, exploitability not proven"**:
      end-to-end proof plus a negative control (the same request
      without the credential fails) in the report. That is the §2
      line — if you are below it, do not submit.
- [ ] **"Duplicate / known issue"**: the dedup paragraph is in the
      report — same-day Known Issues recheck, a point-by-point
      distinction from the closest known issue, and your relationship
      to any earlier submission of yours stated honestly (e.g. a
      resubmission strengthened exactly where an earlier N/A verdict
      pointed).

## 7. Pre-draft checklist (this skill's close-out)

- [ ] Ladder checked: claimed tier = demonstrated tier (§1, §3)
- [ ] Access line passed: consequential action completed, result
      read back, negative control in the report (§2)
- [ ] Fallback position settled in internal notes; no self-downgrade
      in the report (§3)
- [ ] Impact is a formula, discount included (§4)
- [ ] Race/logic root-cause uniqueness checked (§5)
- [ ] Five rebuttals each answered by evidence (§6)
- [ ] Category pre-checked: finding types the brief marks
      informational / non-paying are not submitted — do not gamble
      on a regrade
- [ ] Rate-limit / session / hardening classes: even when verified,
      archive them; they do not enter the submission queue

---

*VRT data from the official Bugcrowd VRT v1.19.1 release. The
discipline in §§2–6 was distilled from real rejection postmortems:
duplicates, "access without impact" N/A verdicts, and downgrade
patterns observed across multiple programs.*
