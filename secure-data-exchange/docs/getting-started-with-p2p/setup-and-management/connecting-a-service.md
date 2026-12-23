---
title: Connecting a service
---

# Connecting a service

## At a glance

**On this page:** Requesting access, reviewing provider decisions, confirming provisioning, calling a service and revoking access.

**When to use it:** When requesting or managing access to a service provided through P2P.

**Who is involved:** Consumer CSS integration requesters, provider Access Managers, provider and consumer technical leads, and the people responsible for subsystem and gateway configuration.

## How a connection is established

Consumers request access through Common Hosted Single Sign-on (CSS). An automatic check confirms whether the consumer organization is set up in P2P and its subsystem is linked to the intended CSS integration. A request reaches the provider for review only after that linking is complete.

The provider's Access Manager reviews the request in Member Console in the SDX Catalogue and decides whether to approve it.

Approval alone does not mean the connection is ready to use. The consumer must also confirm that CSS has received the approved scopes and that the connection is active and provisioned before testing.

Where configured, P2P exchanges the user token across privacy zones so the subject identifies the user in the target zone.

```mermaid
flowchart TD
    A["Consumer requests access through CSS"] --> B{"Automatic check: P2P organization setup and CSS integration linking complete?"}
    B -->|No| C["Request held until required P2P setup is complete"]
    B -->|Yes| D["Provider Access Manager reviews the request in Member Console"]
    D --> I["Provider Access Manager contacts the consumer to understand their intended use of the service"]
    I --> E{"Access approved?"}
    E -->|No| F["Consumer receives the decision"]
    E -->|Yes| G(["Automatic provisioning completes"])
    G --> H["Consumer confirms access and tests the service"]

    classDef default fill:#D8EAFD,stroke:#013366,color:#2D2D2D,stroke-width:2px;
```

If the consumer's CSS access request is held because P2P organization setup or subsystem linking is needed, follow the [Organization onboarding overview](organization-onboarding-overview.md) and [Managing subsystems](managing-subsystems.md). The consumer's System Admin confirms completion through the onboarding ticket so the P2P operator can resume the held request.

The technical instructions below apply when the consumer organization is onboarded and its subsystem is linked to the intended CSS integration. For the wider consumer journey, see [Consume a service](../consume-a-service/overview.md).

## Technical reference

The following instructions cover consumer access requests, provider review and decisions, provisioning checks, service calls and connection cleanup.

| Role | Function |
|---|---|
| Consumer CSS integration requester | A product owner or technical contact who submits the integration and access request through CSS |
| Provider Access Manager | Review requests, approve or reject access and revoke approved connections |
| Provider and consumer technical leads | Help confirm connection readiness and coordinate resolution of provisioning issues with APS, as needed |

### Prerequisites

- Complete [organization onboarding](onboarding-an-organization.md) and
  [subsystem registration](managing-subsystems.md), linking your consumer
  subsystem to the intended CSS integration client.
- Have permission to manage that CSS integration and identify the provider
  service/version and requested scopes from its catalogue/OpenAPI description.
- Use matching CSS, catalogue and runtime [environments](../environments.md).
- Provider decisions require the **Access Manager** role on the provider
  subsystem. Sign-in alone does not grant that role.

### Request access through Common SSO (consumer)

1. Open the **Common SSO** link for your
   [environment](../environments.md) and sign in.
1. Open the integration that will call the API. Use the
   integration and environment linked to your P2P consumer subsystem.
1. In that integration's P2P access-request flow, select the provider service and
   the scopes your application needs. Review the service, target environment
   and requested scopes before submitting.
1. Submit the request and retain its submission identifier and the consumer and
   service identifiers for follow-up with the provider's Access Manager.
1. The provider's Access Manager will contact you to discuss your intended
   use of the service before making an access decision. A submitted request
   does not itself grant access. After approval, confirm the integration has
   received the approved scopes and the P2P connection is provisioned before
   testing a service call.

### Review a request in the SDX Catalogue (provider)

1. Open the **SDX Catalogue** link for your
   [environment](../environments.md) and sign in.
1. Open **Member Console**, then **Connection Requests** (`/connections`). Select
   the provider organization and the intended environment. Requests are grouped
   by subsystem; locate the consumer-to-service pair for your service.
1. For a pending request, select **Approve / Reject**. Check the policy is
   `SDX.R1.00`, the environment, consumer and service identifiers, requester,
   submission ID, integration/client ID and requested scopes.
1. Contact the consumer's Subsystem Owner and Technical Lead to understand their
   intended use of the service. The access request identifies what access is
   being requested but not why it is needed.

    During the discussion, cover the following topics as applicable:

    - The consumer's intended use of the service or data and whether the
      requested access and scopes meet their needs.
    - Any required adjustments to the connection, including custom gateway
      controls such as rate limiting.
    - Any additional provider-specific onboarding processes or prerequisites.
    - Any obligations the provider has to return information confirming that
      a requested service or action has been completed. For example, this
      information may be required to support the Single Digital Gateway or
      other digital services.
    - How applicable requirements and obligations are reflected in policy
      agreements.

    Before recording the access decision in the SDX Catalogue, communicate
    the decision, reasons and next steps to the consumer. Explain that they
    will receive an email confirming the decision. The email does not include
    the reasons for approval or rejection.

