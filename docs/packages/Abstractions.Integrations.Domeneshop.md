# Abstractions.Integrations.Domeneshop

A client for the [API of Domeneshop](https://api.domeneshop.no/docs/), the Norwegian registrar and DNS host: the domains of an account, their DNS
records, and dynamic DNS.

Use this package in an application without dependency injection, such as a console application. In an ASP.NET Core application or a worker, install
**Abstractions.Integrations.Domeneshop.AspNetCore** instead, which registers the client as a service.

## Installation

```bash
dotnet add package Abstractions.Integrations.Domeneshop
```

It has builds for .NET 8, 9, 10 and 11, and for .NET Standard 2.0, which the .NET Framework 4.6.2 and later uses, with `System.Net.Http.Json`.

## Setup

The API signs in with a token and a secret, which belong to your Domeneshop account; create them as the API documentation describes. The client
calls them `ClientId` and `ClientSecret`. Keep the secret out of source code that others can read.

## Example

```csharp
using System;
using Abstractions.Integrations.Domeneshop;

var options = new DomeneshopOptions
{
    ClientId = Environment.GetEnvironmentVariable("DOMENESHOP_CLIENTID"),
    ClientSecret = Environment.GetEnvironmentVariable("DOMENESHOP_CLIENTSECRET"),
};

using var client = new DomeneshopClient(options);

var domain = (await client.GetDomainsAsync())[0];
await client.EnsureDnsRecordAsync(domain.Id, new DnsRecord(DnsRecordType.CNAME, "www", domain.Name));
```

`EnsureDnsRecordAsync` creates the record, or updates the one of the same type and host. `DomeneshopClient` disposes its `HttpClient` with itself:
make one, and use it for every call.
