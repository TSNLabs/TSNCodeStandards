# Coding Style Guidelines - C#

## Table of Contents
- [Naming Conventions](#naming-conventions)
- [Code Structure](#code-structure)
- [Properties & Methods](#properties--methods)
- [Collections & LINQ](#collections--linq)
- [Null Handling](#null-handling)
- [Pattern Matching](#pattern-matching)
- [Async/Await](#asyncawait)
- [Error Handling](#error-handling)
- [Best Practices](#best-practices)
- [Resources](#resources)

---

## Naming Conventions

### PascalCase
- Classes, interfaces, structs, enums
- Methods, properties, events
- Namespaces

```csharp
public class UserProfile { }
public interface IUserRepository { }
public enum UserRole { }

public void ProcessData() { }
public string FirstName { get; set; }
```

### camelCase
- Private fields (with underscore prefix)
- Local variables
- Method parameters

```csharp
private readonly string _connectionString;
private int _retryCount;

public void ProcessUser(string userName, int userId)
{
    var processedData = Transform(userName);
}
```

### Special Cases
- **Interfaces:** Prefix with 'I'
```csharp
public interface IUserService { }
public interface IRepository<T> { }
```

- **Async methods:** Suffix with 'Async'
```csharp
public async Task<User> GetUserAsync(int id) { }
public async Task SaveChangesAsync() { }
```

---

## Code Structure

### Indentation
- **4 spaces** for indentation (no tabs)
- **Allman style** braces (opening brace on new line)

```csharp
public class Example
{
    public void Method()
    {
        if (condition)
        {
            // Code here
        }
    }
}
```

### File Organization
- One class per file (generally)
- File name matches class name
- Order: fields → constructors → properties → methods

```csharp
public class UserService
{
    // 1. Fields
    private readonly IUserRepository _repository;
    private readonly ILogger<UserService> _logger;
    
    // 2. Constructors
    public UserService(
        IUserRepository repository,
        ILogger<UserService> logger)
    {
        _repository = repository ?? throw new ArgumentNullException(nameof(repository));
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }
    
    // 3. Properties
    public int MaxRetryCount { get; set; } = 3;
    
    // 4. Methods
    public async Task<User> GetUserAsync(int id)
    {
        // Implementation
    }
}
```

### Line Length
- Keep lines to **100-120 characters**
- Break long statements logically

```csharp
var result = longMethodName(parameter1, parameter2)
    .Where(x => x.IsActive)
    .OrderBy(x => x.Name)
    .ToList();
```

---

## Properties & Methods

### Properties

#### Auto-properties
```csharp
public string Name { get; set; }
public int Age { get; private set; }
public string Id { get; init; }  // Init-only (C# 9+)
```

#### Expression-bodied Properties
```csharp
public string FullName => $"{FirstName} {LastName}";
public bool IsAdult => Age >= 18;
```

#### Property Validation
```csharp
private int _age;
public int Age
{
    get => _age;
    set
    {
        if (value < 0)
            throw new ArgumentException("Age cannot be negative");
        _age = value;
    }
}
```

### Methods

#### Expression-bodied Methods
```csharp
public int Add(int a, int b) => a + b;
public string GetDisplayName() => $"{FirstName} {LastName}";
```

#### Method Parameters
```csharp
// Optional parameters
public void ProcessData(string data, bool validate = true) { }

// Named parameters (at call site)
ProcessData(data: input, validate: false);

// out parameters
public bool TryGetUser(int id, out User user) { }

// ref parameters (use sparingly)
public void Increment(ref int value) => value++;
```

---

## Collections & LINQ

### LINQ Query Syntax vs Method Syntax

```csharp
// Method syntax (preferred)
var activeUsers = users
    .Where(u => u.IsActive)
    .OrderBy(u => u.Name)
    .Select(u => u.Name)
    .ToList();

// Query syntax (for complex queries)
var result = from user in users
             where user.IsActive
             orderby user.Name
             select user.Name;
```

### Collection Initialization

```csharp
var numbers = new List<int> { 1, 2, 3, 4, 5 };

var dictionary = new Dictionary<string, int>
{
    ["one"] = 1,
    ["two"] = 2,
    ["three"] = 3
};
```

### Foreach vs LINQ
- Use LINQ for transformations
- Use foreach for side effects

```csharp
// ✅ Good - transformation
var names = users.Select(u => u.Name).ToList();

// ✅ Good - side effect
foreach (var user in users)
{
    user.LastLoginDate = DateTime.UtcNow;
    _repository.Update(user);
}
```

---

## Null Handling

### Nullable Reference Types (C# 8+)

Enable in project file:
```xml
<PropertyGroup>
    <Nullable>enable</Nullable>
</PropertyGroup>
```

Or in code:
```csharp
#nullable enable

public class UserService
{
    // Non-nullable
    public string Name { get; set; } = string.Empty;
    
    // Nullable
    public string? MiddleName { get; set; }
    
    public void ProcessUser(User? user)
    {
        if (user is null)
            return;
        
        // user is not null here
        Console.WriteLine(user.Name);
    }
}
```

### Null-conditional Operator

```csharp
// Safe navigation
var length = user?.Name?.Length;

// With default value
var firstName = user?.Profile?.FirstName ?? "Unknown";
```

### Null-coalescing Assignment

```csharp
_cache ??= new Dictionary<string, object>();
```

---

## Pattern Matching

### Type Patterns

```csharp
if (obj is string str)
{
    Console.WriteLine(str.ToUpper());
}

// Switch expressions (C# 8+)
var result = obj switch
{
    string s => s.ToUpper(),
    int i => i.ToString(),
    null => "null",
    _ => "unknown"
};
```

### Property Patterns

```csharp
public decimal GetDiscount(User user) => user switch
{
    { IsVip: true, OrderCount: > 10 } => 0.20m,
    { IsVip: true } => 0.15m,
    { OrderCount: > 5 } => 0.10m,
    _ => 0m
};
```

---

## Async/Await

### Guidelines
- Use **async/await** for I/O operations
- Suffix async methods with **'Async'**
- Return **Task** or **Task<T>**
- Avoid **async void** except for event handlers

```csharp
public async Task<List<User>> GetActiveUsersAsync()
{
    var users = await _repository.GetAllAsync();
    return users.Where(u => u.IsActive).ToList();
}

// ❌ Avoid - use Task instead
private async void LoadData()
{
    try
    {
        await FetchDataAsync();
    }
    catch (Exception ex)
    {
        // Error handling
    }
}
```

### ConfigureAwait

```csharp
// In library code
var result = await SomeOperationAsync().ConfigureAwait(false);
```

---

## Error Handling

### Try-Catch

```csharp
public async Task<User> GetUserAsync(int id)
{
    try
    {
        var user = await _repository.GetByIdAsync(id);
        if (user == null)
            throw new NotFoundException($"User with ID {id} not found");
        
        return user;
    }
    catch (DbException ex)
    {
        _logger.LogError(ex, "Database error fetching user {UserId}", id);
        throw new DataAccessException("Failed to retrieve user", ex);
    }
}
```

### Custom Exceptions

```csharp
public class NotFoundException : Exception
{
    public NotFoundException(string message)
        : base(message) { }
    
    public NotFoundException(string message, Exception innerException)
        : base(message, innerException) { }
}
```

---

## Best Practices

### 1. Dependency Injection

```csharp
public interface IUserService
{
    Task<User> GetUserAsync(int id);
}

public class UserService : IUserService
{
    private readonly IUserRepository _repository;
    private readonly ILogger<UserService> _logger;
    
    public UserService(
        IUserRepository repository,
        ILogger<UserService> logger)
    {
        _repository = repository;
        _logger = logger;
    }
    
    public async Task<User> GetUserAsync(int id)
    {
        _logger.LogInformation("Fetching user {UserId}", id);
        return await _repository.GetByIdAsync(id);
    }
}
```

### 2. Records (C# 9+)

For immutable data objects:

```csharp
// Basic record
public record User(int Id, string Name, string Email);

// With methods
public record User(int Id, string Name, string Email)
{
    public string DisplayName => $"{Name} ({Email})";
}

// With inheritance
public record Person(string Name);
public record Employee(string Name, int EmployeeId) : Person(Name);
```

### 3. XML Documentation

```csharp
/// <summary>
/// Retrieves a user by their unique identifier.
/// </summary>
/// <param name="id">The unique identifier of the user.</param>
/// <returns>
/// A task that represents the asynchronous operation.
/// The task result contains the user, or null if not found.
/// </returns>
/// <exception cref="NotFoundException">
/// Thrown when the user is not found.
/// </exception>
public async Task<User> GetUserAsync(int id)
{
    // Implementation
}
```

### 4. String Interpolation

```csharp
// Preferred
var message = $"Hello, {userName}!";
var formatted = $"Total: {total:C2}";

// Verbatim interpolated strings
var path = $@"C:\Users\{userName}\Documents";

// Raw string literals (C# 11+)
var json = """
    {
        "name": "John",
        "age": 30
    }
    """;
```

### 5. Code Organization
- Keep methods small (< 30 lines ideal)
- Single Responsibility Principle
- Use meaningful names
- Avoid deep nesting (max 3 levels)

### 6. Testing
- Write unit tests for business logic
- Use descriptive test names
- Follow AAA pattern (Arrange, Act, Assert)

```csharp
[Fact]
public async Task GetUserAsync_WithValidId_ReturnsUser()
{
    // Arrange
    var userId = 1;
    var expectedUser = new User { Id = userId, Name = "John" };
    _repository.Setup(r => r.GetByIdAsync(userId))
        .ReturnsAsync(expectedUser);
    
    // Act
    var result = await _service.GetUserAsync(userId);
    
    // Assert
    Assert.NotNull(result);
    Assert.Equal(userId, result.Id);
}
```

### 7. Performance
- Avoid LINQ to Objects for large datasets
- Use async/await for I/O
- Profile before optimizing

### 8. Security
- Validate all inputs
- Use parameterized queries
- Never store secrets in code
- Use environment variables
- Apply principle of least privilege

---

## Resources

### Official Documentation
- [Microsoft C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- [.NET Framework Design Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/)
- [C# Language Features](https://docs.microsoft.com/en-us/dotnet/csharp/)

### Tools & Analyzers
- [StyleCop Analyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers)
- [Roslyn Analyzers](https://github.com/dotnet/roslyn-analyzers)
- [SonarAnalyzer for C#](https://github.com/SonarSource/sonar-dotnet)

### Style Guides
- [Microsoft Design Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/)
- [Google C# Style Guide](https://google.github.io/styleguide/csharp-style.html)

---

*Last Updated: November 24, 2025*
