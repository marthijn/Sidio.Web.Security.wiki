The Permissions-Policy header provides mechanisms to explicitly declare which features and APIs can be used in the browser.

# Usage
```csharp
app.UsePermissionPolicy(
    p =>
    {
        // configure the various features
        p
            .AddAccelerometer(x => x.Disallow())
            .AddPayment(x => x.AddOrigin("example.com"))
            .AddBluetooth(x => x.AllowAll())
            .AddAutoplay(x => x.AddSelf());
    });
```

# References
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Permissions_Policy)