# Git - Get Work Directory Files

## Brief
Get files from the working directory of the repository.

## Input Fields

### Config
#### Repository (required)
Repository resource.<br>
You need an output value from [Git - Get Repository](git_get_repository) step to load the repository.

### Settings
#### Retrieve File Type

| File Type   | Description                          |
|-------------|--------------------------------------|
| All         | All affected files will be retrieved |
| Staged Only | Only staged files will be retrieved  |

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