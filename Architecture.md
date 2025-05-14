# Overview

KriseFikser is built as a modern Vue 3 application using the Composition API with TypeScript. The architecture follows a clear separation of concerns with distinct layers for UI components, business logic, and data access.

## Core Architectural Elements

## Presentation Layer

### Vue Components (`/src/components/`)

Our components follow a **feature-first organization**, with each sub-folder representing a functional area:

- **Admin Components** – Manage map icons, crisis events, and gamification features  
- **Auth Components** – Handle user authentication flows  
- **Common Components** – Reusable UI elements shared across the application  
- **Map Components** – Mapbox integration for interactive maps  
- **Storage Components** – Manage user's emergency inventory and preparedness
- **Navigation Components** - Components that are responsible for navigating the website, such as the navigation bar
- **Privacy-policy Componens** - Reusable methods for managing the privacy policy of the organization
- **User Componenets** - Handles users information and settings, also provides user groupings in emergency groups

**Component Design Principles:**

- **Focused** – Each component has a single responsibility  
- **Reusable** – Common patterns are extracted into shared components  
- **Decoupled** – Components communicate through props and events 

### Views (`/src/views/`)

Views are specialized components that:

- Correspond directly to routes defined in the router  
- Compose multiple smaller components together  
- Handle page-level concerns like layouts and data fetching  

---

## Logic Layer

### Composables (`/src/composables/`)

Composables extract and encapsulate reusable reactive logic:

- `useAffectedAreas` – Manages crisis zone polygons and containment testing  
- `useHouseholdMarker/Positions` – Handles household location markers  
- `useLocationSharing` – Controls location sharing functionality  
- `useMapInitialization` – Manages Mapbox map instance and plugins  
- `usePointsOfInterest` – Caches and clusters map POIs  
- `useSearchGeocoder` – Wraps geocoding service functionality  

**Composable Design Principles:**

- **Focused** – Extract specific pieces of reactive logic  
- **Reusable** – Can be imported by multiple components  
- **Injectable** – Receive dependencies through arguments  
- **Testable** – Can be tested in isolation  

---

## State Management

### Pinia Stores (`/src/stores/`)

Stores manage application state that persists across components and navigation:

- `auth` – Authentication tokens and refresh logic  
- `userStore` – User profile and feature flags  
- `storageItem` – Household emergency supplies inventory  
- `groupStorageItem` – Group-level emergency supplies  
- `itemStore` – Product catalog for emergency supplies  
- `readinessStore` – Calculated emergency preparedness metrics
- `counter` - Used for keeping track of counts and other amounts  

**Store Design Patterns:**

- **Single Responsibility** – Manages a specific domain of state  
- **Actions** – Define methods for state mutations  
- **Getters** – Expose derived state  
- **No Direct API Calls** – Delegates to service layer  

---

## Data Access Layer

### API Services (`/src/services/`)

Services encapsulate all backend communication:

- **Household Services** – Manage household data and storage items  
- **User Services** – Handle user profile and authentication  
- **Emergency Services** – Access crisis information and group coordination  
- **Map Services** – Retrieve geographical data and points of interest  

**Service Design Principles:**

- **Stateless** – Do not maintain state between calls  
- **Typed** – Return typed DTOs from backend  
- **Error Handling** – Normalize errors through interceptors  
- **Dependency Injection** – Auto-injected through service index  

---

## Data Flow

1. **User Interaction** – User interacts with a component in the UI  
2. **Component Action** – Component calls a composable or dispatches a store action  
3. **Logic Processing** – Composable or store processes the request  
4. **API Communication** – If needed, services make API calls to the backend  
5. **State Update** – Store state is updated with the response data  
6. **Reactive Rendering** – Components reactively re-render based on state changes  

---

## Key Technical Decisions

- **Vue 3 + TypeScript** – Strong typing for better development experience  
- **Composition API** – More flexible component organization and logic reuse  
- **Pinia** – Type-safe and modular state management  
- **Vite** – Fast development server and optimized builds  
- **Mapboc** – Interactive maps with crisis overlays and points of interest  
- **Axios** – Type-safe API communication with interceptors  
- **Vitest + Cypress** – Comprehensive testing strategy aswell as cypress for end to end testing important usage flows

---

## Testing Strategy

- **Unit Tests** – Test individual functions and composables in isolation  
- **Component Tests** – Test component behavior with mocked dependencies  
- **Integration Tests** – Test interactions between multiple components  
- **E2E Tests** – Test complete user flows with Cypress  

---

## Development Principles

- **Clean Component Architecture** – Components should be focused and reusable  
- **Separation of Concerns** – UI logic separate from business logic separate from data access  
- **Dependency Injection** – Services and stores are injected rather than imported directly  
- **Type Safety** – Leverage TypeScript for better tooling and fewer runtime errors  
- **Testability** – Design components and functions to be easily testable  


## Architecture Diagram

```mermaid
graph TD
    User(User) -->|interacts with| UI[Vue Components]
    
    subgraph "Presentation Layer"
        UI -->|uses| Composables[Composables]
        UI -->|navigates via| Router[Vue Router]
        UI -->|rendered by| Views[Views]
    end
    
    subgraph "State Management"
        UI -->|dispatches actions to| Stores[Pinia Stores]
        Composables -->|may read/write to| Stores
    end
    
    subgraph "Business Logic Layer"
        Composables -->|call| Services[API Services]
        Stores -->|call| Services
    end
    
    subgraph "Data Access Layer"
        Services -->|HTTP requests via| Axios[Axios]
        Axios -->|communicates with| Backend[Backend API]
    end
    
    subgraph "External Integrations"
        Services -->|calls| GeoServices[GeoNorge Service]
        Backend <-->|connects to| ExternalSystems[External Systems]
    end