## Why
On a folder that is not a Git repository, `analyze` returned empty results. They read as "no hotspots", and sent YodaMan's agent looking for a reason until it ran out of steps.

## What Changes
- The actions that read Git history fail with a clear message on such a folder.
- `lightsaber.js` stays byte-identical to YodaMan core's copy.

## Capabilities
### New Capabilities
None.
### Modified Capabilities
- `health-analysis`

## Impact
`lightsaber.js`, `test/lightsaber.test.js`.
