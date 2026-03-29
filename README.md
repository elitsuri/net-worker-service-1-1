# .NET Worker Service 1

> Background worker service with .NET, queues, and health checks

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
.NET, C#, Blazor, SQL Server, EF Core

## 🏗️ Architecture
Backend service with .NET, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/.net-worker-service-1
cd .net-worker-service-1

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
