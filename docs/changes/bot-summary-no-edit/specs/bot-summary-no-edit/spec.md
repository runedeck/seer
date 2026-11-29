## ADDED Requirements

### Requirement: Bot Summary Is No Body Edit

The controller MUST decide whether a pull request body changed by a digest that leaves out every bot summary block and the whitespace around it. A bot summary block is the text between Macroscope's summary markers. A block that a bot adds or rewrites MUST NOT move the generation or drop the verdict. The ledger MUST still record the digest of the raw body, which the mirror compares with the live body. A ledger without the content digest MUST be compared by its raw digest.

#### Scenario: Macroscope summarizes after the round

- **WHEN** a round has judged a head, and Macroscope then writes its summary block into the body
- **THEN** the ledger keeps its generation and its verdict
- **AND** the ledger records the raw digest of the live body, so the mirror finds the body current

#### Scenario: Author edits the body beside the block

- **WHEN** the author changes the body outside the summary block
- **THEN** the generation moves and the verdict drops
