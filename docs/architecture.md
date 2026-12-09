# TaskFlow Architecture

## Architectural Style

TaskFlow will initially follow a layered monolithic architecture.

The backend will be developed as a single Spring Boot application with responsibilities separated into logical layers.

The frontend will be a separate React application that communicates with the backend through REST APIs.
