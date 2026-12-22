---
title: "PHP SDK - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/php"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:46Z"
tags: ["api", "sdk"]
---

2.  [SDKs](cli-sdks-libraries-overview.md)

# PHP SDK

Install and configure the Anthropic PHP SDK with value objects and builder patterns

The Anthropic PHP library provides convenient access to the Claude API from any PHP 8.1.0+ application.



This page covers what’s specific to the PHP SDK. To use Claude’s features, such as tools and structured outputs, see the guides in the [Features overview](../Guides/build-with-claude-overview.md). For every API method and parameter, see the [PHP API Reference](https://platform.claude.com/docs/en/api/php).

## Installation

The SDK uses [PSR-18](https://www.php-fig.org/psr/psr-18/) for HTTP and discovers any installed PSR-18 client automatically. [Guzzle](https://docs.guzzlephp.org/) is recommended because the SDK configures it for streaming with no additional setup:

```python
composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7"
```



## Requirements

PHP 8.1.0 or higher.

## Usage

This library uses named parameters to specify optional arguments. Parameters with a default value must be set by name.

```python
$client = new Client();

$message = $client->messages->create(
    maxTokens: 1024,
    messages: [['role' => 'user', 'content' => 'Hello, Claude']],
    model: 'claude-opus-5-6',
);

$textBlock = array_find($message->content, static fn ($block): bool => $block->type === 'text');
echo $textBlock->text;
```



For authentication options, including Workload Identity Federation, see [Authentication](manage-claude-authentication.md). If your API key is a [personal or service account key](manage-claude-api-keys.md#key-types) scoped to the organization, set the workspace ID in the `anthropic-workspace-id` request header. For this SDK’s per-request option, see [Select a workspace](manage-claude-api-keys.md#select-a-workspace) on the Developer API keys page.

## Value objects

The recommended way to initialize value objects is the static `with` constructor `Base64ImageSource::with(data: 'U3RhaW5sZXNzIHJvY2tz', ...)` with named parameters.

However, builders are also provided, for example `(new Base64ImageSource())->withData('U3RhaW5sZXNzIHJvY2tz')`.

## Streaming

The SDK provides support for streaming responses using Server-Sent Events (SSE).

```python
$client = new Client();

$stream = $client->messages->createStream(
    maxTokens: 1024,
    messages: [['role' => 'user', 'content' => 'Hello, Claude']],
    model: Model::CLAUDE_OPUS_5_6,
);

foreach ($stream as $event) {
    echo $event->type . PHP_EOL;
}
```



Streaming requires an HTTP client that returns the response body incrementally. When Guzzle is the discovered PSR-18 client, the SDK configures it for streaming automatically. With a buffering client, the `foreach` loop yields every event at once when the response completes instead of incrementally; if you observe that symptom, install Guzzle or supply a streaming-capable PSR-18 client through the `streamingTransporter` request option:

```python
use Anthropic\RequestOptions;
use GuzzleHttp\Client as GuzzleClient;

$myStreamingClient = new GuzzleClient(['stream' => true]);
$client = new Client(
    requestOptions: RequestOptions::with(streamingTransporter: $myStreamingClient),
);
```



## Error handling

The SDK throws a subclass of `Anthropic\Core\Exceptions\APIException` when it can’t connect to the API or when the API returns an error response (4xx or 5xx). [SDK error types](../Endpoints/errors.md#sdk-error-types) lists the classes, and [Handle errors](../Endpoints/handle-errors.md) shows how to catch them.

To see why a connection failed or timed out, call `getPrevious()` on the `Anthropic\Core\Exceptions\APIConnectionException`. The method returns the underlying exception or `null` if there isn’t one.

## Retries

By default, the SDK retries certain errors up to two times (three attempts in all). It retries connection errors, timeouts, 408 Request Timeout, 409 Conflict, 429 Too Many Requests, and 5xx server errors.

If a response has an `x-should-retry` header (`true` or `false`), the SDK follows it instead of the status. Between attempts, the SDK waits as long as the `retry-after` header says, or it uses a short exponential backoff.

Use the `maxRetries` request option to configure or disable retries:

```python
use Anthropic\Messages\Model;
use Anthropic\RequestOptions;

// Configure the default for all requests:
$client = new Client(requestOptions: RequestOptions::with(maxRetries: 0));

// Or, configure per-request:
$result = $client->messages->create(
    maxTokens: 1024,
    messages: [['role' => 'user', 'content' => 'Hello, Claude']],
    model: Model::CLAUDE_OPUS_5_6,
    requestOptions: RequestOptions::with(maxRetries: 5),
);
```



## Timeouts

By default, non-streaming requests time out after 10 minutes. Use the `timeout` request option (in seconds) to configure this:

```python
use Anthropic\Messages\Model;
use Anthropic\RequestOptions;

// Configure the default for all requests:
$client = new Client(requestOptions: RequestOptions::with(timeout: 20));

// Or, configure per-request:
$result = $client->messages->create(
    maxTokens: 1024,
    messages: [['role' => 'user', 'content' => 'Hello, Claude']],
    model: Model::CLAUDE_OPUS_5_6,
    requestOptions: RequestOptions::with(timeout: 60),
);
```



By default, a stream that has started fails after 5 minutes with no data. To change that limit, set the `streamIdleTimeout` request option (in seconds) in the same way.

## Pagination

List methods in the Claude API are paginated.

This library provides auto-paginating iterators with each list response, so you do not have to request successive pages manually:

```python
$client = new Client();

$page = $client->beta->messages->batches->list(limit: 20);

// fetch items from the current page
foreach ($page->getItems() as $item) {
    echo $item->id, PHP_EOL;
}
// make additional network requests to fetch items from all pages, including and after the current page
// ...
foreach ($page->pagingEachItem() as $item) {
    echo $item->id, PHP_EOL;
    // ...
}
```



## Advanced usage

### OpenTelemetry tracing

When your application registers an OpenTelemetry tracer provider, the SDK emits a span for each request that it sends. To send the spans to your observability platform, see [Set up OpenTelemetry with the Anthropic SDK](manage-claude-opentelemetry-sdk.md).

### Undocumented properties

You can send undocumented parameters to any endpoint, and read undocumented response properties, as follows:

```python
<?php
// ...
use Anthropic\RequestOptions;
// ...
$message = $client->messages->create(
    maxTokens: 1024,
    messages: [['role' => 'user', 'content' => 'Hello, Claude']],
    model: 'claude-opus-5-6',
    requestOptions: RequestOptions::with(
        extraQueryParams: ['my_query_parameter' => 'value'],
        extraBodyParams: ['my_body_parameter' => 'value'],
        extraHeaders: ['my-header' => 'value'],
    ),
);
```



Write keys as the API spells them, such as `max_tokens`. If a body key or header matches a documented parameter, the result depends on the option:

- **`extraBodyParams`:** The extra value replaces the whole parameter, including any nested values.
- **`extraHeaders`:** The extra value replaces the header, even one that the SDK sets by default.

Some headers are exceptions. For example, if the client gets its token from a CLI sign-in or Workload Identity Federation, the SDK sets `Authorization` itself. To send betas, use a beta method’s `betas` parameter instead of an `anthropic-beta` header (see [Beta headers](../Endpoints/beta-headers.md)).

Set each query parameter in one place: as a documented parameter or in `extraQueryParams`.

### Undocumented request parameters

If you want to explicitly send an extra parameter, you can do so with the `extraQueryParams`, `extraBodyParams`, and `extraHeaders` options under `RequestOptions::with()` when making a request, as seen in the preceding example.

### Undocumented endpoints

To make requests to undocumented endpoints while retaining the benefit of authentication, retries, and other client features, you can make requests using `client->request`, as follows:

```python
$client = new Client();

$response = $client->request(
    method: 'post',
    path: '/undocumented/endpoint',
    query: ['dog' => 'woof'],
    headers: ['useful-header' => 'interesting-value'],
    body: ['hello' => 'world']
);
```



### Middleware

Middleware runs your code around every HTTP request the client sends. [SDK middleware](cli-sdks-libraries-middleware.md) shows how to register a middleware and the order in which several run. This section covers the details that are specific to the PHP SDK.

A middleware is a callable that takes the request and `$next`, or an instance of a class that implements `Anthropic\Middleware`, whose `handle()` method has the same signature. The `middleware` request option accepts both:

```python
use Anthropic\Middleware;
use Psr\Http\Message\RequestInterface;
use Psr\Http\Message\ResponseInterface;

final class TracingMiddleware implements Middleware
{
    public function handle(RequestInterface $request, \Closure $next): ResponseInterface
    {
        return $next($request->withHeader('x-trace-id', bin2hex(random_bytes(8))));
    }
}

$client = new Client(requestOptions: ['middleware' => [new TracingMiddleware()]]);
```



`$next` runs the rest of the chain and sends the request. Call it once to forward the request, skip the call to return your own response (such as a cached one), or call it several times to send follow-up requests (such as a custom retry).

The SDK also passes every middleware a third argument: the request’s `Anthropic\RequestOptions`, which merges the client’s options with the options of the call. To read an option such as `fallbackState`, declare an optional third parameter, `?RequestOptions $options = null`. Treat the object as read-only, because every middleware and every retry of the request shares it. If your callable already has a third parameter with another purpose, rewrite it, because the SDK fills that parameter on every call.

At runtime:

- **Retries:** Middleware runs once for each HTTP attempt, inside the SDK’s retry loop, so it runs again on each retry.
- **Error responses:** `$next` returns a response for every HTTP status. The SDK throws its [typed exceptions](#error-handling) only after the whole chain returns, so a middleware can inspect or replace a 4xx or 5xx response.
- **Exceptions:** An exception that a middleware throws reaches your code unchanged, except in two cases. The SDK handles a PSR-18 `ClientExceptionInterface` as a connection error, which surfaces as `APIConnectionException`. It retries the attempt after an `Anthropic\Core\Exceptions\RetryableException`, and throws that exception unchanged when no retries are left.
- **Authentication:** The SDK refreshes OAuth tokens, and signs or authorizes Amazon Bedrock and Google Cloud requests, inside the innermost `$next`. A request that your middleware changes is therefore signed after the change, and again each time you call `$next`.
- **Response bodies:** A middleware that reads the response body must rewind it, or return `$response->withBody(...)` with a new body, so that the SDK can still decode it. A streaming body can’t be rewound, so pass it through unread.

## Platform integrations



For detailed platform setup guides with code examples, see:

- [Amazon Bedrock (`bedrock-mantle`)](../Guides/build-with-claude-claude-in-amazon-bedrock.md)
- [Amazon Bedrock (`bedrock-runtime`)](../Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)
- [Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md)
- [Claude Models on Google Cloud (Google managed)](../Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md)
- [Microsoft Foundry](../Guides/build-with-claude-claude-in-microsoft-foundry.md)

See also [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md).

The PHP SDK supports the following platforms:

- **Claude Models on Google Cloud (Google managed):** `Anthropic\Vertex\Client`. Use `::fromEnvironment()`.
- **Amazon Bedrock (`bedrock-mantle`):** `Anthropic\Bedrock\MantleClient`. Use `new MantleClient(awsRegion: ...)`.
- **Amazon Bedrock (`bedrock-runtime`):** `Anthropic\Bedrock\Client`, for the `InvokeModel` API. Use `::fromEnvironment()` or `::withCredentials()`.
- **Claude Platform on AWS:** `Anthropic\Aws\Client` (requires `aws/aws-sdk-php` as a soft dependency). Use `new Anthropic\Aws\Client(workspaceId: ...)` or set `ANTHROPIC_AWS_WORKSPACE_ID`. Available in beta.
- **Foundry:** `Anthropic\Foundry\Client`. Use `::withCredentials()`.

The PHP SDK also supports Claude Models on Google Cloud (Anthropic managed) through `Anthropic\GoogleCloud\Client`. This client is in beta. `Anthropic\GoogleCloud\Client` requires `google/auth` as a soft dependency. Use `new Anthropic\GoogleCloud\Client(workspaceId: ...)` or set the `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` environment variable. See [Project, location, and workspace resolution](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#project-location-and-workspace-resolution).

## Semantic versioning

This package follows [SemVer](https://semver.org/spec/v2.0.0.html) conventions.

This package considers improvements to the (non-runtime) PHPDoc type definitions to be non-breaking changes.

Every request to the Claude API uses an API version. With this SDK, your requests use the API version that was current when your SDK’s major version was released, so you move to a new API version by upgrading to a new major version. Version 1.0.0 is the first to use `2026-10-21`. See [Migrating to API version 2026-10-21](../Endpoints/migration-2026-10-21.md#upgrade) for how to upgrade.

## Additional resources

- [GitHub repository](https://github.com/anthropics/anthropic-sdk-php)
- [Packagist](https://packagist.org/packages/anthropic-ai/sdk)
- [PHP API Reference](https://platform.claude.com/docs/en/api/php)
- [Streaming Messages](../Guides/build-with-claude-streaming.md)

[PreviousJava](cli-sdks-libraries-sdks-java.md)[NextRuby](cli-sdks-libraries-sdks-ruby.md)
