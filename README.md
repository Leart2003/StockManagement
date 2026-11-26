# StockManagement

StockManagement is an ASP.NET Core MVC application for managing products and orders. It includes ASP.NET Core Identity authentication, role-based access for an authorized administrator, image storage, comments, and Excel export functionality.

## Features

- Product creation, editing, listing, and deletion
- Order creation and management
- Product comments
- ASP.NET Core Identity authentication
- Email-based administrator authorization policy
- Local product image storage
- Excel export for product data
- SQL Server database support

## Technology Stack

- C# and .NET 10
- ASP.NET Core MVC and Razor Pages
- Entity Framework Core
- SQL Server / SQL Server LocalDB
- ASP.NET Core Identity
- EPPlus for Excel exports
- MailKit and MimeKit
- Bootstrap and JavaScript

## Project Structure

```text
Areas/                       Identity UI areas
Controllers/                 MVC controllers
Views/                       Razor views
wwwroot/                     Static files, scripts, and styles
PunimDiplome.Application/    DTOs, interfaces, and application services
PunimDiplome.Domain/         Domain entities
PunimDiplome.Infrastructure/Database context, repositories, and infrastructure services
```

## Prerequisites

- .NET 10 SDK
- SQL Server or SQL Server LocalDB
- Visual Studio 2022 or a compatible IDE

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Leart2003/StockManagement.git
   cd StockManagement
   ```

2. Configure a SQL Server connection string in `appsettings.json` or with local user secrets:

   ```bash
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "YOUR_SQL_SERVER_CONNECTION_STRING"
   ```

3. Set the authorized administrator email:

   ```bash
   dotnet user-secrets set "AuthorizedUser:Email" "ADMIN_EMAIL"
   ```

4. Restore dependencies and apply database migrations:

   ```bash
   dotnet restore
   dotnet ef database update --project "Punim Diplome.csproj"
   ```

5. Run the application:

   ```bash
   dotnet run --project "Punim Diplome.csproj"
   ```

Open the URL printed by the .NET CLI, usually `https://localhost:<port>`.

> Do not commit real database credentials or administrator emails. Prefer environment variables or .NET user secrets for local development.

## Configuration

The application reads configuration from `appsettings.json`, environment variables, and .NET user secrets.

| Key | Purpose |
|---|---|
| `ConnectionStrings:DefaultConnection` | SQL Server database connection |
| `AuthorizedUser:Email` | Email address allowed by the `AdminEmail` authorization policy |

## Database

Entity Framework Core is configured with the `ApplicationDbContext` and SQL Server provider. Create or update the database using the Entity Framework Core CLI:

```bash
dotnet ef migrations add InitialCreate --project "Punim Diplome.csproj"
dotnet ef database update --project "Punim Diplome.csproj"
```

## License

No license has been specified for this repository.
