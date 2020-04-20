# Export UnityPackage

## Source Code
`stable` https://github.com/RockTomate/Steps/tree/stable/Classes/Assets/ExportUnityPackageStep.cs
<br>
`develop` https://github.com/RockTomate/Steps/tree/develop/Classes/Assets/ExportUnityPackageStep.cs

## Brief

Exports asset files as a .unitypackage file.

## Input Fields

### General

#### File Path (required)
File path where .unitypackage file will be saved to. Must be relative to the project directory.

#### Export Recursively
If true, will recurse through any subdirectories listed and include all assets inside them.

#### Include Dependencies
If true, then in addition to the assets paths listed, all dependent assets will be included as well.

#### Include Library Assets

If true, then the exported package will include all library assets, ie. the project settings located in the Library folder of the project.

## Output Fields

### Is Success
Returns true if this step has been executed successfully.