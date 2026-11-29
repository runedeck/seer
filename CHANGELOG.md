# Changelog

All notable changes to Rune Seer are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Initial repository layout.

### Changed

- Compare the pull request body without Macroscope's summary block, so a summary written after a round keeps the verdict.
- Stop re-requesting the `owner-seal` check after a ledger update, and drop the seal wording from the controller, the README, and INSTALL: the owner's key signs release tags only.
- Sync the ceremony files to skeleton `2c8fb6c0` through `copier update`: no `owner-seal` workflow or required check, no signature check on a direct push to `main`, and the newer Vale styles.
- Sync the ceremony files to skeleton `d7c9bdf7` through `copier update`: Quality on push and merge queue, `scripts/trash`, `secretspec.toml` with the CI secrets, the sideways-push guard.
- Sync the ceremony files to skeleton `6374d8fc` through `copier update`: seven dcg packs with fixtures, `.dcg.toml`, the lane table, the direct-push signature check, admin-role rulesets.
- Change the ceremony files to skeleton `60ad8249` through `copier update`: owner-seal and verify-seal messages and nonce, jq guards, versioned display names, `thread-resolver.yaml` retired.
