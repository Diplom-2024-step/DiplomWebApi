# Anytour Web API (`DiplomWebApi`)

A production-structured **ASP.NET Core 8 REST API** powering **Anytour**, a full-stack travel & tour agency platform built as the final cross-functional capstone project for **Step Academy**.

Designed with **Clean Architecture**, **PostgreSQL + Entity Framework Core**, **.NET Aspire** orchestration & OpenTelemetry observability, **auto-generated TypeScript DTOs (TypeGen)**, and **100+ automated unit and Testcontainers integration test files**.

> **Related Repositories**
> - **Customer Website (Next.js 14):** [Diplom-2024-step/diplom-website](https://github.com/Diplom-2024-step/diplom-website)
> - **Admin Panel (Next.js 14):** [Diplom-2024-step/admin-panel-diplom](https://github.com/Diplom-2024-step/admin-panel-diplom)
> - **Shared TypeScript DTOs:** [Diplom-2024-step/AppDtos](https://github.com/Diplom-2024-step/AppDtos)

---

## API Preview (Swagger / OpenAPI 3.0)

![Swagger UI Overview](docs/screenshots/swagger-overview.png)

*Interactive Swagger UI exposing 32 REST controller groups with standardized CRUD and relation endpoints.*

![Dynamic Filtering and Pagination](docs/screenshots/swagger-tour-filter.png)

*Dynamic `POST /api/v1/{Resource}/GetAll` endpoint supporting pagination, multi-column filtering, negation, and sorting.*

---

## Key Features

- **Clean Architecture & Generic CRUD/Relation Pipeline:** Clear separation across `Domain`, `Application`, `Application.Repositories`, `EfPersistence`, `Infrastructure`, `Dtos`, and `WebApi`, with custom `RelationControllerModelConvention` for many-to-many hotel, tour, and order relations.
- **Dynamic Filtering, Sorting & Pagination:** Unified `FilterPagination` query engine across all catalog resources (tours, hotels, countries, cities, orders, reviews, and amenities).
- **Authentication, Authorization & Email Flows:** ASP.NET Core Identity + JWT Bearer authentication, role-based access policies (User / Admin), and **Mailjet** email integration for registration confirmation and password recovery.
- **Media & Photo Management:** Image handling and processing powered by **SkiaSharp** and **ImageSharp** for hotels, tours, and reviews.
- **Type-Safe Frontend Contract:** **TypeGen** generates TypeScript DTO definitions directly from C# DTOs so the customer website and admin panel stay in sync with the API.
- **Cloud-Native Observability:** Built-in **.NET Aspire** (`AppHost` & `ServiceDefaults`) with OpenTelemetry tracing/metrics, HTTP resilience, service discovery, and health checks.
- **Comprehensive Automated Testing:** **68 unit test files** (`AnytourApi.UnitTests`) and **34 integration test files** (`Anytour.IntegrationTests`) running against real ephemeral PostgreSQL instances via **Testcontainers**, plus GitHub Actions CI workflows.

---

## Architecture

```mermaid
flowchart LR
    Web["Customer Website\n(Next.js 14 + TypeScript)"] -- "REST / JSON + JWT" --> API
    Admin["Admin Panel\n(Next.js 14 + TypeScript)"] -- "REST / JSON + JWT" --> API

    subgraph Backend["DiplomWebApi (.NET 8 + .NET Aspire)"]
        API["WebApi\n(32 Controllers + Swagger + Middleware)"]
        App["Application & Services\n(AutoMapper + Business Logic)"]
        Dom["Domain\n(Entities, Relations, Filter/Sort)"]
        Infra["EfPersistence & Infrastructure\n(EF Core, Identity, JWT, SkiaSharp, Mailjet)"]
        API --> App --> Dom
        API --> Infra --> Dom
    end

    Infra -- "Npgsql / EF Core" --> DB[("PostgreSQL")]
    Infra -- "Mailjet API" --> Email["Transactional Email\n(Confirm / Password Reset)"]
```

---

## Solution Structure

| Project | Description |
| :--- | :--- |
| `WebApi` | ASP.NET Core 8 entry point, 32 versioned (`/api/v1/...`) REST controllers, Swagger/OpenAPI, JWT auth, and logging middleware. |
| `Domain` | Core entities (`Tour`, `Hotel`, `Order`, `ProcessedOrder`, `Country`, `City`, `Review`, `Photo`, `User`, etc.), many-to-many relation models, and filter/sort abstractions. |
| `Application` | Application services and AutoMapper profiles implementing business rules. |
| `Application.Repositories` | Repository interfaces abstracting data access. |
| `EfPersistence` | `AppDbContext`, EF Core entity configurations, and PostgreSQL migrations (auto-applied at startup). |
| `Infrastructure` | PostgreSQL (`Npgsql`) wiring, JWT token service, Mailjet email service, and SkiaSharp image processing. |
| `Dtos` | Request/response DTOs configured with **TypeGen** for TypeScript contract generation. |
| `Constants` & `SharedModels` | Shared constants, test data helpers (`Faker.Net`), and common models. |
| `AnytourApi.AppHost` & `ServiceDefaults` | **.NET Aspire** distributed app host, OpenTelemetry instrumentation, health checks, and service discovery. |
| `UnitTests` | 68 xUnit test files with `FluentAssertions`, `Moq`, and `FakeItEasy`. |
| `Anytour.IntegrationTests` | 34 end-to-end controller integration test files using `WebApplicationFactory` and `Testcontainers.PostgreSql`. |

---

## API Overview

All endpoints are versioned under `/api/v1/` and documented interactively at `/swagger`:

| Domain Area | Controllers |
| :--- | :--- |
| **Tours & Activities** | `Tour`, `Activity`, `TourActivityRelation`, `FavoriteTourRelation`, `TransportationType` |
| **Hotels & Amenities** | `Hotel`, `RoomType`, `DietType`, `BeachType`, `ForKids`, `ForSport`, `InHotel`, `InRoom`, plus 8 hotel-amenity relation controllers & `FavoriteHotelRelation` |
| **Locations** | `Country`, `City` |
| **Orders & Bookings** | `Order`, `ProcessedOrder`, `OrderStatus`, `OrderActivityRelation` |
| **Users & Reviews** | `User` (auth, profile, email verification, password reset), `Review`, `ReviewOnCompany`, `Photo`, `Health` |

---

## Tech Stack

- **Runtime & Framework:** .NET 8, ASP.NET Core Web API, .NET Aspire 8
- **Database & ORM:** PostgreSQL, Entity Framework Core 8 (`Npgsql`)
- **Auth & Security:** ASP.NET Core Identity, JWT Bearer Authentication
- **Mapping & Contracts:** AutoMapper, TypeGen (C# → TypeScript DTOs), Swashbuckle / Swagger
- **Email & Media:** Mailjet API, SkiaSharp, SixLabors.ImageSharp
- **Observability:** OpenTelemetry (ASP.NET Core, HTTP, Runtime, OTLP Exporter)
- **Testing & CI:** xUnit, FluentAssertions, Moq, FakeItEasy, Testcontainers.PostgreSql, GitHub Actions

---

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [PostgreSQL 15+](https://www.postgresql.org/download/)
- [Docker](https://www.docker.com/) *(required to run `Anytour.IntegrationTests` with Testcontainers)*

### 1. Clone the repository

```bash
git clone --recurse-submodules https://github.com/Diplom-2024-step/DiplomWebApi.git
cd DiplomWebApi
```

### 2. Configure environment variables / User Secrets

Configure your PostgreSQL connection string, JWT signing key, and Mailjet credentials via `dotnet user-secrets` or environment variables (avoid committing real secrets to `appsettings.json`):

```bash
cd WebApi
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Database=Diplom;Username=postgres;Password=your_password"
dotnet user-secrets set "Jwt:Key" "your_strong_jwt_secret_key_at_least_64_chars"
dotnet user-secrets set "EmailSettings:ApiKey" "your_mailjet_api_key"
dotnet user-secrets set "EmailSettings:ApiSecret" "your_mailjet_api_secret"
```

### 3. Run the API

EF Core migrations are automatically applied on startup.

```bash
# PowerShell
$env:AllowedHosts="*"
dotnet run --project WebApi --launch-profile http
```

```bash
# Bash / macOS / Linux
AllowedHosts="*" dotnet run --project WebApi --launch-profile http
```

Once running, open Swagger UI at **`http://localhost:5227/swagger`**.

*(Alternatively, run with .NET Aspire orchestration via `dotnet run --project AnytourApi.AppHost`.)*

### 4. Run Tests

```bash
# Run unit tests
dotnet test UnitTests/AnytourApi.UnitTests.csproj

# Run integration tests (requires Docker running for Testcontainers.PostgreSql)
dotnet test Anytour.IntegrationTests/Anytour.IntegrationTests.csproj
```

---

## Team & Context

Built as the final graduation project at **Step Academy** by a cross-functional team of **3 web designers** and **2 software engineers**, coordinated using **Azure DevOps** and **GitHub**.

- **Team Lead & Backend/Frontend Engineer:** [Denys Ilchenko](https://github.com/Denys1209)
- **Collaborators:** [MariykoVladislav](https://github.com/MariykoVladislav), [ArtemSharaievskyi](https://github.com/ArtemSharaievskyi)
