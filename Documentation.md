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

### R2 Element conversion  
1. The system shall be able to convert images in .jpg and .png to text
2. The system shall be able to convert tables in .jpg and .png format to a text format
3. The system shall be able to convert text in .jpg and .png format to a text format  
  

### R3 Document conversion  
1. The system shall be able to convert text documents to a .txt format  
2. The system shall be able to convert text documents to a .pdf format  
3. The system shall be able to convert text documents to .html format
4. The system shall be able to convert text documents to .md format
5. The system shall be able to convert text documents to .jpg format
6. The system shall be able to convert text documents to .png format  


### R4 Document editing  
1. The system shall provide a way for the user to edit the contents of a text document
2. The system shall provide a way for the user to add images to their text document
3. The system shall provide a way for the user to add a table to their text document
4. The system shall provide a way for the user to add an image from the user’s file system
5. The system shall provide a way for the user to add scanned text to their text document
6. The system shall provide a way for the user to add scanned tables to their text document
7. The system shall provide a way for the user to add scanned images to their text document
 

### R5 Document management:  
1. The system shall provide a folder structure for the user to save, move and copy files in
2. The system shall provide a way for the user to import text documents saved locally on their device
3. The system shall provide a way for the user to create a new text document
4. The system shall provide a way for the user to open a text document saved on the server
5. The system shall provide a way for the user to share a text document
 

## Use cases
### S1 Image Processing Subsystem
U1.1 User can take a photo(s) through the app  
U1.2 User can upload image, or images from their file system  
U1.3 User can crop their image  
U1.4 User can apply filters to their image  
U1.5 User can adjust the contrast of their image  
![Image processing subsystem](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/cf90d2a6-e944-46eb-836a-ffe3f214022c)

### S2 Document Editing Subsystem
U2.1 User edits the text contents of a text document  
U2.2 User views assets related to the specific html project  
U2.3 User inserts assets into the text document  
![S2 Document editing subsystem](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/77aa6554-70f4-49d2-95a5-c038e2d6b320)  

### S3 Document Management Subsystem
U3.1 User can store the document on the system  
U3.2 User can retrieve stored documents on the system  
U3.3 User can create a new text document  
U3.4 User can delete a stored text document  
U3.5 User can share a text document  
U3.6 User can rename a text document  
U3.7 User can import a text document from their file system  
U3.8 User can download a text document to their file system  
U3.9 User can view all scanned assets  
U3.10 User can arrange files in a directory structure  
![S3 Document management subsystem](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/b759a317-1494-46a3-9cdc-ca142561f1f9)  

### S4 Document Conversion Subsystem
U4.1 User can export a text document to pdf  
U4.2 User can export a text document to txt  
U4.3 User can export a text document to docx  
U4.4 User can export a text document to html   
U4.5 User can export a text document to md   
U4.6 User can export a text document to jpg   
![S4 Document conversion subsystem](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/6d3e6c87-182d-4d98-836c-f3553af58730)  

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
![Traceability Matrix v2](https://github.com/COS301-SE-2023/WriteToPdf/assets/91600480/bc252e32-17c1-4d88-9bec-bd7dec1c68dd)