1. Once the review is complete, proceed with the access decision.
   **Cancel** closes the review without making a decision.


### Approve or reject in the SDX Catalogue (provider)

In the review dialog, select **Approve** to approve the request or **Reject** to
remove the pending request. Check the result message after returning to the
list. If an error is displayed, the action has not been confirmed; review the
error and refresh the list before retrying.

After approval, expand **Connection details** to review the provisioner status
and any diagnostic message. An **Approved** connection is not necessarily
**Active**: activation and the required R1 gateway resources must also be ready.
Coordinate outstanding provisioning with the subsystem's technical lead; see
[SDX.R1.00 connection resources](connection-resources.md#sdxr100-policy). The consumer should check CSS scope synchronization and test with an
appropriate new token before relying on access. Approval does not replace
technical gateway setup.

To review existing access later, return to **Connection Requests**, select the
same provider organization/environment, locate the connection and expand
**Connection details**. Check its client/service pair, scopes, approval/active
state and provisioner status before changing access.

### Confirm provisioning and call the service (consumer)

1. Confirm the provider approved the intended service and scopes, CSS synchronized
   those grants, and the P2P connection is active and provisioned on both
   edges. Ask the technical lead or APS team to resolve provisioning errors
   before testing.
1. Obtain a fresh user access token through your integration's supported CSS
   authentication flow for the intended environment and approved scopes. A
   token used to manage P2P is separate from the token your application sends
   to the API.
1. Confirm the token meets the consumer endpoint's issuer/audience requirements.
   When token exchange is enabled, its original `aud` must include the
   configured P2P exchange client ID and any target resource audiences. The
   exchange transfers scopes from the verified token; it does not grant
   additional access. Confirm target privacy-zone scope setup with APS/Common
   SSO before activation; see
   [token-exchange scopes and audiences](connection-resources.md#token-exchange-scopes).
1. Call your consumer runtime's `consumerEndpoint` (or the configured override),
   using the registered service `name` as `serviceId` and your subsystem ID as
   `X-Client-Id`:

   ```sh
   curl 'https://<consumer-runtime-host>/sdx/0/<serviceId>/<operation-path>' \
     -H 'X-Client-Id: <consumer-subsystem-id>' \
     -H "Authorization: Bearer ${ACCESS_TOKEN}"
   ```

   Use the service's documented method and operation path. The token's
   authorized client must be allowed for the selected consumer subsystem. See
   [Connection resources](connection-resources.md).

1. Verify an actual service operation with the provider, including approved scopes
   and target-zone identity when exchange applies. `/hello` tests the provider
   edge only. Check that missing/invalid credentials and unapproved access are
   denied.

### Revoke access in the SDX Catalogue (Access Manager)

Revocation removes an existing approved connection. To reject an unapproved
request, use **Approve / Reject** instead.

1. In **Member Console → Connection Requests**, select the provider organization
   and environment, and find the approved consumer-to-service connection.
   Confirm the consumer, service and scopes before proceeding.
1. If the connection is active, select **Customize...**, clear **Active**, then
   select **Save**. Coordinate this step with the subsystem's technical lead if
   your account is not permitted to change activation. Wait for the provisioner
   to remove the gateway configuration on both sides; review **Connection
   details** for progress or errors.
1. Select **Revoke access** and review the confirmation dialog. Confirm only when
   you intend to remove that connection; this action deletes the connection,
   rather than merely pausing it.
1. Check the result message and refresh the list to confirm the connection is
   gone. If deletion reports remaining gateway configuration, wait for cleanup
   or ask the technical lead/APS team to resolve the provisioner error, then
   retry. An error message is not confirmation that access was revoked.
1. Coordinate with the consumer to confirm CSS has processed the revocation and
   removed the corresponding integration access/scopes. Verify the service is
   no longer accessible through the revoked connection; do not infer immediate
   invalidation of already issued tokens from the UI message alone.

The UI performs the connection deletion on your behalf, replacing the Restish
commands in
[deleting a connection](#deleting-a-connection).
Reinstating access after deletion requires a new request and approval. If a
connection or action is missing, confirm the provider organization, environment
and subsystem role with your administrator.

<!-- prettier-ignore -->
!!! note "Associating an OAuth integration client with a connection"
    `requesterDetails.client.clientId` (used for
    `sdx-p2p-consumer-access.r1`/ACL and, when configured, `consumerMatch`) is
    provisioner-managed. It cannot be written directly through the P2P
    management API — attempting a direct `upsert-connection` update of
    `requesterDetails` returns `HTTP 400`. Registering an `integrationClientId`
    on the consumer subsystem (see
    [Register an P2P Subsystem](managing-subsystems.md)) is only the first
    half of the relationship: the field is populated by calling the supported
    `POST /v1/integrations/{clientId}/access-requests` operation on the P2P
    Partner Authorization Services API, which validates the requested scopes
    against the registered OAD and writes the requester metadata with trusted
    provisioner credentials. That API uses a separate base URL and bearer-token
    audience from the main P2P API — consult the APS team for the current
    Restish/API configuration for it. Before enabling strict `consumerMatch`,
    verify that the connection contains the integration client and that the Kong
    consumer created by `sdx-p2p-consumer-access.r1` exists, since enabling
    `consumerMatch` ahead of a matching consumer blocks legitimate traffic.

### Troubleshooting token-exchange scopes and audiences

#### Original token does not authorize the P2P exchange client

When token exchange is enabled, the verified original token's `aud` claim must
contain the consumer `tokenExchange.clientId`. If the value is missing, the
claim is malformed, or it is not a string or array of strings, P2P returns HTTP
400 without calling the authorization server:

```json
{
  "message": "The supplied token is not authorized for SDX token exchange. Refer to the SDX documentation and use request ID <request-id> when requesting support.",
  "error": {
    "code": "SDX_TOKEN_EXCHANGE_NOT_AUTHORIZED"
  }
}
```

The `<request-id>` in the message matches the `X-Kong-Request-Id` response
header and the diagnostic P2P Kong log entry. The public response does not
contain the original audiences, configured client ID, token, or authorization
server details.

The requesting client is responsible for requesting any audience required by the
provider API or another downstream resource. P2P propagates those verified
original audiences and removes exact duplicates. Retaining the P2P exchange
client allows the provider to use the exchanged token for a subsequent P2P call.
An original token containing only the P2P exchange client is valid when no
target resource requires another audience.

The optional plugin setting `tokenExchange.audience` adds one configured
audience to the exchange request. When present, P2P merges it with the verified
original audiences and removes duplicates. This supports both connections that
use a configured audience and connections whose target audiences are already
present in the original token. Current provisioning policies may require or
supply the configured value.

#### Original token has no usable scope claim (E4)

Verified-subject scope derivation fails before the token endpoint is called when
the verified token is unavailable, its `scope` claim is missing or is not a
string, or the claim is empty or contains only whitespace. Each condition
returns HTTP 500:

```json
{
  "message": "Token exchange failed",
  "error": { "code": "E4" }
}
```

This E4 response does not include a request ID. Kong logs
`Unable to derive token exchange scopes:` followed by
`verified subject token is unavailable`,
`verified subject token has no string scope claim`, or
`verified subject token has an empty scope claim`.

#### P2P exchange client cannot request a scope or audience

The P2P token-exchange client must be permitted to request every scope and
audience sent in the exchange. If the authorization server rejects the exchange
because a requested scope or audience is unavailable, P2P returns HTTP 500 with
a generic response:

```json
{
  "message": "The SDX token-exchange client is not configured to complete this request. Refer to the SDX Kong token-exchange plugin logs using request ID <request-id> for details.",
  "error": {
    "code": "SDX_TOKEN_EXCHANGE_CONFIGURATION_ERROR"
  }
}
```

The `<request-id>` in the message matches the `X-Kong-Request-Id` response
header. Provide that value to the P2P support team. P2P operators can use it to
find the diagnostic entry in the Kong token-exchange plugin logs. That entry
records the authorization server status and error code, requested scopes, and
audiences.

The client response does not include the requested scopes, audience,
authorization server response or error description, client assertion, or tokens.

An explicit granted scope set that differs from the requested set is a warning,
not an exchange failure. P2P continues with the successful exchanged token, and
the provider's normal token validation and authorization rules apply.

### CLI alternative for connection cleanup

#### Deleting a connection

To delete a connection request, first make the connection inactive:

```sh
restish p2p upsert-connection \
  my-org \
  clientId: MIN.MYORG.MY-NEW-SUBSYSTEM, \
  serviceId: LAB.MIN.MYORG.EFV-ICBC.v0, \
  isActive: false
```

Then delete the connection using its unique identifier.

=== "Restish CLI"

    Help information about the operation:

    ```sh linenums="0"
    restish p2p delete-connection
    ```

    Example call:

    ```sh
    restish p2p delete-connection \
      ministry-of-citz 2010
    ```

=== "Reference"

    - **API** `DELETE /organizations/{org}/connections/{id}`

    Parameters:

    - `{org}=<your-organization>`
    - `{id}=<connection-request-id>`

    The `{org}` value can be the consumer organization or the provider
    organization for the connection request.

    Successful response:

    ```json
    {
      "result": "deleted",
      "id": "1"
    }
    ```

    If gateway configuration still exists on either side, P2P rejects the
    request. Remove the remaining gateway configuration and try again.

## Next steps

- [Connection resources](connection-resources.md): Review the connection policies and configuration referenced in the technical instructions.
- [Publish a service](../publish-a-service/overview.md): Return to the provider journey.
- [Consume a service](../consume-a-service/overview.md): Return to the consumer journey.
