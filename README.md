# Abstractions Domeneshop

Clients for the API of [Domeneshop](https://domene.shop), the Norwegian registrar and DNS host: the domains of an account, their DNS records, and dynamic DNS; and `domeneshop-dns`, a .NET tool for the DNS of an account from the command line.

| Package | What |
| --- | --- |
| [Abstractions.Integrations.Domeneshop](https://www.nuget.org/packages/Abstractions.Integrations.Domeneshop) | The client, for an application without dependency injection |
| [Abstractions.Integrations.Domeneshop.AspNetCore](https://www.nuget.org/packages/Abstractions.Integrations.Domeneshop.AspNetCore) | The client as a service for dependency injection |
| [Abstractions.Integrations.Domeneshop.Models](https://www.nuget.org/packages/Abstractions.Integrations.Domeneshop.Models) | The models and the client's interface |
| [Abstractions.Integrations.Domeneshop.Cli](https://www.nuget.org/packages/Abstractions.Integrations.Domeneshop.Cli) | `domeneshop-dns`, the .NET tool |

Start with [Getting started](docs/guide/getting-started.md).

- [The guide](docs/guide/index.md)
- [The packages](docs/packages)
- [The release channels](docs/release-channels.md)
- [The changelog](CHANGELOG.md)

---

This repository holds the documentation and the changelog of each release of the Abstractions Domeneshop packages, written by their pipeline; it takes no pull requests. The packages are licensed under [MIT-0](https://spdx.org/licenses/MIT-0.html).
