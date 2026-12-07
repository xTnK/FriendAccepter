# FriendAccepter
Simple ASF plugin for accepting all friend invites.

## ASF V7 build

This fork publishes an ASF **7.0.0.11 / .NET 11** build of the upstream
V7-ready code. Friend-request acceptance behavior is unchanged. The ASF
submodule is pinned to 7.0.0.11, the plugin version is 2.2.0.0, and plugin
updates point to `xTnK/FriendAccepter`. Original authorship and Apache 2.0
licensing are preserved.

Download `FriendAccepter.zip` from this fork's releases, extract it into
`ASF/plugins/FriendAccepter/`, and restart ASF. This build requires ASF V7.
The old upstream 2.1.0.0 release archives predate V7 and are incompatible.

Build with the .NET 11 SDK:

```sh
git submodule update --init ArchiSteamFarm
dotnet build FriendAccepter -c Release -p:ContinuousIntegrationBuild=true -p:UseAppHost=false -p:RuntimeIdentifiers=
```

Package `FriendAccepter.dll`, `FriendAccepter.deps.json`, and `LICENSE` from
the build. Do not copy ASF's own assemblies into the plugin directory.

## How to use
1. Put all the files from a release archive into `plugins/FriendAccepter` inside ASF
2. Done!
