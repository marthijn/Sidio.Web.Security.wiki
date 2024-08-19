The HTTP X-XSS-Protection response header was a feature of Internet Explorer, Chrome and Safari that stopped pages from loading when they detected reflected cross-site scripting (XSS) attacks.

⚠️ This header is non-standard and is not on a standards track. Do not use it on production sites facing the web: it will not work for every user.

# Usage
## Header
Default usage (i.e. `1; mode=block`):
```csharp
app.UseXXssProtection();
```
With options:
```csharp
app.UseXXssProtection(new XXssProtectionHeaderOptions
{
    Enabled = true,
    Block = true,
});
```

```csharp
app.UseXXssProtection(new XXssProtectionHeaderOptions
{
    Enabled = true,
    ReportUri = "/Home/Report",
});
```

# References
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-XSS-Protection)