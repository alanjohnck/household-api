# TaskFlow API - .NET 8 Backend

A comprehensive household services platform backend built with .NET 8, Entity Framework Core, and SQL Server.

## Features

- ? JWT Authentication with Refresh Tokens
- ? Role-based Authorization (Customer, Worker, Admin)
- ? Complete Task Management System
- ? Bidding System
- ? Real-time Progress Tracking
- ? Review & Rating System
- ? Dispute Resolution
- ? SQL Server Database with Entity Framework Core
- ? Repository & Service Pattern
- ? AutoMapper for DTO Mapping
- ? Exception Handling Middleware
- ? Swagger/OpenAPI Documentation

## Prerequisites

- .NET 8 SDK
- SQL Server (LocalDB, Express, or Full Edition)
- Visual Studio 2022 or VS Code
- SQL Server Management Studio (optional)

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd household-api
```

### 2. Update Connection String

Edit `appsettings.json` and update the connection string for your SQL Server instance:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=TaskFlowDB;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true"
  }
}
```

For SQL Server Express, use:
```
Server=localhost\\SQLEXPRESS;Database=TaskFlowDB;Trusted_Connection=True;TrustServerCertificate=True;
```

For Azure SQL or remote SQL Server with credentials:
```
Server=your-server.database.windows.net;Database=TaskFlowDB;User Id=your-username;Password=your-password;TrustServerCertificate=True;
```

### 3. Install EF Core Tools

```bash
dotnet tool install --global dotnet-ef
```

### 4. Create Database Migration

```bash
dotnet ef migrations add InitialCreate
```

### 5. Update Database

```bash
dotnet ef database update
```

### 6. Run the Application

```bash
dotnet run
```

The API will be available at:
- HTTPS: `https://localhost:7xxx`
- HTTP: `http://localhost:5xxx`
- Swagger UI: `https://localhost:7xxx/swagger`

## API Endpoints

### Authentication

- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login with email and password
- `POST /api/auth/refresh-token` - Refresh access token
- `POST /api/auth/logout` - Logout and revoke refresh token
- `GET /api/auth/me` - Get current user info

### Tasks

- `GET /api/tasks` - Get all tasks (with filters)
- `GET /api/tasks/{id}` - Get task by ID
- `POST /api/tasks` - Create a new task (Customer only)
- `PUT /api/tasks/{id}/status` - Update task status
- `DELETE /api/tasks/{id}` - Delete/Cancel a task

### Bids

- `GET /api/bids/task/{taskId}` - Get all bids for a task
- `POST /api/bids` - Submit a bid (Worker only)
- `PUT /api/bids/{id}/accept` - Accept a bid (Customer only)
- `PUT /api/bids/{id}/reject` - Reject a bid (Customer only)

## Project Structure

```
household-api/
??? Controllers/          # API Controllers
??? Data/                 # DbContext
??? DTOs/                 # Data Transfer Objects
?   ??? Auth/
?   ??? Task/
?   ??? Bid/
?   ??? Review/
?   ??? Dispute/
??? Helpers/              # Helper classes (AutoMapper, JWT Settings)
??? Middleware/           # Custom middleware
??? Models/
?   ??? Entities/         # Database entities
?   ??? Enums/            # Enumerations
??? Services/
?   ??? Interfaces/       # Service interfaces
?   ??? Implementations/  # Service implementations
??? appsettings.json      # Configuration
??? Program.cs            # Application entry point
```

## Database Schema

### Core Tables

- **Users** - User accounts (Customer, Worker, Admin)
- **Addresses** - User addresses
- **WorkerSkills** - Worker skills
- **WorkerCategories** - Worker service categories
- **Tasks** - Service tasks
- **TaskLocations** - Task location details
- **TaskPhotos** - Task photos
- **Bids** - Worker bids on tasks
- **ProgressUpdates** - Task progress tracking
- **Reviews** - Customer reviews
- **Disputes** - Dispute management
- **DisputeEvidence** - Dispute evidence files
- **ChatMessages** - Dispute chat messages
- **PlatformActivity** - Activity logs
- **RefreshTokens** - JWT refresh tokens

