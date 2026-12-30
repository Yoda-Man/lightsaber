## MODIFIED Requirements

### Requirement: Change data
The `analyze`, `find-hotspots` and `report` actions SHALL call `gitService.getHeatmapData(workspacePath, days)`, where `days` is `daysToAnalyze`, at least 1, or 90 when it is not a number. YodaMan's gitService runs `git log --since=<days> days ago --date=iso-strict --pretty=format:commit%x09%H%x09%an%x09%ad --name-only`. A failure SHALL give an empty list. Paths SHALL pass the file filter, in the heatmap order of change count, highest first.

#### Scenario: Change entry fields
- **WHEN** a file passes the filter
- **THEN** its entry has `path`, `commitCount` (the change count), `changeFrequency`, `lastChange` and `authorCount`
- **AND** `changeFrequency` is `commitCount / maxCount * 100`, where `maxCount` is the highest change count among kept files, or 1 if none

#### Scenario: Git fails
- **WHEN** `getHeatmapData` throws in a folder that is a Git repository
- **THEN** the action continues with no files, and `find-hotspots` returns `hotspots: []`, `totalFiles: 0` and `averageHealth: 0`

#### Scenario: Window
- **WHEN** `find-hotspots` runs with `daysToAnalyze: 7`
- **THEN** `getHeatmapData` is called with the workspace and 7

## ADDED Requirements

### Requirement: Missing commands are errors
`find-todos` SHALL need `grep`, and `test-coverage` without a graph SHALL need `find`. When the command is not installed the action MUST reject with `"<command>" is needed for this and is not installed.` A health score SHALL then only lose its TODO part.

#### Scenario: No grep
- **WHEN** `find-todos` runs on a computer without `grep`
- **THEN** it rejects with that message instead of `total: 0`
