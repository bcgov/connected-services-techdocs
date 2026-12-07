---
title: Event management
---

# Event management

## At a glance

**On this page:** Publishing an event-based service, configuring publisher and webhook endpoints, and sending messages.

**When to use it:** When exploring experimental event-based messaging in the LAB environment.

**Who is involved:** Subsystem Owners from organizations publishing or consuming events.

!!! warning "Preview"

    This feature is in `preview` only, which means it is experimental.
    It is available in our `LAB` environment as is.

## How event management works

Event management enables organizations to publish and consume event-based messages through P2P using AsyncAPI services. It supports scenarios where consumers need to receive information when an event occurs, rather than requesting information directly from an API.

The provider registers an AsyncAPI service and configures a publisher endpoint for sending messages. After a consumer's connection is approved, the consumer configures a webhook to receive messages from the publisher.

## Technical reference

This page shows how to publish an AsyncAPI service that can be used to publish messages
and for consumers to setup webhooks to receive messages.

The steps described in this page are performed by the following roles:

| Role | Function |
|---|---|
| Subsystem Owner | Subsystem-level role for managing services for a subsystem |

Use cases:

- Register an async service
- Configure a publisher endpoint
- Connecting a service
- Configure a webhook
- Publishing a message

### Prerequisites

- [Install Restish CLI](../getting-started-with-p2p/reference/restish-cli.md)

### Register an async service

=== "Restish CLI"

    Help information about the operation:

    ```sh
    restish p2p upsert-oas-service
    ```

    Example:

    ```sh
    restish p2p upsert-oas-service \
      ministry-of-citz \
      --subsystem MY-NEW-SUBSYSTEM \
      --rsh-header "Content-Type: application/json" \
      < asyncapi.yaml
    ```

### Configure a publisher endpoint

This sets up a protected URL that can be used by the Resource Server to publish
messages on the topics described in the AsyncAPI.
It uses the `events-publisher.r1`
[gateway pattern](../getting-started-with-p2p/reference/gateway-patterns.md).

=== "Restish CLI"

    Help information about the operation:

    ```sh
    restish p2p provision-config-from-pattern
    ```

    Example call:

    ```sh
    restish p2p provision-config-from-pattern \
      ministry-of-citz events-publisher.r1 \
      --action apply \
      parameters:{serviceId:"LAB.USR.ACOPE.HELLO-WORLD-APPLICATION.v0"}
    ```

    The output from this call will be a `publisher_url` that the Resource
    Server will be able to securely call to send messages.

### Connecting a service

With the async service published, clients can request access to the AsyncAPI service.

All the same security controls that are in place for OpenAPIs, are also available for AsyncAPIs.

The how to guide for making connections is at [Connecting a service](../getting-started-with-p2p/setup-and-management/connecting-a-service.md).

### Configure a webhook

Once a connection has been approved, the client is able to configure the webhook
details so that it can start to receive messages from the publisher.

=== "Restish CLI"

    Help information about the operation:

    ```sh
    restish p2p provision-config-from-pattern
    ```

    Example call:

    ```sh
    echo '
      {
        "parameters": {
          "connId": "42",
          "clientId": "LAB.MIN.CITZ.SDG-FE",
          "serviceId": "LAB.USR.ACOPE.HELLO-WORLD-APPLICATION.v0",
          "webhookUrl": "https://bright-island-08.webhook.cool"
        }
      }' | \
    restish p2p provision-config-from-pattern \
      ministry-of-citz \
      --action apply
    ```

### Publishing a message

The RS published an AsyncAPI spec to state all the events it will publish.

The RS will use its local runtime group publisher endpoint to send a message.

The client authentication will use the same approach described in the
[P2P Data Access Protocol](../getting-started-with-p2p/reference/data-access-protocol.md) document.

```sh
curl -v -H "Host:internal.share0.servers.sdx" \
  http://localhost:8000/sdx/1/815a243837865c1ed61e94c0/messages \
  -H "Content-Type: application/json" \
  -d '{"value":{"note":"return it!"}}'
```

The return, if successful, is a `202 Accepted`, payload:

```json
{
  "topicName": "Event-LAB.USR.ACOPE.HELLO-WORLD-APPLICATION.v0",
  "partition": 0,
  "errorCode": 0,
  "baseOffset": "0",
  "logAppendTime": "-1",
  "logStartOffset": "0"
}
```