## Testing with Swagger

1. Navigate to `https://localhost:7xxx/swagger`
2. Register a new user (Customer or Worker)
3. Login to get access token
4. Click "Authorize" button and enter: `Bearer {your-access-token}`
5. Test the API endpoints

## Sample Requests

### Register Customer

```json
POST /api/auth/register
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123!",
  "role": "CUSTOMER",
  "phone": "+1-555-0100"
}
```

### Register Worker

```json
POST /api/auth/register
{
  "name": "Mike Worker",
  "email": "mike@example.com",
  "password": "SecurePass123!",
  "role": "WORKER",
  "phone": "+1-555-0101"
}
```

### Login

```json
POST /api/auth/login
{
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

### Create Task

```json
POST /api/tasks
Headers: Authorization: Bearer {access-token}
{
  "title": "Fix Leaky Pipe",
  "description": "Kitchen sink is leaking badly",
  "category": "plumber",
  "budgetMin": 500,
  "budgetMax": 2000,
  "preferredDate": "2024-02-15",
  "location": {
    "state": "California",
    "city": "Los Angeles",
    "area": "Downtown",
    "fullAddress": "123 Main St, Los Angeles, CA 90012",
    "latitude": 34.0522,
    "longitude": -118.2437
  },
  "photos": [
    "https://example.com/photo1.jpg"
  ]
}
```

### Submit Bid

```json
POST /api/bids
Headers: Authorization: Bearer {worker-access-token}
{
  "taskId": "guid-here",
  "amount": 1500,
  "estimatedDays": 1,
  "message": "I can fix this today with quality materials"
}
```

## Configuration

### JWT Settings

Customize JWT settings in `appsettings.json`:

```json
{
  "JwtSettings": {
    "SecretKey": "Your-Super-Secret-Key-Here-Min-32-Chars",
    "Issuer": "TaskFlowAPI",
    "Audience": "TaskFlowClient",
    "AccessTokenExpirationMinutes": 60,
    "RefreshTokenExpirationDays": 7
  }
}
```

**Important:** Change the `SecretKey` in production to a secure random string!

### CORS Settings

Update `Program.cs` to add your frontend URLs:

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAngularApp",
        builder =>
        {
            builder.WithOrigins("http://localhost:4200", "https://your-frontend.com")
                   .AllowAnyHeader()
                   .AllowAnyMethod()
                   .AllowCredentials();
        });
});
```

## Deployment

### Azure App Service

1. Create Azure SQL Database
2. Update connection string in Azure App Service Configuration
3. Publish from Visual Studio or use Azure DevOps

### Docker

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["household-api.csproj", "."]
RUN dotnet restore
COPY . .
RUN dotnet build -c Release -o /app/build

FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "household-api.dll"]
```

## Security Considerations

1. **Change JWT Secret Key** - Use a strong random key in production
2. **Enable HTTPS** - Always use HTTPS in production
3. **Configure CORS** - Restrict to your frontend domains only
4. **SQL Injection** - EF Core handles this automatically
5. **Password Storage** - Uses BCrypt hashing
6. **Token Expiration** - Tokens expire after 60 minutes
7. **Refresh Tokens** - Can be revoked on logout

## Troubleshooting

### Database Connection Issues

1. Check SQL Server is running:
   ```bash
   # For LocalDB
   sqllocaldb info
   
   # For Windows Service
   Get-Service MSSQLSERVER
   ```

2. Verify connection string in `appsettings.json`
3. Check firewall rules for remote SQL Server

### Migration Issues

```bash
# Drop database and recreate
dotnet ef database drop
dotnet ef database update

# Remove all migrations and start fresh
dotnet ef migrations remove
dotnet ef migrations add InitialCreate
dotnet ef database update
```

### Port Already in Use

Update `Properties/launchSettings.json` to use different ports.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License.

## Support

For issues and questions:
- Open an issue on GitHub
- Email: support@taskflow.com

---

**Built with ?? using .NET 8, Entity Framework Core, and SQL Server**
"# household-api" 
