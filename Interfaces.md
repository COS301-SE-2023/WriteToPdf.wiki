# Interfaces

## 1. IUser
Contains information pertaining to a user such as:
- `username` (String): the username belonging to this user
- `password` (String): the password belonging to this user
- `root_ref` (Reference): pointer to the root of this user's directory of projects

## 2. IProject
Contains the markdown file as well as associated assets for the project. Attributes:
- name (String): the name of the project
- last_modified (Timestamp): the timestamp of the most recent modification to this project
- size (Number): the size in kilobytes of this project
- assets (Folder): a collection of assets related to this project

## 3. IFolder
Used in the directory structure where the user saves their projects. Attributes:
- name (String): the name of the folder
- last_modified (Timestamp): the timestamp of the most recent modification to this folder
- md_children (Markdown[]): an array of markdown files stored in this folder
- subdirectories (Folder[]): an array of sub-folders stored as part of this folder

## 4. IAsset
Item that can be added into the markdown file. Linked to a specific project (and/or folder?). Attributes:
- image (png/jpeg/mpeg): raw, unconverted file uploaded by the user for later use in the document editor
- format (notes/table/etc.): the type of element
- date_created (Timestamp): the date and time that this asset was uploaded to WriteToPdf
- cnv_element (String): the classified and converted asset in a form that can be used in the document editor
- Converted element (i.e. thing that can be added to markdown)
