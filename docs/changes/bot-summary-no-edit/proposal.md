---
adr: "https://github.com/runedeck/deck/blob/main/docs/decisions/DECK-0017%20Sealed%20Review%20Ceremony.md"
status: proposed
---

# Bot Summary No Edit

## Why

Most pull requests between 2026-11-24 and 2026-11-28 lost a clean verdict with nothing new to judge. Macroscope writes its summary of the diff into the pull request body, between its own markers, often after a round has read the body. The controller hashed the whole body, so the digest moved, the generation moved, and the verdict dropped. Deck pull request 86 went stale this way, and the owner merged it with the admin bypass. The keep rule of `edit-keeps-verdict` did not help, because it compares the same whole-body digest.

## What Changes

- The ledger records `content_digest`: the digest of the body with Macroscope's summary block and the surrounding whitespace left out. The controller compares it to decide whether the body changed.
- `body_digest` still records the raw body. Every consumer's mirror compares that field with the live body, so no consumer needs a template change.
- The keep rule compares `content_digest`, and the ledger it keeps takes the current `body_digest`, so the mirror does not report the body stale.
- A ledger written before `content_digest` existed compares by `body_digest`, as before.

## Capabilities

- bot-summary-no-edit (new)

## Impact

- `.github/scripts/runeseer_summary.py`: `content_digest` and the body comparison in `build_ledger`.
- `.github/workflows/review-correctness.yaml`: the keep rule in the controller step.
- `.github/scripts/test_runeseer_summary.py` and `.github/scripts/test_review_controller.py`: one test each.
- The skeleton's Release Notes Attestation requirement carries the same exception, in its change `retire-review-seals`.
