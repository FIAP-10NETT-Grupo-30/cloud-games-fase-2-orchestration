![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)

# Tech Challenge - FIAP Cloud Games - 10NETT - Group 30 - Phase 2

## Table of Contents 📝

- Documents
  - [Phase 2 TC Instructions](./docs/TC-NETT-FASE-2.md)
  - [Collaboration Process](./docs/PROCESSO-COLABORACAO.md)
  - [Flows](./docs/Fluxos/README.md)
- How to run the project
  - [with Docker Compose](./docs/Compose/README.md)
  - [with Kubernetes](./docs/Kubernetes/README.md)
- [Folder structure of each repository](#estrutura-de-pastas-de-cada-repositorio)
- [How to Add migrations and update the database](#como-adicionar-migracoes-e-atualizar-banco-de-dados)

---

<a id="sobre-o-projeto"></a>

## 🎯 About the Project

This repository is responsible for orchestrating all microservices of the FIAP Cloud Games (FCG) platform developed in Phase 2 of the Tech Challenge. 
The application evolved from a **monolithic architecture** to an **event-driven microservices architecture**, consisting of:

| Microservice | Repository | Responsibility |
|--------------|-------------|------------------|
| **Users API** | [cloud-games-fase-2-users](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-users) | Signup, authentication (JWT), and authorization |
| **Catalog API** | [cloud-games-fase-2-catalog](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-catalog) | Game CRUD and purchase flow |
| **Payments Worker** | [cloud-games-fase-2-payments](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-payments) | Payment processing |
| **Notifications Worker** | [cloud-games-fase-2-notifications](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-notifications) | Sending email notifications |

**Infrastructure:**

- **SQL Server**:  3 isolated databases (Users, Catalog, Payments)
- **RabbitMQ**:  Asynchronous event communication
- **Loki + Grafana**: Log aggregation and visualization

---

<a id="estrutura-de-pastas-de-cada-repositorio"></a>
## Folder structure of each repository 📁

```
├── cloud-games-fase-2-orchestration/		# Orchestration with Docker Compose and Kubernetes
│ ├── docs/
│ │ ├── Compose/							# Folder with Docker Compose documentation
│ │ ├── Kubernetes/							# Folder with Kubernetes documentation
│ │ ├── Fluxos/								# Flows folder
│ │ ├── FLUXOS.md							# Table of contents of flows
│ │ ├── PROCESSO-COLABORACAO.md				# Collaboration Process
│ │ └── TC-NETT-FASE-2.md					# Phase 2 Tech Challenge Instructions
│ │
│ ├── k8s/									# Kubernetes manifests
│ │
│ ├── scripts/
│ │ ├── docker-compose-commands.ps1			# Script to manage Docker Composes
│ │ ├── manage-migrations.ps1				# Script to manage migrations
│ │ └── open-user-secrets.ps1				# Script to open user-secrets for each microservice
│ │
│ ├── .env									# Environment variables file (not committed)
│ ├── .env.example							# Sample environment variables file
│ ├── docker-compose.infra.yaml				# Docker Compose file for infrastructure
│ ├── docker-compose.users.yaml				# Docker Compose file for the Users microservice
│ ├── docker-compose.catalog.yaml			# Docker Compose file for the Catalog microservice
│ ├── docker-compose.payments.yaml			# Docker Compose file for the Payments microservice
│ ├── docker-compose.notifications.yaml		# Docker Compose file for the Notifications microservice
│ └── README.md
│
├── cloud-games-fase-2-users/				# Users microservice
│ ├── .config/
│ │ └── dotnet-tools.json					# .NET CLI tool settings (EF Core)
│ │
│ ├── docs/
│ │
│ ├── k8s/									# Kubernetes manifests
│ │
│ ├── src/
│ │ ├── Fiap.CloudGames.Api/				# API layer
│ │ ├── Fiap.CloudGames.Application/		# Application services and use cases
│ │ ├── Fiap.CloudGames.Domain/				# Entities, Value Objects, Enums, and Interfaces
│ │ └── Fiap.CloudGames.Infrastructure/		# Persistence implementations and external integrations
│ │
│ ├── tests/
│ │ └── Fiap.CloudGames.Tests/				# Unit Tests
│ │
│ ├── .dockerignore							# File for excluding files from the Docker build
│ ├── .editorconfig							# Editor settings
│ ├── .gitattributes						# Git settings
│ ├── .gitignore							# File for excluding files from Git
│ ├── Dockerfile							# Dockerfile for building the image
│ ├── cloud-games-fase-2-users.sln			# Visual Studio solution
│ └── README.md
│
├── cloud-games-fase-2-catalog/				# Catalog microservice
│ ├── .config/
│ │ └── dotnet-tools.json					# .NET CLI tool settings (EF Core)
│ │
│ ├── docs/
│ │
│ ├── k8s/									# Kubernetes manifests
│ │
│ ├── src/
│ │ ├── Fiap.CloudGames.Api/				# API layer
│ │ ├── Fiap.CloudGames.Application/		# Application services and use cases
│ │ ├── Fiap.CloudGames.Domain/				# Entities, Value Objects, Enums, and Interfaces
│ │ └── Fiap.CloudGames.Infrastructure/		# Persistence implementations and external integrations
│ │
│ ├── tests/
│ │ └── Fiap.CloudGames.Tests/				# Unit Tests
│ │
│ ├── .dockerignore							# File for excluding files from the Docker build
│ ├── .editorconfig							# Editor settings
│ ├── .gitattributes						# Git settings
│ ├── .gitignore							# File for excluding files from Git
│ ├── Dockerfile							# Dockerfile for building the image
│ ├── cloud-games-fase-2-catalog.sln		# Visual Studio solution
│ └── README.md
│
├── cloud-games-fase-2-payments/			# Payments microservice
│ ├── .config/
│ │ └── dotnet-tools.json					# .NET CLI tool settings (EF Core)
│ │
│ ├── docs/
│ │
│ ├── k8s/									# Kubernetes manifests
│ │
│ ├── src/
│ │ ├── Fiap.CloudGames.Worker/				# Worker layer
│ │ ├── Fiap.CloudGames.Application/		# Application services and use cases
│ │ ├── Fiap.CloudGames.Domain/				# Entities, Value Objects, Enums, and Interfaces
│ │ └── Fiap.CloudGames.Infrastructure/		# Persistence implementations and external integrations
│ │
│ ├── tests/
│ │ └── Fiap.CloudGames.Tests/				# Unit Tests
│ │
│ ├── .dockerignore							# File for excluding files from the Docker build
│ ├── .editorconfig							# Editor settings
│ ├── .gitattributes						# Git settings
│ ├── .gitignore							# File for excluding files from Git
│ ├── Dockerfile							# Dockerfile for building the image
│ ├── cloud-games-fase-2-payments.sln		# Visual Studio solution
│ └── README.md
│
└── cloud-games-fase-2-notifications/		# Notifications microservice
  ├── .config/
  │ └── dotnet-tools.json					# .NET CLI tool settings (EF Core)
  │
  ├── docs/
  │
  ├── k8s/									# Kubernetes manifests
  │
  ├── src/
  │ ├── Fiap.CloudGames.Worker/				# Worker layer
  │ ├── Fiap.CloudGames.Application/		# Application services and use cases
  │ ├── Fiap.CloudGames.Domain/				# Entities, Value Objects, Enums, and Interfaces
  │ └── Fiap.CloudGames.Infrastructure/		# Persistence implementations and external integrations
  │
  ├── tests/
  │ └── Fiap.CloudGames.Tests/				# Unit Tests
  │
  ├── .dockerignore							# File for excluding files from the Docker build
  ├── .editorconfig							# Editor settings
  ├── .gitattributes						# Git settings
  ├── .gitignore							# File for excluding files from Git
  ├── Dockerfile							# Dockerfile for building the image
  ├── cloud-games-fase-2-notifications.sln			# Visual Studio solution
  └── README.md
```

---

<a id="como-adicionar-migracoes-e-atualizar-banco-de-dados"></a>
## How to Add migrations and update the database 🛠️

Open the terminal and navigate to the orchestration directory:
``` bash
cd .\cloud-games-fase-2-orchestration\
```

Script to add a new migration:
``` bash
# service_name = users|catalog|payments|notifications
.\scripts\manage-migrations.ps1 service_name add "MigrationName"
```

Script to update the database:
``` bash
# service_name = users|catalog|payments|notifications
.\scripts\manage-migrations.ps1 service_name update
```

Script to remove the last migration (which is still pending application to the database):
``` bash
# service_name = users|catalog|payments|notifications
.\scripts\manage-migrations.ps1 service_name remove
```
