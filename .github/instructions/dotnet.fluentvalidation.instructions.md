---
description: 'Formal coding rules for FluentValidation validators in the Filini2 project.'
applyTo: "**/*.cs"
---

# FluentValidation Validator Instructions

## Mandatory Base Class Selection

Never extend `AbstractValidator<T>` directly. Always select from the project's base hierarchy:

| Scenario | Base Class |
|---|---|
| No authentication needed (e.g., login input) | `StringSanitizerValidator<T>` |
| Authenticated user required, no role restriction | `BaseAuthenticatedValidator<T>` |
| Validated user must hold a specific role | `BasedRolesValidator<T>` |
| Validates a `QueryRequest<T>` | `QueryRequestValidator<T>` |
| Validates a `QueryRequest<T>` with tenant scope | `TenantQueryRequestValidator<T>` |

```csharp
// CORRECT
public class CreateCommessaValidator : BaseAuthenticatedValidator<CreateCommessaRequest> { }

// WRONG - never do this
public class CreateCommessaValidator : AbstractValidator<CreateCommessaRequest> { }
```


## Constructor Signature

Every validator constructor must:
1. Accept `Context ctx` as the last parameter.
2. Store it in a private `readonly` field named `_ctx`.
3. Pass the current user principal (`ICommonIdentifier`) to `base(...)` where the base class requires it.

```csharp
public class UpdateTeamValidator : BaseAuthenticatedValidator<UpdateTeamRequest>
{
    private readonly Context _ctx;

    /// <summary>
    /// Initializes a new instance of the <see cref="UpdateTeamValidator"/> class.
    /// </summary>
    /// <param name="user">The current authenticated user.</param>
    /// <param name="ctx">The database context.</param>
    public UpdateTeamValidator(FiliniPrincipal user, Context ctx) : base(user)
    {
        _ctx = ctx;
        // rules here
    }
}
```


## Error Message Constants

Every validator file must define its error messages as `public static string` constants at the top of the class:

```csharp
public class CreateCommessaValidator : BaseAuthenticatedValidator<CreateCommessaRequest>
{
    // Error message constants
    public static string ERR_NAME_REQUIRED = "Il nome della commessa è obbligatorio.";
    public static string ERR_NAME_DUPLICATE = "Esiste già una commessa con questo nome.";
    public static string ERR_INVALID_STATUS = "Lo stato specificato non è valido.";
```

Rules for error message constants:
- Name in `SCREAMING_SNAKE_CASE` prefixed with `ERR_`.
- Message text must end with a period `.`.
- Messages are written in Italian (the domain language).
- Do not inline string literals in `.WithMessage()` — always reference a constant.

```csharp
// CORRECT
.WithMessage(ERR_NAME_REQUIRED);

// WRONG
.WithMessage("Il nome è obbligatorio.");
```


## String Comparison Rules

For uniqueness and case-insensitive comparisons in `RuleFor` predicates:
- Always call `.Trim()` before comparison.
- For uniqueness checks against the database, always compare using `.ToUpper()` or `.ToUpperInvariant()`.

```csharp
RuleFor(x => x.Name)
    .NotEmpty().WithMessage(ERR_NAME_REQUIRED)
    .MustAsync(async (name, token) =>
    {
        var trimmed = name.Trim().ToUpperInvariant();
        return !await _ctx.Commesse
            .AnyAsync(c => c.Name.ToUpper() == trimmed, token);
    }).WithMessage(ERR_NAME_DUPLICATE);
```


## Async Database Rules

Always use `MustAsync` with `AnyAsync` (or `FindAsync`) for database-backed rules.

### Existence check (single entity by ID):
```csharp
RuleFor(x => x.TeamId)
    .NotEmpty().WithMessage(ERR_TEAM_REQUIRED)
    .MustAsync(async (id, token) =>
        await _ctx.Teams.FindAsync([id], token) is not null)
    .WithMessage(ERR_TEAM_NOT_FOUND);
```

### Uniqueness check (field-level):
```csharp
RuleFor(x => x.Code)
    .NotEmpty()
    .MustAsync(async (code, token) =>
        !await _ctx.Items.AnyAsync(i => i.Code.ToUpper() == code.Trim().ToUpper(), token))
    .WithMessage(ERR_CODE_DUPLICATE);
```

