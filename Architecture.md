## Overview

KriseFikser is built as a modern Vue 3 application using the Composition API with TypeScript. The architecture follows a clear separation of concerns with distinct layers for UI components, business logic, and data access.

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