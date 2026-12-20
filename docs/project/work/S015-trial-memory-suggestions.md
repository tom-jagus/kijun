---
id: S015
status: Draft
---

# Trial memory suggestions after corrections

## Outcome

Find out whether Pi can notice durable preferences during ordinary work and
use approved entries in fresh sessions without adding unnecessary prompts or
changing the existing memory approval rules.

## Acceptance criteria

- Examples distinguish a durable preference the user stated, a one-off request,
  and a preference Pi merely inferred. Pi can propose exact wording for the
  first, follows the second in context, and asks rather than storing the third.
- Project decisions and failures to follow existing rules are not treated as
  personal memories. An unapproved proposal stays out of active memory.
- Fresh-session examples cover relevant recall, an unrelated task where the
  preference should not matter, and a newer instruction that conflicts with
  it. Report what happened without promising consistent model behavior.
- The recommendation distinguishes missed capture from missed recall. Keep
  the existing skill if it suffices. If capture is the problem, consider a
  user-requested session reflection first. If recall is the problem, identify
  a specific retrieval gap before proposing automation.

## Tasks

- [ ] Try the existing `personal-memory` skill on a few ordinary corrections.
  Keep [Brief 8](B008-personal-memory.md)'s memory boundaries. Use synthetic
  examples or material the user chooses to share. Do not scan old sessions
  or request another ChatGPT export.
- [ ] Use a specifically approved, non-sensitive entry for a recall example
  if the user supplies one. Otherwise, report real recall as unverified.
- [ ] Recommend the smallest useful change, if any. Do not add background
  capture, automatic writes or injection, or a second memory store.
