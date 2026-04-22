---
description: 'Project coding standards for C#.'
applyTo: "**/*.cs"
---
# Project coding standards for C#
- Follow the C# coding conventions.
- Always prioritize readability and clarity.
- Write clear and concise comments for each method or property.
- Ensure methods have descriptive names and include XML documentation comments.
- Always use braces `{}` for control statements, even for single-line statements.
- Always use English for naming conventions, documentation, comments and code examples.
- Maintain proper indentation (use 4 spaces for each level of indentation).
- Do not suggest non-existent Names, Fields, Properties, Methods: always check before making a suggestion.
- Use `var` for local variable declarations when the type is obvious from the right side of the assignment.
- Use explicit types when the type is not obvious.
- prefer `string.Empty` over `""` for initializing strings.
- Use expression-bodied members for simple property getters and methods.
- Use `switch` expressions for complex conditional logic when appropriate.
- Use pattern matching for type checks and casts.
- Use `null`-conditional operators (`?.`) to avoid null reference exceptions.
- Use `string interpolation` for constructing strings instead of concatenation.
- Prefer user array instead of `List<T>` for fixed-size collections.
- Use `readonly` modifier for fields that are not intended to be modified after construction.
- Prefer `private` or `internal` access modifier for class members unless wider accessibility is required.
- Prefer use of `record` types for immutable data structures instead of classes.
- Use `nameof` operator instead of hardcoding strings for member names.
- Use `async` and `await` for asynchronous programming.
- Use `using` statements to ensure proper disposal of resources.
- Follow SOLID principles for object-oriented design.
- Use LINQ for collections and data manipulation.
- Avoid magic numbers: use named constants or enums instead.
- Ensure logging is meaningful and not excessive, use `ILogger<T>`.
- Prefer `foreach` loops over `for` loops when iterating through collections.
- Prefer use of `record` types for immutable data structures: always use `init` properties, empty constructor and a secondo constructor with all public properties.
- Use `Task` and `Task<T>` for asynchronous methods.
- Avoid use of Moq in Unit Tests: inject real instances of dependencies instead (always prefer real implementations over mocks; Always look for Dependency Injection maps that you can use or replicate.).
- Always use xUnit for unit tests.
- Services: define as interface prefixed with `I` and suffixed with `Service` (e.g., `IOrderService`).
- Components: concrete service implementation suffixed with `Service` (e.g., `OrderService`).



