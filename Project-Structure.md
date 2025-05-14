# Project Structure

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
Components are organized by feature rather than type, allowing developers to work on isolated parts of the application:
- `/components/admin` - Admin management interfaces
- `/components/auth` - Authentication-related components
- `/components/common` - Shared UI components
- etc.

### File Naming
- Component files use PascalCase (e.g., `LoginForm.vue`)
- Composables use camelCase with 'use' prefix (e.g., `useLocationSharing.ts`)
- Service files use camelCase with 'Service' suffix (e.g., `userService.ts`)