### Multi-field cross-property uniqueness:
Use `RuleFor(x => x)` (whole object rule) and `.WithName(nameof(Property))` to associate the error with the correct property:

```csharp
RuleFor(x => x)
    .MustAsync(async (req, token) =>
    {
        var name = req.Name.Trim().ToUpperInvariant();
        return !await _ctx.Teams.AnyAsync(
            t => t.TenantId == req.TenantId && t.Name.ToUpper() == name, token);
    })
    .WithMessage(ERR_NAME_DUPLICATE)
    .WithName(nameof(CreateTeamRequest.Name));
```


## CascadeMode Rules

Set `CascadeMode` at rule level using `.Cascade(CascadeMode.Stop)` when subsequent rules would fail or perform unnecessary DB calls if the preceding rule fails (e.g., a `FindAsync` after a `NotEmpty`).

```csharp
RuleFor(x => x.CommessaId)
    .NotEmpty().WithMessage(ERR_COMMESSA_REQUIRED)
    .Cascade(CascadeMode.Stop)
    .MustAsync(async (id, token) =>
        await _ctx.Commesse.FindAsync([id], token) is not null)
    .WithMessage(ERR_COMMESSA_NOT_FOUND);
```

Use `ClassLevelCascadeMode = CascadeMode.Stop` only for validators where ALL rules should stop on first failure (uncommon — prefer per-rule cascade).


## Dependent Rules

When a child rule should only execute if a parent field is valid, use `.DependentRules()`:

```csharp
RuleFor(x => x.ParentId)
    .NotEmpty()
    .Cascade(CascadeMode.Stop)
    .MustAsync(async (id, token) =>
        await _ctx.Parents.FindAsync([id], token) is not null)
    .WithMessage(ERR_PARENT_NOT_FOUND)
    .DependentRules(() =>
    {
        RuleFor(x => x.ChildName)
            .NotEmpty().WithMessage(ERR_CHILD_NAME_REQUIRED)
            .MustAsync(async (req, name, token) => { /* ... */ })
            .WithMessage(ERR_CHILD_DUPLICATE);
    });
```


## CustomAsync for Complex Block Validation

Use `.CustomAsync()` when a single validation block must issue multiple errors or validate multiple conditions atomically:

```csharp
RuleFor(x => x)
    .CustomAsync(async (req, ctx, token) =>
    {
        var entity = await _ctx.Items
            .AsNoTracking()
            .FirstOrDefaultAsync(i => i.Id == req.Id, token);

        if (entity is null)
        {
            ctx.AddFailure(nameof(req.Id), ERR_NOT_FOUND);
            return;
        }

        if (entity.TenantId != req.TenantId)
        {
            ctx.AddFailure(nameof(req.TenantId), ERR_TENANT_MISMATCH);
        }
    });
```


## Include — Reusing Validators

Use `.Include()` to compose validators without duplication when an inner record is also independently validated:

```csharp
public class CreateJobActionValidator : BaseAuthenticatedValidator<CreateJobActionRequest>
{
    public CreateJobActionValidator(FiliniPrincipal user, Context ctx,
        CreateJobActionItemValidator itemValidator) : base(user)
    {
        _ctx = ctx;
        Include(itemValidator);
        // additional rules for the outer request
    }
}
```


## RuleForEach — Collection Rules

Use `RuleForEach` for collections. Always include a `.Cascade(CascadeMode.Stop)` on elements that reference the DB:

```csharp
RuleForEach(x => x.Members)
    .ChildRules(member =>
    {
        member.RuleFor(m => m.UserId)
            .NotEmpty()
            .Cascade(CascadeMode.Stop)
            .MustAsync(async (id, token) =>
                await _ctx.Users.FindAsync([id], token) is not null)
            .WithMessage(ERR_USER_NOT_FOUND);
    });
```


## Entity Caching Pattern

When a validator must access the same entity in multiple rules (e.g., both to verify existence and check a property), cache it in the constructor or use a private nullable field populated via `CustomAsync`:

