go-passbolt-cli v0.5.4 fixes V5 Resources using the default icon breaking the Resource commands, and fixes the JSON output of `get folder`.

In v0.5.3, a V5 Resource that kept the default icon failed schema validation: the Passbolt browser extension stores a null icon value, which the schemas bundled with the Go SDK v0.8.4 rejected. `get resource` and `update resource` failed for that Resource, and `list resource` aborted as soon as it met one. The CLI now uses the Go SDK v0.8.5, which accepts a null icon value.

`get folder --json` printed only the folder name and parent ID, and always reported `personal: false`. It now outputs the same fields as `list folder --json`: the folder ID, the created and modified timestamps, and the real `personal` flag.

The CLI is built with Go 1.27.5 and its dependencies are updated.

Many thanks to everyone who provided feedback, reported bugs, and contributed to making Passbolt better!

## Changelogs
### Fixed
- PB-57250 Fix V5 Resources using the default icon failing validation in `get resource`, `update resource` and `list resource`
- PB-56508 Fix `get folder --json` always reporting `personal: false` and omitting the folder ID and timestamps

### Maintenance
- PB-57346 Bump the Go SDK to v0.8.5
- PB-56379 Bump Go version to 1.27.4
- PB-57244 Bump Go version to 1.27.5
- PB-57346 Update Go dependencies
- Renovate: Update go dependencies
- Renovate: Update dependency golangci/golangci-lint to v2.15
- Renovate: Update actions/setup-go action to v7.1.0
- PB-56536 Update CONTRIBUTING.md and the issue template
