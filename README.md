# Nginx UI plugins

A plugin catalog for [Nginx UI](https://nginxui.com). It holds the catalog
(`v1/index.json`), the plugin pages, and the signed packages as
[GitHub releases](https://github.com/jburanen/nginxui-plugins/releases).

## Adding the catalog

In Nginx UI, open **Plugins > Marketplace > Sources**, click **Add source**,
and enter:

```text
https://jburanen.github.io/nginxui-plugins/v1/index.json
```

The plugins below then appear in the marketplace, and their updates arrive
there.

## Plugins

| Plugin | Id | |
| --- | --- | --- |
| Access Gate | `io.github.jburanen.access-gate` | Internal networks get in, everyone else logs in with htpasswd; applied to sites on every cluster node. [Details](plugins/access-gate/README.md) |

## Signing

Every package is signed. Packages are community plugins, signed with a signing
key certified by this primary key:

```text
RWTQ7rJRr9Z/ztPnxDzwIQGm/cX0JbTfrRh6eUHSYThYKWnHIPD9B6NW
```

To install a package downloaded from the releases page without this catalog,
add that key under **Preferences > Plugins > Trusted Publishers**.
