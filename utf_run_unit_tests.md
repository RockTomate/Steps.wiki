# Run Unit tests

## Brief
Runs unit tests using Unity Test Runner.<br>
This test requires a UPM package [`com.unity.test-framework`](https://docs.unity3d.com/Packages/com.unity.test-framework@1.1/manual/index.html) to be installed.

## Input Fields

### General
#### Test Mode (required)

This is a mask field, meaning that you can select more than 1 option here.

| Test Mode | Description           |
|-----------|-----------------------|
| Edit Mode | Editor unit tests     |
| Play Mode | Standalone unit tests |

#### Categories
Test categories that will run. Leave empty to run all.

#### Assembly Names
Test Assemblies that will run. Leave empty to run all.

#### Test Names
Test that will run. Leave empty to run all.

## Output Fields

### General

#### Is Success
Specifies if this Step was executed with no errors.

#### Has Failed Tests
Whether this test run has at least one failed test.

#### TestResults
Executed test results. Only contains leaf tests (the ones with no tests nested within them).<br>
This is a list of `ITestResultAdaptor` instance, which is part of `com.unity.test-framework`.