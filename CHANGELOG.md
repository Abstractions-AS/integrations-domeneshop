# Changelog

What changes for the people who use the packages: what you can do now, what behaves differently, and what to change.

## 2.0.0 (2026-12-06)

### Breaking

- **.NET 6 and .NET 7 no longer have builds of their own**: they take the .NET Standard 2.0 build, which depends on `System.Text.Json` and
  `System.Net.Http.Json` 10.0, and for the AspNetCore package on `Microsoft.Extensions.Http` and `Microsoft.Extensions.Options.ConfigurationExtensions`
  10.0 in place of the ASP.NET Core shared framework. Those packages warn that they do not support .NET 6 and 7 and have not been tested with them,
  which `<SuppressTfmSupportBuildWarnings>true</SuppressTfmSupportBuildWarnings>` silences; a build that treats warnings as errors fails. An
  application on .NET 6 or 7 moves to .NET 8 or later, or stays on 1.0.
- **`IDomeneShopClient` has a new member, `UpdateDynamicDnsAsync(string hostname, IReadOnlyCollection<IPAddress> addresses)`.** A class of your own
  that implements the interface (as a fake in tests) implements it too.
- **`UpdateDnsRecordAsync` throws an `HttpRequestException` when the API refuses the update**, as the other calls do, and so does
  `EnsureDnsRecordAsync` when it updates. An update that failed was reported as done: code that relied on it not throwing catches the exception.

### Added

- **The packages have builds for .NET 10 and .NET 11, and for .NET Standard 2.0**, which the .NET Framework 4.6.2 and later uses.
- **`domeneshop-dns`, a .NET tool in the new package Abstractions.Integrations.Domeneshop.Cli**, for the DNS of an account from the command line:
  `list` the domains or a domain's records, `set` a record (created, or updated where the host name has one of the type), `delete` a record, and
  `dyndns`, which points host names at the machine's public IP address, or at the addresses given with `--ip`. Install it with
  `dotnet tool install --global Abstractions.Integrations.Domeneshop.Cli`; the API key is in `DOMENESHOP_CLIENTID` and `DOMENESHOP_CLIENTSECRET`, or
  in `--client-id` and `--client-secret`. Its exit code is 1 when a command could not be done, and 2 when the arguments are wrong.
- **`UpdateDynamicDnsAsync(hostname, addresses)` points a host name at the IPv4 and IPv6 addresses given**, in place of the caller's.

### Fixed

- **The client of the AspNetCore package no longer leaks memory.** Each `IDomeneShopClient` that was injected subscribed to changes of the options
  and never let go, so the application kept every client it had made, and its `HttpClient`, for as long as it ran. A client now takes the options as
  they are when it is made; a key that changes in the configuration is the key of the clients made after it.
- **`UpdateDynamicDnsAsync` escapes the host name** in the request.

### Changed

- **The packages' copyright is Abstractions AS, and they show the Abstractions logo.** The code is the same.
- **The packages are documented on docs.abstractions.no**, with a guide (getting started, dependency injection, DNS records, dynamic DNS and the
  command line tool), and their project address leads there. Their READMEs stand on their own, with the names as in the code:
  `AddDomeneshopClient` and `IDomeneShopClient`.
