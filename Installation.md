## ⚙️ Installation and Running Guide

This section describes how to install and run the backend solution. You can either use Docker or run the project manually using Java and Maven.

### 📋 Prerequisites

- **Git** – for cloning the repository  
- **Docker** – for containerized setup  
- **.env file** – must be created manually (see below)

---

### 🧭 Clone the Repository

```bash
git clone https://github.com/idatt2106-2025-07/krisefikser-backend.git
cd your-backend-repo
```

### 📄 Enviromental parameters

To properly run the application you must create a .env file following the structure as the .env-example file. These parameters do not come with this project.

### 🐳 For use with Docker (recommended)

Make sure docker is running and open a terminal inside project folder (where you left off after cloning step).

```bash
docker compose up --build
```
To stop the application press ctrl+C

```bash
docker compose down
```
