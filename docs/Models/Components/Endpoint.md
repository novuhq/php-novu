# Endpoint

Endpoint data specific to the channel type. Secret fields (a PagerDuty routing key, an Opsgenie API key, a Grafana OnCall url and auth token, a tool webhook url and header values) are returned in full to a secret key. Dashboard members who can manage integrations get them masked to their first and last characters; other members, OAuth apps and keyless environments get a run of "•" alone. Send a masked value back on update to keep the stored secret; with a new url, send header values and the auth token again in full.


## Supported Types

### `Components\SlackChannelEndpointDto`

```php
/**
* @var \novu\Models\Components\SlackChannelEndpointDto
*/
Components\SlackChannelEndpointDto $value = /* values here */
```

### `Components\SlackUserEndpointDto`

```php
/**
* @var \novu\Models\Components\SlackUserEndpointDto
*/
Components\SlackUserEndpointDto $value = /* values here */
```

### `Components\WebhookEndpointDto`

```php
/**
* @var \novu\Models\Components\WebhookEndpointDto
*/
Components\WebhookEndpointDto $value = /* values here */
```

### `Components\PhoneEndpointDto`

```php
/**
* @var \novu\Models\Components\PhoneEndpointDto
*/
Components\PhoneEndpointDto $value = /* values here */
```

### `Components\MsTeamsChannelEndpointDto`

```php
/**
* @var \novu\Models\Components\MsTeamsChannelEndpointDto
*/
Components\MsTeamsChannelEndpointDto $value = /* values here */
```

### `Components\MsTeamsUserEndpointDto`

```php
/**
* @var \novu\Models\Components\MsTeamsUserEndpointDto
*/
Components\MsTeamsUserEndpointDto $value = /* values here */
```

### `Components\TelegramChatEndpointDto`

```php
/**
* @var \novu\Models\Components\TelegramChatEndpointDto
*/
Components\TelegramChatEndpointDto $value = /* values here */
```

### `Components\WebexRoomEndpointDto`

```php
/**
* @var \novu\Models\Components\WebexRoomEndpointDto
*/
Components\WebexRoomEndpointDto $value = /* values here */
```

### `Components\WebexPersonEndpointDto`

```php
/**
* @var \novu\Models\Components\WebexPersonEndpointDto
*/
Components\WebexPersonEndpointDto $value = /* values here */
```

### `Components\LineUserEndpointDto`

```php
/**
* @var \novu\Models\Components\LineUserEndpointDto
*/
Components\LineUserEndpointDto $value = /* values here */
```

### `Components\PagerDutyServiceEndpointDto`

```php
/**
* @var \novu\Models\Components\PagerDutyServiceEndpointDto
*/
Components\PagerDutyServiceEndpointDto $value = /* values here */
```

### `Components\OpsgenieIntegrationEndpointDto`

```php
/**
* @var \novu\Models\Components\OpsgenieIntegrationEndpointDto
*/
Components\OpsgenieIntegrationEndpointDto $value = /* values here */
```

### `Components\GrafanaOnCallIntegrationEndpointDto`

```php
/**
* @var \novu\Models\Components\GrafanaOnCallIntegrationEndpointDto
*/
Components\GrafanaOnCallIntegrationEndpointDto $value = /* values here */
```

### `Components\ToolWebhookEndpointDto`

```php
/**
* @var \novu\Models\Components\ToolWebhookEndpointDto
*/
Components\ToolWebhookEndpointDto $value = /* values here */
```

