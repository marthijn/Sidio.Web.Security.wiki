The reporting API can be used to report violations of the Content Security Policy.

# Usage
## Headers
```csharp
app.UseContentSecurityPolicy(
    (services, b) =>
    {
        // ...
        b.AddReportTo("csp-report");
    });

app.UseReportTo(
    new ReportToHeaderOptions
    {
        Groups =
        [
            new("csp-report", "/Home/Report")
        ],
    });
```

## Receiving a report
Create an action named `Report` in the `HomeController`:
```csharp
[HttpPost]
public IActionResult Report([FromBody] Reports model)
{
    _logger.LogWarning("Report sent from browser: {Report}", JsonSerializer.Serialize(model));
    return Ok();
}
```

See also:
- [Report class](https://github.com/marthijn/Sidio.Web.Security/blob/main/src/Sidio.Web.Security.AspNetCore/Reporting/Report.cs)
- [Reports class](https://github.com/marthijn/Sidio.Web.Security/blob/main/src/Sidio.Web.Security.AspNetCore/Reporting/Reports.cs)

# Documentation
- [Mozilla web docs: Report To](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/report-to)
- [Mozilla web docs: Reporting API](https://developer.mozilla.org/en-US/docs/Web/API/Reporting_API)
- [W3C](https://www.w3.org/TR/reporting-1/)
