---
order: 50
summary: List, set and delete the records of your domains, and update dynamic DNS, from the command line with domeneshop-dns.
---
# The command line tool

<!-- navigation -->
[Domeneshop](index.md) › The command line tool
<!-- /navigation -->

`domeneshop-dns` is a .NET tool that calls the Domeneshop API from the command line, for scripts, schedulers and a quick change by hand. It needs
.NET 8 or later.

```bash
dotnet tool install --global Abstractions.Integrations.Domeneshop.Cli
```

<!-- navigation -->
**On this page**

- [The API key](#the-api-key)
- [Host names](#host-names)
- [list](#list)
- [set](#set)
- [delete](#delete)
- [dyndns](#dyndns)
- [Exit codes](#exit-codes)
<!-- /navigation -->

## The API key

Give the tool the API key as environment variables:

```bash
export DOMENESHOP_CLIENTID=<your token>
export DOMENESHOP_CLIENTSECRET=<your secret>
```

or as the options `--client-id <id>` and `--client-secret <secret>`, which take precedence and work with every command.

## Host names

The commands that change a record take its full host name, as `www.example.com`. The tool finds the domain among your account's domains, and the
record's host in it: `www.example.com` is the host `www` in `example.com`, and `example.com` is the domain's own records (`@`). Where the account has
both `example.com` and `sub.example.com`, `www.sub.example.com` is in `sub.example.com`. A host name in none of the account's domains is an error.

## list

```bash
domeneshop-dns list
domeneshop-dns list example.com
```

Without a domain, it lists the account's domains with their status and expiry date. With one, it lists the domain's records: the host, the type, the
time to live, and the data, with the priority, weight and port before it where the record has them.

## set

```bash
domeneshop-dns set <hostname> <type> <data> [--ttl <seconds>] [--priority <n>] [--weight <n>] [--port <n>]
```

Creates the record, or updates the record of the same type and host name: running it again with other data changes the record, and does not add a
second one.

| Argument or option | What |
| --- | --- |
| `<type>` | `A`, `AAAA`, `CNAME`, `ANAME`, `MX`, `SRV` or `TXT`, in any case. |
| `<data>` | The value: an IP address, a host name, or text. Quote text with spaces. |
| `--ttl <seconds>` | The time to live, a whole number of minutes in seconds (as `300`); 3600 when it is left out. |
| `--priority <n>` | For `MX` and `SRV`. |
| `--weight <n>`, `--port <n>` | For `SRV`. |

```bash
domeneshop-dns set www.example.com CNAME example.com
domeneshop-dns set example.com MX mail.example.com --priority 10
domeneshop-dns set _sip._tcp.example.com SRV sip.example.com --priority 10 --weight 5 --port 5060
domeneshop-dns set example.com TXT "v=spf1 include:_spf.example.net ~all"
```

A host name with several records of the type (as the `TXT` records of a domain) has one of them updated: add another with the API, or delete the one
you do not want first.

## delete

```bash
domeneshop-dns delete <hostname> <type> [--data <data>]
```

Deletes the record of the type and host name. Where the host name has several records of the type, it deletes none, and lists their data: run it
again with `--data` for the one to delete. A host name in `--data` matches with or without the dot at its end that the API adds
(`mail.example.com` is `mail.example.com.`); the text of a `TXT` record matches as it is.

## dyndns

```bash
domeneshop-dns dyndns <hostname>... [--ip <address>]...
```

Points each host name at the public IP address of the machine it runs on, as Domeneshop sees it, or at the addresses given with `--ip`, once for each
(an IPv4 address for the `A` record, an IPv6 address for the `AAAA` record). A host name that has no record yet gets one. See
[dynamic DNS](dynamic-dns.md).

```bash
domeneshop-dns dyndns home.example.com vpn.example.com
domeneshop-dns dyndns home.example.com --ip 203.0.113.20 --ip 2001:db8::20
```

## Exit codes

| Exit code | When |
| --- | --- |
| 0 | The command was done. |
| 1 | It could not be done: the API answered with an error, a host name is not in the account's domains, or `delete` found no record or several. For `dyndns`, a host name could not be updated; the others were. |
| 2 | The arguments are wrong, or the API key is missing; nothing was done. |

The errors are written to standard error.

<!-- navigation -->
---

[‹ Previous: Dynamic DNS](dynamic-dns.md) · [Up: Domeneshop](index.md)
<!-- /navigation -->
