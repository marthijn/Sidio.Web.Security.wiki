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
    MaxAge = 0,
    IncludeSubDomains = false,
    Preload = true,
});
```

# References
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security)