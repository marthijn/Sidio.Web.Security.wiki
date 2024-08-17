The X-Frame-Options HTTP response header can be used to indicate whether a browser should be allowed to 
render a page in a `<frame>`, `<iframe>`, `<embed>` or `<object>`.

# Usage
Default usage (i.e. `DENY`):
```csharp
app.UseXFrameOptions();
```

With options:
```csharp
app.UseXFrameOptions(new XFrameOptionsHeaderOptions
{
    Directive = XFrameOptionsHeaderOptions.XFrameOptionsDirective.SameOrigin
});
```

# Documentation
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options)