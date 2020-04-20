# Refresh Asset Database

## Source Code
`stable` https://github.com/RockTomate/Steps/tree/stable/Classes/Assets/RefreshAssetDatabaseStep.cs
<br>
`develop` https://github.com/RockTomate/Steps/tree/develop/Classes/Assets/RefreshAssetDatabaseStep.cs

## Brief

Refreshes an Asset Database of the project. Synchronously imports any changed assets into the project if any.

## Input Fields

#### Force Update
User initiated asset import.

#### Import Recursive
When a folder is imported, import all its contents as well.

#### Download from Cache Server
Force a full reimport and download the assets from the cache server.

#### Force Uncompressed Import
Forces asset import as uncompressed for edition facilities.

## Output Fields

### Is Success
Returns true if this step has been executed successfully.