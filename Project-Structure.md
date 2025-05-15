# Project Structure (frontend)

## Root Directory

- `/src` - Source code including tests
- `/cypress` - End-to-end testing files
- `/node_modules` - Third-party dependencies
- Various configuration files (see Configuration Files section)

## Source Code (`/src`)
- `/assets` - Dynamic assets processed by build tools (images, styles, fonts)
- `/components` - Vue components organized by feature
- `/composables` - Vue composition functions for reusable logic
- `/config` - Application configuration files and constants
- `/router` - Vue Router configuration and route definitions
- `/services` - API service clients for external communication
- `/stores` - Pinia state stores for application state management
- `/tests` - Unit and integration tests
- `/types` - TypeScript type definitions and interfaces
- `/utils` - Utility functions and helpers
- `/views` - Page-level Vue components that correspond to routes

### Root Files in `/src`
- `app.vue` - Main application component
- `global.d.ts` - Global TypeScript declarations
- `main.ts` - Application entry point

## Configuration Files
The project uses multiple configuration files for various tools:

### Build and Environment
- `vite.config.js/ts/d.ts` - Vite bundler configuration
- `env.d.ts` - TypeScript definitions for environment variables
- `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json` - TypeScript configurations
- `package.json`, `package-lock.json` - NPM package definitions
- `pnpm-lock.yaml` - PNPM package lock file

### Linting and Formatting
- `eslint.config.js/ts/d.ts` - ESLint configuration
- `.prettierrc.json`, `.prettierignore` - Prettier code formatting
- `.editorconfig` - Editor configuration for consistent coding styles

### Testing
- `vitest.config.js/ts/d.ts` - Vitest unit testing configuration
- `cypress.config.js/ts/d.ts` - Cypress end-to-end testing configuration

### Version Control and CI/CD
- `.github`, `.gitlab` - GitHub and GitLab related files
- `.gitattributes`, `.gitignore` - Git configuration
- `.gitlab-ci.yml` - GitLab CI/CD pipeline configuration
- `issue_template.yml` - Template for issue creation

### Other
- `index.html` - Main HTML entry point
- `README.md` - Project documentation
- `Makefile` - Build automation

## Key Conventions

### Component Organization
Components are organized by feature rather than type.
- `/components/admin` - Admin management interfaces
- `/components/auth` - Authentication-related components
- `/components/common` - Shared UI components
- etc.

### File Naming
- Component files use PascalCase (e.g., `LoginForm.vue`)
- Composables use camelCase with 'use' prefix (e.g., `useLocationSharing.ts`)
- Service files use camelCase with 'Service' suffix (e.g., `userService.ts`)

# Project Structure (Backend)

The backend is structured as a standard Maven-based Spring boot application.

## Libraries and framworks

## 🧰 Libraries and Frameworks

The backend uses a range of frameworks and libraries to support functionality, testing, and maintainability:

### 🔧 Core Frameworks
- **Spring Boot Web** – RESTful web services and API handling
- **Spring Boot Security** – Authentication and authorization
- **Spring Boot Data JPA** – Database access with Hibernate
- **Spring Boot Mail** – Email integration
- **Spring Boot Validation** – Java Bean validation support

### 🗃️ Database and Persistence
- **MySQL Connector** – MySQL database driver
- **H2 Database** – In-memory test database for integration testing
- **Flyway** – Database schema version control and migrations
- **JDBC Template** – Manual SQL execution with parameter safety

### 🔐 Security and Auth
- **Java JWT (Auth0)** – JSON Web Token (JWT) creation and validation
- **Spring Security Test** – Testing support for Spring Security

### 📦 Environment Management
- **spring-dotenv** – Loads `.env` environment variables into Spring context

### 🔍 API Documentation
- **Springdoc OpenAPI UI** – Auto-generates Swagger UI for API exploration

### 🧪 Testing
- **JUnit Jupiter (Junit 5)** – Unit testing framework
- **Mockito Core** – Mocking framework for service-layer tests
- **Spring Boot Starter Test** – Includes test utilities and assertions
- **Spring Security Test** – Enables security testing
- **H2** – In-memory database for repository integration tests

### 💡 Utilities
- **Lombok** – Reduces boilerplate (getters/setters, constructors, etc.)
- **MapStruct** – Automatic mapping between DTOs and entities
- **Guava** – Additional utility functions for collections, caching, etc.

### 🚀 Development Tools
- **Spring Boot Devtools** – Hot reloading and developer support

### Plugins
- **Spring Boot Maven Plugin** Used to build and run the Spring Boot application.
- **JaCoCo Plugin** Generates code coverage reports.
- **Checkstyle Plugin** Enforces coding standards based on Google's Java style guide.
- **Javadoc Plugin** Generates Java documentation
- **OWASP Dependency-Check Plugin** Scans dependencies for known vulnerabilities

## Root Directory

- `/src` - Source code for main application and tests
- `pom.xml` - Maven configuration file
- `.env` - Contains environment-specific secrets and configurations (not versioned)
- Various configuration and CI/CD files (`.github`, `.gitignore`, etc.)

---

## Source Code (`/src`)

The source is organized into `main` and `test` directories:

- `/config` Application configuration
- `/controller` REST controllers grouped by domain
- `/service` Business logic
- `/repository` JDBC repositories
- `/model` entity classes
- `/dto` Data transfer objects
  - `/request` requests
  - `/response` responses
- `/mapper` Mappers for converting between entity/DTO
- `/validation` Custom validation
- `/exception` Custom exceptions
- `/security` Custom security filters
- `/utils` Utility classes

---

### Domain-Specific Subfolders

Inside most major folders (`controller`, `service`, `repository`, `dto`, `model`, etc.), code is further organized by domain:

- `article/` – News and general information
- `household/` – Household and member management
- `location/` – Position sharing and affected area features
- `item/` – Items and storage handling
- `user/` – User management and authentication
- `other/` – Shared or general-purpose logic

---

## Configuration Files

- `application.properties` or `application.yml` – Main Spring Boot configuration
- `.env` – Used locally to store secrets like DB credentials or API keys (loaded manually)
- `pom.xml` – Defines dependencies, plugins (like Jacoco, OWASP, Checkstyle), and build settings

---

## Key Conventions

### DTO Naming
- `*Request` – for request payloads
- `*Response` – for response objects

### Class Suffixes
- `Controller`, `Service`, `Repository`, `Mapper`, `Utils` – help quickly identify roles
- `Exception` and `*Validator` – for exception handling and custom validation
