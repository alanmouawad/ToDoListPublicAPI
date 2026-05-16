# ToDoList API

## Overview

This is a RESTful API for managing a ToDo list, built with ASP.NET Core. It includes features such as:

* **User Authentication:** Uses JWT (JSON Web Token) for authentication.
* **Role-Based Access Control (RBAC):** Implements RBAC with "Owner" and "Guest" roles.
* **Authorization:** Supports both role-based and claim-based authorization.
* **Data Management:** Uses Entity Framework Core for database interactions.
* **Clean Architecture:** Follows a clean architecture with Dependency Injection and the Repository Pattern for better maintainability and testability.
* **Input Validation:** Uses FluentValidation for request body validation.
* **Object Mapping:** Uses AutoMapper for mapping between models and entities.
* **Global Error Handling:** Includes a global exception handler.
* **Logging:** Uses Microsoft.Extensions.Logging for logging events.
* **Containerization:** Includes a `Dockerfile` and `docker-compose.yml` for easy containerization with Docker.
* **API Documentation:** Uses Swagger for API documentation.

## Technologies Used

* ASP.NET Core 7.0
* Entity Framework Core 7.0
* Microsoft Identity
* JWT Authentication
* Role-Based Access Control (RBAC)
* FluentValidation
* AutoMapper
* Swagger
* Docker

## Getting Started

### Prerequisites

* .NET SDK 7.0
* Docker Desktop

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/alanmouawad/ToDoListAPI.git
    cd ToDoListAPI
    ```
2.  **Set up the database:**
    * Ensure you have a SQL Server instance running.  You can use Docker (see below) or a local installation.
    * Update the `ConnectionStrings__DefaultConnection` in the `appsettings.json` file or the `docker-compose.yml` file with your SQL Server connection details.
3.  **Run with Docker:**
    * In the root directory of the project (where the `Dockerfile` and `docker-compose.yml` files are located), run:
        ```bash
        docker-compose up -d
        ```
    * This will build the Docker image, start the SQL Server container, and start the application container.  The database will be automatically created and migrated.

### API Documentation

The API documentation is available via Swagger.  Once the application is running, you can access it at `/swagger/index.html`.

## Project Structure

The project follows a clean architecture, with the following structure:

* **ToDoList.Core:** Contains the core business logic, entities, interfaces, and models.
    * `Entities`:  Defines the domain entities (e.g., `TodoItem`, `ServiceList`).
    * `Interfaces`:  Defines the interfaces for repositories and services (e.g., `ITodoItemRepository`, `ITodoItemService`).
    * `Models`: Defines the data transfer objects (DTOs) used for API requests and responses (e.g., `CreateTodoItemModel`, `UpdateTodoItemModel`).
    * `Services`:  Implements the core business logic (e.g., `TodoItemService`).
* **ToDoList.Infrastructure:** Contains the infrastructure-specific implementations.
    * `Data`:  Contains the Entity Framework Core `DbContext` and database configuration.
    * `Repositories`:  Implements the data access logic (e.g., `TodoItemRepository`).
* **ToDoList:** The main ASP.NET Core Web API project.
    * Contains the controllers, middleware, and startup configuration.

## Key Components

* **Controllers:** Handle HTTP requests and responses.  They use the services to perform the business logic.
* **Services:** Implement the core business logic.  They use the repositories to access data.
* **Repositories:** Handle data access.  They interact with the database using Entity Framework Core.
* **Entities:** Represent the data in the database.
* **Models:** Represent the data that is sent to and received from the API.
* **DbContext:** Represents a session with the database, allowing you to query and save data.
* **Middleware:** Handles cross-cutting concerns such as authentication, authorization, and error handling.

## Authentication and Authorization

* **Authentication:** The API uses JWT for authentication.  Users can log in and receive a JWT token, which they must include in the `Authorization` header of subsequent requests.
* **Authorization:**
    * **Roles:** The API uses roles ("Owner", "Guest") to control access to certain endpoints.
    * **Permissions:** The API also uses a permission system, where permissions are associated with roles.
    * The `[Authorize]` attribute is used to protect endpoints.

## Error Handling

The API includes a global exception handler that catches unhandled exceptions and returns a user-friendly error message.  The errors are also logged using `ILogger`.

## Logging

The API uses `ILogger` to log events.  By default, it logs to the console and debug output.  You can configure additional logging providers in the `Program.cs` file.

## Input Validation

The API uses FluentValidation to validate the request bodies.  Validation rules are defined for the `CreateTodoItemModel` and `UpdateTodoItemModel` classes.

## Object Mapping

The API uses AutoMapper to map between entities and models.  This simplifies the code and reduces boilerplate.

## Docker

The project includes a `Dockerfile` and `docker-compose.yml` file, which makes it easy to containerize and deploy the application using Docker.

## Contributing

1.  Fork the repository.
2.  Create a new branch for your feature or bug fix.
3.  Commit your changes.
4.  Push to the branch.
5.  Create a pull request.
