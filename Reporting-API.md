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
