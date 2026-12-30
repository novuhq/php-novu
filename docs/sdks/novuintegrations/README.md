# Agents.Integrations

## Overview

### Available Operations

* [create](#create) - Create an agent integration
* [list](#list) - List agent integrations
* [update](#update) - Update an agent integration
* [delete](#delete) - Delete an agent integration
* [callPlatformApi](#callplatformapi) - Call the platform's API through an agent integration
* [subscribeToThread](#subscribetothread) - Make the agent follow a thread

## create

Create a link between an agent (by identifier) and an integration (by integration **identifier**, not the internal _id).

### Example Usage

<!-- UsageSnippet language="php" operationID="AgentIntegrationsController_addAgentIntegration" method="post" path="/v1/agents/{identifier}/integrations" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use novu;
use novu\Models\Components;

$sdk = novu\Novu::builder()
    ->setSecurity(
        'YOUR_SECRET_KEY_HERE'
    )
    ->build();

$addAgentIntegrationRequestDto = new Components\AddAgentIntegrationRequestDto();

$response = $sdk->agents->integrations->create(
    identifier: '<value>',
    novuAnalyticsSource: '<value>',
    addAgentIntegrationRequestDto: $addAgentIntegrationRequestDto

);

if ($response->agentIntegrationResponseDto !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `identifier`                                                                                         | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `novuAnalyticsSource`                                                                                | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `addAgentIntegrationRequestDto`                                                                      | [Components\AddAgentIntegrationRequestDto](../../Models/Components/AddAgentIntegrationRequestDto.md) | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `idempotencyKey`                                                                                     | *?string*                                                                                            | :heavy_minus_sign:                                                                                   | A header for idempotency purposes                                                                    |

### Response

**[?Operations\AgentIntegrationsControllerAddAgentIntegrationResponse](../../Models/Operations/AgentIntegrationsControllerAddAgentIntegrationResponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| Errors\ErrorDto                   | 414                               | application/json                  |
| Errors\ErrorDto                   | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| Errors\ValidationErrorDto         | 422                               | application/json                  |
| Errors\ErrorDto                   | 500                               | application/json                  |
| Errors\APIException               | 4XX, 5XX                          | \*/\*                             |

## list

Retrieve integration links for an agent identified by its external identifier. Supports cursor pagination via **after**, **before**, **limit**, **orderBy**, and **orderDirection**.

### Example Usage

<!-- UsageSnippet language="php" operationID="AgentIntegrationsController_listAgentIntegrations" method="get" path="/v1/agents/{identifier}/integrations" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use novu;
use novu\Models\Operations;

$sdk = novu\Novu::builder()
    ->setSecurity(
        'YOUR_SECRET_KEY_HERE'
    )
    ->build();

$request = new Operations\AgentIntegrationsControllerListAgentIntegrationsRequest(
    identifier: '<value>',
    limit: 10,
);

$response = $sdk->agents->integrations->list(
    request: $request
);

if ($response->listAgentIntegrationsResponseDto !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                                                                | Type                                                                                                                                                     | Required                                                                                                                                                 | Description                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$request`                                                                                                                                               | [Operations\AgentIntegrationsControllerListAgentIntegrationsRequest](../../Models/Operations/AgentIntegrationsControllerListAgentIntegrationsRequest.md) | :heavy_check_mark:                                                                                                                                       | The request object to use for the request.                                                                                                               |

### Response

**[?Operations\AgentIntegrationsControllerListAgentIntegrationsResponse](../../Models/Operations/AgentIntegrationsControllerListAgentIntegrationsResponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| Errors\ErrorDto                   | 414                               | application/json                  |
| Errors\ErrorDto                   | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| Errors\ValidationErrorDto         | 422                               | application/json                  |
| Errors\ErrorDto                   | 500                               | application/json                  |
| Errors\APIException               | 4XX, 5XX                          | \*/\*                             |

## update

Update which integration a link points to (by integration **identifier**, not the internal _id), and which platform events Novu forwards to the agent bridge as `onPlatformEvent`.

### Example Usage

<!-- UsageSnippet language="php" operationID="AgentIntegrationsController_updateAgentIntegration" method="patch" path="/v1/agents/{identifier}/integrations/{agentIntegrationId}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use novu;
use novu\Models\Components;

$sdk = novu\Novu::builder()
    ->setSecurity(
        'YOUR_SECRET_KEY_HERE'
    )
    ->build();

$updateAgentIntegrationRequestDto = new Components\UpdateAgentIntegrationRequestDto(
    platformEvents: new Components\AgentIntegrationPlatformEventsDto(
        forward: [
            'link_shared',
        ],
    ),
);

$response = $sdk->agents->integrations->update(
    identifier: '<value>',
    agentIntegrationId: '<id>',
    updateAgentIntegrationRequestDto: $updateAgentIntegrationRequestDto

);

if ($response->agentIntegrationResponseDto !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `identifier`                                                                                               | *string*                                                                                                   | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `agentIntegrationId`                                                                                       | *string*                                                                                                   | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `updateAgentIntegrationRequestDto`                                                                         | [Components\UpdateAgentIntegrationRequestDto](../../Models/Components/UpdateAgentIntegrationRequestDto.md) | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `idempotencyKey`                                                                                           | *?string*                                                                                                  | :heavy_minus_sign:                                                                                         | A header for idempotency purposes                                                                          |

### Response

**[?Operations\AgentIntegrationsControllerUpdateAgentIntegrationResponse](../../Models/Operations/AgentIntegrationsControllerUpdateAgentIntegrationResponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| Errors\ErrorDto                   | 414                               | application/json                  |
| Errors\ErrorDto                   | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| Errors\ValidationErrorDto         | 422                               | application/json                  |
| Errors\ErrorDto                   | 500                               | application/json                  |
| Errors\APIException               | 4XX, 5XX                          | \*/\*                             |

## delete

Delete a specific agent-integration link by its document id.

### Example Usage

<!-- UsageSnippet language="php" operationID="AgentIntegrationsController_removeAgentIntegration" method="delete" path="/v1/agents/{identifier}/integrations/{agentIntegrationId}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use novu;

$sdk = novu\Novu::builder()
    ->setSecurity(
        'YOUR_SECRET_KEY_HERE'
    )
    ->build();



$response = $sdk->agents->integrations->delete(
    identifier: '<value>',
    agentIntegrationId: '<id>'

);

if ($response->statusCode === 200) {
    // handle response
}
```

### Parameters

| Parameter                         | Type                              | Required                          | Description                       |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `identifier`                      | *string*                          | :heavy_check_mark:                | N/A                               |
| `agentIntegrationId`              | *string*                          | :heavy_check_mark:                | N/A                               |
| `idempotencyKey`                  | *?string*                         | :heavy_minus_sign:                | A header for idempotency purposes |

### Response

**[?Operations\AgentIntegrationsControllerRemoveAgentIntegrationResponse](../../Models/Operations/AgentIntegrationsControllerRemoveAgentIntegrationResponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| Errors\ErrorDto                   | 414                               | application/json                  |
| Errors\ErrorDto                   | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| Errors\ValidationErrorDto         | 422                               | application/json                  |
| Errors\ErrorDto                   | 500                               | application/json                  |
| Errors\APIException               | 4XX, 5XX                          | \*/\*                             |

## callPlatformApi

Calls the chat platform's own API (e.g. Slack `chat.unfurl`) with the credentials Novu holds for the integration. The platform's status and body come back unchanged. Available for agents connected through your own app, behind platform events.

### Example Usage

<!-- UsageSnippet language="php" operationID="PlatformApiController_callPlatformApi" method="post" path="/v1/agents/{identifier}/integrations/{integrationIdentifier}/platform-api" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use novu;
use novu\Models\Components;

$sdk = novu\Novu::builder()
    ->setSecurity(
        'YOUR_SECRET_KEY_HERE'
    )
    ->build();

$platformApiProxyRequestDto = new Components\PlatformApiProxyRequestDto(
    method: Components\Method::Post,
    path: '/chat.unfurl',
);

$response = $sdk->agents->integrations->callPlatformApi(
    identifier: '<value>',
    integrationIdentifier: '<value>',
    platformApiProxyRequestDto: $platformApiProxyRequestDto

);

if ($response->platformApiProxyResponseDto !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `identifier`                                                                                   | *string*                                                                                       | :heavy_check_mark:                                                                             | Agent identifier.                                                                              |
| `integrationIdentifier`                                                                        | *string*                                                                                       | :heavy_check_mark:                                                                             | Integration identifier.                                                                        |
| `platformApiProxyRequestDto`                                                                   | [Components\PlatformApiProxyRequestDto](../../Models/Components/PlatformApiProxyRequestDto.md) | :heavy_check_mark:                                                                             | N/A                                                                                            |
| `idempotencyKey`                                                                               | *?string*                                                                                      | :heavy_minus_sign:                                                                             | A header for idempotency purposes                                                              |

### Response

**[?Operations\PlatformApiControllerCallPlatformApiResponse](../../Models/Operations/PlatformApiControllerCallPlatformApiResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| Errors\ErrorDto                        | 414                                    | application/json                       |
| Errors\ErrorDto                        | 400, 401, 403, 404, 405, 409, 413, 415 | application/json                       |
| Errors\ValidationErrorDto              | 422                                    | application/json                       |
| Errors\ErrorDto                        | 500                                    | application/json                       |
| Errors\APIException                    | 4XX, 5XX                               | \*/\*                                  |

## subscribeToThread

Starts a conversation from a channel message that did not mention the agent. The message goes to `onMessage`, and so does every later message in its thread, whatever the reply policy. Subscribing to the same message again does nothing. Slack only, for agents connected through your own app, behind platform events.

### Example Usage

<!-- UsageSnippet language="php" operationID="ThreadSubscriptionsController_subscribeToThread" method="post" path="/v1/agents/{identifier}/integrations/{integrationIdentifier}/thread-subscriptions" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use novu;
use novu\Models\Components;

$sdk = novu\Novu::builder()
    ->setSecurity(
        'YOUR_SECRET_KEY_HERE'
    )
    ->build();

$subscribeToThreadRequestDto = new Components\SubscribeToThreadRequestDto(
    channelId: 'C0123456789',
    messageId: '1735290000.000100',
);

$response = $sdk->agents->integrations->subscribeToThread(
    identifier: '<value>',
    integrationIdentifier: '<value>',
    subscribeToThreadRequestDto: $subscribeToThreadRequestDto

);

if ($response->subscribeToThreadResponseDto !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `identifier`                                                                                     | *string*                                                                                         | :heavy_check_mark:                                                                               | Agent identifier.                                                                                |
| `integrationIdentifier`                                                                          | *string*                                                                                         | :heavy_check_mark:                                                                               | Integration identifier.                                                                          |
| `subscribeToThreadRequestDto`                                                                    | [Components\SubscribeToThreadRequestDto](../../Models/Components/SubscribeToThreadRequestDto.md) | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `idempotencyKey`                                                                                 | *?string*                                                                                        | :heavy_minus_sign:                                                                               | A header for idempotency purposes                                                                |

### Response

**[?Operations\ThreadSubscriptionsControllerSubscribeToThreadResponse](../../Models/Operations/ThreadSubscriptionsControllerSubscribeToThreadResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| Errors\ErrorDto                        | 414                                    | application/json                       |
| Errors\ErrorDto                        | 400, 401, 403, 404, 405, 409, 413, 415 | application/json                       |
| Errors\ValidationErrorDto              | 422                                    | application/json                       |
| Errors\ErrorDto                        | 500                                    | application/json                       |
| Errors\APIException                    | 4XX, 5XX                               | \*/\*                                  |