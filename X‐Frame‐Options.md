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

## Content security policy equivalent
It is recommended to use both X-Frame-Options and [Content security policy](Content%E2%80%90Security%E2%80%90Policy) to control site embedding, since X-Frame-Options supports older browsers. The CSP equivalent is as follows:
| X-Frame-Options | CSP | Builder example |
|-----|-----|-----|
| `DENY` | `frame-ancestors 'none'` | `b.SetFrameAncestors(x => x.AllowNone());` |
| `SAMEORIGIN` | `frame-ancestors 'self'` | `b.SetFrameAncestors(x => x.AllowSelf());` |

# References
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options)