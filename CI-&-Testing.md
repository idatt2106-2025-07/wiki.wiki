# Continuous Integration and Testing
## 🛠️ Continuous Integration Setup (backend)

The backend project uses GitHub Actions for continuous integration (CI), with two main workflows:

- Pull Request Workflow
  Triggered when a pull request to development is created. It performs the following steps:

  - Builds the project using mvn clean verify

  - Runs unit and integration tests

  - Checks code style using Checkstyle

  - Runs the OWASP Dependency Check plugin for vulnerabilities

- Development Branch Workflow
  Triggered on push to the development branch. It includes:

  - Generating Javadoc

  - Running JaCoCo for code coverage reports

  - Generating OWASP Dependency Check report

  - Deploying all generated reports to GitHub Pages

These workflows help ensure code quality, security, and maintainability throughout the development process.

## Testing Strategy (backend)

Testing has been implemented for key backend layers:

- **Controller Tests** (Integration Tests)
  These are full integration tests using @SpringBootTest.
  They verify that REST endpoints behave as expected, returning correct status codes and validating input/output.
  Real HTTP requests are simulated via Spring's testing tools.

- **Service Tests** (Unit Tests)
  Pure unit tests targeting business logic.
  Dependencies like repositories and mappers are mocked to isolate the service logic.

- **Repository Tests** (Integration Tests)
  Use Spring’s @SpringBootTest with a test database.
  These tests validate that custom queries and persistence methods work correctly with the database layer.

## Test Coverage

The current test coverage for backend is at 75%, a more detailed report can be found at: https://idatt2106-2025-07.github.io/krisefikser-backend/jacoco/

## Running Tests

To run the tests, run the following commands in a terminal inside project folder

```bash
mvn clean test
```

## Continuous Ingtegration Setup (frontend)
The frontend uses github actions for continuous integrations with two workflows:

### Pull Request Workflow
 Triggered when a pull request to the ``` development ``` branch is opened, it does the following:
  - Installs dependencies using npm ci
  - Performs lint checks with ESLint
  - Runs type checks using Vue's TypeScript tooling ``` vue-tsc ```
  - Runs Prettier checks
  - Builds the project with Vite to ensure it compiles without errors

### Development Branch Workflow
Triggered on push to the ``` development ``` branch, it does the following:
- Runs end-to-end (E2E) tests using cypress in headless mode
- Generates static analysis reports (code coverage, lint results)

These workflows help detect errors early, and enforces consistent code style and ensures the application is always in a working state when it is pushed to ```development```.

## Testing Strategy (frontend)
The frontend testing covers multiple levels of the application:
 - ### Unit & Component Tests.
       - Implemented using Vitest. These tests focus on Vue components and utility functions, checking logic, rendering, props, events and state behaviour.
 - ### End-to-End (E2E) tests.
       - Conducted using Cypress. These simulate real user interactions in a browser environment to verify entire user flows.

## Test Coverage
Frontend test coverage is monitored using vitest. The current coverage is around 34%. A detailed report of the frontend test coverage can be viewed [here](https://idatt2106-2025-07.github.io/krisefikser-frontend/).

## Running tests
To run the frontend tests locally, use these commands:
```bash
# Run unit/component tests
pnpm test

# Run E2E tests with Cypress
pnpm cypress run

# Lint the code
pnpm lint

# Type check the project
pnpm type-check
```