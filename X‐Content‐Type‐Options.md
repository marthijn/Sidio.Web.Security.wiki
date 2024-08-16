The X-Content-Type-Options response HTTP header is a marker used by the server to indicate that the 
MIME types advertised in the Content-Type headers should be followed and not be changed. 
The header allows you to avoid MIME type sniffing by saying that the MIME types are deliberately configured.

# Usage
```csharp
app.UseXContentTypeOptions();
```

# Documentation
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options)