Asks for the progress comment only on the events the review action accepts, so a round that starts on a body edit reaches the model call.

## Plan

Change `progress-on-supported-events`: proposal and tasks under `docs/changes/progress-on-supported-events/`. With #69, an edit run that replaces a push run starts the round, and the action fails on `edited` when the progress flag is set. Round 2 on #68 failed this way and tripped the circuit breaker.

## Changes

- Sets `track_progress` in `.github/workflows/review-correctness.yaml` from a list of the four events the action accepts, in place of `github.event.action != 'labeled'`.
- Rewrites the `track_progress` constraint in `INSTALL.md`.
- Adds `test_progress_tracking_runs_only_on_the_events_the_action_accepts` in `.github/scripts/test_review_controller.py`.

## Testing

- `python3 -m unittest discover -s .github/scripts -p 'test_*.py'`: 322 tests pass. The new test fails against the workflow on `main` with "track_progress must name the events it runs on".
- `actionlint .github/workflows/review-correctness.yaml` reports nothing.

## Release Notes

- A review round that starts on a body edit no longer fails before the model call.
