---
order: 90
summary: The channels the packages are published in, what each is for, where each is published, and how to follow one.
---
# Release channels

The packages are published as stable versions and as prereleases in four channels, and the channel says how far a change has come. A change goes
through them in this order, so a feature in a release candidate has been in the earlier channels before it. The packages are published together, with
the same version.

## The channels

| Channel | Example | For | The API | Published to |
| --- | --- | --- | --- | --- |
| Alpha | `2.0.0-alpha.3` | Abstractions only, for testing with its own applications. | Can change at any time. | The public Abstractions feed |
| Beta | `2.0.0-beta.2` | Anyone who wants to test what is coming. | Unstable: can change, and features can be removed again. | The public Abstractions feed |
| Preview | `2.0.0-preview.5` | Anyone who wants to test what is coming, in a version that is close to done. | More stable than beta, but not promised. | The public Abstractions feed and nuget.org |
| Release candidate | `2.0.0-rc.1` | Anyone who wants to test the coming release. | The one that will be released. Only fixes are added. | The public Abstractions feed and nuget.org |
| Stable | `2.0.0` | Every application. | Stable, and kept compatible within the major version. | The public Abstractions feed and nuget.org |

A prerelease is the stable version it leads to, with the channel and a number after it: `2.0.0-preview.5` is a preview of `2.0.0`. Prereleases sort
before the stable version, and the channels in their order: `2.0.0-alpha.3` < `2.0.0-beta.2` < `2.0.0-preview.5` < `2.0.0-rc.1` < `2.0.0`.

The public Abstractions feed is `https://pkgs.dev.azure.com/abstractions-no/Public/_packaging/public/nuget/v3/index.json`, and needs no credentials.

## Following a channel

Use the stable version unless you are testing something that is not released yet. Prereleases are only found when you ask for them
(`dotnet add package Abstractions.Integrations.Domeneshop --prerelease`). To follow a channel, float on its name:

| Version | Takes |
| --- | --- |
| `2.0.*` | The newest stable 2.0. |
| `2.*` | The newest stable version of 2. |
| `2.0.*-preview*` | The newest preview or stable version of 2.0, whichever is newer. |
| `2.0.*-rc*` | The newest release candidate or stable version of 2.0. |
| `2.0.*-*` | The newest version of 2.0 in any channel, alpha included. |

With central package management, a floating version in `Directory.Packages.props` needs
`<CentralPackageFloatingVersionsEnabled>true</CentralPackageFloatingVersionsEnabled>`.

A .NET tool is updated with `dotnet tool update --global Abstractions.Integrations.Domeneshop.Cli`, with `--prerelease` for the newest
prerelease.
