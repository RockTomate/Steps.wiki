# Run External Job

## Brief
Runs Job from another Unity project

## Input Fields

### General
#### Unity Exe Path (required)
Path to a unity executable that will be run in batch mode.

#### Project Path (required)
Path to a project which has a job that will be executed.

#### Local Job Path (required)
File path to a job that will be executed (relative to target project path).

### Arguments
#### Job Arguments
Arguments that will be passed to a job execution (do not include dash).

#### Other Arguments
Additional arguments for Unity executable (must contain dashes to work).

### Executable Settings
#### Use Shell Execute
*no description provided*

#### Window Style
*no description provided*

#### Exit Timeout
How long to wait (in milliseconds) for the process to finish and exit. Value below 0 means it will wait indefinitely.

#### Kill On Timeout
Should the process be killed if the timeout period has been exceeded?.


## Output Fields

### General

### 

#### Is Success
Specifies if this Step was executed with no errors.

#### Exit Code
*no description provided*

