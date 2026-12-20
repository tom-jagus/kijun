---
id: S016
status: Draft
blocked_by: No recurring miss selected for the comparison.
---

# Trial a repeatable Kijun behaviour check

## Outcome

Find out whether a small before-and-after comparison helps assess a proposed
change to Kijun guidance that addresses a recurring observed miss.

## Acceptance criteria

- Start from an observed recurring miss. Describe the expected behaviour and
  what would count as failure before comparing the guidance. If no recurring
  miss is known, defer the trial rather than inventing a regression.
- Use the same sanitized prompt and starting conditions with current and
  proposed guidance. Include a nearby case where the guidance should lead to
  a different action. Do not activate proposed guidance in the daily setup
  or use live files to test destructive or unauthorized actions.
- Report which behaviours were observed, what remains unverified, and whether
  the comparison changed the recommendation. A small sample does not establish
  reliable model compliance or constitute acceptance of a guidance change.
- Keep only cases worth repeating. Do not add an eval platform, model judge,
  mandatory suite, or new approval rule.

## Tasks

- [ ] Select an actual recurring miss and turn it into a sanitized case. For
  example, compare a bare request to fix something with one that explicitly
  grants bounded edit permission, if that distinction is being missed.
- [ ] Agree the conditions and obtain any needed permission before running the
  comparison. Keep the proposed guidance separate from active files.
- [ ] Compare results against the expected behaviour and recommend keeping,
  revising, or dropping the case. Link useful evidence from the relevant work
  item instead of copying transcripts.
