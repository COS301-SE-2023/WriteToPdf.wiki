## 1. User 

```typescript
export class UserDTO {
 UserID : integer; // autonum
 FirstName : string;  
 LastName : string;  
 Email : string;  
 Password : string;  
}
```

## 2. Markdown file
Contains the markdown file as well as associated assets for the project.

```typescript
export class MarkdownDTO {
 MarkdownID: string; // DateCreated concatenated to 32 character long random string
 Name: string;
 Content: string;
 Path: string;
 DateCreated: Date;
 LastModified: Date;
 Size: number;
 ParentFolderID: string;
 UserID: string;
}
```

### Path: 
- Does not include a trailing slash  
- Stops at the parent folder  
- Root directory is the UserID, but it is not only inferred
- Thus file in root directory will have empty path


## 3. Folder

Used in the directory structure where the user saves their projects.
```typescript
export class FolderDTO {
 FolderID: string; // DateCreated concatenated to 32 character long random string
 DateCreated: Date;
 LastModified: Date;
 FolderName: string;
 Path: string;
 ParentFolderID: string;
 UserID: string;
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
 AssetID : string; // DateCreated concatenated to 32 character long random string
 Format : string; 
 FileName : string;
 ConvertedElement : string;
 Image : string;
 DateCreated : Date;
 Size : number;
 ParentFolderID : string; 
}
```