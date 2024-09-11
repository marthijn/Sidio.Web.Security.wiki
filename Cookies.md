A cookie (also known as a web cookie or browser cookie) is a small piece of data a server 
sends to a user's web browser. The browser may store cookies, create new cookies, modify 
existing ones, and send them back to the same server with later requests.

# Usage
In the default configuration, the `Secure` attribute is set to `true`, the `HttpOnly` attribute 
is set to `true`, and the `MinimumSameSitePolicy` is set to `Strict`.
```csharp
app.UseSecureCookiePolicy();
```

# Read more
- [Article: ASP.Net Core security - cookies](https://medium.com/c-sharp-programming/asp-net-core-security-cookies-6113ec5698e6)

# References
- [Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)