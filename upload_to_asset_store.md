# Upload to Asset Store

## Source Code
`stable` https://github.com/RockTomate/Steps/tree/stable/Classes/AssetStorePublisher
<br>
`develop` https://github.com/RockTomate/Steps/tree/develop/Classes/AssetStorePublisher

## Brief

Compresses files into a .unitypackage and uploads it to the Asset Store Dashboard. This utility tool is useful for uploading asset updates to the Asset Store.

## Input Fields

### General

#### Package Id (required)
This is the ID of the asset package for which assets will be uploaded to.

### Credentials

#### Username (required)
Username of the AssetStore account.

#### Password (required)
A password of the AssetStore account.

### Package

#### Asset Directory Path (required)
Directory path which will be uploaded to the asset store. The path must be relative to the project's Assets directory.

#### Include Dependencies
If true, then in addition to the assets paths listed, all dependent assets will be included as well.

#### Include Library Assets
The exported package will include all library assets, ie. the project settings located in the Library folder of the project.

## Output Fields

### Is Success
Returns true if this step has been executed successfully.