# 🧭 Jawla — Tourism & Trip Booking Backend API

> **Jawla** (جولة, Arabic for "tour") is the backend of a tourism platform that lets travelers browse trips, manage their accounts, and (in upcoming milestones) reserve trips, build custom tours, hire tour guides and cars, and pay online.
>
> 🎓 This project is a **Graduation Project**.

![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-5C2D91)
![EF Core](https://img.shields.io/badge/EF%20Core-9.0.2-512BD4)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-JWT%20%2B%20ASP.NET%20Identity-orange)
![Swagger](https://img.shields.io/badge/Docs-Swagger%20UI-85EA2D?logo=swagger&logoColor=black)

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Features](#-features)
3. [Tech Stack](#-tech-stack)
4. [Architecture](#-architecture)
5. [Project Structure](#-project-structure)
6. [Database Design](#-database-design)
7. [API Reference](#-api-reference)
8. [Getting Started](#-getting-started)
9. [Configuration](#-configuration)
10. [Security Notes](#-security-notes)
11. [Roadmap](#-roadmap)
12. [Contributing](#-contributing)
13. [Author](#-author)

---

## 📖 Overview

Jawla is a RESTful Web API built with **ASP.NET Core (.NET 9)**. It follows a clean, layered architecture (API → Repository/Service → Infrastructure) and uses **Entity Framework Core** with **SQL Server** for persistence, **ASP.NET Core Identity** for user management, and **JWT** for issuing access tokens.

The data model covers the full domain of a tourism marketplace: **users, trips, custom trips, reservations, payments, tour guides, cars, drivers, and trip images**.

---

## ✨ Features

### ✅ Implemented

- **User registration** with username uniqueness validation and ASP.NET Identity password rules.
- **Login** that returns a signed **JWT** (HS256, 1-hour expiry) containing the user's name, ID, unique token ID (`jti`) and roles.
- **Forgot / Reset password flow** using Identity password-reset tokens, delivered by email over SMTP (HTML email).
- **Trips listing** — returns every trip with its main image.
- **Trip details** — returns a single trip by ID.
- **Generic Repository pattern** (`GetAll`, `GetById`, `Add`, `Update`, `Delete`, `Exists`, `SaveChanges`) reusable for every entity.
- **AutoMapper** profiles to map entities to DTOs.
- **Swagger / OpenAPI** UI enabled in the Development environment.
- **CORS** configured to allow any origin, method and header (for front-end development).

### 🧩 Modeled in the database (endpoints coming soon)

- Reservations, payments, favorites (user ↔ trip).
- Custom trips with cars and tour guides.
- Cars and drivers.
- Tour guides (name, language, phone, state).
- Trip image galleries.

---

## 🛠 Tech Stack

| Layer | Technology |
| --- | --- |
| Language / Runtime | C# 13, **.NET 9** (SDK `9.0.200`, pinned in `global.json`) |
| Web framework | ASP.NET Core Web API (controllers) |
| ORM | Entity Framework Core **9.0.2** (SQL Server provider, Proxies, Tools, Design) |
| Database | Microsoft SQL Server |
| Authentication | ASP.NET Core Identity + JWT Bearer (`Microsoft.AspNetCore.Authentication.JwtBearer` 9.0.2) |
| Mapping | AutoMapper **14.0.0** |
| API documentation | Swashbuckle (Swagger UI) **7.3.1** |
| Email | `System.Net.Mail` (SMTP, Gmail) |
| IDE | Visual Studio 2022 (solution format v17) |

---

## 🏗 Architecture

The solution is split into three projects with a one-way dependency flow:

```
┌──────────────────────┐
│         API          │  Controllers, Program.cs, configuration (HTTP layer)
└──────────┬───────────┘
           │ references
┌──────────▼───────────┐
│      Repository      │  Repositories, Services (business logic), Email service
└──────────┬───────────┘
           │ references
┌──────────▼───────────┐
│    Infrastructure    │  EF Core DbContext, Models (entities), DTOs,
│                      │  AutoMapper profile, Migrations
└──────────────────────┘
```

**Request flow (example: `GET /api/Trip/GetAllTrips`):**

```
Client → TripController → TripService → TripRepository (GenericRepository<Trip,int>)
       → AppContext (EF Core) → SQL Server
       ← Entities → AutoMapper → AllTripsDTO → JSON response
```

**Design patterns used:** Repository pattern, Generic Repository, Service layer, DTO pattern, Dependency Injection.

---

## 📂 Project Structure

```
Jawla-Project/
├── jawla.sln                         # Visual Studio solution
├── global.json                       # Pins the .NET SDK version (9.0.200)
│
├── API/                              # 🌐 Presentation layer (ASP.NET Core Web API)
│   ├── Controllers/
│   │   ├── AccountController.cs      # Register, Login, Forget/Reset password
│   │   └── TripController.cs         # Trips endpoints
│   ├── Program.cs                    # DI container, middleware pipeline
│   ├── appsettings.json              # Connection string + JWT settings
│   └── Properties/launchSettings.json
│
├── Repository/                       # ⚙️ Data-access + business layer
│   ├── IRepositories/                # IGenericRepository, ITripRepository, ICarRepository, ...
│   ├── Repository/                   # GenericRepository, TripRepository, CarRepository, ...
│   └── Service/
│       ├── ITripService.cs
│       ├── TripService.cs            # Trip business logic + entity→DTO mapping
│       └── EmailService.cs           # SMTP email sender
│
└── Infrastructure/                   # 🗄 Domain + persistence layer
    ├── AppContext.cs                 # EF Core DbContext (IdentityDbContext<User>)
    ├── Models/                       # Car, CustomTrip, Driver, Payment, PlacesImage,
    │                                 # Reservation, Tourguide, Trip, User
    ├── DTO/                          # AllTripsDTO, TripDetailsDTO, CarDTO, ...
    │   └── UserDTO/                  # RegisterDTO, LoginDTO, ForgotPasswordDto, ...
    ├── AutoMapperProfile/            # Entity ↔ DTO mappings
    └── Migrations/                   # EF Core model snapshot
```

---

## 🗄 Database Design

The database is named **`jawla`** and is created with EF Core. The schema extends the standard **ASP.NET Identity** tables (`AspNetUsers`, `AspNetRoles`, ...) with the domain tables below.

### Entities

| Entity | Key fields | Description |
| --- | --- | --- |
| **User** | `UserName`, `Email`, `Phone`, `Role` | Extends `IdentityUser`. Owns reservations, payments, custom trips and favorite trips. |
| **Trip** | `Title`, `Location`, `start_date`, `end_date`, `Description` | A trip offered on the platform. |
| **PlacesImage** | `main_image`, `image`, `Trib_Id` (FK → Trip) | Image gallery of a trip; the main image is shown in the trips list. |
| **Reservation** | `User_Id`, `Trip_Id`, `DateTime` | A user's booking of a trip. |
| **Payment** | `Type`, `Amount`, `User_Id`, `Trip_Id` | A payment made by a user for a trip. |
| **CustomTrip** | `Title`, `Days`, `NumberOfParticipants`, `Price`, `StartLocation`, `EndLocation`, `StartTime`, `EndTime`, `user_id` | A personalized trip designed by a user. |
| **Tourguide** | `name`, `language`, `phone`, `state` | A tour guide who can be assigned to trips / custom trips. |
| **Car** | `State`, `Capacity`, `License` | A vehicle that can be assigned to trips / custom trips. |
| **Driver** | `Name`, `Phone`, `State`, `Car_Id` | A driver assigned to a car. |

### Relationships

```
User ──< Reservation >── Trip
User ──< Payment     >── Trip
User ──< CustomTrip
User >──< Trip            (Favorite trips, many-to-many)

Trip >──< Car             Trip >──< Tourguide
CustomTrip >──< Car       CustomTrip >──< Tourguide

Trip ──< PlacesImage
Car  ──< Driver
```

Join tables generated by EF Core: `CarTrip`, `CarCustomTrip`, `TourguideTrip`, `CustomTripTourguide`, `TripUser`.

---

## 📡 API Reference

Base URL (development): `http://localhost:5172` or `https://localhost:7115`
Interactive documentation: **`/swagger`**

### 🔐 Account — `api/Account`

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/Account/Register` | Create a new user account. |
| `POST` | `/api/Account/Login` | Authenticate and receive a JWT. |
| `POST` | `/api/Account/forget-password` | Send a password-reset email. |
| `POST` | `/api/Account/reset-password` | Set a new password using the reset token. |

**Register** — request body

```json
{
  "username": "john",
  "password": "P@ssw0rd123",
  "email": "john@example.com",
  "phone": "01000000000"
}
```

Responses: `200 OK` `{ "message": "User registered successfully." }` · `400 Bad Request` (username taken, empty password, or Identity validation errors)

**Login** — request body

```json
{
  "username": "john",
  "password": "P@ssw0rd123"
}
```

Response `200 OK`:

```json
{
  "token": "<jwt>",
  "expiration": "2026-01-01T12:00:00Z"
}
```

`401 Unauthorized` is returned for an unknown username or a wrong password.

**Forget password** — request body

```json
{ "email": "john@example.com" }
```

Generates an Identity reset token and emails the user a reset link.

**Reset password** — request body

```json
{
  "email": "john@example.com",
  "token": "<reset-token>",
  "newPassword": "NewP@ssw0rd123"
}
```

### 🌍 Trips — `api/Trip`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/Trip/GetAllTrips` | List all trips (id, title, location, dates, description, main image). |
| `GET` | `/api/Trip/GetTrip?id={id}` | Get the details of a single trip. |
| `GET` | `/api/Trip/Get` | Simple health-check endpoint (`{ "message": "Hello, World!" }`). |

**Example — `GET /api/Trip/GetAllTrips`**

```json
[
  {
    "id": 1,
    "title": "Pyramids Day Tour",
    "location": "Giza",
    "start_date": "2026-03-01T09:00:00",
    "end_date": "2026-03-01T17:00:00",
    "description": "A full-day guided tour...",
    "main_Image": "https://.../pyramids.jpg"
  }
]
```

---

## 🚀 Getting Started

### Prerequisites

- [.NET SDK 9.0.200](https://dotnet.microsoft.com/download/dotnet/9.0) (or a compatible newer feature band)
- [SQL Server](https://www.microsoft.com/sql-server) (Express / LocalDB / Developer) and optionally SSMS
- [Visual Studio 2022 17.12+](https://visualstudio.microsoft.com/) *(optional — the CLI is enough)*
- EF Core CLI tools:
  ```bash
  dotnet tool install --global dotnet-ef
  ```

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/Jawla-Project.git
cd Jawla-Project
```

### 2. Configure the application

Open `API/appsettings.json` and set your SQL Server connection string and JWT values (see [Configuration](#-configuration)).

### 3. Create the database

Run these commands from the solution root. The migrations live in `Infrastructure`, while the startup project is `API`:

```bash
# Create the initial migration (only needed if the Migrations folder has no migration files yet)
dotnet ef migrations add InitialCreate --project Infrastructure --startup-project API

# Apply it to SQL Server (creates the "jawla" database)
dotnet ef database update --project Infrastructure --startup-project API
```

### 4. Run the API

```bash
dotnet restore
dotnet run --project API --launch-profile https
```

Then open **https://localhost:7115/swagger** (or **http://localhost:5172/swagger** with the `http` profile).

Alternatively, open `jawla.sln` in Visual Studio, set **API** as the startup project, and press **F5**.

---

## ⚙️ Configuration

`API/appsettings.json`:

```json
{
  "ConnectionStrings": {
    "myCon": "Data Source=.;Initial Catalog=jawla;Integrated Security=True;Encrypt=False;"
  },
  "JWT": {
    "Issuer": "http://localhost:5172",
    "Audience": "http://localhost:55555",
    "SecretKey": "<a-long-random-secret-at-least-32-characters>"
  }
}
```

| Key | Description |
| --- | --- |
| `ConnectionStrings:myCon` | SQL Server connection string used by `AppContext`. |
| `JWT:Issuer` | Issuer claim written into generated tokens. |
| `JWT:Audience` | Audience claim written into generated tokens. |
| `JWT:SecretKey` | HMAC-SHA256 signing key. Use a long random value (32+ characters). |

**Launch profiles** (`API/Properties/launchSettings.json`): `http` → `http://localhost:5172`, `https` → `https://localhost:7115`, plus an `IIS Express` profile.

### Keep secrets out of Git

Use the .NET **User Secrets** feature (or environment variables) for local development:

```bash
cd API
dotnet user-secrets init
dotnet user-secrets set "JWT:SecretKey" "<your-long-random-secret>"
dotnet user-secrets set "ConnectionStrings:myCon" "<your-connection-string>"
```

---

## 🔒 Security Notes

This project is under active development. Before deploying to production, please address the following:

- **Never commit credentials.** Move the SMTP username/app-password (currently in `EmailService`) and the JWT secret into User Secrets, environment variables, or a secret manager. Rotate any credential that was ever committed.
- **Enable JWT validation.** Tokens are issued by `/Login`, but the `AddAuthentication().AddJwtBearer(...)` middleware must be registered in `Program.cs` (and `app.UseAuthentication()` added before `app.UseAuthorization()`) before `[Authorize]` can protect endpoints.
- **Do not store plain-text passwords.** The `User` model has a `password` property; ASP.NET Identity already stores a salted hash, so this field should be removed.
- **Restrict CORS** to your front-end origin(s), and call `app.UseCors(...)` **before** `app.MapControllers()` so the policy is applied.
- Use HTTPS everywhere and tighten `AllowedHosts` in production.

---

## 🗺 Roadmap

- [ ] Wire up JWT Bearer authentication and role-based authorization (Admin / User)
- [ ] Reservation endpoints (create, cancel, list my reservations)
- [ ] Payment endpoints and gateway integration
- [ ] Custom trip builder (select cars, tour guides, dates, participants)
- [ ] Favorite trips (add / remove / list)
- [ ] CRUD endpoints for cars, drivers, tour guides and trips (Admin)
- [ ] Trip image upload and gallery endpoint
- [ ] Move email settings to configuration; email confirmation
- [ ] Pagination, filtering and search for trips
- [ ] Global exception handling and consistent error responses
- [ ] Unit and integration tests
- [ ] Docker support and CI/CD pipeline

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "Add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 👤 Author

**Abdalrahman**

- GitHub: [@your-username](https://github.com/your-username)

---

<p align="center">Made with ❤️ as a graduation project</p>
