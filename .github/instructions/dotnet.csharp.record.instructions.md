---
description: Instructions for generating C# records following the project's established patterns
applyTo: '**/*.cs'
---

# C# Record Generation Instructions

## Record Pattern Guidelines

When generating C# records, follow these established patterns from the Prada .NET 9.0 application:

### DTO Record Structure

Generate records following the pattern:
- Use `record` keyword for defining DTOs.
- Define all properties with `init` accessors.
- Include an empty constructor.
- Include a secondary constructor that accepts parameters for all public properties.
- Include XML documentation comments for the record and its properties.
- Include a deconstructor if applicable.

Example:
```csharp
/// <summary>
/// Represents a user data transfer object.
/// </summary>
public record UserDto
{
    /// <summary>
    /// Gets the user identifier.
    /// </summary>
    public string Id { get; init; }

    /// <summary>
    /// Gets the user name.
    /// </summary>
    public string Name { get; init; }

    /// <summary>
    /// Gets the user email address.
    /// </summary>
    public string Email { get; init; }

    /// <summary>
    /// Initializes a new instance of the <see cref="UserDto"/> record.
    /// </summary>
    public UserDto() : this(string.Empty, string.Empty, string.Empty) { }

    /// <summary>
    /// Initializes a new instance of the <see cref="UserDto"/> record with specified values.
    /// </summary>
    /// <param name="id">The user identifier.</param>
    /// <param name="name">The user name.</param>
    /// <param name="email">The user email address.</param>
    public UserDto(string id, string name, string email)
    {
        Id = id;
        Name = name;
        Email = email;
    }

    /// <summary>
    /// Deconstructs the record into its component values.
    /// </summary>
    /// <param name="id">The user identifier.</param>
    /// <param name="name">The user name.</param>
    /// <param name="email">The user email address.</param>
    public void Deconstruct(out string id, out string name, out string email)
    {
        id = Id;
        name = Name;
        email = Email;
    }
}

```
### Immutability
- Ensure all properties are immutable by using `init` accessors.
- Avoid using `set` accessors in records.
### Naming Conventions
- Use PascalCase for record names and property names.   
- Suffix DTO records with `Dto` (e.g., `UserDto`, `ProductDto`) or `Request` and `Response`.

### Documentation
- Include XML documentation comments for all public properties.

### File Organization
- Place each record in its own file named after the record (e.g., `UserDto.cs`).
- Organize records in appropriate folders based on their functionality (e.g., `Dtos`, `Requests`, `Responses`). 
### Usage Contexts
- Use records for data transfer objects (DTOs), request models, and response models.
- Avoid using records for entities that require behavior or mutable state.
