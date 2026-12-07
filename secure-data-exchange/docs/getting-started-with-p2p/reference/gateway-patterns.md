---
title: Gateway patterns
---

# Gateway patterns

## At a glance

**On this page:** What gateway patterns are, how to run them, and which ones P2P provides.

**When to use it:** When a setup guide tells you to run a pattern, or when you need to preview, check or remove configuration a pattern created.

**Who is involved:** System Admins and technical leads who manage runtime groups, keys and services for their organization.

## What is a gateway pattern?

A _gateway pattern_ turns a small set of parameters into the full Gateway
configuration for one P2P task, such as the default routes for a runtime group
or the public keys in the key registry. You supply the parameters, and P2P
generates and publishes the configuration, so you don't write or maintain it
yourself.

Pattern names end in a revision, for example `sdx-keys.r1`. The revision
belongs to the pattern. It does not change a connection's authorization policy,
such as `SDX.R1.00`.

## Run a pattern

Every pattern uses the same operation:

=== "Restish CLI"

    ```sh
    restish p2p provision-config-from-pattern \
      <org> <pattern> \
      --action <action> \
      'parameters:{ <name>: <value>, ... }'
    ```

    Run `restish p2p provision-config-from-pattern` with no arguments for the
    generated help.

=== "API"

    `PUT /organizations/{org}/patterns/{pattern}?action={preview|diff|apply|delete}`

    ```json
    {
      "pattern": "<pattern>",
      "parameters": { "<name>": "<value>" }
    }
    ```

### Actions

| Action | What it does |
| ------ | ------------ |
| `preview` | Returns the configuration the pattern would produce. Nothing is published. |
| `diff` | Dry run. Shows what `apply` would create, update or delete. |
| `apply` | Publishes the configuration. |
| `delete` | Removes the configuration the pattern created. |

Run `preview` or `diff` first, then `apply`.

### Reading `diff` results

The `diff` response still includes an `applied` count and a per-provider
`status: applied` when nothing changed. Those fields mean the dry run was
processed, not that changes were committed. Check `details.message` (for
example `Dry-run. No changes applied.`) and the Created/Updated/Deleted summary
for the proposed changes.

### Required authorization scope

The generated help lists `System.Manage` as the required scope. The endpoint
actually checks `GatewayPattern.Publish` on the namespace the pattern targets
(for example `<namespace>:GatewayPattern.Publish`). Registering a runtime group
grants that scope to the System Admin who registered it.

`GatewayPattern.Publish` allows all four actions. `diff` and `apply` also
publish to GWA using `GatewayConfig.Publish` on the internal `sdx-provisioner`
client, so you don't need that scope yourself.

## Available patterns

| Pattern | What it configures | Parameters | Where it's used |
| ------- | ------------------ | ---------- | --------------- |
| `sdx-runtime-group.r1` | Default routes and controls for a runtime group | `runtimeGroupName`, `environment` | [Install an Edge Runtime Group](../setup-and-management/install-an-edge-runtime-group.md#provision-default-routes-and-controls) |
| `sdx-keys.r1` | Public keys in the key registry (JWKS): add, rotate, replace or remove | `environment`, `certificatePem`, and optionally `runtimeGroupName`, `caCerts`, `operation` | [Install an Edge Runtime Group](../setup-and-management/install-an-edge-runtime-group.md#add-public-key-to-the-registry), [Set up organization signing](../setup-and-management/set-up-organization-signing.md) |
| `events-publisher.r1` (experimental) | A publisher endpoint for an AsyncAPI service | `serviceId` | [Event management](../../experimental-features/sdx-ape-event-mgmt.md) |

### Connection resources are not run as patterns

`sdx-p2p-consumer.r1`, `sdx-p2p-consumer-access.r1` and `sdx-p2p-provider.r1`
are applied for you when a connection is approved. You configure them through
the connection's resource settings, not with `provision-config-from-pattern`.
See [Connection resources](../setup-and-management/connection-resources.md).
