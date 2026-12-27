## MODIFIED Requirements

### Requirement: Exported plugin object
`lightsaber.js` SHALL export an object with `name` `lightsaber`, a `description`, `permissions` `['read', 'search']`, a `parameters` map and an async `execute(params = {})` function. It SHALL require YodaMan's `GraphFacts` and `ImpactAnalyzer` from `../backend/infrastructure/`. `package.json` SHALL name `lightsaber.js` as `main`, set version `0.6.8`, require Node `>=24` and declare `yodaman.type` `tool` with `minVersion` `0.3.8`.

#### Scenario: Load the plugin
- **WHEN** a host requires `lightsaber.js` from YodaMan's `plugins/` folder
- **THEN** it gets an object whose `name` is `lightsaber` and whose `execute` is a function
- **AND** loading does not throw, even when `gitService` cannot be found

### Requirement: Single-file install
The README SHALL say that YodaMan already bundles this plugin, and that `lightsaber.js` replaces the bundled `plugins/lightsaber.js` to try a newer copy. The repository MUST NOT hold plugin code that YodaMan does not load.

#### Scenario: Install
- **WHEN** a user runs `cp lightsaber.js /path/to/yodaman/plugins/lightsaber.js` and restarts YodaMan
- **THEN** the `lightsaber` tool runs that copy

#### Scenario: Dead code
- **WHEN** a script other than `lightsaber.js` is added outside `test/`
- **THEN** `npm test` fails
