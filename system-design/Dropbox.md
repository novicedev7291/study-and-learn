### Functional Requirements
1. User must be able to upload the files.
2. User must be able to download the files.
3. User must be able to share file with others.
4. User must be able to download the files shared by others.
5. User must be able to delete the file.

### Non-Functional Requirements
1. The service must be highly available.
2. Should support file size <= 50GB.
3. In case of failures, user data must not be lost.
4. Service must be secure, so that only authenticated user can perform operations.

### Core Entities
1. File
2. FileMetadata
3. User

### API Contract

#### Solution 1: Upload file directly to backend service

```
POST /files

{
	File,
	FileMetadata
}
```

Uploader would call the API with request body with `File` and `FileMetadata` and backend File service would receive the file and then upload the file to blob storage and metadata to database.

![solution-1-file-upload](imgs/solution-1-file-upload.png)

##### Problems with solution
1. File is being uploaded to backend server first and then the server uploads it to the blob storage, so uploading the file twice. 
2. Since, file metadata needs to be updated in a separate database, it is very difficult to keep both in sync in case of failures with either blob storage or database transaction.
3. For large files, server needs to have enough capacity to temporarily holds large no. of files in case of scale, which can contribute to the unnecessary cost in short term and can accumulate over time.
#### Solution 2: Upload direct to blob storage and sync metadata.
Better solution would be to upload direct to blob storage and then sync the metadata to backend service using API call.
![solution 2 file upload](imgs/solution-2-file-upload.PNG)
