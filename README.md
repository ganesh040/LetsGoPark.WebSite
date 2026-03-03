# LetsGoPark

A web application to help residents and visitors discover and explore municipal, state, and federal parks in the Seattle area.

> **Mission**: Match Seattle's wonderful parks with people based on their interests and desired activities.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
- [Data Model](#data-model)
- [API Endpoints](#api-endpoints)
- [Pages](#pages)
- [Running Tests](#running-tests)
- [Configuration](#configuration)
- [Team](#team)

---

## Overview

**LetsGoPark** is an ASP.NET Core 6.0 Razor Pages web application that allows users to browse, rate, and comment on parks in the Seattle area. It includes a full CRUD interface for managing park entries, a star-based rating system, and a comment system — all backed by a lightweight JSON file data store (no database required).

---

## Features

- **Browse Parks** — View all available parks in a responsive card layout.
- **Filter & Search** — Filter parks by type (State, National, Local, Others) and search by title.
- **Park Details** — View full information about each park including description, activities, and official URL.
- **Star Ratings** — Rate parks on a 1–5 star scale; view average ratings and total vote counts.
- **Comments** — Leave and view comments on individual park pages.
- **Full CRUD**
  - Create new park entries
  - Update existing park information
  - Delete parks from the catalog
- **REST API** — JSON API endpoints for park data and rating submission.
- **About Us** — Team information page.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | ASP.NET Core 6.0 (Razor Pages + Blazor Server) |
| Language | C# .NET 6 |
| Frontend | Bootstrap, jQuery, Font Awesome |
| Data Storage | JSON file (`wwwroot/data/products.json`) |
| Testing | NUnit 3, bUnit, Moq |
| Serialization | System.Text.Json |

---

## Project Structure

```
LetsGoPark.WebSite/
├── src/                            # Main web application
│   ├── Components/
│   │   └── ProductList.razor       # Blazor component for interactive park listing
│   ├── Controllers/
│   │   └── ProductsController.cs   # REST API controller
│   ├── Models/
│   │   ├── ProductModel.cs         # Park entity model
│   │   ├── CommentModel.cs         # Comment entity model
│   │   └── ProductTypeEnum.cs      # Park type enumeration
│   ├── Services/
│   │   └── JsonFileProductService.cs  # Data access / business logic layer
│   ├── Pages/
│   │   ├── Index.cshtml            # Homepage
│   │   ├── AboutUs.cshtml          # About page
│   │   ├── Privacy.cshtml          # Privacy policy
│   │   └── Product/
│   │       ├── Index.cshtml        # Park listing
│   │       ├── Read.cshtml         # Park detail view
│   │       ├── Create.cshtml       # Create new park
│   │       ├── Update.cshtml       # Edit park
│   │       └── Delete.cshtml       # Delete park
│   ├── wwwroot/
│   │   ├── css/site.css            # Custom styles
│   │   ├── js/site.js              # Client-side scripts
│   │   └── data/products.json      # JSON data store
│   ├── Program.cs                  # Application entry point
│   ├── Startup.cs                  # DI and middleware configuration
│   └── LetsGoPark.WebSite.csproj
├── UnitTests/                      # Test project
│   ├── Controllers/
│   ├── Models/
│   ├── Pages/
│   ├── Services/
│   ├── Components/
│   └── UnitTests.csproj
└── LetsGoPark.WebSite.sln
```

---

## Getting Started

### Prerequisites

- [.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)
- A modern web browser
- (Optional) Visual Studio 2022 or VS Code with C# extension

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd LetsGoPark.WebSite

# Restore dependencies
dotnet restore
```

### Running the Application

```bash
cd src
dotnet run
```

The application will start and be available at:
- `https://localhost:5001`
- `http://localhost:5000`

To run with a specific environment:

```bash
ASPNETCORE_ENVIRONMENT=Development dotnet run
```

---

## Data Model

### ProductModel (Park)

| Field | Type | Description |
|---|---|---|
| `Id` | string (GUID) | Unique identifier |
| `Title` | string (max 33 chars) | Park name |
| `Description` | string | Park description |
| `Image` | string (URL) | Image URL (jpg/jpeg/png) |
| `Url` | string (URL) | Official park website |
| `ParkType` | enum | Statepark, Nationalpark, Localpark, Others |
| `Activities` | string[] | List of activities at the park |
| `Ratings` | int[] | Array of user ratings (0–5) |
| `CommentList` | CommentModel[] | User comments |

### CommentModel

| Field | Type | Description |
|---|---|---|
| `Id` | string (GUID) | Unique comment identifier |
| `Comment` | string | Comment text |

### ParkTypeEnum

| Value | Name |
|---|---|
| 0 | Statepark |
| 1 | Nationalpark |
| 2 | Localpark |
| 3 | Others |

---

## API Endpoints

Base URL: `/products`

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `GET` | `/products` | Retrieve all parks | — |
| `PATCH` | `/products` | Add a rating to a park | `{ "productId": "...", "rating": 1-5 }` |

### Example: Add Rating

```http
PATCH /products
Content-Type: application/json

{
  "productId": "abc123",
  "rating": 4
}
```

---

## Pages

| Route | Page | Description |
|---|---|---|
| `/` | Index | Homepage displaying the park listing |
| `/Product` | Product/Index | Full parks listing with search and filter |
| `/Product/Read?id=...` | Product/Read | Detailed park view with ratings & comments |
| `/Product/Create` | Product/Create | Form to add a new park |
| `/Product/Update?id=...` | Product/Update | Form to edit an existing park |
| `/Product/Delete?id=...` | Product/Delete | Confirm and delete a park |
| `/AboutUs` | AboutUs | Team information |
| `/Privacy` | Privacy | Privacy policy |

---

## Running Tests

The solution includes a comprehensive unit test project using NUnit, bUnit (for Blazor components), and Moq.

```bash
# Run all tests
cd UnitTests
dotnet test

# Run tests with code coverage
dotnet test --collect:"XPlat Code Coverage"
```

### Test Coverage

Tests are provided for:
- **Models** — Validation and business rules
- **Services** — Data access and CRUD operations
- **Controllers** — API endpoint behavior
- **Pages** — Razor page model logic
- **Components** — Blazor component rendering and interaction

---

## Configuration

### appsettings.json (Production)

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

### appsettings.Development.json

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  }
}
```

The park data is stored in `src/wwwroot/data/products.json` and is read/written at runtime. No database setup is required.

---

## Team

Created by graduate students in Computer Science at **Seattle University**:

- **Ganesh Gudibandi**
- **Shatakshi Purankar**

---

## License

This project is for educational purposes.
