## MODIFIED Requirements

### Requirement: gitService resolution
At load time the plugin SHALL try to require `../backend/services/gitService` relative to its own folder, then `backend/services/gitService` under `process.cwd()`. If both fail, the `analyze`, `find-hotspots`, `report` and `coupling` actions MUST throw `Cannot load gitService from yodaman. Ensure yodaman/backend/services/gitService.js is accessible.`. `find-todos` and `test-coverage` SHALL still run.

#### Scenario: Copy inside YodaMan core
- **WHEN** the file runs as `core/plugins/lightsaber.js`
- **THEN** it loads `core/backend/services/gitService.js`

#### Scenario: Standalone repository
- **WHEN** YodaMan's `GraphFacts` and `ImpactAnalyzer` load but neither path has `gitService.js`
- **THEN** `coupling` rejects with the cannot-load message, and `find-todos` and `test-coverage` return results

### Requirement: Time window
`daysToAnalyze` SHALL set the heatmap window and the commits kept for coupling. It SHALL be at least 1, and SHALL default to 90 when it is 0 or not a number.

#### Scenario: Custom window
- **WHEN** `execute` is called with `daysToAnalyze: 7`
- **THEN** the heatmap is asked for 7 days and coupling ignores commits older than 7 days
