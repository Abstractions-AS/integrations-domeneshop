# Abstractions.Integrations.Domeneshop.AspNetCore

The client for the [API of Domeneshop](https://api.domeneshop.no/docs/) as a service, `IDomeneShopClient`, for an application with dependency
injection, such as an ASP.NET Core application or a worker: the domains of an account, their DNS records, and dynamic DNS. Its API key comes from
the configuration, and its `HttpClient` from the application's `IHttpClientFactory`.

## Installation

```bash
dotnet add package Abstractions.Integrations.Domeneshop.AspNetCore
```

It has builds for .NET 8, 9, 10 and 11, which reference the ASP.NET Core shared framework, and for .NET Standard 2.0, which the .NET Framework
4.6.2 and later uses, with the packages `Microsoft.Extensions.Http` and `Microsoft.Extensions.Options.ConfigurationExtensions` in its place.

## Setup

The API signs in with a token and a secret, which belong to your Domeneshop account; create them as the API documentation describes. Put them in a
section of the configuration (for the secret, user secrets or an environment variable rather than `appsettings.json`):

```json
{
  "Domeneshop": {
    "ClientId": "<your token>",
    "ClientSecret": "<your secret>"
  }
}
```

Register the client in `Program.cs`:

```csharp
using Abstractions.Integrations.Domeneshop;

builder.Services.AddDomeneshopClient(builder.Configuration.GetSection("Domeneshop"));
```

Or set the options in code: `builder.Services.AddDomeneshopClient(options => { options.ClientId = …; options.ClientSecret = …; });`.

## Example

Inject `IDomeneShopClient`:

```csharp
public sealed class DomainsController : ControllerBase
{
    private readonly IDomeneShopClient domeneshop;

    public DomainsController(IDomeneShopClient domeneshop)
        => this.domeneshop = domeneshop;

    [HttpGet("domains")]
    public async Task<IEnumerable<string>> GetDomains()
        => (await domeneshop.GetDomainsAsync()).Select(d => d.Name);
}
```
