# Week 1 Hands-on Activity

## Student Information

- **Student Name:** Whitney R. Pasculado
- **Course and Section:** BSIT – 3A
- **Activity Title:** Development Environment Setup,GitHub Repository, Web Application Analysis, and Web Architecture Diagram 

## Activity Objectives

- To install and verify the required development tools.
- To create and organize a GitHub repository.
- To analyze an existing web application.
- To understand the basic components and layers of web architecture.
- To practice using Git and GitHub.

## Installed Development Tools

The following tools were installed and verified:

- Visual Studio Code
- Google Chrome
- Git – Version 2.56.1
- PHP – Version 8.6.0
- Composer – Version 2.11.3
- Node.js – Version 26.14.0
- NPM – Version 11.21.3
- Postman – Successfully tested using a GET request.

The verification screenshots are saved in the `screenshots` folder.

## Existing Web Application Analysis Summary

The selected web application is Google Classroom. It is an online learning platform used by teachers and students to manage classes, share learning materials, submit assignments, and communicate.

Its frontend includes the class dashboard, assignments, announcements, classwork, and grades. Its backend handles user authentication, class management, assignment submissions, file storage, and notifications. Its database stores user accounts, class information, assignments, submissions, and grades.

The browser communicates with the server through HTTP/HTTPS requests and responses.

## Web Architecture Diagram and Explanation

### Task Management Web Service

![Web Architecture Diagram](web-architecture-diagram.png)

The proposed Task Management Web Service uses a three-layer architecture.

- **Presentation Layer:** Includes the user or client, web browser, and frontend application. This is where users interact with the system.
- **Application Layer:** Includes the Laravel Backend Application and REST API. It processes requests and handles the system's main functions.
- **Data Layer:** Includes the MySQL or PostgreSQL database, which stores user accounts, tasks, and other system information.

HTTP/HTTPS allows the frontend and backend to communicate. The frontend sends requests to the backend, and the backend returns responses. The backend also communicates with the database to save and retrieve information.

## Learning Reflection

### 1. What did you learn from this laboratory activity?

I learned how to prepare a development environment, install and verify the required tools, create a GitHub repository, and use basic Git commands. I also learned how to analyze a web application and understand its architecture.

### 2. Why is proper web architecture important in application development?

Proper web architecture organizes the different parts of an application. It makes the system easier to understand, maintain, update, and improve.

### 3. How can Git and GitHub help you in your future development projects?

Git helps track changes in the source code and allows developers to return to previous versions. GitHub stores project files online and makes it easier to share projects and collaborate with other developers.