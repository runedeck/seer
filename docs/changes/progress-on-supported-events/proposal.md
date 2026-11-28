---
adr: "https://github.com/runedeck/deck/blob/main/docs/decisions/DECK-0017%20Sealed%20Review%20Ceremony.md"
status: proposed
---

# Progress on Supported Events

## Why

Round 2 on seer pull request 68 failed on 2026-11-28 before the model call. A body edit replaced the push run of the new head `792e4537`, and the edit-on-unrecorded-head rule let that edit run start the round. The review action failed at once: `track_progress for pull_request events is only supported for actions: opened, synchronize, ready_for_review, reopened. Current action: edited` ([run][RUN]). The workflow asked for the progress comment on every event except `labeled`. The circuit breaker then marked the head with `issue:rune`. Every open-seal whose body edit replaces its push run fails the same way.

## What Changes

- The review step asks for the progress comment only on the four events the action accepts.
- A round that starts on any other event, the review label or a body edit that acts as a push, runs without the progress comment.

## Capabilities

- progress-on-supported-events (new)

## Impact

- `.github/workflows/review-correctness.yaml`: the review step.
- `.github/scripts/test_review_controller.py`: one test for the flag and the events the job admits.
- `INSTALL.md`: the operating constraint for the flag.
- Every consumer that calls the body at `main`.

[RUN]: https://github.com/runedeck/seer/actions/runs/46202259016
