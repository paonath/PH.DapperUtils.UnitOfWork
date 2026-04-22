---
description: 'Guidelines for building REST APIs with ASP.NET Core Minimal API using modern C# patterns and best practices.'
applyTo: '**/*.cs, **/*.json, **/*.http'
---
# Minimal API Instructions for GitHub Copilot

## Overview
Instructions for developing .NET Minimal APIs following modern C# patterns and best practices.

## Architecture Patterns

### Minimal API Structure
- Use `WebApplication.CreateBuilder()` for setup.
- Leverage endpoint routing with `app.MapGet()`, `app.MapPost()`, etc.
- Implement dependency injection in Program.cs.
- Use record types for DTOs and request/response models, Always use `record` for input and output data in endpoints.
- Always place endpoint mapping on separate file `EndpointMap.cs` under folder `Endpoints`.
- Always place each endpoint-group on same file under appropriate sub-folder of `Endpoints`.

### Project Organization
```
/Endpoints       - Route handlers organized by feature
/Models         - DTOs, requests, responses  
/Services       - Business logic and external integrations
/Data          - Entity Framework context and configurations
/Validators    - Input validation logic
```

### Code Conventions
- **File Scoped Namespaces**: Use correct namespaces.
- **Global Usings**: Define common imports in GlobalUsings.cs
- **Nullable Reference Types**: Always enabled
- **Record Types**: Prefer records for immutable data contracts
- **Async/Await**: Use async patterns for I/O operations

## Endpoint Patterns

### Response Patterns
- Use `Results.Ok()`, `Results.Created()`, `Results.NotFound()` 
- Return `IResult` from endpoint handlers
- Implement consistent error response format
- Use `TypedResults` for strongly-typed responses

### Validation & Error Handling
- Use FluentValidation for input validation
- Implement global exception handling middleware
- Return appropriate HTTP status codes
- Include correlation IDs for tracing

## Service Layer Integration

### Dependency Injection
```csharp
// Register services
builder.Services.AddScoped<IItemService, ItemService>();
builder.Services.AddDbContext<AppDbContext>(options => 
    options.UseSqlServer(connectionString));

// Register validators
builder.Services.AddValidatorsFromAssemblyContaining<CreateItemValidator>();
```

### Database Integration
- Use Entity Framework Core or Dapper
- Implement async operations throughout
- Handle database exceptions appropriately  
- Use transactions for multi-step operations

## Security & Authentication

### Authorization Patterns
- Use `[Authorize]` attributes or `.RequireAuthorization()`
- Implement role-based and policy-based authorization
- Secure endpoints by default, explicitly allow anonymous access

## Documentation & OpenAPI

### Swagger Configuration
```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

app.UseSwagger();
app.UseSwaggerUI();
```

### Endpoint Documentation
- Use `.WithName()` for operation IDs
- Add `.WithTags()` for grouping
- Include `.WithSummary()` and `.WithDescription()`
- Document response types with `.Produces<T>()`

## Performance & Monitoring

### Health Checks
```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<AppDbContext>()
    .AddCheck<CustomHealthCheck>("custom");

app.MapHealthChecks("/health");
```

### Caching & Performance
- Implement response caching where appropriate
- Use output caching for expensive operations
- Add compression middleware
- Monitor with Application Insights or similar

## Testing Strategies

### Unit Testing
- Test endpoint handlers separately from routing.
- Use `WebApplicationFactory` for integration tests.

### Integration Testing
```csharp
var factory = new WebApplicationFactory<Program>();
var client = factory.CreateClient();
var response = await client.GetAsync("/api/items");
```

