## Introduction 
In our project we have separated the frontend, backend and infrastructure as code, which means that the conventions used in different scopes of the project differ. The standards followed in the appropriate scope are listed here.

## Repository structure
We have separated our backend, frontend and infrastructure as code to allow for better testability into the following folders:  
``` 
.
|-- /frontend
|-- /backend
|-- /infrastructure
```
The `frontend` folder holds all the code related to the user-facing interface and the client-side functionality. This includes HTML, CSS, JavaScript, and any relevant assets.

The `backend` folder contains the server-side code responsible for handling data processing, business logic, and integration with external services. This includes server-side programming languages, frameworks, and libraries.

To address the need for infrastructure as code, the `infrastructure` folder houses all the necessary configurations and scripts for provisioning and managing the underlying infrastructure components. This allows for automated and reproducible deployment and scaling of the application.

By structuring the repository in this manner, we maintain a clear separation of concerns, enabling efficient collaboration and ease of maintenance across different parts of the project.

## Git strategy 
The main branch is the live/deployed branch. Test branch is used to run all tests. A feature branch will be created for each feature being worked on ending in `_dev`.

Merge feature branches into test, then merge test into main which gets deployed.

## Angular
### File Structure
```
|-- frontend
    |-- cypress
       |-- e2e
          |-- component.cy.ts
       |-- support
          |-- app.po.ts
          |-- commands.ts
          |-- e2e.ts
    |-- src
       |-- app
          |-- component
             |-- component.html
             |-- component.scss
             |-- component.spec.ts
             |-- component.ts
          |-- services
             |-- service.spec.ts
             |-- service.ts
          |-- app-routing.module.ts
          |-- app.component.html
          |-- app.component.scss
          |-- app.component.spec.ts
          |-- app.component.ts
          |-- app.module.ts
       |-- assets
          |-- Fonts
          |-- Icons
          |-- Logos
          |-- MockData
       |-- favicon.ico
       |-- index.html
       |-- main.ts
       |-- styles.scss
```
### Naming conventions

1. Modules:

   - Use singular nouns for module names.
   - Separate words with dashes.
   - Example: `user-profile.module.ts`

2. Components:

   - Use PascalCase for component names.
   - Use a noun or noun phrase that describes the component's purpose.
   - Append the word "Component" at the end.
   - Example: `UserProfileComponent`

3. Directives:

   - Use camelCase for directive names.
   - Use a verb or verb phrase that describes the directive's purpose.
   - Example: `highlightDirective`

4. Services:

   - Use camelCase for service names.
   - Use a noun or noun phrase that describes the service's purpose.
   - Append the word "Service" at the end.
   - Example: `userService`

5. Pipes:

   - Use camelCase for pipe names.
   - Use a noun or noun phrase that describes the pipe's purpose.
   - Append the word "Pipe" at the end.
   - Example: `capitalizePipe`

6. Routes:

   - Use lowercase for route paths.
   - Separate words with dashes.
   - Example: `/user-profile`

7. Variables and Properties:

   - Use camelCase for variable and property names.
   - Use descriptive names that reflect their purpose.
   - Example: `loggedInUser`

8. Methods and Functions:

   - Use camelCase for method and function names.
   - Use descriptive names that reflect their action or purpose.
   - Example: `getUserProfile`

9. HTML Templates:

   - Use kebab-case for HTML element selectors and attribute names.
   - Use descriptive names that reflect the purpose of the element or attribute.
   - Example: `<app-user-profile></app-user-profile>`

10. CSS/SCSS Classes:

    - Use kebab-case for CSS/SCSS class names.
    - Use descriptive names that reflect the purpose or style of the element.
    - Example: `.user-profile-container`

### Formatting

1. Indentation:

   - Use consistent indentation with four spaces or tabs.
   - Indent code blocks, such as components, services, and modules.
   - Example:
    ```typescript
    @Component({
        selector: 'app-example',
        templateUrl: './example.component.html',
        styleUrls: ['./example.component.css']
    })
    export class ExampleComponent implements OnInit {
        // ...
    }
    ```
2. Line Length:

   - Aim to keep lines of code within a reasonable length (e.g., 80-120 characters) to enhance readability.
   - Break long lines by using appropriate indentation and line continuation techniques.
   - Example:
    ```typescript
    this.longVariableName = someValue + anotherValue + yetAnotherValue +
        someFunctionCall(argument1, argument2);
    ```
