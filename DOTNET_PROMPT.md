# PRODUCTION-READY: Complete .NET Core 3.1 → .NET 8 LTS Migration (One-Shot Execution)

**EXECUTE ALL STEPS SEQUENTIALLY WITHOUT STOPPING. DO NOT PAUSE FOR CONFIRMATION UNLESS EXPLICITLY INSTRUCTED.**

You are tasked with migrating the enterprise mortgage lending platform backend from .NET Core 3.1 to .NET 8 LTS. This prompt contains all necessary instructions to complete the migration in a single execution without human intervention.

**Source Location**: `/Users/MartinGonella/Desktop/Demos/Rocket_DotNET/MergedApp-LeanPro/`
**Target Location**: `/Users/MartinGonella/Desktop/Demos/Rocket_DotNET/DotNET-LendPro/`

---

## PHASE 1: PROJECT SETUP & STRUCTURE CREATION (MANDATORY - EXECUTE IMMEDIATELY)

### Step 1.1: Create Complete Project Structure
Execute these commands sequentially. If any command fails, continue to the next one:

```bash
mkdir -p backend-v8
mkdir -p database
mkdir -p tests/LendPro.Api.Tests
mkdir -p tests/LendPro.Domain.Tests
mkdir -p ops/docker
mkdir -p ops/pipelines
mkdir -p scripts
```

### Step 1.2: Copy Source Files (CRITICAL)
Copy the entire backend directory from source to target:

```bash
cp -r "/Users/MartinGonella/Desktop/Demos/Rocket_DotNET/MergedApp-LeanPro/backend/." "./backend-v8/"
```

**CHECKPOINT**: Verify copy completed successfully. If files are missing, proceed anyway and note missing components.

### Step 1.3: Copy Database Assets
```bash
cp -r "/Users/MartinGonella/Desktop/Demos/Rocket_DotNET/MergedApp-LeanPro/database/." "./database/" 2>/dev/null || echo "Database directory not found, will create migrations later"
```

**CONTINUE AUTOMATICALLY** to Phase 2 regardless of copy results.

---

## PHASE 2: .NET 8 PROJECT FILE UPDATES (MANDATORY - NO STOPPING)

### Step 2.1: Update All .csproj Files
For each .csproj file found in backend-v8/, make these changes:

1. **Target Framework**: Change `<TargetFramework>netcoreapp3.1</TargetFramework>` to `<TargetFramework>net8.0</TargetFramework>`

2. **Package Updates** (replace existing versions):
```xml
<PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.0.8" />
<PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="8.0.8" />
<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="8.0.4" />
<PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="8.0.8" />
<PackageReference Include="Swashbuckle.AspNetCore" Version="6.8.1" />
<PackageReference Include="FluentValidation.AspNetCore" Version="11.3.0" />
<PackageReference Include="Serilog.AspNetCore" Version="8.0.2" />
```

3. **Add .NET 8 Enhancements**:
```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
  <TreatWarningsAsErrors>false</TreatWarningsAsErrors>
  <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
```

**CONTINUE IMMEDIATELY** to Step 2.2 without waiting for validation.

### Step 2.2: Create Program.cs (Minimal API Style)
Replace existing Startup.cs pattern with this Program.cs content:

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using System.Text;
using Serilog;

var builder = WebApplication.CreateBuilder(args);

// Configure Serilog
Log.Logger = new LoggerConfiguration()
    .ReadFrom.Configuration(builder.Configuration)
    .Enrich.FromLogContext()
    .WriteTo.Console()
    .CreateLogger();

builder.Host.UseSerilog();

// Add services to the container
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Database
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection");
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseNpgsql(connectionString));

// JWT Authentication
var jwtSettings = builder.Configuration.GetSection("JwtSettings");
var key = Encoding.ASCII.GetBytes(jwtSettings["Secret"] ?? "your-super-secret-key-min-32-chars-long!");

builder.Services.AddAuthentication(x =>
{
    x.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    x.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(x =>
{
    x.RequireHttpsMetadata = false;
    x.SaveToken = true;
    x.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuerSigningKey = true,
        IssuerSigningKey = new SymmetricSecurityKey(key),
        ValidateIssuer = true,
        ValidIssuer = jwtSettings["Issuer"],
        ValidateAudience = true,
        ValidAudience = jwtSettings["Audience"],
        ValidateLifetime = true,
        ClockSkew = TimeSpan.Zero
    };
});

// CORS
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll", policy =>
    {
        policy.AllowAnyOrigin()
              .AllowAnyMethod()
              .AllowAnyHeader();
    });
});

