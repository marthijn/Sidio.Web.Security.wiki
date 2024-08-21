# Getting started with ASP.NET Core
1. Install the NuGet package: [Sidio.Web.Security.AspNetCore](https://www.nuget.org/packages/Sidio.Web.Security.AspNetCore/)
2. In the `Program.cs` file, add the following code to add your first header:
```csharp
app.UseXFrameOptions();
```
3. Run your application and check the response headers in the browser's developer tools.
4. View and configure the [recommended configuration](Recommended-configuration-for-ASP.NET-Core) in your application.

## Online validation tools
When your website is live, you can use the following online tools to validate your security headers:
- [SecurityHeaders.com](https://securityheaders.com/)
- [Mozilla Observatory](https://observatory.mozilla.org/)