# Abstractions.Integrations.Domeneshop.Models

The models of the [API of Domeneshop](https://api.domeneshop.no/docs/), and the interface of its client, `IDomeneShopClient`: `Domain`,
`DomainServices`, `DomainStatus`, `WebhotelType`, `DnsRecord`, `DnsRecordType`, `ObjectId` and `DynDnsRespose`.

The client packages depend on it, so an application that installs one of them has it. Install it on its own in a project that only passes the models
around, or that depends on `IDomeneShopClient` without the client, as a library that an application gives the client to.

## Installation

```bash
dotnet add package Abstractions.Integrations.Domeneshop.Models
```

It has builds for .NET 8, 9, 10 and 11, without dependencies, and for .NET Standard 2.0, which the .NET Framework 4.6.2 and later uses, with
`System.Text.Json`.

## Example

```csharp
using System.Linq;
using System.Threading.Tasks;
using Abstractions.Integrations.Domeneshop;

public sealed class MailCheck
{
    private readonly IDomeneShopClient domeneshop;

    public MailCheck(IDomeneShopClient domeneshop)
        => this.domeneshop = domeneshop;

    public async Task<bool> HasMailExchangeAsync(Domain domain)
        => (await domeneshop.GetDnsRecordsAsync(domain.Id)).Any(r => r.Type == DnsRecordType.MX);
}
```
