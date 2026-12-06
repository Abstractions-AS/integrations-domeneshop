---
order: 40
summary: Point a host name at the public IP address of the machine that asks, or at the addresses you give, from code or from the command line.
---
# Dynamic DNS

<!-- navigation -->
[Domeneshop](index.md) › Dynamic DNS
<!-- /navigation -->

Dynamic DNS points a host name at the public IP address of the machine that makes the call, as Domeneshop sees it. Use it for a machine whose address
changes, such as a server at home, and run it on a schedule.

<!-- navigation -->
**On this page**

- [From code](#from-code)
- [Other addresses](#other-addresses)
- [From the command line](#from-the-command-line)
<!-- /navigation -->

## From code

```csharp
var response = await client.UpdateDynamicDnsAsync("home.example.com");
if (!response.Success)
    Console.Error.WriteLine(response.Error.Message);
```

The host name is the full name, and its domain is one of your account's; a host name that has no record yet gets one. `UpdateDynamicDnsAsync` does
not throw when the API answers with an error: it returns a `DynDnsRespose` whose `Success` is `false`, with the exception in `Error`.

## Other addresses

Without addresses, the host name points at the address of the machine that makes the call. To point it somewhere else, as from a machine that
updates the name of another, give the addresses:

```csharp
var addresses = new[] { IPAddress.Parse("203.0.113.20"), IPAddress.Parse("2001:db8::20") };
var response = await client.UpdateDynamicDnsAsync("home.example.com", addresses);
```

An IPv4 address sets the host name's `A` record, and an IPv6 address its `AAAA` record.

## From the command line

`domeneshop-dns dyndns` does the same for one or more host names, with `--ip` for the addresses, and ends with an exit code that a scheduler can act
on: see [the command line tool](command-line-tool.md#dyndns).

```bash
domeneshop-dns dyndns home.example.com vpn.example.com
```

<!-- navigation -->
---

[‹ Previous: DNS records](dns-records.md) · [Up: Domeneshop](index.md) · [Next: The command line tool ›](command-line-tool.md)
<!-- /navigation -->
