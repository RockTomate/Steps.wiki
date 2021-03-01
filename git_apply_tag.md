# Git - Apply Tag

## Brief
Applies a tag on a specific commit on current branch.

## Input Fields

### Config
#### Repository (required)
Repository resource.<br>
You need an output value from [Git - Get Repository](git_get_repository) step to load the repository.

### General
#### Tag Name (required)
Name of the tag.

#### Commit Search
Commit onto which tag will be applied.<br><br>
If empty or 0, latest commit will be retrieved.<br>
If -N, N to last commit will be retrieved (where N is a number).<br>
Alternatively, a commit hash can be supplied directly (searches globally)

## Output Fields

### General
#### Is Success
Specifies if this Step was executed with no errors.