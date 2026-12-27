## Why
The project is being frozen, so it must hold only code that runs. YodaMan loads `lightsaber.js` alone. The dashboard, routes, hooks and manifest never run, and the README says so. YodaMan refuses a plugin whose name it already bundles, so the copies of `CodeTrooper.js` and `Droid-Sweep.js` cannot load, and `find-unused.js` is the older text scan that core's Droid-Sweep replaced.

## What Changes
- Remove `backend/`, `frontend/`, `assets/`, `main.js`, `plugin.json`, `CodeTrooper.js`, `Droid-Sweep.js` and `find-unused.js`, with their tests and specs.
- Stop tracking `graphify-out/`, which is generated.
- Set the version to 0.6.8, the same as YodaMan.
- Say in the README that YodaMan already bundles this plugin.

## Capabilities
### Removed Capabilities
- `dashboard-reference`, `companion-plugins`
### Modified Capabilities
- `plugin-contract`: version 0.6.8, and the repository holds only the plugin.

## Impact
No behaviour of `lightsaber.js` changes. Everything removed stays in Git history.
