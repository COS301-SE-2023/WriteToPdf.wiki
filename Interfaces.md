## 1. User 
Users of the system.  
```typescript
export class UserDTO {
  UserID: number;
  FirstName: string;
  LastName: string;
  Email: string;
  Password: string;
  Salt: string;
}
```

## 2. Markdown file
The main text document that is used in the app.  
```typescript
export class MarkdownDTO {
  MarkdownID: string; // SHA256 of UserID + Timestamp
  Name: string;
  Content: string;
  Path: string;
  DateCreated: Date;
  LastModified: Date;
  Size: number;
  ParentFolderID: string;
  UserID: number;
}
```

### Path: 
- Does not include a trailing slash  
- Stops at the parent folder  
- Root directory is the UserID, but it is not only inferred
- Thus file in root directory will have empty path


## 3. Folder
Folders that contain other folders or markdown files.
```typescript
export class FolderDTO {
  FolderID: string; // SHA256 of UserID + Timestamp
  DateCreated: Date;
  LastModified: Date;
  FolderName: string;
  Path: string;
  ParentFolderID: string;
  UserID: number;
}
```
### Path: 
- Does not include a trailing slash  
- Stops at the parent folder  
- Root directory is the UserID, but it is not only inferred
- Thus folder in root directory will have empty path

## 4. Asset
Item that can be added into the markdown file.  
```typescript
export class AssetDTO {
  AssetID: string; // SHA256 of UserID + Timestamp
  Format: string;
  FileName: string;
  ConvertedElement: string;
  Image: string;
  DateCreated: Date;
  Size: number;
  ParentFolderID: string;
  UserID: number;
  Content: string;
  Type: string;
}
```

## 5. File 
Used when dealing with files stored on S3.  
```typescript
export class FileDTO {
  UserID: string;
  FileName: string;
  ParentDirectory: string;
}
```

## 6. Export
Used when a file needs to be converted to a different when exported.  
```typescript
export class ExportDTO {
  UserID: number;
  Type: string;
  MarkdownID: number;
  Content: any;
}
```

## 7. Directory files
Used to retrieve all files related to a user to populate their directory.
```typescript
export class DirectoryFilesDTO {
  UserID: number;
  Files: Array<MarkdownFileDTO>;
}
```

## 8. Directory folders
Used to retrieve all folders related to a user to populate their directory.
```typescript
export class DirectoryFoldersDTO {
  UserID: number;
  Folders: Array<FolderDTO>;
}
```

## 9. Retrieve all
Used to retrieve all assets related to a specific parent folder.
```typescript
export class RetrieveAllDTO {
  UserID: number;
  Thumbnails: string[]; 
  TextSnippets: string[]; 
  FileNames: string[]; 
  DatesCreated: Date[]; 
  ImageIDs: number[]; 
  Sizes: number[];
  ParentFolderID: string;
}
```

## 10. Refresh token
Used to refresh the user's access token before it expires.
```typescript
export class RefreshTokenDTO {
  UserID: number;
  Email: string;
  Token: string;
  ExpiresAt: Date;
}
```