3. Braces and Brackets:

   - Use consistent brace and bracket placement style.
   - Place opening braces and brackets on the same line as the associated statement.
   - Place closing braces and brackets on a new line, aligned with the corresponding opening brace or bracket.
   - Example:
    ```typescript
    if (condition) {
        // Code block
    } else {
        // Code block
    }
    
    const myArray = [
        'item1',
        'item2',
        'item3'
    ];
    ```
4. Naming Conventions:

   - Follow the naming conventions mentioned earlier for modules, components, services, variables, methods, etc.
   - Use descriptive and meaningful names for variables and functions to improve code clarity.
   - Example:
    ```typescript
    export class UserProfileComponent {
        loggedInUser: User;
    
        getUserProfile() {
            // Code to get user profile
        }
    }
    ```
5. Imports:

   - Organize import statements in a consistent manner.
   - Separate external imports (e.g., Angular modules) from internal imports (e.g., components, services).
   - Alphabetize import statements within each group.
   - Example:
    ```typescript
    import { Component, OnInit } from '@angular/core';
    
    import { UserService } from '../services/user.service';
    import { User } from '../models/user.model';
    ```
6. HTML Templates:

   - Indent HTML code within templates with two spaces or tabs.
   - Use consistent and logical formatting for tags, attributes, and content.
   - Example:
    ```typescript
    <div class="user-profile">
        <h1>{{ user.name }}</h1>
        <p>{{ user.email }}</p>
    </div>
    ```
7. CSS/SCSS Styles:

   - Use consistent indentation and formatting in CSS/SCSS files.
   - Organize styles logically and group related properties together.
   - Use comments to describe sections or important styles.
   - Example:
    ```typescript
    .user-profile {
        font-size: 16px;
        color: #333;
    
        .name {
            font-weight: bold;
        }
    }
    ```

## Nest
### File Structure
```
|-- backend
    |-- src
       |-- assets
          |-- assets.module.ts
          |-- assets.service.ts
          |-- assets.controller.ts
          |-- assets.spec.ts
       |-- auth
          |-- auth.module.ts
          |-- auth.service.ts
          |-- auth.controller.ts
          |-- auth.spec.ts
       |-- conversion
          |-- conversion.module.ts
          |-- conversion.service.ts
          |-- conversion.controller.ts
          |-- conversion.spec.ts
       |-- edit
          |-- edit.module.ts
          |-- edit.service.ts
          |-- edit.controller.ts
          |-- edit.spec.ts
       |-- file_manager
          |-- file-manager.module.ts
          |-- file-manager.service.ts
          |-- file-manager.controller.ts
          |-- file-manager.spec.ts
       |-- folders
          |-- folders.module.ts
          |-- folders.service.ts
          |-- folders.controller.ts
          |-- folders.spec.ts
       |-- markdown_files
          |-- markdown-files.module.ts
          |-- markdown-files.service.ts
          |-- markdown-files.controller.ts
          |-- markdown-files.spec.ts
       |-- s3
          |-- s3.module.ts
          |-- s3.service.ts
          |-- s3.controller.ts
          |-- s3.spec.ts
       |-- test-utils
          |-- test-utils.module.ts
          |-- test-utils.service.ts
          |-- test-utils.controller.ts
          |-- test-utils.spec.ts
       |-- users
          |-- users.module.ts
          |-- users.service.ts
          |-- users.controller.ts
          |-- users.spec.ts
       |-- app.module.ts
       |-- main.ts
```
### Naming Conventions
1. Modules:

   - Use plural nouns for module names.
   - For file name use snake case e.g. `markdown_files.module.ts`
   - For exported class name use single word with Pascal case e.g. `MarkdownFilesModule`

2. Controllers:

   - Use plural nouns for controller names.
   - For file name use snake case e.g. `markdown_files.controller.ts`
   - For exported class name use single word with Pascal case e.g. `MarkdownFilesController`

3. Services:

   - Use plural nouns for service names.
   - For file name use snake case e.g. `markdown_files.service.ts`
   - For exported class name use single word with Pascal case e.g. `MarkdownFilesService`

