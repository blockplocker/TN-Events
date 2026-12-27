# TN-Events

TN-Events is an event discovery and booking platform with confirmed bookings and an automated waitlist. It was developed as a thesis/MVP project with an intentional focus on backend architecture, authentication and security, testability, and CI/CD.

## Key Features

- Browse upcoming events and view event details, availability, categories, and capacity.
- Create an account and sign in with ASP.NET Core Identity.
- Book events as a confirmed participant or join the waitlist when an event is full.
- Automatically promote the first waitlisted participant when a confirmed booking is cancelled.
- Automatically renumber remaining waitlist positions and promote participants when an event capacity is increased.
- Cancel bookings and event bookings through the service and repository layers.
- Manage events, categories, and members through an Admin role-protected administration area.
- Create, edit, cancel/restore, and review events and their confirmed-booking counts.
- Create and remove event categories.
- View and manage registered members and assign or remove the Admin role.
- Seed the database with initial categories and sample events during development/startup.
- Send GitHub pull-request notifications to Discord through GitHub Actions using a repository secret.

## Tech Stack

| Area | Technology |
| --- | --- |
| Application framework | .NET 10, ASP.NET Core Razor Components |
| UI | Blazor Server interactive components, Razor, Bootstrap |
| Data access | Entity Framework Core 10, SQL Server |
| Authentication | ASP.NET Core Identity, Identity roles and cookies |
| Architecture | Repository and service layers with interface-based dependency injection |
| Testing | xUnit 2.9, Microsoft.NET.Test.Sdk, coverlet |
| CI/CD | GitHub Actions |
| Notifications | Discord webhook notification in GitHub Actions |

## Architecture & Project Structure

The solution is organized into four projects:

```text
TN-Events/
|-- Tn-Events/                 Blazor web application and presentation layer
|   |-- Components/            Razor components, layouts, and account pages
|   |-- Program.cs             Dependency injection, Identity, EF, and startup
|   |-- appsettings.json       Local SQL Server connection configuration
|
|-- Services/                  Application/service layer
|   |-- Services/              Booking, event, category, and member services
|   |-- Dto/                   Request and response models
|   `-- Mappers/               Entity-to-DTO mapping
|
|-- DAL/                       Data and persistence layer
|   |-- Data/                  DbContext, Identity user, and EF migrations
|   |-- Models/                Event, category, booking, and booking-status models
|   `-- Repositories/          EF-backed repositories and repository interfaces
|
`-- Test/                      Unit tests and repository fakes
    `-- Unit/                  Service-level xUnit tests
```

```mermaid
flowchart LR
    UI[Razor/Blazor Components] --> S[Services]
    S --> R[Repositories]
    R --> DB[(SQL Server via EF Core)]
    UI --> I[ASP.NET Core Identity]
    I --> DB
```

The presentation project hosts the interactive Blazor UI and account flows. Services implement booking, event, category, and member behavior and expose DTOs. The DAL owns EF Core entities, migrations, `ApplicationDbContext`, and repositories. The Test project uses in-memory repository fakes to verify service behavior without requiring a database.

## Engineering Decisions & MVP Scope

The MVP intentionally prioritizes backend and platform quality over visual polish:

- Service and repository abstractions keep UI components from directly containing persistence logic.
- Booking operations that create or cancel reservations use transaction-backed repository execution to keep status changes consistent.
- ASP.NET Core Identity and role-based authorization protect account and administration features.
- Automated waitlist promotion is handled in the booking and event services.
- Unit tests and GitHub Actions cover core behavior and provide repeatable build/test feedback.

Custom frontend styling and visual refinement were deliberately deprioritized. The interface uses the existing Razor/Bootstrap components rather than a separate SPA or design system.

Features not implemented in this MVP include group bookings and an advanced analytics/statistics dashboard.

## Getting Started (Local Setup)

### Prerequisites

- .NET 10 SDK
- SQL Server LocalDB (the default Windows development configuration) or another SQL Server instance
- Git

The project targets `net10.0`.

### 1. Clone the repository

```powershell
git clone https://github.com/blockplocker/TN-Events.git
cd TN-Events
```

### 2. Configure the SQL Server connection

The repository includes a local SQL Server LocalDB connection in `Tn-Events/Tn-Events/appsettings.json`. For a machine-specific value, use ASP.NET Core user secrets from the web project directory:

```powershell
cd Tn-Events\Tn-Events
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\mssqllocaldb;Database=TNEvents;Trusted_Connection=True;MultipleActiveResultSets=true"
```

For an external SQL Server instance, use a placeholder in this form:

```text
Server=<SQL_SERVER>;Database=<DATABASE_NAME>;User Id=<USER>;Password=<PASSWORD>;MultipleActiveResultSets=true;TrustServerCertificate=True
```

Do not commit real credentials. The application also requires no application-level Discord environment key: Discord is used only by the GitHub Actions workflow.

### 3. Apply EF Core migrations

Install the EF CLI if it is not already available, then run the migrations from the solution directory:

```powershell
dotnet tool install --global dotnet-ef --version 10.*
cd ..\..\Tn-Events
dotnet ef database update --project DAL/DAL.csproj --startup-project Tn-Events/Tn-Events.csproj --context ApplicationDbContext
```

The migrations create the ASP.NET Core Identity tables and the categories, events, and bookings tables.

### 4. Run the application

```powershell
dotnet run --project Tn-Events/Tn-Events.csproj
```

Open the HTTPS URL printed in the terminal. When the database has no categories, the startup code seeds the default categories and sample events.

### 5. Run the tests

From the solution directory:

```powershell
dotnet test Tn-Events.slnx
```

## CI/CD & Testing

The `Ci.yml` GitHub Actions workflow runs for pull requests and manual `workflow_dispatch` runs. It checks out the repository, installs the .NET 10 SDK, restores `Tn-Events.slnx`, builds it without restore, and runs the full xUnit test suite.

For newly opened pull requests, the workflow also builds a short notification and sends it to Discord through `Ilshidur/action-discord`. Configure the repository secret `DISCORD_WEBHOOK` with a Discord incoming webhook URL:

```text
DISCORD_WEBHOOK=https://discord.com/api/webhooks/<ID>/<TOKEN>
```

The xUnit suite is organized around:

- Event lookup, filtering DTO mapping, creation, updates, cancellation toggles, and capacity behavior.
- Booking confirmation versus waitlist placement, duplicate-active-booking prevention, cancellation, promotion, and waitlist renumbering.
- Category creation and deletion.
- Member projection and assigning/removing the Admin role.

Tests use repository fakes and service-level assertions, keeping the suite independent of SQL Server.
