---
title: Install an Edge Runtime Group
---

# Install an Edge Runtime Group

## At a glance

**On this page:** Hosting options, client-hosted installation and runtime group management.

**When to use it:** Initial onboarding and setup, or ongoing maintenance.

**Who is involved:** P2P operator, System Admin and runtime group operator.

## Choose a hosting option

An Edge Runtime Group provides the infrastructure your organization uses to
connect its systems to peer-to-peer (P2P) data exchange.

Your organization can connect to P2P using:

- **Community hosting:** Use shared infrastructure managed through the P2P platform.
- **Client hosting:** Deploy and manage an Edge Runtime Group within your organization's infrastructure.

Discuss the options with a P2P operator during onboarding.

```mermaid
flowchart TD
    A["Discuss hosting options with a P2P operator"] --> B{"Hosting choice"}
    B -->|Community-hosted| C["Work with APS to arrange setup"]
    B -->|Client-hosted| D["System Admin coordinates installation"]
    D --> E["System Admin and runtime group operator complete setup and verification"]
    classDef default fill:#D8EAFD,stroke:#013366,color:#2D2D2D,stroke-width:2px;
```

*Choosing an Edge Runtime Group hosting option*

!!! note "Client-hosted installation"
    The technical installation instructions on this page apply only to
    client-hosted Edge Runtime Groups. If you select community hosting,
    work with the API Program Services (APS) team through your onboarding ticket.

!!! note "Alternative names"
    P2P Edge Runtime Group is also referred to as "*Edge Runtime*",
    "*Edge Runtime Group*", or "*Runtime Group*".

To learn more about the communication protocol between a client Edge Runtime
Group and a service Edge Runtime Group, visit the
[P2P Data Access Protocol](../reference/data-access-protocol.md) document.

## Compare hosting options

Both options provide a secure connection to P2P. The appropriate choice
depends on your organization's infrastructure, technical capabilities
and onboarding requirements.

| Hosting consideration | Community-hosted Edge Runtime Group | Client-hosted Edge Runtime Group |
|---|---|---|
| **Hosting and management** | Shared infrastructure provided and managed through the P2P platform | Infrastructure deployed and managed by your organization |
| **Your organization's responsibilities** | Work with APS to arrange setup | Coordinate installation, configuration and ongoing infrastructure management |
| **May suit organizations that** | Do not have the resources or infrastructure to host their own runtime group | Have the infrastructure and technical resources to manage their own runtime group |
| **Setup guidance** | Contact APS to discuss availability and onboarding requirements | Follow the technical reference below |

## Public Consumer Gateway

Some consumer organizations can use the shared Public Consumer Gateway (PZGW)
instead of running their own public-facing Edge Runtime Group.

This does not replace the provider's runtime group. Providers still need a
client-hosted or community-hosted runtime group.

## Technical reference

The following sections are for System Admins and runtime group operators
installing and maintaining client-hosted Edge Runtime Groups.

The steps described in this page are performed by the following roles:

| Role | Function |
|---|---|
| System Admin | Request a runtime group and certificate signing token, publish its routes, and publish, replace, and retire its public keys |
| Runtime group operator | Deploy the edge in the client cluster, provide its public certificate, monitor certificate renewal, prepare replacement certificates, and restart the edge |

!!! note "Community Hosted"

    If you are going to use one of the `community-hosted` runtime groups, please
    reach out to the APS team, and skip this how-to guide.

Use cases for `client-hosted`:

- Establish a new runtime group
- Register a runtime group gateway
- Deploy runtime group infrastructure
  - Request a one-time-use certificate signing token
  - Deploy the runtime group infrastructure
  - Apply default routes and controls
  - Verification test
  - Add public key to the registry
- Rotate runtime group keys
- Troubleshoot certificate renewal

### Prerequisites

- The System Admin has [installed the Restish CLI](../reference/restish-cli.md).
- The runtime group operator has access to a Kubernetes or OpenShift namespace,
  directly or through approved deployment automation, with permission to create
  workloads, jobs, secrets, routes, and role-based access controls.
