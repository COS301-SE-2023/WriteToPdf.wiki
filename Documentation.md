## Business analysis
The demand for the conversion of handwritten to digital text is prevalent, especially as more people are working remotely and need to share digital versions of their notes and documents. This is especially the case since the recent pandemic. The trend has created an opportunity for businesses to provide a solution that can quickly and accurately convert handwritten notes to digital text, which can save time and improve productivity for users.
Due to advances in AI, the use of OCR technology in handwriting recognition has improved in recent years. This means that a viable business venture could leverage this technology to create an app that is easy to use, accurate, and efficient. Additionally, the ability to recognize tables and, in the future, images and drawings, could be a significant competitive advantage in the market. 
Since the application will be web-based any user can access it with the latest browser. This approach allows for no on-board software to be installed, and gives it platform agnosticism. Furthermore, with the advent of the internet being a readily available resource to most individuals who would be interested in using such an app, an internet-based approach is not only functional, but advantageous.
With the above in mind, we believe WriteToPdf can make an impact in the online document editing industry.

## Functional requirements
### R1 Image uploading:  
1. The system shall provide a way for the user to upload images from their file system
2. The system shall provide a way for the user to take a photo through the companion app to upload
3. The system shall provide a way for the user to upload an image through the companion app’s file system
4. The system shall provide a way for the user to perform basic image editing on the uploaded image. These edits include:  
      a. Cropping and resizing  
      b. Conversion to black and white  
      c. Contrast adjustments  

### R2 Element recognition  
1. The system shall recognise handwritten text from the uploaded image
2. The system shall recognise hand drawn tables from uploaded image
3. The system shall recognise pictures from the uploaded image  

### R3 Element conversion  
1. The system shall be able to convert images in .jpg and .png to markdown  
2. The system shall be able to convert tables in .jpg and .png format to a markdown format  
3. The system shall be able to convert text in .jpg and .png format to a markdown format  

### R4 Document conversion  
1. The system shall be able to convert markdown files to a .txt format  
2. The system shall be able to convert markdown files to a .pdf format  

### R5 Document editing  
1. The system shall provide a way for the user to edit the contents of a markdown file  
2. The system shall provide a way for the user to add images to their markdown document  
3. The system shall provide a way for the user to add a table to their markdown document  
4. The system shall provide a way for the user to add an image from the user’s file system  
5. The system shall provide a way for the user to add scanned text to their markdown file  
6. The system shall provide a way for the user to add scanned tables to their markdown file  
7. The system shall provide a way for the user to add scanned images to their markdown file  
8. The system will provide a live markdown renderer to allow for a visually pleasing interface  

### R6 Document management:  
1. The system shall provide a folder structure for the user to save, move and copy files in  
2. The system shall provide a way for the user to import markdown files saved locally on their device  
3. The system shall provide a way for the user to create a new markdown file  
4. The system shall provide a way for the user to open a markdown file saved on the server  
5. The system shall provide a way for the user to share a markdown file  

### R7 Interface:  
1. The system shall provide a web application providing full document editing functionality  
2. The system shall provide a mobile application with scanning, document viewing and document sharing functionality  

## Use cases
### S1 Image Processing Subsystem
U1.1 User can take a photo(s) through the app  
U1.2 User can upload image, or images from their file system  
U1.3 User can crop their image  
U1.4 User can apply filters to their image  
U1.5 User can adjust the contrast of their image  
![Image processing subsystem](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/cf90d2a6-e944-46eb-836a-ffe3f214022c)

### S2 Recognition Subsystem
U2.1 User can adjust classifications made by the app  
U2.2 User approves image classification and image is added to assets  
![Recognition subsystem](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/0a30252e-414f-4a97-82e0-4ab041a44187)

### S3 Document Editing Subsystem
U3.1 User edits the text contents of a markdown file  
U3.2 User views assets related to the specific markdown project  
U3.3 User views rendered markdown  
U3.4 User inserts assets into the markdown file  
![Document editing subsystem](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/5f4aaad2-3f2c-4ab8-8661-f216f6fdb1c3)

### S4 Document Management Subsystem
U4.1 User can store the document on the system  
U4.2 User can retrieve stored documents on the system  
U4.3 User can create a new markdown file  
U4.4 User can delete a stored markdown file  
U4.5 User can share a markdown file  
U4.6 User can rename a markdown file  
U4.7 User can import a markdown file from their file system  
U4.8 User can download a markdown file to their file system  
U4.9 User can view all scanned assets  
U4.10 User can arrange files in a directory structure  
![Document management subsystem](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/c89e6ee1-40a0-487c-b041-7aa10f9655d6)

### S5 Document Conversion Subsystem
U5.1 User can export a markdown file to pdf  
U5.2 User can export a markdown file to txt  
U5.3 User can export a markdown file to docx  
![Document conversion subsystem](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/184d0577-c3fb-4d55-9ff3-46ef44bde731)

## Domain model
![WriteToPdf Domain Model](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/b4bb5096-0a73-4d55-9654-f9ebc90fd440)

## Service contracts
### Technology Stack
The technologies used in this project are NestJS backend server together with an Angular frontend. The database used for the system is AWS DynamoDB which is a NoSQL database that will be used to store user data and document data. Our application will be hosted using AWS EC2 instances.  

### Project Management
A weekly meeting will be held with industry mentors to report on the progress made during the week, what we are planning on working on going forward, as well as our implementation goals for the current sprint.  

### Module Agreement
The final implementation will consist of no more than 15% libraries and/or plugins.  
The final application will be an original codebase, developed in line with the University of Pretoria’s plagiarism guidelines and the University’s code of conduct.  
The project will be completed to comply with the deadlines for the demos and project day.  
### Security
End-to-end encryption and HTTPS is used to ensure the integrity of all data transferred between any points of the system.

## Class diagram
![WriteToPdf Class diagram](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/1c2b46d2-5b95-4dc1-9a18-a02f366628ec)

## Traceability matrix 
![xParadigm Traceability Matrix](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/33f61519-f788-458b-b2aa-50514f3a8f06)


