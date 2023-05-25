# Interfaces

## 1. User 
```
IUser {
 username : string // the username belonging to this user
 password : string // the password belonging to this user
 root_ref : Folder // pointer to the root of this user's directory of projects
}
```
## 2. Markdown file
Contains the markdown file as well as associated assets for the project.
```
IMarkdown {
 name : string // the name of the project
 last_modified : Timestamp // the timestamp of the most recent modification to this project
 size : number // the size in kilobytes of this project
 assets : Asset[] // a collection of assets related to this file
}
```

## 3. Folder
Used in the directory structure where the user saves their projects.
```
IFolder {
 name : string // the name of the folder
 last_modified : Timestamp // the timestamp of the most recent modification to this folder
 md_children : Markdown[] // an array of markdown files stored in this folder
 subdirectories : Folder[] // an array of sub-folders stored as part of this folder
 assets : Asset[] // a collection of assets related to this folder
}
```
## 4. Asset
Item that can be added into the markdown file. Linked to a specific project (and/or folder?). 
```
IAsset {
 image : Image // (png/jpeg/mpeg) raw, unconverted file uploaded by the user for later use in the document editor
 format : string // (notes/table/etc.) the type of element
 date_created : Timestamp // the date and time that this asset was uploaded to WriteToPdf
 cnv_element : string // the classified and converted asset in a form that can be used in the document editor
}
```