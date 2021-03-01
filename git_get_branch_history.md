# Git - Get Branch History

## Brief
Retrieves branch commit history.

## Input Fields

### Config
#### Repository (required)
Repository resource.<br>
You need an output value from [Git - Get Repository](git_get_repository) step to load the repository.

### General
#### Branch Name (required)
Name of the branch which history will be returned.

#### Commit Count (required)
Specifies number of recent commits to return.<br>
If 0 or less than 0, the entire commit history will be returned.

## Output Fields

### General
#### Is Success
Specifies if this Step was executed with no errors.

#### Commit History
A list of entire commit history.<br>
This field returns a list of a `Commit` instance, which is part of LibGit2Sharp library.<br>
You can explore [its source code](https://github.com/libgit2/libgit2sharp/blob/7fc4be5193dbdd08538b4b150332b5a73770e0f6/LibGit2Sharp/Commit.cs) to find out about its properties/fields.