# Git - Compare Commits

## Brief
Get file differences between 2 commits of the repository.

## Input Fields

### Config
#### Repository (required)
Repository resource.<br>
You need an output value from [Git - Get Repository](git_get_repository) step to load the repository.

### General
#### Commit Search 1 (required)
Commit 1.<br><br>
If empty or 0, latest commit will be retrieved.<br>
If -N, N to last commit will be retrieved (where N is a number).<br>
Alternatively, a commit hash can be supplied directly (searches globally).

#### Commit Search 2 (required)
Commit 2.<br><br>
If empty or 0, latest commit will be retrieved.<br>
If -N, N to last commit will be retrieved (where N is a number).<br>
Alternatively, a commit hash can be supplied directly (searches globally).

## Output Fields

### General
#### Is Success
Specifies if this Step was executed with no errors.

#### File Paths
Array of file paths that were affected (added, deleted, renamed etc.).

#### Added File Paths
Array of file paths that were added.

#### Deleted File Paths
Array of file paths that were deleted.

#### Renamed File Paths
Array of file paths that were renamed.

#### Modified File Paths
Array of file paths that were modified.

#### Conflicted File Paths
Array of file paths which contents are in merge conflict.