4. Specifications (Tests):  

   - Use the same name as the module, service, or controller being tested.
   - Append the word "spec" or "test" at the end eg. `users.spec.ts`

### Formatting
1. Indentation:  

   - Use consistent indentation with four spaces or tabs.  
   - Indent code blocks, such as modules, services, controllers, etc.  
   - Example:  
```typescript
import { Module } from '@nestjs/common';

@Module({
    // ...
})
export class ExampleModule {}
```  
2. Line Length:  

   - Aim to keep lines of code within a reasonable length (e.g., 80-120 characters) to enhance readability.
   - Break long lines by using appropriate indentation and line continuation techniques.
   - Example:
```typescript
const longVariableName = someValue + anotherValue + yetAnotherValue +
    someFunctionCall(argument1, argument2);
```  
3. Braces and Brackets:  

   - Use consistent brace and bracket placement style.
   - Place opening braces and brackets on the same line as the associated statement.
   - Place closing braces and brackets on a new line, aligned with the corresponding opening brace or bracket.
   - Example:
```typescript
if (condition) {
    // Code block
} else {
    // Code block
}

const myArray = [
    'item1',
    'item2',
    'item3'
];
```
4. Naming Conventions:  

   - Follow the naming conventions mentioned earlier for modules, services, controllers, variables, methods, etc.
   - Use descriptive and meaningful names for variables and functions to improve code clarity.
   - Example:
```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UserService {
    loggedInUser: User;

    getUserProfile() {
        // Code to get user profile
    }
}
```
5. Imports:  

   - Organize import statements in a consistent manner.
   - Separate external imports (e.g., NestJS modules) from internal imports (e.g., services, 
controllers).
   - Alphabetize import statements within each group.
   - Example:
```typescript
import { Module } from '@nestjs/common';

import { UserService } from '../services/user.service';
import { User } from '../models/user.model';
```
6. Decorators:  

   - Use consistent indentation and formatting for decorators.
   - Place each decorator on a new line for improved readability.
   - Example:
```typescript
@Module({
    imports: [UserModule, AuthModule],
    providers: [UserService, AuthService],
    controllers: [UserController, AuthController]
})
export class AppModule {}
```
7. Routes:  

   - Use lowercase for route paths.
   - Separate words with dashes.
   - Example: '/user-profile'

8. Error Handling:  

   - Implement proper error handling techniques, such as using NestJS's built-in exception filters or interceptors.
   - Provide meaningful error messages and appropriate HTTP status codes in the responses.
   - Example:
```typescript
@Post()
async createUser(@Body() createUserDto: CreateUserDto) {
    try {
        await this.userService.createUser(createUserDto);
    } catch (error) {
        throw new InternalServerErrorException('Failed to create user');
    }
}
```

## MariaDB
### File Structure
- Each user in the WriteToPdf ecosystem has an entry in the `USERS` table that stores their relevant credentials. The `UserID` attribute, in the `USERS` table, serves as the root of that user’s directory tree in which all of their markdown files and document assets are stored.  
- Although physical storage is the responsibility of the S3 bucket associated with the WriteToPdf system, a logical representation (in the database) of the directory tree is necessary to enable the user to create empty folders (for later use) and to make it easier for the frontend to display the directory tree to the user in the browser.  
- The `FOLDERS` table serves this purpose. Each folder in the user’s directory has an entry in the `FOLDERS` table and contains a `ParentFolderID` attribute to enable recursive, visual reconstruction of the user’s directory tree.
- A folder can be left empty or can contain assets, markdown files and/or sub-folders.  
- Each asset is represented by a single entry in the `ASSETS` table and, similarly, each markdown file is represented by a single entry in the `MARKDOWN_FILES` table.  
- An entry in the `MARKDOWN_FILES` table contains a path to a file location in the S3 bucket where the raw data for the given markdown file are physically stored.

### Naming Conventions
- Throughout the database, table names use constant case (e.g. `MARKDOWN_FILES`) while attribute names use Pascal case (e.g. `FirstName`).

### Query pipeline
- Thus far, queries are handled by calls to functions defined in the TypeORM Repository API. In future iterations of the WriteToPdf system, it is anticipated that the TypeORM QueryBuilder API will need to be used in order to implement more complex queries to the database. The QueryBuilder API allows queries to be written, in typescript, in the style of SQL and caters for advanced query structures such as subqueries. 