```csharp
public class UpdateCommessaValidator : BaseAuthenticatedValidator<UpdateCommessaRequest>
{
    private readonly Context _ctx;
    private Commessa? _commessa;

    public UpdateCommessaValidator(FiliniPrincipal user, Context ctx) : base(user)
    {
        _ctx = ctx;

        RuleFor(x => x.Id)
            .NotEmpty()
            .Cascade(CascadeMode.Stop)
            .CustomAsync(async (id, ctx2, token) =>
            {
                _commessa = await _ctx.Commesse.FindAsync([id], token);
                if (_commessa is null)
                {
                    ctx2.AddFailure(nameof(UpdateCommessaRequest.Id), ERR_NOT_FOUND);
                }
            });

        RuleFor(x => x.Name)
            .NotEmpty().WithMessage(ERR_NAME_REQUIRED)
            .When(_ => _commessa is not null);
    }
}
```


## Role-Conditional Rules

Use `.When()` with `User.IsInRole(...)` or similar principal checks to conditionally enforce rules based on the authenticated user's role:

```csharp
RuleFor(x => x.BudgetOverride)
    .InclusiveBetween(0, 1_000_000)
    .WithMessage(ERR_BUDGET_RANGE)
    .When(_ => User.IsInRole(RoleConstants.ADMIN));
```


## Dependency Injection Registration

All validators must be registered in `ServiceRegistration.cs` as `Scoped`. Never use `AddValidatorsFromAssemblyContaining`.

| Pattern | Scenario | Registration |
|---|---|---|
| A | No DB, no user | `services.AddScoped<LoginRequestValidator>();` |
| B | Authenticated user required | Factory resolving `FiliniPrincipal` via `IHttpContextAccessor` + `Context` |
| C | User + child validator | Factory resolving user, `Context`, and pre-registered child validator |

```csharp
// Pattern B
services.AddScoped<CreateCommessaValidator>(sp =>
{
    var user = sp.GetRequiredService<IHttpContextAccessor>().HttpContext!.GetFiliniPrincipal();
    var ctx = sp.GetRequiredService<Context>();
    return new CreateCommessaValidator(user, ctx);
});
```

Always register child validators before parent validators.


## ValidationResultFlow Usage in Services

In service methods that call a validator, always use `ValidationResultFlow.Init()` pattern and return a tuple:

```csharp
public async Task<(ValidationResultFlow Validation, CommessaDto? Item)> CreateAsync(
    CreateCommessaRequest request)
{
    _logger.LogTrace("{Method} started - Request: '{@Request}'",
        nameof(CreateAsync), request);

    var validationResult = await _validator.ValidateAsync(request);
    var validation = ValidationResultFlow.Init(validationResult);

    if (!validation.IsValid)
    {
        _logger.LogWarning("{Method} validation failed: '{@Errors}'",
            nameof(CreateAsync), validation.Errors);
        return (validation, null);
    }

    // proceed with creation
}
```

Rules:
- Never return raw `ValidationResult` from a service method.
- Always log a `Warning` when `!validation.IsValid`.
- Return `(validation, null)` on failure; `(validation, dto)` on success.


## XML Documentation

Every validator class must have an XML `<summary>` documentation comment:

```csharp
/// <summary>
/// Validates a <see cref="CreateCommessaRequest"/> for creating a new Commessa.
/// </summary>
public class CreateCommessaValidator : BaseAuthenticatedValidator<CreateCommessaRequest>
```


## XSS Sanitization

When validating free-text string inputs (names, descriptions, notes):
- Use the `WithNoScripts()` extension from `PH.FluentValidationExtensions`.

```csharp
RuleFor(x => x.Description)
    .NotEmpty().WithMessage(ERR_DESCRIPTION_REQUIRED)
    .WithNoScripts().WithMessage(ERR_DESCRIPTION_SCRIPTS);
```

Add `ERR_*_SCRIPTS` constant for the XSS violation message as with all other error messages.


## File Organization

- Place each validator in its own file named `{Entity}Validator.cs` or `{Request}Validator.cs`.
- Organize validators under `Filini2.Services.Components/Validators/{Domain}/`.
- One validator class per file.
- The file name must match the class name exactly.
