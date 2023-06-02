## Design strategy
Placeholder

## Strategies
Placeholder

## Quality requirements
### Security
- Data Privacy: The application should implement AES-256 encryption to securely handle user data. User privacy measures should include user authentication and authorization protocols following industry best practices.  

### Functionality
- Correctness: The application should achieve a minimum accuracy rate of 75% when parsing images, tables, and text from the mobile app into the markdown editor. It should correctly handle various image formats, table structures, and text encodings as defined in the project specifications.  
- Compatibility: The web app should be compatible with the latest versions of the following browsers: Chrome, Firefox, Safari, and Edge. The mobile app should be compatible with the two most recent versions of iOS and Android operating systems.  
- Integration: The mobile app and web app should achieve accurate and prompt data synchronisation, with a maximum delay of 10 seconds between data updates on one platform and its availability on the other platform.

### Usability
- User Experience: Common user tasks such as scanning and editing should be completed within an average time of 10 seconds or less. User feedback response time should be under 2 seconds for any action performed within the app.

### Availability
- Uptime: The app should maintain a minimum uptime of 99.9% over a period of one month, allowing for a maximum downtime of 43.2 minutes per month. Availability should be calculated based on a 24/7 service, excluding scheduled maintenance windows.

## Design patterns
### Client - Server
The application where the user uploads and edits their image will act as the client, sending the processed image to the server which will then perform the classification of the elements in the image and the conversion from image to pdf. The server will then send the converted document back to the client.  

### Pipe - filter
The recognition subsystem can be structured as a pipe-filter where each filter performs a different type of processing on the image before sending it through the pipe to the next filter. The different filters include OCR, OCR blanking and element recognition and element classification. OCR blanking entails parts of the image being identified as text, then removing that text from the image so that the element recognition system does not have to waste time classifying text - and can continue classifying other elements such as tables.  

### Layered
An extra security layer can be added between the client and the server to ensure that all communication between the two parties is secure since sensitive data will be passed between the two.  

## Constraints
Placeholder

