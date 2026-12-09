# TaskFlow Architecture

## Architectural Style

TaskFlow will initially follow a layered monolithic architecture.

The backend will be developed as a single Spring Boot application with responsibilities separated into logical layers.

The frontend will be a separate React application that communicates with the backend through REST APIs.

## High-Level Request Flow

When a user performs an operation through the React frontend, the request travels through the following components:

1. React Frontend sends an HTTP request to the backend REST API.
2. Spring Security processes authentication and authorization rules.
3. Controller receives the HTTP request and delegates to the Service.
4. Service executes the required business logic.
5. Repository performs database access operations.
6. Hibernate/JPA handles object-relational mapping and persistence.
7. PostgreSQL stores or retrieves the application data.

The response travels back through the backend to the frontend.
