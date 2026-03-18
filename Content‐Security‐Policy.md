Content Security Policy (CSP) is an added layer of security that helps to detect and mitigate certain types 
of attacks, including Cross-Site Scripting (XSS) and data injection attacks. These attacks are used for everything
from data theft, to site defacement, to malware distribution.

# Usage
Register the services:
```csharp
builder
    .Services
    .AddContentSecurityPolicy();
```

Add the middleware:
```csharp
app.UseContentSecurityPolicy(
    (services, b) =>
    {
        // example directives:
        b.AddDefaultSrc(x => x
            .AllowSelf() // allows the origin from which the protected document is being served
            .AllowAll() // allows any host name or IP address to be loaded
            .AllowUrl("https://example.com") // allows a host name or IP address
            .AllowNone() // refers to the empty set
            .AllowData() // allows the data scheme
            .AllowUnsafeInline() // allows the use of inline resources
            .AllowHttps() // allows the https scheme
            );
        
        b.AddScriptSrc(x => x
            .AddNonce(services) // allows the use of a cryptographic nonce for (inline) scripts and/or styles
            );        

        // reporting instructions, see the Reporting API
        b.AddReportTo("csp-report");
    });
```
See the [CSP directives and source values on MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/Sources) for a complete list of options.

## Nonce
The `script-src` and `style-src` directives can be provided with a nonce. This nonce is a random value that is
generated for each request. The nonce is added to the script or style tag in the `nonce` attribute. First register
the tag helpers in the `_ViewImports.cshtml`:
```cshtml
@* add specific tag helper (recommended) *@
@addTagHelper Sidio.Web.Security.AspNetCore.Html.NonceTagHelper, Sidio.Web.Security.AspNetCore

@* add all tag helpers *@
@addTagHelper *, Sidio.Web.Security.AspNetCore
```

### Manually add nonce attributes
Then add the nonce taghelper `asp-add-nonce="true"` to the script or style tag:
```cshtml
<link rel="stylesheet" href="~/bootstrap.min.css" asp-add-nonce="true" />
<script src="~/site.js" asp-add-nonce="true"></script>
```

### Automatically add nonce attributes
Alternatively, the nonce attribute can be applied automatically to all script and style tags by configuring 
the tag helpers:
```csharp
builder.Services
    .ConfigureTagHelpers(
        x => x.AutoApplyNonce = true;
    );
```

# Reporting
See the [Reporting API](Reporting-API) for more information.

# Predefined policies
__[Browser link](https://learn.microsoft.com/en-us/aspnet/core/client-side/using-browserlink)__:
```cshtml
app.UseContentSecurityPolicy(
    (services, b) =>
    {
        // .. csp policies .. 
         
        // Use the Browser link policy in development mode only!
        if (app.Environment.IsDevelopment())
        {
            b.AppendBrowserLinkPolicy();
        }
    });
```

# References
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy)
- [OWASP CSP cheatsheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)