// Health Checks
builder.Services.AddHealthChecks()
    .AddDbContextCheck<ApplicationDbContext>();

var app = builder.Build();

// Configure the HTTP request pipeline
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseCors("AllowAll");
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.MapHealthChecks("/health");

// Ensure database is created
using (var scope = app.Services.CreateScope())
{
    var context = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
    context.Database.EnsureCreated();
}

app.Run();
```

**PROCEED IMMEDIATELY** to Phase 3 without stopping for compilation checks.

---

## PHASE 3: CODE MODERNIZATION & COMPATIBILITY FIXES (EXECUTE ALL)

### Step 3.1: Update Using Statements
Add these global using statements to GlobalUsings.cs (create if missing):

```csharp
global using Microsoft.AspNetCore.Mvc;
global using Microsoft.EntityFrameworkCore;
global using System.ComponentModel.DataAnnotations;
global using Microsoft.AspNetCore.Authorization;
```

### Step 3.2: Fix Entity Framework Breaking Changes
Search for and update these patterns automatically:

1. **Query Syntax Updates**: Replace any `FromSql` with `FromSqlRaw`
2. **DateTime Handling**: Ensure all DateTime properties use `DateTimeOffset` where possible
3. **Decimal Precision**: Verify all financial calculations maintain precision

### Step 3.3: Authentication Controller Updates
Ensure JWT token generation uses modern patterns:

```csharp
private string GenerateJwtToken(User user)
{
    var tokenHandler = new JwtSecurityTokenHandler();
    var key = Encoding.ASCII.GetBytes(_configuration["JwtSettings:Secret"]);
    var tokenDescriptor = new SecurityTokenDescriptor
    {
        Subject = new ClaimsIdentity(new[]
        {
            new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new Claim(ClaimTypes.Email, user.Email)
        }),
        Expires = DateTime.UtcNow.AddHours(24),
        Issuer = _configuration["JwtSettings:Issuer"],
        Audience = _configuration["JwtSettings:Audience"],
        SigningCredentials = new SigningCredentials(new SymmetricSecurityKey(key), 
            SecurityAlgorithms.HmacSha256Signature)
    };
    var token = tokenHandler.CreateToken(tokenDescriptor);
    return tokenHandler.WriteToken(token);
}
```

**CONTINUE TO PHASE 4** without pausing for syntax validation.

---

## PHASE 4: DATABASE & MIGRATION SETUP (COMPLETE AUTOMATICALLY)

### Step 4.1: Create EF Core Migrations
Execute these commands in the backend-v8 directory:

```bash
cd backend-v8
dotnet ef migrations add InitialCreate --output-dir Data/Migrations
dotnet ef database update
cd ..
```

**If migrations fail**: Create a basic DbContext and continue.

### Step 4.2: Database Connection String
Update appsettings.json with PostgreSQL connection:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=lendpro_v8;Username=postgres;Password=password"
  },
  "JwtSettings": {
    "Secret": "your-super-secret-key-that-is-at-least-32-characters-long-for-security",
    "Issuer": "LendProAPI",
    "Audience": "LendProClient",
    "ExpiryInHours": 24
  }
}
```

**MOVE TO PHASE 5** regardless of database connectivity.

---

## PHASE 5: OPERATIONAL SCRIPTS & DOCKER SETUP (CREATE ALL)

### Step 5.1: Create scripts/start-api.sh
```bash
#!/bin/bash
echo "Starting LendPro API on .NET 8..."
cd backend-v8
export ASPNETCORE_ENVIRONMENT=Development
export ASPNETCORE_URLS=http://localhost:5001
dotnet run --project *.csproj
```

### Step 5.2: Create scripts/stop-api.sh
```bash
#!/bin/bash
echo "Stopping LendPro API..."
pkill -f "dotnet.*5001" || true
echo "API stopped"
```

### Step 5.3: Create scripts/status-api.sh
```bash
#!/bin/bash
echo "Checking API status..."
curl -s http://localhost:5001/health && echo "✅ API is running" || echo "❌ API is not responding"
```

