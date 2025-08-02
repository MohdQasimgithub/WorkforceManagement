# Workforce Management - Starter Project

This is a Spring Boot application for the Backend Engineer take-home assignment.

## How to Run

1. Ensure you have Java 17 and Gradle installed.
2. Open the project in your favorite IDE (IntelliJ, VSCode, etc.).
3. Run the main class `com.railse.hiring.workforcemgmt.Application`.
4. The application will start on `http://localhost:8080`.

## API Endpoints

Here are some example `cURL` commands to interact with the API.

### Get a single task
```bash
curl --location 'http://localhost:8080/task-mgmt/1'