# Download from URL

## Brief
Downloads a file from a given URL.

## Input Fields

### General
#### URL (required)
URL to download files from.

#### Destination File Path (required)
Destination directory where downloaded file will be placed.

### Advanced
#### Redirect Limit
Indicates the number of redirects which this request will follow before halting with a “Redirect Limit Exceeded” system error.
If you do not wish to limit the number of redirects, you may set this property to any negative number. (NOT RECOMMENDED).

#### Use Chunked Transfer
Indicates whether the UnityWebRequest system should employ the HTTP/1.1 chunked-transfer encoding method.


## Output Fields

### General

### 

#### Is Success
Specifies if this Step was executed with no errors.