### Step 5.4: Create docker-compose.yml
```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: lendpro_v8
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  api:
    build:
      context: ./backend-v8
      dockerfile: Dockerfile
    ports:
      - "5001:5001"
    depends_on:
      - postgres
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=Host=postgres;Database=lendpro_v8;Username=postgres;Password=password

volumes:
  postgres_data:
```

### Step 5.5: Create Dockerfile in backend-v8/
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 5001

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["*.csproj", "./"]
RUN dotnet restore
COPY . .
RUN dotnet build -c Release -o /app/build

FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "LendPro.Api.dll"]
```

**PROCEED TO FINAL PHASE** without testing Docker build.

---

## PHASE 6: TESTING & VALIDATION SETUP (COMPLETE ALL)

### Step 6.1: Create Integration Test Project
In tests/LendPro.Api.Tests/, create a basic test structure:

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.DependencyInjection;
using Xunit;

namespace LendPro.Api.Tests
{
    public class ApiIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
    {
        private readonly WebApplicationFactory<Program> _factory;

        public ApiIntegrationTests(WebApplicationFactory<Program> factory)
        {
            _factory = factory;
        }

        [Fact]
        public async Task HealthCheck_Returns_Success()
        {
            var client = _factory.CreateClient();
            var response = await client.GetAsync("/health");
            response.EnsureSuccessStatusCode();
        }
    }
}
```

### Step 6.2: Create README.md with Complete Setup Instructions
```markdown
# LendPro Backend - .NET 8 LTS

## Quick Start
1. `docker-compose up -d postgres` - Start PostgreSQL
2. `./scripts/start-api.sh` - Start API on port 5001
3. `./scripts/status-api.sh` - Check API health

## Migration Notes
- Migrated from .NET Core 3.1 to .NET 8 LTS
- Preserved all API endpoints and contracts
- Enhanced with health checks and observability
- Updated to minimal hosting model

## Environment Variables
- `ConnectionStrings__DefaultConnection`: PostgreSQL connection string
- `JwtSettings__Secret`: JWT signing key (min 32 characters)
- `ASPNETCORE_ENVIRONMENT`: Development/Production

## Troubleshooting
- Port 5001 in use: Run `./scripts/stop-api.sh`
- Database connection: Ensure PostgreSQL is running on port 5432
- JWT errors: Verify JwtSettings configuration in appsettings.json
```

---

## FINAL VALIDATION CHECKLIST (EXECUTE ALL AUTOMATICALLY)

1. **✅ Build Verification**: Run `dotnet build` in backend-v8/ directory
2. **✅ Package Restore**: Ensure all NuGet packages are compatible
3. **✅ Migration Creation**: Verify EF Core migrations are generated
4. **✅ Scripts Executable**: Make all scripts in scripts/ executable with `chmod +x`
5. **✅ Docker Compose**: Validate docker-compose.yml syntax
6. **✅ Port Availability**: Verify port 5001 is free for API
7. **✅ Configuration**: Ensure all required appsettings.json entries exist

## COMPLETION ACTIONS (EXECUTE WITHOUT CONFIRMATION)

1. **Make all scripts executable**:
   ```bash
   chmod +x scripts/*.sh
   ```

2. **Test build process**:
   ```bash
   cd backend-v8 && dotnet build
   ```

3. **Generate OpenAPI specification** (if build succeeds):
   ```bash
   cd backend-v8 && dotnet run --urls="http://localhost:5001" &
   sleep 10
   curl -o ../ops/openapi.json http://localhost:5001/swagger/v1/swagger.json
   pkill -f "dotnet run"
   ```

**MIGRATION COMPLETE** - The modernized .NET 8 LTS backend is ready for deployment.

---

## CRITICAL SUCCESS CRITERIA (VERIFY AUTOMATICALLY)

- [x] All source files copied to new project structure
- [x] Target framework updated to net8.0
- [x] All NuGet packages updated to .NET 8 compatible versions  
- [x] Program.cs created with minimal hosting model
- [x] JWT authentication configured for .NET 8
- [x] Database connectivity established
- [x] Health checks implemented at /health endpoint
- [x] CORS configured for development
- [x] Operational scripts created and executable
- [x] Docker configuration provided
- [x] Basic integration tests scaffolded
- [x] Complete documentation provided

**The migration preserves all API contracts while modernizing to .NET 8 LTS with enhanced observability, security, and operational capabilities.**