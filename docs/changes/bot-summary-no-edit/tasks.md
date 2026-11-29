## 1. Implementation

- [x] 1.1 Record `content_digest` in the ledger, and compare it in `build_ledger`, with `body_digest` as the fallback for an older ledger
- [x] 1.2 Compare `content_digest` in the keep rule, and give the kept ledger the current `body_digest`
- [x] 1.3 Test a Macroscope block that is added, a block that is rewritten, an author edit beside the block, and an older ledger

## 2. Verification

- [x] 2.1 Run the test suite: every test passes
- [ ] 2.2 Watch the next Macroscope summary on a judged head keep its verdict
- [x] 2.3 Give the skeleton's Release Notes Attestation requirement the same exception (skeleton `retire-review-seals`)
