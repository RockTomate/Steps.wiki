# Git - Remove Files

## Brief
Un-stages files in the target repository.

## Input Fields

### Config
#### Repository (required)
Repository resource.<br>
You need an output value from [Git - Get Repository](git_get_repository) step to load the repository.

### General
#### Files To Stage (required)
Array of file paths that will be un-staged.
File paths must be relative to the repository directory path, where `.git` folder is.

## Output Fields

### General
#### Is Success
Specifies if this Step was executed with no errors.