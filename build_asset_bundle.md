# Build Asset Bundle

## Brief
Builds all asset bundles specified in the editor.

## Input Fields

### General
#### Output Path (required)
Output path for the AssetBundles.

#### Build Target
Chosen target build platform.

### Options
#### Compression
Compression type that will be used when building asset bundles.
Uncompressed - Don't compress the data when creating the asset bundle.
Chunk Based - Use chunk-based LZ4 compression when creating the AssetBundle.

#### Append Hash
Append the hash to the assetBundle name.

#### Force Rebuild
Force rebuild the assetBundles.

#### Deterministic
Builds an asset bundle using a hash for the id of the object stored in the asset bundle.

#### Dry Run Build
Do a dry run build.

#### Strict Mode
Do not allow the build to succeed if any errors are reporting during it.

#### Load Asset By File Name
Enable Asset Bundle LoadAsset by file name.

#### Load Asset By File Name With Extension
Enable Asset Bundle LoadAsset by file name with extension.

#### Enable Write Type Tree
Whether or not to include type information within the AssetBundle.

#### Ignore Type Tree Changes
Ignore the type tree changes when doing the incremental build check.


## Output Fields

### General

### 

#### Is Success
Specifies if this Step was executed with no errors.

