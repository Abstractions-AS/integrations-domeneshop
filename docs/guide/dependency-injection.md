---
order: 20
summary: Register the client as a service in ASP.NET Core or a worker, with its API key in the configuration, and inject IDomeneShopClient.
---
# Dependency injection

<!-- navigation -->
[Domeneshop](index.md) › Dependency injection
<!-- /navigation -->

In an application with dependency injection, such as an ASP.NET Core application or a worker, register the client as a service, and inject
`IDomeneShopClient` where you need it. The client then uses an `HttpClient` from the application's `IHttpClientFactory`, and its API key comes from
the configuration.

<!-- navigation -->
**On this page**

- [Register the client](#register-the-client)
- [Other ways to give the key](#other-ways-to-give-the-key)
- [Use the client](#use-the-client)
<!-- /navigation -->

## Register the client

```bash
dotnet add package Abstractions.Integrations.Domeneshop.AspNetCore
```

On .NET 8 and later, the package references the ASP.NET Core shared framework, so the application runs on the ASP.NET Core runtime. On the .NET
Framework, it takes `Microsoft.Extensions.Http` and `Microsoft.Extensions.Options.ConfigurationExtensions` from NuGet instead.

Put the API key in a section of the configuration (for a secret, in user secrets or an environment variable rather than `appsettings.json`):

```json
{
  "Domeneshop": {
    "ClientId": "<your token>",
    "ClientSecret": "<your secret>"
  }
}
```

And register the client with that section, in `Program.cs`:

```csharp
using Abstractions.Integrations.Domeneshop;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDomeneshopClient(builder.Configuration.GetSection("Domeneshop"));
```

As environment variables, the section's keys are `Domeneshop__ClientId` and `Domeneshop__ClientSecret`.

## Other ways to give the key

`AddDomeneshopClient` has three overloads:

| Overload | The options |
| --- | --- |
| `AddDomeneshopClient(IConfigurationSection configuration)` | Bound to the section. |
| `AddDomeneshopClient(Action<DomeneshopOptions> configure)` | Set by your code. |
| `AddDomeneshopClient()` | Not set: configure `DomeneshopOptions` yourself, as with `services.Configure<DomeneshopOptions>(...)`. |

## Use the client

Inject `IDomeneShopClient`:

```csharp
app.MapGet("/domains", async (IDomeneShopClient domeneshop) =>
    (await domeneshop.GetDomainsAsync()).Select(d => d.Name));
```

`IDomeneShopClient` has the same methods as `DomeneshopClient`: see [DNS records](dns-records.md) and [dynamic DNS](dynamic-dns.md). It is not
disposable: the `HttpClient` under it is the factory's.

<!-- navigation -->
---

[‹ Previous: Getting started](getting-started.md) · [Up: Domeneshop](index.md) · [Next: DNS records ›](dns-records.md)
<!-- /navigation -->
