# Book Partner Portal — Frontend

## Project Overview

Book Partner Portal is a full-stack web application designed to simplify the management of publishing-related information through a centralized and user-friendly interface.

The project was developed collaboratively by a five-member team during Capgemini internship training.

## Technology Stack

- Java
- Spring Boot
- Spring MVC
- Thymeleaf
- HTML5
- CSS3
- JavaScript
- Bootstrap
- REST API Integration
- Maven
- Git and GitHub

## Application Modules

- Authors
- Publishers
- Stores
- Jobs
- Titles

Each module provides four primary functionalities:

1. View records
2. Add new records
3. Update existing records
4. View associated details

## Key Features

- Responsive and consistent user interface
- Dynamic server-side rendering using Thymeleaf
- REST API integration
- Search and pagination
- Form validation
- Success and error notifications
- Related record details
- Centralized backend connectivity
- Configurable backend API URL

## Frontend Architecture

```text
User / Browser
      |
Thymeleaf Templates
      |
Spring MVC Controller
      |
Frontend Service
      |
REST API
      |
Spring Boot Backend
      |
Cloud MySQL Database
```

## My Individual Contribution — Authors Module

Designed and implemented the Authors module, including:

- Author directory with search and pagination
- Add Author webpage
- Edit Author webpage
- Associated Books webpage
- AuthorController, AuthorService and AuthorDto
- GET, POST and PUT API integration
- Form validation and error handling
- Consistent styling and user interface
- Frontend integration and compatibility fixes

Also contributed to final project integration, backend connectivity and application troubleshooting.

## Running the Application

1. Clone the repository.
2. Open the Maven project in IntelliJ IDEA.
3. Ensure the backend application is running.
4. Configure the backend API URL.
5. Build and start the frontend application.

```bash
mvn clean package -DskipTests
mvn spring-boot:run
```

Default frontend URL:

```text
http://localhost:8086
```

Default backend API URL:

```text
http://localhost:8085/api
```

The backend URL can be configured using the BACKEND_URL environment variable, allowing the frontend and backend to run on separate machines.

## Backend Repository

[Book Partner Portal — Backend](https://github.com/diksha313/BookPartner_Main)

## Project Team

- Diksha Prabhu — Authors
- Afzal — Publishers
- Aniket — Stores
- Pooja — Jobs
- Pranali — Titles

## Project Status

Completed — December 2026.

Developed as part of Capgemini internship training.
