The HTTP Strict-Transport-Security response header (often abbreviated as HSTS) informs browsers that the site 
should only be accessed using HTTPS, and that any future attempts to access it using HTTP should 
automatically be converted to HTTPS.

# Usage
Default usage (i.e. `max-age` set to two years, and include subdomains):
```csharp
app.UseStrictTransportSecurity();
```

With options:
```csharp
app.UseStrictTransportSecurity(new StrictTransportSecurityHeaderOptions
{
    // MaxAge set to 0 will immediately expire the header, might be handy for testing.
    // It is not recommended for production.
    MaxAge = 0,
    IncludeSubDomains = false,
    Preload = true,
});
```

## Localhost requests
By default, the HSTS header is not appended for localhost requests. However, when the [testing](Testing) library
is used and the header is not found, the test wil fail. To enable HSTS for localhost requests, use:
```csharp
app.UseStrictTransportSecurity(new StrictTransportSecurityHeaderOptions
{
    DisableForLocalhostRequests = false,
});
```

# Alternatives
ASP.NET Core has built-in support for HSTS. The following code can be used to enable HSTS:
```csharp
app.UseHsts();
```
A configuration can be provided by registering the `HstsOptions` class. Note the default settings are different from
the default settings in this library. By default, the `max-age` is set to 30 days, while this library sets it to 
two years (which is recommended).

For more information, see: [UseHsts](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.hstsbuilderextensions.usehsts?view=aspnetcore-8.0).

# References
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security)