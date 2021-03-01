# Git - Create Branch

## Brief
Creates a new branch.

## Input Fields

### Config
#### Repository (required)
Repository resource.<br>
You need an output value from [Git - Get Repository](git_get_repository) step to load the repository.

### General
#### New Branch Name (required)
Name of the new branch.

#### Checkout Behaviour

| Behaviour      | Description                                                          |
|----------------|----------------------------------------------------------------------|
| On Create Only | Will checkout to new branch only if it has been successfully created |
| Always         | Will checkout to specified branch even if it already existed before  |
| Never          | Will never checkout to new branch                                    |

## Output Fields

### General
#### Is Success
Specifies if this Step was executed with no errors.

#### Branch Created
Whether new branch has been created after this step.