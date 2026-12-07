---
name: evidence-hygiene
description: >-
  Pre-release hygiene for any evidence artefact that leaves your machine
  (submission attachments, embedded images, shared recordings):
  credentials shown in evidence must be dead or masked, third-party and
  personal data must never appear, screenshots must show only the
  intended state, file names short ASCII, and the final set hash-listed
  so what is attached is exactly what was checked. Use when assembling
  an evidence package, before attaching anything to a submission, and
  when reviewing someone else's evidence before it goes up.
---

# Evidence Hygiene

Evidence is the one artefact that leaves your control and lands in front
of the vendor. A live token, a stranger's data, or your own account
details in a screenshot can do more damage than the bug earns. Run this
on every package before upload — the producer runs it, the reviewer
runs it again.

## The checks

### 1. Credentials in evidence are dead or masked

- Any token, API key, password, or session cookie visible in a
  screenshot, recording, or log must be **revoked/rotated before the
  package ships** (capture the proof, revoke the credential, and
  capture the revocation itself as evidence).
- If the value must be recognisable for verification, mask the middle:
  show the prefix/suffix the verifier can match, nothing usable.
- A live credential in an artefact = package does not ship. No
  exceptions for "it's only a test account" — test accounts get reused.

### 2. Only your own test data appears

- Accounts, repositories, files, and records in evidence are yours,
  created for the test.
- If real user data or a third party's data appears in a capture by
  accident: stop, do not ship that artefact, retake with test data,
  and flag the exposure to your team immediately.
- Redact unrelated screen content: other tabs, notifications, other
  accounts' names, personal email addresses, internal chat windows.

### 3. Decisive values stay readable

Hygiene never redacts the thing the triager must verify: the returned
marker string, the victim-test-account data in an IDOR response, the
HTTP status line, the denied-vs-allowed contrast. Mask secrets, not
proof.

### 4. Capture form

- Full-screen (or full-window) captures for the decisive steps; crops
  allowed only as supplements beside the full frame.
- Recordings continuous through the decisive moment — a cut at the
  critical second reads as fabrication.
- File names: short, ASCII, no spaces (long or non-ASCII names have
  broken form uploads before).

### 5. The set is frozen and listed

- Final evidence set gets a hash list (name + sha256) saved with the
  finding. What is attached to the submission must match the list 1:1;
  any change after listing restarts this check.

## Verdict

Ship / do-not-ship, with the failing item named. "Probably fine" is a
do-not-ship.
