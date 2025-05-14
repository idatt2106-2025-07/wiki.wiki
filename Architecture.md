%%{init: {'theme':'base'}}%%
flowchart LR
  classDef box fill:#ffffff,stroke:#000000,color:#000000,stroke-width:1px;

  %% ─────────────── Browser ───────────────
  subgraph BROWSER["Client (Vue 3 SPA in Browser)"]
    direction TB
    Router["Vue‑Router\n<router‑view/>"]:::box
    Views["Route Views\n(Dashboard · Map · Stock)"]:::box
    Components["Shared & Leaf Components"]:::box
    Composables["Vue Composables\n(useAuth · useMap · useLocationSharing)"]:::box
    Pinia["Pinia Stores\n(auth · user · stock · group)"]:::box
    ApiSvc["API Services\n(Axios wrappers)"]:::box

    Router --> Views
    Views --> Components
    Components --> Composables
    Composables --> Pinia
    Composables --> ApiSvc
    Pinia --> Components
  end

  %% ─────────────── Backend ───────────────
  subgraph BACKEND["Spring Boot Backend"]
    direction TB
    Controllers["REST Controllers"]:::box
    ServiceLayer["Service Layer"]:::box
    DB[(PostgreSQL)]:::box
    Notifications["E‑mail / Push\nNotifier"]:::box

    Controllers --> ServiceLayer
    ServiceLayer --> DB
    ServiceLayer --> Notifications
  end

  %% ─────────────── External API ───────────────
  GeoNorge["GeoNorge\nGeocoder API"]:::box

  %% ─────────────── Edges ───────────────
  ApiSvc -- "JSON REST" --> Controllers
  ApiSvc -- "GeoJSON" --> GeoNorge
