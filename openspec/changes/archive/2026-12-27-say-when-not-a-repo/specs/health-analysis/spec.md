## ADDED Requirements

### Requirement: Git repository needed for history
`analyze`, `find-hotspots`, `report` and `coupling` MUST fail when `workspacePath` is not inside a Git repository, never return empty results. `find-todos` and `test-coverage` SHALL work without one.

#### Scenario: Plain folder
- **WHEN** `analyze` runs on a folder that is not a Git repository
- **THEN** it throws `<path> is not a Git repository, so there is no history to analyze. Choose a workspace that is one, or use the find-todos or test-coverage action.`
