# Corp.Lib.Security.Permissions

A .NET library for accessing user security information, authentication, and authorization in Voyager applications. This library provides seamless integration with Windows Authentication and the Corp.API.Security.Permissions API to manage user permissions, roles, functions, and access control.

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Getting Started](#getting-started)
  - [ASP.NET Core Web Applications](#aspnet-core-web-applications)
  - [Console and Windows Applications](#console-and-windows-applications)
- [Usage](#usage)
  - [Retrieving the Logged-In User](#retrieving-the-logged-in-user)
  - [Retrieving Claims by User](#retrieving-claims-by-user)
  - [Session Extensions](#session-extensions)
  - [Authorization Filters](#authorization-filters)
  - [User Service](#user-service)
  - [Login Service](#login-service)
- [API Reference](#api-reference)
- [Dependencies](#dependencies)
- [Troubleshooting](#troubleshooting)

## Features

- **Windows Authentication Integration**: Built-in support for Windows Integrated Authentication using the Negotiate authentication scheme.
- **Session Management**: Automatic session initialization with logged-in user information.
- **Role-Based Authorization**: Filter attributes for authorizing access based on user roles.
- **Function-Based Authorization**: Filter attributes for authorizing access based on user functions.
- **User Services**: Comprehensive services for retrieving user information, roles, organizations, tiers, and functions.
- **Screen Access Control**: Check user access permissions for specific screens.
- **Claim Tier Access**: Validate user access to specific claims based on tier permissions.
- **Claims Retrieval**: Retrieve claims associated with a user.
- **Tier Access Authorization**: Filter attribute for authorizing access based on claim tier permissions.
- **Login Tracking**: Track and manage failed login attempts.

## Requirements

- .NET 10.0 or later
- ASP.NET Core (for web applications)
- Access to Corp.API.Security.Permissions API
- Valid SSL certificate for API communication

## Installation

Install the NuGet package:

```bash
dotnet add package Corp.Lib.Security.Permissions
```

Or via the Package Manager Console:

```powershell
Install-Package Corp.Lib.Security.Permissions
```

## Configuration

### Required Configuration Settings

The library requires the following configuration values to be set in your `appsettings.json`:

#### Option 1: Certificate Thumbprint (Recommended)

```json
{
  "TargetedVoyagerInstance": "YourInstanceName",
  "TargetedVoyagerEnvironment": "DEV",
  "YourInstanceName.DEV.SecurityApiUrl": "https://your-security-api-url.com",
  "YourInstanceName.DEV.SecurityApiCertificateThumbprint": "ABC123DEF456..."
}
```

#### Option 2: Certificate Path and Password

```json
{
  "TargetedVoyagerInstance": "YourInstanceName",
  "TargetedVoyagerEnvironment": "DEV",
  "YourInstanceName.DEV.SecurityApiUrl": "https://your-security-api-url.com",
  "YourInstanceName.DEV.SecurityApiCertificatePath": "C:\\path\\to\\certificate.pfx",
  "YourInstanceName.DEV.SecurityApiPassword": "EncryptedPasswordUsingCorpLibCryptography"
}
```

> **Note:** Either the certificate thumbprint **or** the certificate path and password must be provided. If both are present, the thumbprint takes precedence.

### Configuration Parameters

| Parameter | Description |
|-----------|-------------|
| `TargetedVoyagerInstance` | The name of your Voyager instance |
| `TargetedVoyagerEnvironment` | The target environment (e.g., DEV, QA, PROD) |
| `{Instance}.{Environment}.SecurityApiUrl` | The base URL for the Security Permissions API |
| `{Instance}.{Environment}.SecurityApiCertificateThumbprint` | Thumbprint of the SSL certificate installed on the machine (alternative to path and password) |
| `{Instance}.{Environment}.SecurityApiCertificatePath` | Path to the SSL certificate file (.pfx) (required if thumbprint is not provided) |
| `{Instance}.{Environment}.SecurityApiPassword` | AES-encrypted password for the SSL certificate (encrypted using `Corp.Lib.Cryptography.Aes`; required if thumbprint is not provided) |

### Environment Variables (Console/Windows Applications)

For non-web applications, set the following environment variables:

- `{Instance}.{Environment}.SecurityApiUrl`
- `{Instance}.{Environment}.SecurityApiCertificateThumbprint` (option 1)
- `{Instance}.{Environment}.SecurityApiCertificatePath` (option 2)
- `{Instance}.{Environment}.SecurityApiPassword` (required with option 2)

## Getting Started

### ASP.NET Core Web Applications

#### 1. Configure Services in `Program.cs`

```csharp
using Corp.Lib.Security.Permissions.Extensions;

var builder = WebApplication.CreateBuilder(args);

// Add security permissions library (includes Windows Authentication)
builder.AddSecurityPermissionsLibrary();

// Add session support (required for session-based user storage)
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(options =>
{
    options.IdleTimeout = TimeSpan.FromMinutes(30);
    options.Cookie.HttpOnly = true;
    options.Cookie.IsEssential = true;
});

var app = builder.Build();

// Enable session before security middleware
app.UseSession();

// Enable Windows Authentication and Authorization
app.UseSecurityPermissionsLibrary();

// Initialize session with logged-in user (optional but recommended)
app.UseInitializeSessionWithLoggedInUser();

app.MapRazorPages();
app.Run();
```

#### 2. Access User Information in Razor Pages

```csharp
using Corp.Lib.Security.Permissions.Extensions;
using Corp.Obj.Security;
using Microsoft.AspNetCore.Mvc.RazorPages;

public class IndexModel : PageModel
{
    public User? CurrentUser { get; private set; }

    public void OnGet()
    {
        // Get the logged-in user from session
        CurrentUser = HttpContext.Session.GetLoggedInUser();
        
        if (CurrentUser != null)
        {
            // Access user properties
            var userName = CurrentUser.UserName;
            var roles = CurrentUser.Roles;
            var functions = CurrentUser.Functions;
        }
    }
}
```

### Console and Windows Applications

```csharp
using Corp.Lib.Security.Permissions.Extensions;
using Corp.Lib.Security.Permissions.Services.Interfaces;
using Microsoft.Extensions.DependencyInjection;

// Create service collection
var services = new ServiceCollection();

// Add security permissions library
services.AddSecurityPermissionsLibrary();

// Build service provider
var serviceProvider = services.BuildServiceProvider();

// Resolve and use the user service
var userService = serviceProvider.GetRequiredService<IUserService>();
var user = await userService.GetLoggedInUserAsync();

if (user != null)
{
    Console.WriteLine($"Welcome, {user.FirstName} {user.LastName}!");
}
```

## Usage

### Retrieving the Logged-In User

#### From Session (Web Applications)

```csharp
using Corp.Lib.Security.Permissions.Extensions;

// In a Razor Page or Controller
var user = HttpContext.Session.GetLoggedInUser();
```

#### Using IUserService

```csharp
public class MyService
{
    private readonly IUserService _userService;

    public MyService(IUserService userService)
    {
        _userService = userService;
    }

    public async Task DoSomethingAsync()
    {
        // Get currently logged-in user
        var user = await _userService.GetLoggedInUserAsync();

        // Or get a specific user by username
        var specificUser = await _userService.GetUserByUserNameAsync("DOMAIN\\username");

        // Get basic user info (excludes Orgs, Tiers, Functions)
        var basicUser = await _userService.GetBasicUserByUserNameAsync("DOMAIN\\username");

        // Get claims for a user
        var claims = await _userService.GetClaimsByUserIdAsync(user!.UserId);
    }
}
```

### Retrieving Claims by User

```csharp
var claims = await _userService.GetClaimsByUserIdAsync(userId);

foreach (var claim in claims)
{
    Console.WriteLine($"Claim ID: {claim.ClaimId}, FH Claim Number: {claim.FhClaimNumber}");
}
```

### Session Extensions

The library provides extension methods for `ISession`:

```csharp
using Corp.Lib.Security.Permissions.Extensions;

// Get the logged-in user
User? user = HttpContext.Session.GetLoggedInUser();

// Check if session is initialized
bool isInitialized = HttpContext.Session.IsSessionInitialized();

// Store custom objects in session
HttpContext.Session.SetObject("MyKey", myObject);

// Retrieve custom objects from session
var myObject = HttpContext.Session.GetObject<MyClass>("MyKey");
```

### Authorization Filters

#### Role-Based Authorization

Use `RolesAuthorizationFilter` to restrict access based on user roles:

```csharp
using Corp.Lib.Security.Permissions.Filters;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

public class AdminPageModel : PageModel
{
    [RolesAuthorizationFilter(["Admin", "SuperUser"])]
    public IActionResult OnGet()
    {
        // Only users with "Admin" or "SuperUser" role can access this
        return Page();
    }
}
```

#### Function-Based Authorization

Use `FunctionsAuthorizationFilter` to restrict access based on user functions:

```csharp
using Corp.Lib.Security.Permissions.Filters;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

public class ReportPageModel : PageModel
{
    [FunctionsAuthorizationFilter(["ViewReports", "ExportData"])]
    public IActionResult OnGet()
    {
        // Only users with "ViewReports" or "ExportData" function can access this
        return Page();
    }
}
```

#### Tier Access Authorization

Use `TierAccessAuthorizationFilter` to restrict access based on the user's claim tier permissions. The filter reads the claim number from a request parameter and verifies the user has tier access to that claim:

```csharp
using Corp.Lib.Security.Permissions.Filters;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;

public class ClaimDetailModel : PageModel
{
    // "claimNumber" is the name of the action/query parameter containing the claim number
    [TierAccessAuthorizationFilter("claimNumber")]
    public IActionResult OnGet(string claimNumber)
    {
        // Only users with tier access to this claim can access this page
        return Page();
    }
}
```

The optional `isNullOrEmptyAuthorized` parameter (default `false`) controls behavior when the claim number is missing or empty. Set to `true` to allow access when no claim number is provided:

```csharp
[TierAccessAuthorizationFilter("claimNumber", isNullOrEmptyAuthorized: true)]
public IActionResult OnGet(string? claimNumber)
{
    // Access is allowed even if claimNumber is null or empty
    return Page();
}
```

### User Service

The `IUserService` interface provides methods for user operations:

```csharp
public interface IUserService
{
    // Get the currently logged-in user (full details)
    Task<User?> GetLoggedInUserAsync();

    // Get a user by Active Directory username (full details)
    Task<User?> GetUserByUserNameAsync(string userName);

    // Get basic user info (excludes Orgs, Tiers, Functions)
    Task<User?> GetBasicUserByUserNameAsync(string userName);

    // Check screen access permissions
    Task<ScreenAccess?> GetScreenAccessByUserIdAndDwIdAsync(string userId, string dwId);

    // Check claim tier access
    Task<ClaimTierAccess?> GetClaimTierAccessByUserIdAndClaimNumberAsync(string userId, string claimNumber);

    // Get claims for a user
    Task<List<Claim>> GetClaimsByUserIdAsync(string userId);
}
```

### Login Service

The `ILoginService` interface provides login-related operations:

```csharp
public interface ILoginService
{
    // Record a failed login attempt
    Task<SetFailedLoginAttemptResponse?> SetFailedLoginAttemptAsync(string userName);
}
```

## API Reference

### User Entity Properties

| Property | Type | Description |
|----------|------|-------------|
| `UserId` | `string` | Unique user identifier |
| `UserName` | `string` | Active Directory username |
| `FirstName` | `string` | User's first name |
| `LastName` | `string` | User's last name |
| `Email` | `string` | User's email address |
| `Active` | `bool` | Whether the user is active |
| `ActiveDirectoryId` | `string` | Active Directory identifier |
| `UpdateDateTime` | `DateTime` | Last update timestamp |
| `UpdateUser` | `string` | User who last updated the record |
| `Roles` | `List<Role>` | User's assigned roles |
| `Orgs` | `List<Org>` | User's assigned organizations |
| `Tiers` | `List<Tier>` | User's assigned tiers |
| `Functions` | `List<Function>` | User's assigned functions |
| `AdGroups` | `List<string>` | User's Active Directory groups |

### Claim Entity Properties

| Property | Type | DB Column | Description |
|----------|------|-----------|-------------|
| `FhClaimNumber` | `string` | `fh_claim_num` | The FH claim number |
| `ClaimId` | `string` | `claim_id` | The unique claim identifier |

### Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `Constants.SessionLoggedInUserKey` | `"Session:LoggedInUser"` | Session key for the logged-in user |

## Dependencies

- **Corp.Lib.Cryptography** (v10.1.1) - For password decryption
- **Corp.Lib.Refit** (v10.1.5) - For API client generation
- **Corp.Obj.Security.Permissions** - Entity objects (bundled with package)
- **Microsoft.AspNetCore.Authentication.Negotiate** (v10.0.5) - Windows Authentication

## Troubleshooting

### Common Issues

#### ConfigurationErrorsException: Security library configuration error

**Cause**: Missing or invalid configuration values.

**Solution**: Ensure all required configuration values are present in `appsettings.json`:
- `TargetedVoyagerInstance`
- `TargetedVoyagerEnvironment`
- `{Instance}.{Environment}.SecurityApiUrl`
- Either `{Instance}.{Environment}.SecurityApiCertificateThumbprint`, or both `{Instance}.{Environment}.SecurityApiCertificatePath` and `{Instance}.{Environment}.SecurityApiPassword`

#### SecurityException: Voyager user object is null

**Cause**: The user could not be found in the security system.

**Solution**: Verify that:
1. The user exists in the Voyager security database
2. The Active Directory username is correct
3. Windows Integrated Authentication is properly configured

#### Session not available

**Cause**: Session middleware is not configured or called in the wrong order.

**Solution**: Ensure session is configured in `Program.cs`:
```csharp
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession();
// ...
app.UseSession();  // Must be called before UseSecurityPermissionsLibrary()
```

#### Certificate errors

**Cause**: Invalid or inaccessible SSL certificate.

**Solution**:
1. Verify the certificate path is correct
2. Ensure the application has read access to the certificate file
3. Verify the password is correctly encrypted using `Corp.Lib.Cryptography.Aes.Encrypt()`

### Logging

The library uses `Corp.Lib.Logging` for error logging. Check your application logs for detailed error messages with the prefix "Security library error."

## License

Copyright © Sedgwick 2026. All rights reserved.

## Author

Mathew Hamilton

## Version

10.2.0
