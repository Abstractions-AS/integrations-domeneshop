---
order: 10
summary: Create an API key, install the client, and list the domains of your account and their DNS records.
---
# Getting started

<!-- navigation -->
[Domeneshop](index.md) › Getting started
<!-- /navigation -->

This page lists the domains of your Domeneshop account and their DNS records from a console application.

<!-- navigation -->
**On this page**

- [Create an API key](#create-an-api-key)
- [Install the client](#install-the-client)
- [List your domains](#list-your-domains)
<!-- /navigation -->

## Create an API key

The API signs in with a token and a secret, which belong to your Domeneshop account and give access to all its domains. Create them as the
[API documentation](https://api.domeneshop.no/docs/) describes. The client calls them `ClientId` (the token) and `ClientSecret` (the secret).

Keep the secret out of source code that others can read: read it from the configuration, user secrets or an environment variable.

## Install the client

```bash
dotnet add package Abstractions.Integrations.Domeneshop
```

The stable versions, the previews and the release candidates are on nuget.org, and every version is on the public Abstractions feed (see
[release channels](../release-channels.md)).

## List your domains

```csharp
using System;
using Abstractions.Integrations.Domeneshop;

var options = new DomeneshopOptions
{
    ClientId = Environment.GetEnvironmentVariable("DOMENESHOP_CLIENTID"),
    ClientSecret = Environment.GetEnvironmentVariable("DOMENESHOP_CLIENTSECRET"),
};

using var client = new DomeneshopClient(options);

foreach (var domain in await client.GetDomainsAsync())
{
    Console.WriteLine($"{domain.Name} ({domain.Status}, expires {domain.ExpiryDate:d})");

    foreach (var record in await client.GetDnsRecordsAsync(domain.Id))
        Console.WriteLine($"  {record.Host} {record.Type} {record.Data}");
}
```

`DomeneshopClient` has an `HttpClient` of its own, which it disposes with itself: make one client, and use it for every call. In an application with
dependency injection, register the client as a service instead (see [dependency injection](dependency-injection.md)).

A call that the API answers with an error throws an `HttpRequestException` with the status code: `401 (Unauthorized)` for a wrong key, and
`429 (Too Many Requests)` when the account has made too many calls in a short time. The client does not retry. Dynamic DNS reports errors in its
answer instead: see [dynamic DNS](dynamic-dns.md).

<!-- navigation -->
---

[Up: Domeneshop](index.md) · [Next: Dependency injection ›](dependency-injection.md)
<!-- /navigation -->