- The deployment mechanism can install OCI Helm charts and provide their
  required values. The operator can also inspect the resulting workloads and
  retrieve the generated public certificate, either directly or through the
  deployment automation.
- The organization has an internet-facing IP address that routes TCP port 443
  to the client cluster.
- The client cluster can pull the P2P Edge Runtime Group chart and images and
  reach the P2P control plane and certificate authority for its environment.
- Both roles have agreed on the runtime group name and one of the
  [P2P environment labels](../environments.md#environment-labels).

### Establish a new runtime group

To establish a runtime group, you need to know the internet-facing IP address that
will be used to route traffic to this runtime group.

=== "Restish CLI"

    Help information about the operation to list available runtimes:

    ```sh
    restish p2p create-runtime-group
    ```

    Example:

    ```sh
    restish p2p create-runtime-group \
      my-org \
      'name: newrg, environment: apstst, hostedOrganizations: ["my-org"], sdxEndpoint: "https://142.34.194.118:443"'
    ```

=== "Reference"

    This is performed by a System Admin to create a new runtime group.

    - **API** `PUT /organizations/{org}/runtime-groups`

    Parameters:

    - `{org}=<your-organization>`

    ```json
    {
      "name": "abc123",
      "environment": "apstst",
      "sdxEndpoint": "https://142.34.194.118:443",
      "hostedOrganizations": ["ministry-X", "ministry-Y"]
    }
    ```

    | Attribute | Description |
    |---|---|
    | `name` | Unique identifier (lowercase alphanumeric text between 3 and 8 characters) |
    | `environment` | Target environment |
    | `sdxEndpoint` | Routable IP-based endpoint from the internet (example above is the Gold ingress IP) |
    | `consumerEndpoint` | Optional. When omitted, P2P generates `http://internal.<name>.<environment>.servers.sdx` for traffic from systems inside the client network on port 8000 |
    | `hostedOrganizations` | List of all the organizations that are permitted to use this particular Runtime Group |

### Register a runtime group gateway

As a System Admin, you perform this task. Once complete, you can set up the
default routing policies for this runtime group.

!!! warning "Registration is not a safe retry"

    `register-runtime-group-gateway` is create-only. If the runtime group's
    namespace was already partially registered (for example after an earlier
    failed or interrupted attempt), rerunning registration for the same name
    fails rather than repairing the existing namespace, and manually deleting
    the namespace can leave retained Kong catalog services/routes with no
    corresponding live data-plane configuration. There is no documented
    preflight or reconcile command for this state. Verify with the APS team
    before deleting an existing runtime namespace to retry registration.

=== "Restish CLI"

    Help information about the operation to assign a runtime group:

    ```sh
    restish p2p register-runtime-group-gateway
    ```

    Example:

    ```sh
    restish p2p register-runtime-group-gateway \
      my-org newrg
    ```

=== "Reference"

    - **API** `PUT /organizations/{org}/runtime-groups/{name}/gateway`

    Parameters:

    - `{org}=<your-organization>`
    - `{name}=<your-runtime-group-name>`

An assigned Gateway ID will be returned. This Gateway can be used to configure
default routes and controls for this runtime group.

!!! note "Granting namespace access to additional users"

    Registration grants P2P namespace scopes only to the caller who created
    the runtime group's gateway. There is no Restish or other APS/P2P REST
    operation for granting or repairing another user's scopes on an existing
    namespace. Additional users must be granted access through the API
    Services Portal's **Administration Access** page (GraphQL API), which
    itself requires the requesting user to hold `Namespace.Manage` on that
    namespace. Do not attempt to grant access by creating an ordinary
    Keycloak authorization permission directly. The platform expects a
    resource-owner-managed UMA permission ticket, and the two are not
    interchangeable. A namespace with no `Namespace.Manage` holder has no
    self-service recovery path. Contact the APS team.

### Deploy runtime group infrastructure

#### Request a one-time-use certificate signing token

The runtime group infrastructure uses a token from the CA to bootstrap
the first certificate.

The certificate is used for supporting `mTLS` between runtime groups.

This is performed by a System Admin to request a new cert signing token.

=== "Restish CLI"

    Help information about the operation:

    ```sh
    restish p2p generate-one-time-use-token
    ```

    Example call:

    ```sh
    restish p2p generate-one-time-use-token \
      my-org newrg apstst
    ```

=== "Reference"

    - **API** `POST /organizations/{org}/runtime-groups/{name}/environments/{environment}/tokens`

    Parameters:

    - `{org}=<your-organization>`
    - `{name}=<your-runtime-group-name>`
    - `{environment}=<target-environment>`

The response includes a one-time token. Send that token to the runtime group
operator using an approved secure method. Include the runtime group name,
environment, and the IP address from `sdxEndpoint`. The operator uses these
values to deploy the edge. Do not reuse a token that has already been spent.

#### Deploy the runtime group infrastructure

The Edge Runtime Group is distributed as an OCI Helm chart. The Helm and
`kubectl` commands below are a reference CLI procedure. You can deploy the
chart with Helm directly or with automation capable of installing Helm charts,
such as Terraform or a GitOps tool. The automation must supply the same chart
values and let the operator verify the deployment and retrieve the public
certificate.

The runtime group operator selects the target namespace and sets the values
provided by the System Admin:

```sh
export P2P_TOKEN="<one-time-use-token>"
export IP="142.34.194.118"
export EDGE_ID="newrg"
export ENVIRONMENT="apstst"
export DOMAIN="${EDGE_ID}.${ENVIRONMENT}.servers.sdx"
```

Install the Edge Runtime Group chart:

```sh
helm upgrade --install "${EDGE_ID}" \
  --wait --wait-for-jobs \
  --set-string bootstrap.tls.token="${P2P_TOKEN}" \
  --set bootstrap.tls.cn="${DOMAIN}" \
  --set bootstrap.tls.ip="${IP}" \
  --set route.host="${DOMAIN}" \
  --set environment="${ENVIRONMENT}" \
  oci://ghcr.io/bcgov/aps-devops/sdx-edge
```

The command waits for the one-time certificate bootstrap job and the deployed
workloads. Do not continue if it fails. Review the failed Kubernetes job or
workload, correct the problem, and request a new token if the one-time token
was spent.

Treat the bootstrap token as a secret. Deployment tools can retain submitted
values in logs, release metadata, or state files. For example, marking a
Terraform value as sensitive redacts it from some output but does not prevent
it from being stored in state. Before using automation, confirm its secret and
state handling, restrict access, and use an approved ephemeral secret-injection
method where possible. Do not commit the token or save it in documentation.
Remove it from the shell after the installation finishes:

```sh
unset P2P_TOKEN
```

Confirm that the Edge Runtime Group deployment is available:

```sh
kubectl rollout status "deployment/sdx-edge-${EDGE_ID}"
```

Export the public certificate and send `tls.crt` to the System Admin using an
approved secure method. Do not export or send the private key.

```sh
kubectl get secret "sdx-edge-${EDGE_ID}-client" \
  -o jsonpath='{.data.tls\.crt}' | base64 --decode > tls.crt
```

For chart configuration details, see the
[P2P Edge Runtime Group chart](https://github.com/bcgov/aps-devops/tree/main/sdx).
If deployment is not possible in your infrastructure, contact the APS team.

#### Provision default routes and controls

Run the `sdx-runtime-group.r1` [gateway pattern](../reference/gateway-patterns.md)
to publish the default routing rules for the runtime group. Run it with
`--action preview` or `--action diff` first to check the configuration, then
with `--action apply`.

=== "Restish CLI"

    Help information about the operation to generate and apply Gateway configuration:

    ```sh
    restish p2p provision-config-from-pattern
    ```

    Example:

    ```sh
    restish p2p provision-config-from-pattern \
      my-org sdx-runtime-group.r1 \
      --action apply \
      'parameters:{ runtimeGroupName: newrg, environment: apstst }'
    ```

#### Verification test

Running the following should return `400 No required SSL certificate was sent`.
Replace the host with the runtime group domain and the IP with the address
from `sdxEndpoint`.

```sh
curl -v -k --resolve <runtime-group-host>:443:<ip> \
  https://<runtime-group-host>
```

!!! note "Peer TLS trust"

    These checks verify the runtime group's own edge, but do not verify
    trust between peer runtime groups. Before relying on an active
    peer-to-peer connection, confirm that the calling edge's Kong trusts the
    peer edge's issuing CA (Kong returns `HTTP 502` with an upstream TLS
    verification failure otherwise). The endpoint host displayed by the
    portal may be normalized by GWA to the namespace's permitted environment
    domain.

#### Add public key to the registry

The public key will be used for other runtime groups to verify the integrity
of the request.

Ask the runtime group operator for the edge public certificate and save it
as `tls.crt`. Publish only that public certificate. Do not publish the
private key.

Add the key with the `sdx-keys.r1` [gateway pattern](../reference/gateway-patterns.md).
You use the same pattern later to rotate keys.

The new public key is appended to the key set, and the key id (`kid`) is `{urn}:{8-hex}`
(the first eight hex digits of a UUID). Example:
`urn:ca:bc:sdx:edge:newrg:apstst:8875a149`.

=== "Restish CLI"

    Help information about the operation:

    ```sh
    restish p2p provision-config-from-pattern
    ```

    Example call:

    ```sh
    restish p2p provision-config-from-pattern \
      my-org sdx-keys.r1 \
      --action apply \
      'parameters:{
        certificatePem[0]: @tls.crt,
        runtimeGroupName: newrg,
        environment: apstst
      }'
    ```

=== "Reference"

    - **API** `PUT /organizations/{org}/patterns/sdx-keys.r1` with query
      `action={preview|diff|apply|delete}`

    ```json
    {
      "pattern": "sdx-keys.r1",
      "parameters": {
        "runtimeGroupName": "<runtime-group-name>",
        "environment": "<p2p-environment-label>",
        "certificatePem": ["<public-certificate-pem-format>"],
        "operation": "add"
      }
    }
    ```

    `certificatePem` is an array. The `add`, `rotate`, and `replace`
    operations accept a single public certificate in that array. The private
    key must remain mounted in the runtime group's edge.

A successful `apply` or `diff` returns structured `changes` information:

```json
{
  "operation": "add",
  "added": [
    {
      "kid": "urn:ca:bc:sdx:edge:newrg:apstst:8875a149",
      "name": "sdx.keys.newrg.apstst.edge:8875a149"
    }
  ],
  "removed": [],
  "retained": []
}
```

The `info` result includes `details.endpoint`. That address is inside the
operator cluster and does not resolve from your workstation.

Confirm the key set on the public JWKS URL for the environment. See
[P2P Environments](../environments.md). The path is:

```text
/keysets/sdx.edge.<runtime-group>.<environment>/.well-known/jwks.json
```

In APS Dev (`apsdev`) the host is
`https://pzgw-api-gov-bc-ca.dev.api.gov.bc.ca`. For a runtime group `newrg`:

```text
https://pzgw-api-gov-bc-ca.dev.api.gov.bc.ca/keysets/sdx.edge.newrg.apsdev/.well-known/jwks.json
```

The listed `kid`s should include the value from `changes.added`.

!!! warning "Prerequisite for signed connections"

    Registering the runtime group's public key with `sdx-keys.r1` is a
    mandatory prerequisite before enabling the `sign` upgrade on a consumer
    connection or the `verify` upgrade on a provider connection (see
    [Connecting a Service](connecting-a-service.md)). The `trust-sign`
    plugin embeds the runtime's JWKS URI in the signature. It does not create
    or publish the key set. Until `sdx-keys.r1` has been applied, the JWKS
    URL returns `404 Key set not found` and traffic that requires verification
    fails.

#### Confirm the installation is complete

A client-hosted Edge Runtime Group is fully provisioned when:

- the Helm installation and certificate bootstrap job have completed;
- the `sdx-edge-<runtime-group>` deployment is available;
- the default routes and controls were applied successfully;
- the external verification request returns the expected
  `400 No required SSL certificate was sent` response; and
- the public JWKS URL contains the `kid` returned when the public certificate
  was added.

The organization can now continue with the applicable setup in
[Next steps](#next-steps).

### Runtime group management

#### Rotate runtime group keys

Rotate when the runtime group's edge certificate must change without
dropping verification of in-flight signed traffic. `rotate` publishes the
new public key and retains existing keys so both `kid`s appear in JWKS
until you retire the old one.

The runtime group operator must not restart the edge with the new private
key until the rotate `apply` has succeeded. If the edge starts signing with
a key that is not yet in JWKS, verification denies the requests.

Query `action` is unchanged (`preview`, `diff`, `apply`, `delete`). Body
parameter `operation` selects a targeted update:

| `parameters.operation` | Effect |
|---|---|
| `add` | Append a public key. Retries with the same public key are idempotent. Default when `operation` is omitted on a runtime group. |
| `rotate` | Append a **new** public key and retain existing keys for overlap. |
| `replace` | Atomically swap `targetKid` for the incoming public key. |
| `delete` | Remove only `targetKid`. Refuses if it is the last remaining key. |

`targetKid` is required for `replace` and `delete`. `certificatePem` (one
entry) or `publicKeyPem` is required for `add`, `rotate`, and `replace`.
A caller may supply a full `urn:ca:bc:sdx:edge:...` `kid` to address an
existing key.

!!! warning "Query parameter `action=delete` vs `operation=delete`"

    Do not combine query parameter `action=delete` with body parameter
    `operation=delete`. Query parameter `action=delete` removes the **entire**
    key qualifier, including the key set and all keys. For targeted deletion,
    use `action=apply` with `operation=delete`.

The runtime group operator prepares the new edge certificate and restarts
the edge. You publish and retire the public keys.

Follow these steps for an overlap rotation:

1. Request a new one-time certificate signing token, the same way as in
   [Request a one-time-use certificate signing token](#request-a-one-time-use-certificate-signing-token).
   Send the token to the runtime group operator. Ask the operator to prepare
   the new certificate without restarting the edge, and to send you the new
   public certificate. Save that certificate as `tls-next.crt`.

1. Publish the new public certificate while retaining the existing keys:

   ```sh
   restish p2p provision-config-from-pattern \
     my-org sdx-keys.r1 \
     --action apply \
     'parameters:{
       operation: rotate,
       certificatePem[0]: @tls-next.crt,
       runtimeGroupName: newrg,
       environment: apstst
     }'
   ```

   `operation=rotate` is rejected (`422`) when that public key is already in
   the key set. The key set is unchanged. Use `operation=add` when you need
   to publish a key that is already in the set.

1. Record the new `kid` from `changes.added` and every outgoing `kid` from
   `changes.retained`. Confirm that the public JWKS URL contains both the
   new and outgoing `kid` values. See
   [Add public key to the registry](#add-public-key-to-the-registry).

1. Wait at least 300 seconds after publishing the new key.
   `trust-verify-signature` reloads a cached key set after a missing `kid`
   only when that cache is older than `iss_key_grace_period`. In the P2P
   patterns that period is 300 seconds. Waiting before the edge restarts
   keeps a verifier that cached only the old key from rejecting the new
   `kid`.

1. Ask the runtime group operator to switch the edge to the new certificate
   and restart it. The operator should do this only after the rotate `apply`
   has succeeded and the wait above has elapsed.

1. Ask the runtime group operator to confirm that the edge certificate is
   the public certificate you published. Make a representative P2P connection
   request and confirm that the peer accepts it. The `kid` in a signed
   `X-Edge-Token` is the new `kid` from `changes.added`.

1. Wait another 300 seconds so requests signed with the outgoing key can
   finish. Remove each outgoing `kid` from `changes.retained`. Keep the new
   `kid` from `changes.added` (`8875a149` in the example above):

   ```sh
   restish p2p provision-config-from-pattern \
     my-org sdx-keys.r1 \
     --action apply \
     'parameters:{
       operation: delete,
       targetKid: "urn:ca:bc:sdx:edge:newrg:apstst:3a91b0e2",
       runtimeGroupName: newrg,
       environment: apstst
     }'
   ```

1. Confirm that the public JWKS URL contains the new `kid` and no retired
   `kid`. Delete the local copy of the public certificate.

The equivalent API request to publish the replacement certificate is:

```json
{
  "pattern": "sdx-keys.r1",
  "parameters": {
    "runtimeGroupName": "newrg",
    "environment": "apstst",
    "operation": "rotate",
    "certificatePem": ["<new-public-certificate-pem-format>"]
  }
}
```

To remove an outgoing key, send `action=apply` with:

```json
{
  "pattern": "sdx-keys.r1",
  "parameters": {
    "runtimeGroupName": "newrg",
    "environment": "apstst",
    "operation": "delete",
    "targetKid": "urn:ca:bc:sdx:edge:newrg:apstst:3a91b0e2"
  }
}
```

!!! note "Recovery"

    If rotate `apply` succeeds and the edge has not restarted, traffic still
    signs with the old private key and old `kid`. Both public keys are in
    JWKS, so verification continues.

    If the edge restarts before the new public key is published, signing is
    denied because the new private key has no matching `kid`. Publish the
    new certificate with `operation=rotate`, or with `operation=add` if that
    certificate is already in the set. Wait for the gateway configuration to
    propagate, then test signing again.

    To abandon a new certificate before the edge switches to it, ask the
    runtime group operator to discard it. If you already published that
    public key, remove its `kid` with `operation=delete`.

    After the edge has switched, ask the runtime group operator to restore
    the previous certificate and restart. Remove the new `kid` only after
    verifiers no longer receive traffic signed with it.

### Troubleshooting

#### Certificate renewal fails

The Edge Runtime Group renews its certificate using the existing private key.
A successful renewal does not require a key registry update because the public
key and `kid` do not change.

If certificate renewal fails:

1. The runtime group operator reviews the failed certificate renewal job logs
   and checks cluster access to the environment's certificate authority. Allow
   the scheduled job to retry transient failures while the current certificate
   remains valid.

1. If renewal cannot recover and the operator must create a new key and
   certificate, coordinate with the System Admin and follow the preparation
   and verification steps in
   [Rotate runtime group keys](#rotate-runtime-group-keys). Use `replace`
   instead of `rotate` to replace the failed key. `targetKid` is the active
   key being replaced:

   ```sh
   restish p2p provision-config-from-pattern \
     my-org sdx-keys.r1 \
     --action apply \
     'parameters:{
       operation: replace,
       targetKid: "urn:ca:bc:sdx:edge:newrg:apstst:3a91b0e2",
       certificatePem[0]: @tls-next.crt,
       runtimeGroupName: newrg,
       environment: apstst
     }'
   ```

1. Confirm that `changes.removed` contains `targetKid`, record the replacement
   `kid` from `changes.added`, and confirm that the public JWKS URL contains
   the replacement `kid`.

1. Wait at least 300 seconds after publishing the replacement key. Ask the
   runtime group operator to switch the edge to the replacement certificate
   and restart it, then make a representative P2P request and confirm that its
   `X-Edge-Token` uses the replacement `kid`.

`replace` removes `targetKid` when it publishes the replacement. Do not run the
later `operation=delete` step from the overlap rotation procedure. Unlike
`rotate`, `replace` does not retain the outgoing key for an overlap period and
may interrupt verification. Use it for failed-key recovery only. Use the
overlap rotation procedure for planned key changes.

#### Decommission runtime group

> To be documented..

Steps to decommission:

- runtime group operator uninstalls the edge
- remove default routes
- remove keys (`sdx-keys.r1` with query `action=delete` and no `operation`
  removes the entire key qualifier)
- delete runtime group

## Next steps

- [Set up organization signing](set-up-organization-signing.md): Complete organization signing setup, if applicable.
- [Managing subsystems](managing-subsystems.md): Register a subsystem and complete the applicable provider or consumer setup.

For the broader provider journey, return to
[Publish a service](../publish-a-service/overview.md). For community-hosted
setup or questions about installation, continue working with APS through
your onboarding ticket.