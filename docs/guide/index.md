---
order: 10
summary: Clients for the API of Domeneshop, the Norwegian registrar and DNS host: domains, DNS records and dynamic DNS, with a .NET tool for the command line.
---
# Domeneshop

[Domeneshop](https://domene.shop) registers domains and hosts their DNS. Its [API](https://api.domeneshop.no/docs/) reads the domains of an
account, and reads and changes their DNS records. These packages call it from .NET:

- **`Abstractions.Integrations.Domeneshop`**: the client, `DomeneshopClient`, for an application without dependency injection, such as a console
  application.
- **`Abstractions.Integrations.Domeneshop.AspNetCore`**: the same client as a service, `IDomeneShopClient`, registered with `AddDomeneshopClient` and
  configured from `appsettings.json`.
- **`Abstractions.Integrations.Domeneshop.Models`**: the domains and records, and the interface `IDomeneShopClient`, for a project that only passes
  them around.
- **`Abstractions.Integrations.Domeneshop.Cli`**: `domeneshop-dns`, a .NET tool that lists, sets and deletes records, and updates dynamic DNS, from
  the command line.

The packages have builds for .NET 8, 9, 10 and 11, and for .NET Standard 2.0, which the .NET Framework 4.6.2 and later uses. The tool needs .NET 8
or later.

<!-- overview -->

<!-- navigation -->
1. [Getting started](getting-started.md): Create an API key, install the client, and list the domains of your account and their DNS records.
2. [Dependency injection](dependency-injection.md): Register the client as a service in ASP.NET Core or a worker, with its API key in the configuration, and inject IDomeneShopClient.
3. [DNS records](dns-records.md): Read, create, update and delete the DNS records of a domain, and make sure that a record exists with the data you want.
4. [Dynamic DNS](dynamic-dns.md): Point a host name at the public IP address of the machine that asks, or at the addresses you give, from code or from the command line.
5. [The command line tool](command-line-tool.md): List, set and delete the records of your domains, and update dynamic DNS, from the command line with domeneshop-dns.
<!-- /navigation -->
