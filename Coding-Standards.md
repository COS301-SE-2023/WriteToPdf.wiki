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
   - Example: user-profile.module.ts

2. Components:

   - Use PascalCase for component names.
   - Use a noun or noun phrase that describes the component's purpose.
   - Append the word "Component" at the end.
   - Example: UserProfileComponent

3. Directives:

   - Use camelCase for directive names.
   - Use a verb or verb phrase that describes the directive's purpose.
   - Example: highlightDirective

4. Services:

   - Use camelCase for service names.
   - Use a noun or noun phrase that describes the service's purpose.
   - Append the word "Service" at the end.
   - Example: userService

5. Pipes:

   - Use camelCase for pipe names.
   - Use a noun or noun phrase that describes the pipe's purpose.
   - Append the word "Pipe" at the end.
   - Example: capitalizePipe

6. Routes:

   - Use lowercase for route paths.
   - Separate words with dashes.
   - Example: /user-profile

7. Variables and Properties:

   - Use camelCase for variable and property names.
   - Use descriptive names that reflect their purpose.
   - Example: loggedInUser

8. Methods and Functions:

   - Use camelCase for method and function names.
   - Use descriptive names that reflect their action or purpose.
   - Example: getUserProfile

9. HTML Templates:

   - Use kebab-case for HTML element selectors and attribute names.
   - Use descriptive names that reflect the purpose of the element or attribute.
   - Example: <app-user-profile></app-user-profile>

10. CSS/SCSS Classes:

    - Use kebab-case for CSS/SCSS class names.
    - Use descriptive names that reflect the purpose or style of the element.
    - Example: .user-profile-container

### Formatting

1. Indentation:

   - Use consistent indentation with four spaces or tabs.
   - Indent code blocks, such as components, services, and modules.
   - Example:
    ```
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
    ```
    this.longVariableName = someValue + anotherValue + yetAnotherValue +
        someFunctionCall(argument1, argument2);
    ```
3. Braces and Brackets:

   - Use consistent brace and bracket placement style.
   - Place opening braces and brackets on the same line as the associated statement.
   - Place closing braces and brackets on a new line, aligned with the corresponding opening brace or bracket.
   - Example:
    ```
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
    ```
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
    ```
    import { Component, OnInit } from '@angular/core';
    
    import { UserService } from '../services/user.service';
    import { User } from '../models/user.model';
    ```
6. HTML Templates:

   - Indent HTML code within templates with two spaces or tabs.
   - Use consistent and logical formatting for tags, attributes, and content.
   - Example:
    ```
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
    ```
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


### Naming Conventions
### Formatting

## MariaDB
### File Structure
### Naming Conventions
### SQL


