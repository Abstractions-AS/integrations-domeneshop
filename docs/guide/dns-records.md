---
order: 30
summary: Read, create, update and delete the DNS records of a domain, and make sure that a record exists with the data you want.
---
# DNS records

<!-- navigation -->
[Domeneshop](index.md) › DNS records
<!-- /navigation -->

The DNS records of a domain are `DnsRecord` objects. Every call takes the ID of the domain, `Domain.Id`, which `GetDomainsAsync` gives.

<!-- navigation -->
**On this page**

- [A record](#a-record)
- [Reading records](#reading-records)
- [Creating a record](#creating-a-record)
- [Updating a record](#updating-a-record)
- [Making sure a record exists](#making-sure-a-record-exists)
- [Deleting a record](#deleting-a-record)
<!-- /navigation -->

## A record

| Property | What |
| --- | --- |
| `Id` | The ID of the record, `null` until the record is created. |
| `Type` | `A`, `AAAA`, `CNAME`, `ANAME`, `MX`, `SRV` or `TXT` (`DnsRecordType`). |
| `Host` | The name below the domain, as `www`, or `@` for the domain itself. |
| `Data` | The value: an IP address for `A` and `AAAA`, a host name for `CNAME`, `ANAME`, `MX` and `SRV`, text for `TXT`. |
| `TimeToLive` | How long, in seconds, resolvers may keep the record: 3600 unless set. A whole number of minutes: a value that is not divisible by 60 throws an `ArgumentOutOfRangeException`. |
| `Priority` | For `MX` and `SRV`. |
| `Weight`, `Port` | For `SRV`. |

The API gives a host name in the data back as a full name, with a dot at the end: a record created with `mail.example.com` is read back with
`mail.example.com.`. Compare host names without that dot. Text in a `TXT` record comes back as it was.

`Type` and `Host` are set when the record is made, and do not change: `new DnsRecord(DnsRecordType.CNAME, "www", "example.com")`.
`new DnsRecord(type, data)` makes a record for the domain itself (`@`).

## Reading records

```csharp
var records = await client.GetDnsRecordsAsync(domainId);
var record = await client.GetDnsRecordAsync(domainId, recordId);
```

## Creating a record

```csharp
var id = await client.CreateDnsRecordAsync(domainId, new DnsRecord(DnsRecordType.TXT, "_verify", "token-from-the-service"));
```

`CreateDnsRecordAsync` returns the ID of the new record, `ObjectId.Id`, and leaves the `Id` of the record you passed as it was.

## Updating a record

Change the record's `Data`, `TimeToLive` or the properties of its type, and pass it with its `Id`:

```csharp
var record = await client.GetDnsRecordAsync(domainId, recordId);
record.Data = "203.0.113.20";
await client.UpdateDnsRecordAsync(domainId, record);
```

An update that the API refuses (a record that does not exist, data it does not accept) throws an `HttpRequestException`, as the other calls do.

## Making sure a record exists

`EnsureDnsRecordAsync` creates the record when the domain has none of the same `Type` and `Host`, and otherwise updates the one it has:

```csharp
var record = await client.EnsureDnsRecordAsync(domainId, new DnsRecord(DnsRecordType.A, "home", "203.0.113.20"));
```

It returns the record, with the `Id` of the record it created or updated. When the domain has several records of the same type and host (as two
`TXT` records for `@`), it updates one of them.

## Deleting a record

```csharp
await client.DeleteDnsRecordAsync(domainId, recordId);
```

<!-- navigation -->
---

[‹ Previous: Dependency injection](dependency-injection.md) · [Up: Domeneshop](index.md) · [Next: Dynamic DNS ›](dynamic-dns.md)
<!-- /navigation -->
