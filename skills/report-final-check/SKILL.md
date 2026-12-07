---
name: report-final-check
description: >-
  Final gap audit for a finished bug bounty report draft before submission.
  Takes the draft plus the program brief facts and the evidence inventory,
  and checks item by item: required structure (five-piece title, severity
  justification, Expected vs Actual, test roles and versions), evidence
  completeness (raw artefacts for every claim, use-proof for credential
  findings, visual PoC), wording red lines (no "could potentially",
  no AI-template flavour), every historical rejection reason mapped to the
  paragraph that blocks it, program-brief compliance (scope, AI clause,
  latest version), and a rebuttal rehearsal (top triager objections each
  answered in the text). Outputs a per-item pass/gap list with concrete
  fixes and a submit / do-not-submit verdict. Use on every draft after
  writing and before form entry — the drafting author runs it before
  sending the draft up, and an independent reviewer runs it again
  as the final gate. It reports gaps; it never edits the draft itself.
---

# Report Final Check

This gate encodes hard lessons from real rejection postmortems into one
audit procedure: most rejections are not "the bug was fake" — they are
structure, evidence, and wording failures that were visible in the draft
before it was sent.

## Inputs (refuse to run without them)

1. The full draft text (the exact text that will go into the form).
2. Program facts: platform, in-scope targets, focus areas, pay table,
   the brief's AI clause (rejects AI content / requires disclosure / none
   found — with the date it was checked).
3. Evidence inventory: every file that will be attached, listed.
4. Dedup status: Known Issues count, same-product recent verdicts,
   public-PoC index check result, all with dates.

## Procedure — six gates, every item pass or gap

For structural passes, quote the draft's own line as proof. "Looks fine"
is not a pass.

### 0. Triage self-review

Run this gate FIRST, before gates A–F. It applies the triager's own
review criteria to the draft before a triager applies them to you
(the checklist structure follows the YesWeHack Claude Kit triage skill,
github.com/yeswehack/claude-kit).

- [ ] **Zero-prior-knowledge replay**: a triager who knows nothing about
      this target can replay the finding end to end from the report
      alone — no missing step, no assumed context, no "see attachment"
      without the attachment carrying the full procedure
- [ ] **Claimed impact is DEMONSTRATED by the PoC, not narrated**: every
      impact sentence in the draft is shown happening in the evidence.
      Claiming account takeover → the PoC actually takes over a test
      account; claiming SSRF → the evidence shows your own endpoint
      receiving the inbound request; claiming RCE → command output is
      shown. A claim with no demonstrating artefact is a Critical gap
- [ ] **Chained findings: every link has its own PoC** — no link in the
      chain rests on "and then presumably …"; each hop is executed and
      evidenced
- [ ] **Preconditions are written down** (attacker role, required state,
      any setup) — an unstated precondition is a Major gap
- [ ] **Expected vs Actual appears as a pair** for the key step(s):
      what should happen vs what did happen, side by side (also checked
      in gate A — here it is a triage blocker, not a style item)
- [ ] **Requests and responses are pasted as raw text**, copy-pasteable;
      screenshots are supporting evidence only, never the sole carrier
      of a request (a triager will not retype a request from an image)

Any Critical gap in this gate = **do not submit** regardless of gates A–F.

### A. Structure

- [ ] Title = [bug class] in [exact endpoint/feature] allows [attacker
      role] to [impact] [victim scope] — all five pieces present
- [ ] First sentence of the summary states the exact impact in plain
      language (no buildup, no background first)
- [ ] Claiming above the category default → severity-request
      paragraph is the FIRST body section, citing the program's own
      Focus Areas by name
- [ ] Steps to reproduce: numbered, copy-pasteable requests, **test role
      for each step** (unauthenticated / low-priv / admin) and **component
      versions** stated
- [ ] Expected vs Actual section present, with at least one control
      (a case where the protection works — direct query denied, INVOKER
      view filtered, no-token request 404, etc.)
- [ ] Impact section: only demonstrated impact claimed; anything beyond
      the proof is either cut or explicitly fenced as scope note
- [ ] Remediation: 1–3 sentences, concrete
- [ ] Dedup / distinction paragraph: why this is not the known issues,
      not the same root cause as any same-product prior submission

### B. Evidence

- [ ] Every factual claim in the steps maps to an inventory item (raw
      request/response, screenshot, recording) — no claim rests on prose
- [ ] Credential-class finding → the inventory contains the **use-proof**
      (the extracted credential actually used, result shown) and a
      no-credential control
- [ ] Visual PoC exists (screenshots and/or recording); recording ≤2 min
- [ ] The draft's "evidence attached" list matches the inventory 1:1
- [ ] Every image has been opened and read (content matches its caption;
      a text summary card is not a screenshot)

### C. Wording (AI-slop defence)

- [ ] Zero hits for hedging language: "could potentially", "could be
      used to", "may allow", "may lead to" (unless quoting the
      vendor/triager)
- [ ] Concrete numbers present: counts, timestamps, HTTP codes, exact
      strings returned
- [ ] Sentence lengths vary; no template transitions ("Furthermore, it is
      worth noting"); first person operator voice
- [ ] No paragraph explains what the bug class is in textbook terms

### D. Rejection-history mapping (each must name the blocking paragraph)

Map every classic rejection reason to the paragraph in THIS draft that
blocks it:

- [ ] **Duplicate** → dedup paragraph + cold-target or
      same-product-cooling check is in place
- [ ] **Category pays nothing / informational class** → the claimed
      category is verified payable for this program; no
      informational-class claim
- [ ] **Not reproducible** → a stranger can reproduce from the draft +
      package alone: versions pinned, one-command or numbered steps,
      expected outputs included
- [ ] **Thin impact / AI flavour** → impact demonstrated on a real
      data flow, gate C passed
- [ ] **Credential shown but never used** → gate B use-proof present
- [ ] **Reads as AI-written** → gate C applied to the full text

### E. Program and account

- [ ] Target in scope; tested version is the current version (briefs
      that require latest-only verified today)
- [ ] Brief's AI clause complied with (disclosure added if required;
      if the brief rejects AI content outright — stop, escalate)
- [ ] Same root cause across endpoints merged into ONE report
- [ ] Submission slot free (one in review at a time); weekly cap checked
- [ ] Reputation risk of a rejection on this program noted in the verdict

### F. Rebuttal rehearsal

List the three most likely triager objections for THIS report (by design /
documented behaviour, known issue, impact overstated, needs more info,
wrong category). For each: point to the paragraph that answers it, or mark
GAP and write the fix. An unanswered objection = gate failed.

## Output

Per-item list: PASS (with the quoted line or file name) or GAP (what is
missing + the concrete fix). Then one verdict line: **submit** (all gates
pass) or **do not submit** (list the blocking gaps). The checker never
edits the draft and never softens a gap into a pass.

## Honest limit

This gate catches structural, evidence, and wording gaps — the causes of
most historical rejections. It cannot see other researchers' pending
submissions (duplicate risk) and cannot bind a triager's discretion on
"by design". A pass means "nothing you control is missing", not
"guaranteed accepted".
