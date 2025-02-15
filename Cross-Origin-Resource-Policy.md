The Cross-Origin Resource Policy (CORP) header is a security feature that enables servers to restrict which origins can access the response of a resource.

# Usage
## Header
Default usage:
```csharp
app.UseCrossOriginResourcePolicy();
```
With options:
```csharp
app.UseCrossOriginResourcePolicy(new CrossOriginResourcePolicyHeaderOptions
{
    Policy = CrossOriginResourcePolicy.SameOrigin,
});
```

# References
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cross-Origin_Resource_Policy)