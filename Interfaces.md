## 1. User 

```typescript
export interface IUser {
 user_id : integer // unique generated user id
 email : string // the email/username belonging to this user
 password : string // the password belonging to this user
}
```

## 2. Markdown file
Contains the markdown file as well as associated assets for the project.

```typescript
export interface IMarkdown {
 markdown_id : integer // unique generated markdown id
 name : string // the name of the project
 last_modified : Timestamp // the timestamp of the most recent modification to this file  
 date_created : Timestamp // the timestamp of the creation of this file  
 size : number // the size in kilobytes of this project
 path : string // relative path to this file
 parent_folder : integer // the id of the parent folder of this file
}
```

### Path: 
- Not have trailing slash  
- Stops at the parent folder  
- Root directory is the UserID, but it is not explicitly stated
- Thus file in root directory will have empty path


## 3. Folder

Used in the directory structure where the user saves their projects.
```typescript
export interface IFolder {
 folder_id : integer // unique generated folder id 
 name : string // the name of the folder
 last_modified : Timestamp // the timestamp of the most recent modification to this folder
 date_created : Timestamp // the timestamp of the creation of this file
 parent_folder : integer // the id of the parent folder of this folder
}
```

## 4. Asset
Item that can be added into the markdown file. Linked to a specific project (and/or folder?). 
```typescript
export interface IAsset {
 asset_id : integer // unique generated asset id
 name : string // name of this asset
 image : string // (png/jpeg/mpeg) url of the raw, unconverted file uploaded by the user for later use in the document editor
 format : string // (notes/table/etc.) the type of element
 date_created : Timestamp // the date and time that this asset was uploaded to WriteToPdf
 cnv_element : string // the classified and converted asset in a form that can be used in the document editor
 size : integer // size of the asset in kB
 parent_folder : integer // the id of the parent folder of this asset
}
```