# EchoJournal

EchoJournal is a secure, full-featured digital journal application built with modern Java technologies. It demonstrates advanced Java development skills, leveraging a robust backend architecture, secure authentication, scalable data storage, and seamless integration with external services.

## Overview
EchoJournal allows users to securely create, manage, and analyze personal journal entries. The application features user authentication (including Google OAuth2), sentiment analysis, scheduled notifications, weather integration, and a modern RESTful API documented with OpenAPI/Swagger.

## Tech Stack

**Backend Framework:** Spring Boot (Spring Web, Spring Security, Spring Data MongoDB, Spring Data Redis, Spring Kafka, Spring Boot Starter Mail)

**Programming Language:** Java

**Database:** MongoDB

**Caching:** Redis

**Messaging:** Apache Kafka

**Authentication:** JWT, OAuth2 (Google)

**API Documentation:** Swagger/OpenAPI (springdoc-openapi-ui)

**Testing:** JUnit 5, Mockito

**Build Tool:** Maven

**Logging:** Logback

**Code Quality:** SonarCloud

**Continuous Integration:** GitHub Actions

**Other Libraries:** Lombok, JJWT

## Frameworks and Libraries Used

**Spring Boot**: Core framework for building the application, providing dependency injection, configuration, and application lifecycle management.

**Spring Web**: Enables the creation of RESTful APIs and web endpoints.

**Spring Security**: Provides authentication and authorization, including JWT-based security and OAuth2 integration.

**Spring Data MongoDB**: Facilitates interaction with MongoDB for persistent storage of users and journal entries.

**Spring Data Redis**: Integrates Redis for caching and fast data retrieval.

**Spring Kafka**: Enables Kafka-based messaging for asynchronous event processing and notifications.

**Spring Boot Starter Mail**: Supports sending emails for notifications and alerts.

**Lombok**: Reduces boilerplate code with annotations for getters, setters, constructors, and logging.

**Swagger/OpenAPI (springdoc-openapi-ui)**: Automatically generates interactive API documentation.

**JJWT**: Handles JSON Web Token creation and validation for secure authentication.

**JUnit 5**: Provides a modern testing framework for unit and integration tests.

**Mockito**: Enables mocking and stubbing in tests for isolated component testing.

**Logback**: Configures structured and file-based logging for monitoring and debugging.

**SonarCloud**: Integrates code quality analysis into the CI pipeline.

**Maven**: Manages project dependencies, builds, and plugins.

## Architecture

The application follows a layered architecture:

* Controller Layer: Exposes RESTful endpoints for user, admin, journal, and authentication operations.
* Service Layer: Implements business logic, including user management, journal entry processing, email notifications, and weather integration.
* Repository Layer: Handles data persistence using Spring Data MongoDB and custom queries.
* Security Layer: Manages authentication, authorization, and JWT token processing.
* Scheduler Layer: Executes scheduled tasks for cache maintenance and weekly sentiment analysis.
* Integration Layer: Connects to external services such as Google OAuth2, weather APIs, Redis, Kafka, and email servers.

## Security

* JWT-based authentication for stateless security
* OAuth2 login with Google for seamless user onboarding
* Passwords securely hashed with BCrypt
* Role-based access control for admin and user endpoints

## Data Storage

* MongoDB for persistent storage of users and journal entries
* Redis for caching frequently accessed data and API responses

## Messaging and Scheduling

* Kafka for asynchronous event processing and weekly sentiment notifications
* Spring Scheduler for periodic tasks such as cache clearing and email dispatch

## Testing and Quality Assurance

* JUnit 5 and Mockito for comprehensive unit and integration testing
* SonarCloud for static code analysis and code quality metrics
* GitHub Actions for automated build, test, and analysis workflows

## API Documentation

* Swagger/OpenAPI documentation is available for all REST endpoints, enabling easy exploration and testing of the API.

## Getting Started

1. Clone the repository
2. Configure environment variables and application.yml for MongoDB, Redis, Kafka, email, and OAuth2 credentials
3. Build the project with Maven
4. Run the application using the Spring Boot Maven plugin or your preferred IDE

