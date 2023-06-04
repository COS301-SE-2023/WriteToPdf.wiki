## 1. User 

```typescript
export interface IUser {
 user_id : integer // unique generated user id
 email : string // the email/username belonging to this user
 password : string // the password belonging to this user
 root_id : integer // pointer to the root of this user's directory of projects
}
```

## 2. Markdown file
Contains the markdown file as well as associated assets for the project.

```typescript
export interface IMarkdown {
 name : string // the name of the project
 last_modified : Timestamp // the timestamp of the most recent modification to this project
 size : number // the size in kilobytes of this project
 assets : IAsset[] // a collection of assets related to this file
}
```
## 3. Folder

Used in the directory structure where the user saves their projects.
```typescript
export interface IFolder {
 name : string // the name of the folder
 last_modified : Timestamp // the timestamp of the most recent modification to this folder
 md_children : Markdown[] // an array of markdown files stored in this folder
 subdirectories : IFolder[] // an array of sub-folders stored as part of this folder
 assets : IAsset[] // a collection of assets related to this folder
}
```

## 4. Asset
Item that can be added into the markdown file. Linked to a specific project (and/or folder?). 
```typescript
export interface IAsset {
 image : string // (png/jpeg/mpeg) url of the raw, unconverted file uploaded by the user for later use in the document editor
 format : string // (notes/table/etc.) the type of element
 date_created : Timestamp // the date and time that this asset was uploaded to WriteToPdf
 cnv_element : string // the classified and converted asset in a form that can be used in the document editor
}
```