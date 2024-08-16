The Referrer-Policy controls how much referrer information should be included with requests.

# Usage
## Header
Default usage:
```csharp
app.UseReferrerPolicy();
```
With options:
```csharp
app.UseReferrerPolicy(new ReferrerPolicyHeaderOptions
{
    Policies = [ReferrerPolicy.NoReferrer],
});
```

## HTML

# Documentation
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy)