## Why
Reading every requirement against the code found three scenarios that no longer matched it. It also found that `find-todos` reported zero when `grep` is not installed, which reads as a clean result.

## What Changes
- `find-todos` and the file-count form of `test-coverage` fail with a clear message when `grep` or `find` is missing.
- The specs say what a folder without Git, a zero-day window and a copy outside YodaMan really do.

## Capabilities
### New Capabilities
None.
### Modified Capabilities
- `health-analysis`, `plugin-contract`

## Impact
`lightsaber.js` (and YodaMan's identical copy), `README.md`, `test/lightsaber.test.js`.
