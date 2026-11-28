## ADDED Requirements

### Requirement: Progress Comment Only on Accepted Events

The review step MUST ask the review action for a progress comment only on the events that the action accepts. A round that starts on any other event, such as the review label or a body edit that acts as a push, MUST run without the progress comment.

#### Scenario: Edit run starts the round for a new head

- **WHEN** a body edit replaces the push run of a new head, and the edit run starts the round
- **THEN** the review action runs without the progress comment
- **AND** the round reaches the model call

#### Scenario: Push starts the round

- **WHEN** a push starts the round
- **THEN** the review action posts its progress comment
