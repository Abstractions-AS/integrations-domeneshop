# Abstractions.Integrations.Domeneshop.Cli

`domeneshop-dns`, a .NET tool for the DNS of [Domeneshop](https://domene.shop), the Norwegian registrar and DNS host: it lists the domains and
records of an account, sets and deletes records, and points host names at an IP address with dynamic DNS.

## Installation

```bash
dotnet tool install --global Abstractions.Integrations.Domeneshop.Cli
```

It needs .NET 8 or later.

## Setup

The [API of Domeneshop](https://api.domeneshop.no/docs/) signs in with a token and a secret, which belong to your account; create them as its
documentation describes. Give them to the tool as environment variables:

```bash
export DOMENESHOP_CLIENTID=<your token>
export DOMENESHOP_CLIENTSECRET=<your secret>
```

or as the options `--client-id` and `--client-secret`, which take precedence.

## Example

```bash
domeneshop-dns list                                            # the domains of the account
domeneshop-dns list example.com                                # the records of a domain
domeneshop-dns set www.example.com CNAME example.com           # create, or update the CNAME of www
domeneshop-dns set example.com MX mail.example.com --priority 10
domeneshop-dns delete old.example.com A
domeneshop-dns dyndns home.example.com                         # point it at this machine's public IP address
domeneshop-dns dyndns home.example.com --ip 203.0.113.20       # or at the addresses given
```

A host name is the full name, in one of the account's domains; the domain itself stands for its own records (`@`). `set` creates the record, or
updates the record of the same type and host name. `delete` deletes nothing where a host name has several records of the type, unless `--data` says
which. The exit code is 0 when the command was done, 1 when it could not be (the API answered with an error, or the host name or record was not
found), and 2 when the arguments are wrong; `domeneshop-dns --help` shows every command and option.
