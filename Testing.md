The package [Sidio.Web.Security.Testing](https://www.nuget.org/packages/Sidio.Web.Security.Testing) contains a 
set of tools to test verify the security implementation of your web application. It can be used in combination
with the [Microsoft.AspNetCore.Mvc.Testing](https://www.nuget.org/packages/Microsoft.AspNetCore.Mvc.Testing) package.
To following example demonstrates how to use the package to test the security headers of a ASP.Net Core application:
```csharp
public sealed class HomeControllerTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;

    public HomeControllerTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory;
    }

    [Fact]
    public async Task Index_ReturnsOk()
    {
        // arrange
        var client = _factory.CreateClient();

        // act
        var response = await client.GetAsync("/");

        // assert
        response.IsSuccessStatusCode.Should().BeTrue();

        response.Headers.ShouldHaveXFrameOptionsHeader().WithNonEmptyValue();
        response.Headers.ShouldHaveXFrameOptionsHeader().WithValue("DENY");

        response.Headers.ShouldHaveXContentTypeOptionsHeader().WithValue("nosniff");

        response.Headers.ShouldHaveStrictTransportSecurityHeader()
            .HasValidOptions().WithMaxAge(60000).WithIncludeSubDomains(true).WithPreload(false);

        response.Headers.ShouldNotHaveXXssProtectionHeader();

        response.Headers.ShouldHaveContentSecurityPolicyHeader().ContainsValue("nonce");

        response.Headers.ShouldHaveReportToHeader();

        response.Headers.ShouldHaveReferrerPolicyHeader().HasValidOptions().ContainsPolicy(ReferrerPolicy.NoReferrer);
    }
}
```

⚠️ This package is still under construction and might be subject to change.
For the latest syntax, see [this example](https://github.com/marthijn/Sidio.Web.Security/blob/main/src/Sidio.Web.Security.Examples.AspNetCore.Tests/Controllers/HomeControllerTests.cs).