---
title: "Schema Reference"
source_url: https://modelcontextprotocol.io/specification/draft/schema
description: "A response to a request that indicates an error occurred."
updated: 2026-12-25
---

# Schema Reference

## JSON-RPC

### `JSONRPCErrorResponse`

```ts
interface JSONRPCErrorResponse {
  jsonrpc: "2.0";
  id?: RequestId;
  error: Error;
}
```

A response to a request that indicates an error occurred.

**`jsonrpc: "2.0"`**

**`id?: RequestId`**

**`error: Error`**

### `JSONRPCMessage`

```ts
JSONRPCMessage: JSONRPCRequest | JSONRPCNotification | JSONRPCResponse
```

Refers to any valid JSON-RPC object that can be decoded off the wire, or encoded to be sent.

### `JSONRPCNotification`

```ts
interface JSONRPCNotification {
  method: string;
  params?: { [key: string]: any };
  jsonrpc: "2.0";
}
```

A notification which does not expect a response.

**`method: string`**

Inherited from Notification.method

**`params?: { [key: string]: any }`**

Inherited from Notification.params

**`jsonrpc: "2.0"`**

### `JSONRPCRequest`

```ts
interface JSONRPCRequest {
  method: string;
  params?: { [key: string]: any };
  jsonrpc: "2.0";
  id: RequestId;
}
```

A request that expects a response.

**`method: string`**

Inherited from Request.method

**`params?: { [key: string]: any }`**

Inherited from Request.params

**`jsonrpc: "2.0"`**

**`id: RequestId`**

### `JSONRPCResponse`

```ts
JSONRPCResponse: JSONRPCResultResponse | JSONRPCErrorResponse
```

A response to a request, containing either the result or error.

### `JSONRPCResultResponse`

```ts
interface JSONRPCResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: Result;
}
```

A successful (non-error) response to a request.

**`jsonrpc: "2.0"`**

**`id: RequestId`**

**`result: Result`**

## Common Types

### `Annotations`

```ts
interface Annotations {
  audience?: Role[];
  priority?: number;
  lastModified?: string;
}
```

Optional annotations for the client. The client can use annotations to inform how objects are used or displayed

**Example: Annotations for user audience**

```json
{
  "audience": ["user"],
  "priority": 0.8,
  "lastModified": "2025-01-12T15:00:58Z"
}
```

**`audience?: Role[]`**

Describes who the intended audience of this object or data is.

It can include multiple entries to indicate content useful for multiple audiences (e.g., `["user", "assistant"]`).

**`priority?: number`**

Describes how important this data is for operating the server.

A value of 1 means "most important," and indicates that the data is effectively required, while 0 means "least important," and indicates that the data is entirely optional.

**`lastModified?: string`**

The moment the resource was last modified, as an ISO 8601 formatted string.

Should be an ISO 8601 formatted string (e.g., "2025-01-12T15:00:58Z").

Examples: last activity timestamp in an open file, timestamp when the resource was attached, etc.

### `Cursor`

```ts
Cursor: string
```

An opaque token used to represent a cursor for pagination.

### `EmptyResult`

```ts
EmptyResult: Result
```

A result that indicates success but carries no data.

### `Icon`

```ts
interface Icon {
  src: string;
  mimeType?: string;
  sizes?: string[];
  theme?: "light" | "dark";
}
```

An optionally-sized icon that can be displayed in a user interface.

**Example: Sized PNG icon**

```json
{
  "src": "https://example.com/weather-icon.png",
  "mimeType": "image/png",
  "sizes": ["48x48"]
}
```

**Example: Scalable SVG icon for dark theme**

```json
{
  "src": "https://example.com/weather-icon-dark.svg",
  "mimeType": "image/svg+xml",
  "sizes": ["any"],
  "theme": "dark"
}
```

**`src: string`**

A standard URI pointing to an icon resource. May be an HTTP/HTTPS URL or a `data:` URI with Base64-encoded image data.

Consumers SHOULD take steps to ensure URLs serving icons are from the same domain as the client/server or a trusted domain.

Consumers SHOULD take appropriate precautions when consuming SVGs as they can contain executable JavaScript.

**`mimeType?: string`**

Optional MIME type override if the source MIME type is missing or generic. For example: `"image/png"`, `"image/jpeg"`, or `"image/svg+xml"`.

**`sizes?: string[]`**

Optional array of strings that specify sizes at which the icon can be used. Each string should be in WxH format (e.g., `"48x48"`, `"96x96"`) or `"any"` for scalable formats like SVG.

If not provided, the client should assume that the icon can be used at any size.

**`theme?: "light" | "dark"`**

Optional specifier for the theme this icon is designed for. `"light"` indicates the icon is designed to be used with a light background, and `"dark"` indicates the icon is designed to be used with a dark background.

If not provided, the client should assume the icon can be used with any theme.

### `InputResponseRequestParams`

```ts
interface InputResponseRequestParams {
  _meta: RequestMetaObject;
  inputResponses?: InputResponses;
  requestState?: string;
}
```

Common params for any request.

**`_meta: RequestMetaObject`**

Inherited from [RequestParams](#requestparams).[\_meta](#requestparams)

**`inputResponses?: InputResponses`**

**`requestState?: string`**

### `JSONArray`

```ts
JSONArray: JSONValue[]
```

### `JSONObject`

```ts
JSONObject: { [key: string]: JSONValue }
```

Type Declaration

- \[key: string]: [JSONValue](#jsonvalue)

### `JSONValue`

```ts
JSONValue: string | number | boolean | null | JSONObject | JSONArray
```

### `LoggingLevel`

```ts
LoggingLevel:
  | "debug"
  | "info"
  | "notice"
  | "warning"
  | "error"
  | "critical"
  | "alert"
  | "emergency"
```

The severity of a log message.

These map to syslog message severities, as specified in RFC-5424: [https://datatracker.ietf.org/doc/html/rfc5424#section-6.2.1](https://datatracker.ietf.org/doc/html/rfc5424#section-6.2.1)

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

### `MetaObject`

```ts
MetaObject: Record<string, unknown>
```

Represents the contents of a `_meta` field, which clients and servers use to attach additional metadata to their interactions.

Certain key names are reserved by MCP for protocol-level metadata; implementations MUST NOT make assumptions about values at these keys. Additionally, specific schema definitions may reserve particular names for purpose-specific metadata, as declared in those definitions.

Valid keys have two segments:

**Prefix:**

- Optional — if specified, MUST be a series of *labels* separated by dots (`.`), followed by a slash (`/`).
- Labels MUST start with a letter and end with a letter or digit. Interior characters may be letters, digits, or hyphens (`-`).
- Implementations SHOULD use reverse DNS notation (e.g., `com.example/` rather than `example.com/`).
- Any prefix where the second label is `modelcontextprotocol` or `mcp` is **reserved** for MCP use. For example: `io.modelcontextprotocol/`, `dev.mcp/`, `org.modelcontextprotocol.api/`, and `com.mcp.tools/` are all reserved. However, `com.example.mcp/` is NOT reserved, as the second label is `example`.

**Name:**

- Unless empty, MUST start and end with an alphanumeric character (`[a-z0-9A-Z]`).
- Interior characters may be alphanumeric, hyphens (`-`), underscores (`_`), or dots (`.`).

**`See`**

[General fields: `_meta`](basic.md#_meta) for more details.

### `NotificationMetaObject`

```ts
interface NotificationMetaObject {
  "io.modelcontextprotocol/subscriptionId"?: RequestId;
  [key: string]: unknown;
}
```

Extends [MetaObject](#metaobject) with additional notification-specific fields. All key naming rules from `MetaObject` apply.

**`See`**

- [MetaObject](#metaobject) for key naming rules and reserved prefixes.
- [General fields: `_meta`](basic.md#_meta) for more details.

**`"io.modelcontextprotocol/subscriptionId"?: RequestId`**

Identifies the subscription stream a notification was delivered on. The server MUST include this key on every notification delivered via a [subscriptions/listen](#subscriptionslistenrequest) stream, so the client can correlate the notification with the originating subscription. The key is absent on notifications not delivered via a subscription stream (e.g. progress notifications for an in-flight request), which is why it is optional here.

The value is the JSON-RPC ID of the `subscriptions/listen` request that opened the stream.

### `NotificationParams`

```ts
interface NotificationParams {
  _meta?: NotificationMetaObject;
}
```

Common params for any notification.

**`_meta?: NotificationMetaObject`**

### `PaginatedRequestParams`

```ts
interface PaginatedRequestParams {
  _meta: RequestMetaObject;
  cursor?: string;
}
```

Common params for paginated requests.

**Example: List request with cursor**

```json
{
  "_meta": {
    "io.modelcontextprotocol/protocolVersion": "2026-07-28",
    "io.modelcontextprotocol/clientInfo": {
      "name": "ExampleClient",
      "version": "1.0.0"
    },
    "io.modelcontextprotocol/clientCapabilities": {}
  },
  "cursor": "eyJwYWdlIjogMn0="
}
```

**`_meta: RequestMetaObject`**

Inherited from [RequestParams](#requestparams).[\_meta](#requestparams)

**`cursor?: string`**

An opaque token representing the current pagination position. If provided, the server should return results starting after this cursor.

### `ProgressToken`

```ts
ProgressToken: string | number
```

A progress token, used to associate progress notifications with the original request.

### `RequestId`

```ts
RequestId: string | number
```

A uniquely identifying ID for a request in JSON-RPC.

### `RequestMetaObject`

```ts
interface RequestMetaObject {
  progressToken?: ProgressToken;
  "io.modelcontextprotocol/protocolVersion": string;
  "io.modelcontextprotocol/clientInfo"?: Implementation;
  "io.modelcontextprotocol/clientCapabilities": ClientCapabilities;
  "io.modelcontextprotocol/logLevel"?: LoggingLevel;
  [key: string]: unknown;
}
```

Extends [MetaObject](#metaobject) with additional request-specific fields. All key naming rules from `MetaObject` apply.

**`See`**

- [MetaObject](#metaobject) for key naming rules and reserved prefixes.
- [General fields: `_meta`](basic.md#_meta) for more details.

**`progressToken?: ProgressToken`**

If specified, the caller is requesting out-of-band progress notifications for this request (as represented by [notifications/progress](#progressnotification)). The value of this parameter is an opaque token that will be attached to any subsequent notifications. The receiver is not obligated to provide these notifications.

**`"io.modelcontextprotocol/protocolVersion": string`**

The MCP Protocol Version being used for this request. Required.

For the HTTP transport, this value MUST match the `MCP-Protocol-Version` header; otherwise the server MUST return a `400 Bad Request`. If the server does not support the requested version, it MUST return an [UnsupportedProtocolVersionError](#unsupportedprotocolversionerror).

**`"io.modelcontextprotocol/clientInfo"?: Implementation`**

Identifies the client software making the request. Clients SHOULD include this field on every request unless specifically configured not to do so.

The [Implementation](#implementation) schema requires `name` and `version`; other fields are optional.

The value is self-reported by the client and is not verified by the protocol. It is intended for display, logging, and debugging. Servers SHOULD NOT use it to change their behavior, and SHOULD NOT rely on it for security decisions.

**`"io.modelcontextprotocol/clientCapabilities": ClientCapabilities`**

The client's capabilities for this specific request. Required.

Capabilities are declared per-request rather than once at initialization; an empty object means the client supports no optional capabilities. Servers MUST NOT infer capabilities from prior requests.

**`"io.modelcontextprotocol/logLevel"?: LoggingLevel`**

The desired log level for this request. Optional.

If absent, the server MUST NOT send any [notifications/message](#loggingmessagenotification) notifications for this request. The client opts in to log messages by explicitly setting a level. Replaces the former `logging/setLevel` RPC.

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

### `RequestParams`

```ts
interface RequestParams {
  _meta: RequestMetaObject;
}
```

Common params for any request.

**`_meta: RequestMetaObject`**

### `Result`

```ts
interface Result {
  _meta?: ResultMetaObject;
  resultType: string;
  [key: string]: unknown;
}
```

Common result fields.

**`_meta?: ResultMetaObject`**

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

### `ResultMetaObject`

```ts
interface ResultMetaObject {
  "io.modelcontextprotocol/serverInfo"?: Implementation;
  [key: string]: unknown;
}
```

Extends [MetaObject](#metaobject) with additional result-specific fields. All key naming rules from `MetaObject` apply.

**`See`**

- [MetaObject](#metaobject) for key naming rules and reserved prefixes.
- [General fields: `_meta`](basic.md#_meta) for more details.

**`"io.modelcontextprotocol/serverInfo"?: Implementation`**

Identifies the server software producing the response. Servers SHOULD include this field on every response unless specifically configured not to do so.

The [Implementation](#implementation) schema requires `name` and `version`; other fields are optional.

The value is self-reported by the server and is not verified by the protocol. It is intended for display, logging, and debugging. Clients SHOULD NOT use it to change their behavior, and SHOULD NOT rely on it for security decisions.

### `ResultType`

```ts
ResultType: "complete" | "input_required" | string
```

Indicates the type of a [Result](#result) object, allowing the client to determine how to parse the response.

complete - the request completed successfully and the result contains the final content. input_required - the request requires additional input and the result contains an [InputRequiredResult](#inputrequiredresult) object with instructions for the client to provide additional input before retrying the original request.

### `Role`

```ts
Role: "user" | "assistant"
```

The sender or recipient of messages and data in a conversation.

## Errors

### `Error`

```ts
interface Error {
  code: number;
  message: string;
  data?: unknown;
}
```

**`code: number`**

The error type that occurred.

**`message: string`**

A short description of the error. The message SHOULD be limited to a concise single sentence.

**`data?: unknown`**

Additional information about the error. The value of this member is defined by the sender (e.g. detailed error information, nested errors etc.).

### `HEADER_MISMATCH`

```ts
HEADER_MISMATCH: -32020
```

Error code returned when the HTTP headers of a request do not match the corresponding values in the request body, or required headers are missing or malformed.

### `HeaderMismatchError`

```ts
interface HeaderMismatchError {
  jsonrpc: "2.0";
  id?: RequestId;
  error: Error & { code: -32020 };
}
```

Returned when a server rejects a request because the values in the HTTP headers do not match the corresponding values in the request body, or because required headers are missing or malformed. For HTTP, the response status code MUST be `400 Bad Request`.

**Example: Header mismatch**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32020,
    "message": "Header mismatch: Mcp-Name header value 'foo' does not match body value 'bar'"
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCErrorResponse](#jsonrpcerrorresponse).[jsonrpc](#jsonrpcerrorresponse)

**`id?: RequestId`**

Inherited from [JSONRPCErrorResponse](#jsonrpcerrorresponse).[id](#jsonrpcerrorresponse)

**`error: Error & { code: -32020 }`**

### `InternalError`

```ts
interface InternalError {
  message: string;
  data?: unknown;
  code: -32603;
}
```

A JSON-RPC error indicating that an internal error occurred on the receiver. This error is returned when the receiver encounters an unexpected condition that prevents it from fulfilling the request.

**`See`**

[JSON-RPC 2.0 Error Object](https://www.jsonrpc.org/specification#error_object)

**Example: Unexpected error**

```json
{
  "code": -32603,
  "message": "Internal error"
}
```

**`message: string`**

A short description of the error. The message SHOULD be limited to a concise single sentence.

Inherited from [Error](#error).[message](#error)

**`data?: unknown`**

Additional information about the error. The value of this member is defined by the sender (e.g. detailed error information, nested errors etc.).

Inherited from [Error](#error).[data](#error)

**`code: -32603`**

The error type that occurred.

Overrides [Error](#error).[code](#error)

### `InvalidParamsError`

```ts
interface InvalidParamsError {
  message: string;
  data?: unknown;
  code: -32602;
}
```

A JSON-RPC error indicating that the method parameters are invalid or malformed.

In MCP, this error is returned in various contexts when request parameters fail validation:

- **Tools**: Unknown tool name, or a request that does not satisfy the `CallToolRequest` schema. Invalid tool arguments are instead reported as tool execution errors, with `isError` set to true
- **Prompts**: Unknown prompt name or missing required arguments
- **Pagination**: Invalid or expired cursor values
- **Logging** (deprecated): Invalid log level
- **Sampling** (deprecated): Missing tool result or tool results mixed with other content

**`See`**

[JSON-RPC 2.0 Error Object](https://www.jsonrpc.org/specification#error_object)

**Example: Unknown tool**

```json
{
  "code": -32602,
  "message": "Unknown tool: invalid_tool_name"
}
```

**Example: Malformed tool call**

```json
{
  "code": -32602,
  "message": "Invalid params for tools/call: 'arguments' must be an object"
}
```

**Example: Unknown prompt**

```json
{
  "code": -32602,
  "message": "Unknown prompt: invalid_prompt_name"
}
```

**Example: Invalid cursor**

```json
{
  "code": -32602,
  "message": "Invalid cursor"
}
```

**`message: string`**

A short description of the error. The message SHOULD be limited to a concise single sentence.

Inherited from [Error](#error).[message](#error)

**`data?: unknown`**

Additional information about the error. The value of this member is defined by the sender (e.g. detailed error information, nested errors etc.).

Inherited from [Error](#error).[data](#error)

**`code: -32602`**

The error type that occurred.

Overrides [Error](#error).[code](#error)

### `InvalidRequestError`

```ts
interface InvalidRequestError {
  message: string;
  data?: unknown;
  code: -32600;
}
```

A JSON-RPC error indicating that the request is not a valid request object. This error is returned when the message structure does not conform to the JSON-RPC 2.0 specification requirements for a request (e.g., missing required fields like `jsonrpc` or `method`, or using invalid types for these fields).

**`See`**

[JSON-RPC 2.0 Error Object](https://www.jsonrpc.org/specification#error_object)

**Example: Missing method**

```json
{
  "code": -32600,
  "message": "Invalid Request: missing required field: method"
}
```

**`message: string`**

A short description of the error. The message SHOULD be limited to a concise single sentence.

Inherited from [Error](#error).[message](#error)

**`data?: unknown`**

Additional information about the error. The value of this member is defined by the sender (e.g. detailed error information, nested errors etc.).

Inherited from [Error](#error).[data](#error)

**`code: -32600`**

The error type that occurred.

Overrides [Error](#error).[code](#error)

### `MethodNotFoundError`

```ts
interface MethodNotFoundError {
  message: string;
  data?: unknown;
  code: -32601;
}
```

A JSON-RPC error indicating that the requested method does not exist or is not available.

In MCP, a server returns this error when a client invokes a method the server does not implement — either a genuinely unknown method, or one gated behind a server capability the server did not advertise (e.g., calling `prompts/list` when the `prompts` capability was not advertised).

A request that requires a client capability the client did not declare is signalled instead by [MissingRequiredClientCapabilityError](#missingrequiredclientcapabilityerror) (`-32021`).

**`See`**

[JSON-RPC 2.0 Error Object](https://www.jsonrpc.org/specification#error_object)

**Example: Prompts not supported**

```json
{
  "code": -32601,
  "message": "Prompts not supported",
  "data": {
    "reason": "Server does not support the prompts capability"
  }
}
```

**`message: string`**

A short description of the error. The message SHOULD be limited to a concise single sentence.

Inherited from [Error](#error).[message](#error)

**`data?: unknown`**

Additional information about the error. The value of this member is defined by the sender (e.g. detailed error information, nested errors etc.).

Inherited from [Error](#error).[data](#error)

**`code: -32601`**

The error type that occurred.

Overrides [Error](#error).[code](#error)

### `MISSING_REQUIRED_CLIENT_CAPABILITY`

```ts
MISSING_REQUIRED_CLIENT_CAPABILITY: -32021
```

Error code returned when a server requires a client capability that was not declared in the request's `clientCapabilities`.

### `MissingRequiredClientCapabilityError`

```ts
interface MissingRequiredClientCapabilityError {
  jsonrpc: "2.0";
  id?: RequestId;
  error: Error & {
    code: -32021;
    data: { requiredCapabilities: ClientCapabilities };
  };
}
```

Returned when processing a request requires a capability the client did not declare in `clientCapabilities`. For HTTP, the response status code MUST be `400 Bad Request`.

**Example: Missing elicitation capability**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32021,
    "message": "Server requires the elicitation capability for this request",
    "data": {
      "requiredCapabilities": {
        "elicitation": {}
      }
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCErrorResponse](#jsonrpcerrorresponse).[jsonrpc](#jsonrpcerrorresponse)

**`id?: RequestId`**

Inherited from [JSONRPCErrorResponse](#jsonrpcerrorresponse).[id](#jsonrpcerrorresponse)

**`error: Error & { code: -32021; data: { requiredCapabilities: ClientCapabilities }; }`**

### `ParseError`

```ts
interface ParseError {
  message: string;
  data?: unknown;
  code: -32700;
}
```

A JSON-RPC error indicating that invalid JSON was received by the server. This error is returned when the server cannot parse the JSON text of a message.

**`See`**

[JSON-RPC 2.0 Error Object](https://www.jsonrpc.org/specification#error_object)

**Example: Invalid JSON**

```json
{
  "code": -32700,
  "message": "Parse error: Invalid JSON"
}
```

**`message: string`**

A short description of the error. The message SHOULD be limited to a concise single sentence.

Inherited from [Error](#error).[message](#error)

**`data?: unknown`**

Additional information about the error. The value of this member is defined by the sender (e.g. detailed error information, nested errors etc.).

Inherited from [Error](#error).[data](#error)

**`code: -32700`**

The error type that occurred.

Overrides [Error](#error).[code](#error)

### `UNSUPPORTED_PROTOCOL_VERSION`

```ts
UNSUPPORTED_PROTOCOL_VERSION: -32022
```

Error code returned when the request's protocol version is not supported by the server.

### `UnsupportedProtocolVersionError`

```ts
interface UnsupportedProtocolVersionError {
  jsonrpc: "2.0";
  id?: RequestId;
  error: Error & {
    code: -32022;
    data: { supported: string[]; requested: string };
  };
}
```

Returned when the request's protocol version is unknown to the server or unsupported (e.g., a known experimental or draft version the server has chosen not to implement). For HTTP, the response status code MUST be `400 Bad Request`.

**Example: Unsupported protocol version**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32022,
    "message": "Unsupported protocol version",
    "data": {
      "supported": [
        "2026-07-28",
        "2025-11-25"
      ],
      "requested": "1900-01-01"
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCErrorResponse](#jsonrpcerrorresponse).[jsonrpc](#jsonrpcerrorresponse)

**`id?: RequestId`**

Inherited from [JSONRPCErrorResponse](#jsonrpcerrorresponse).[id](#jsonrpcerrorresponse)

**`error: Error & { code: -32022; data: { supported: string[]; requested: string }; }`**

## Content

### `AudioContent`

```ts
interface AudioContent {
  type: "audio";
  data: string;
  mimeType: string;
  annotations?: Annotations;
  _meta?: MetaObject;
}
```

Audio provided to or from an LLM.

**Example: \`audio/wav\` content**

```json
{
  "type": "audio",
  "data": "UklGRiQAAABXQVZFZm10IBAAAAABAAEARKwAAIhYAQACABAAZGF0YQAAAAA=",
  "mimeType": "audio/wav"
}
```

**`type: "audio"`**

**`data: string`**

The base64-encoded audio data.

**`mimeType: string`**

The MIME type of the audio. Different providers may support different audio types.

**`annotations?: Annotations`**

Optional annotations for the client.

**`_meta?: MetaObject`**

### `BlobResourceContents`

```ts
interface BlobResourceContents {
  uri: string;
  mimeType?: string;
  _meta?: MetaObject;
  blob: string;
}
```

**Example: Image file contents**

```json
{
  "uri": "file:///example.png",
  "mimeType": "image/png",
  "blob": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg=="
}
```

**`uri: string`**

The URI of this resource.

Inherited from ResourceContents.uri

**`mimeType?: string`**

The MIME type of this resource, if known.

Inherited from ResourceContents.mimeType

**`_meta?: MetaObject`**

Inherited from ResourceContents.\_meta

**`blob: string`**

A base64-encoded string representing the binary data of the item.

### `ContentBlock`

```ts
ContentBlock:
  | TextContent
  | ImageContent
  | AudioContent
  | ResourceLink
  | EmbeddedResource
```

### `EmbeddedResource`

```ts
interface EmbeddedResource {
  type: "resource";
  resource: TextResourceContents | BlobResourceContents;
  annotations?: Annotations;
  _meta?: MetaObject;
}
```

The contents of a resource, embedded into a prompt or tool call result.

It is up to the client how best to render embedded resources for the benefit of the LLM and/or the user.

**Example: Embedded file resource with annotations**

```json
{
  "type": "resource",
  "resource": {
    "uri": "file:///project/src/main.rs",
    "mimeType": "text/x-rust",
    "text": "fn main() {\n    println!(\"Hello world!\");\n}"
  },
  "annotations": {
    "audience": ["user", "assistant"],
    "priority": 0.7,
    "lastModified": "2025-05-03T14:30:00Z"
  }
}
```

**`type: "resource"`**

**`resource: TextResourceContents | BlobResourceContents`**

**`annotations?: Annotations`**

Optional annotations for the client.

**`_meta?: MetaObject`**

### `ImageContent`

```ts
interface ImageContent {
  type: "image";
  data: string;
  mimeType: string;
  annotations?: Annotations;
  _meta?: MetaObject;
}
```

An image provided to or from an LLM.

**Example: \`image/png\` content with annotations**

```json
{
  "type": "image",
  "data": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==",
  "mimeType": "image/png",
  "annotations": {
    "audience": ["user"],
    "priority": 0.9
  }
}
```

**`type: "image"`**

**`data: string`**

The base64-encoded image data.

**`mimeType: string`**

The MIME type of the image. Different providers may support different image types.

**`annotations?: Annotations`**

Optional annotations for the client.

**`_meta?: MetaObject`**

### `ResourceLink`

```ts
interface ResourceLink {
  icons?: Icon[];
  name: string;
  title?: string;
  uri: string;
  description?: string;
  mimeType?: string;
  annotations?: Annotations;
  size?: number;
  _meta?: MetaObject;
  type: "resource_link";
}
```

A resource that the server is capable of reading, included in a prompt or tool call result.

Note: resource links returned by tools are not guaranteed to appear in the results of [resources/list](#listresourcesrequest) requests.

**Example: File resource link**

```json
{
  "type": "resource_link",
  "uri": "file:///project/src/main.rs",
  "name": "main.rs",
  "description": "Primary application entry point",
  "mimeType": "text/x-rust"
}
```

**`icons?: Icon[]`**

Optional set of sized icons that the client can display in a user interface.

Clients that support rendering icons MUST support at least the following MIME types:

- `image/png` - PNG images (safe, universal compatibility)
- `image/jpeg` (and `image/jpg`) - JPEG images (safe, universal compatibility)

Clients that support rendering icons SHOULD also support:

- `image/svg+xml` - SVG images (scalable but requires security precautions)
- `image/webp` - WebP images (modern, efficient format)

Inherited from [Resource](#resource).[icons](#resource)

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from [Resource](#resource).[name](#resource)

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for [Tool](#tool), where `annotations.title` should be given precedence over using `name`, if present).

Inherited from [Resource](#resource).[title](#resource)

**`uri: string`**

The URI of this resource.

Inherited from [Resource](#resource).[uri](#resource)

**`description?: string`**

A description of what this resource represents.

This can be used by clients to improve the LLM's understanding of available resources. It can be thought of like a "hint" to the model.

Inherited from [Resource](#resource).[description](#resource)

**`mimeType?: string`**

The MIME type of this resource, if known.

Inherited from [Resource](#resource).[mimeType](#resource)

**`annotations?: Annotations`**

Optional annotations for the client.

Inherited from [Resource](#resource).[annotations](#resource)

**`size?: number`**

The size of the raw resource content, in bytes (i.e., before base64 encoding or any tokenization), if known.

This can be used by Hosts to display file sizes and estimate context window usage.

Inherited from [Resource](#resource).[size](#resource)

**`_meta?: MetaObject`**

Inherited from [Resource](#resource).[\_meta](#resource)

**`type: "resource_link"`**

### `TextContent`

```ts
interface TextContent {
  type: "text";
  text: string;
  annotations?: Annotations;
  _meta?: MetaObject;
}
```

Text provided to or from an LLM.

**Example: Text content**

```json
{
  "type": "text",
  "text": "Tool result text"
}
```

**`type: "text"`**

**`text: string`**

The text content of the message.

**`annotations?: Annotations`**

Optional annotations for the client.

**`_meta?: MetaObject`**

### `TextResourceContents`

```ts
interface TextResourceContents {
  uri: string;
  mimeType?: string;
  _meta?: MetaObject;
  text: string;
}
```

**Example: Text file contents**

```json
{
  "uri": "file:///example.txt",
  "mimeType": "text/plain",
  "text": "Resource content"
}
```

**`uri: string`**

The URI of this resource.

Inherited from ResourceContents.uri

**`mimeType?: string`**

The MIME type of this resource, if known.

Inherited from ResourceContents.mimeType

**`_meta?: MetaObject`**

Inherited from ResourceContents.\_meta

**`text: string`**

The text of the item. This must only be set if the item can actually be represented as text (not binary data).

## `completion/complete`

### `CompleteRequest`

```ts
interface CompleteRequest {
  jsonrpc: "2.0";
  id: RequestId;
  method: "completion/complete";
  params: CompleteRequestParams;
}
```

A request from the client to the server, to ask for completion options.

**Example: Completion request**

```json
{
  "jsonrpc": "2.0",
  "id": "completion-example",
  "method": "completion/complete",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    },
    "ref": {
      "type": "ref/prompt",
      "name": "code_review"
    },
    "argument": {
      "name": "language",
      "value": "py"
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[jsonrpc](#jsonrpcrequest)

**`id: RequestId`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[id](#jsonrpcrequest)

**`method: "completion/complete"`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[method](#jsonrpcrequest)

**`params: CompleteRequestParams`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[params](#jsonrpcrequest)

### `CompleteRequestParams`

```ts
interface CompleteRequestParams {
  _meta: RequestMetaObject;
  ref: PromptReference | ResourceTemplateReference;
  argument: { name: string; value: string };
  context?: { arguments?: { [key: string]: string } };
}
```

Parameters for a `completion/complete` request.

**Example: Prompt argument completion**

```json
{
  "_meta": {
    "io.modelcontextprotocol/protocolVersion": "2026-07-28",
    "io.modelcontextprotocol/clientInfo": {
      "name": "ExampleClient",
      "version": "1.0.0"
    },
    "io.modelcontextprotocol/clientCapabilities": {}
  },
  "ref": {
    "type": "ref/prompt",
    "name": "code_review"
  },
  "argument": {
    "name": "language",
    "value": "py"
  }
}
```

**Example: Prompt argument completion with context**

```json
{
  "_meta": {
    "io.modelcontextprotocol/protocolVersion": "2026-07-28",
    "io.modelcontextprotocol/clientInfo": {
      "name": "ExampleClient",
      "version": "1.0.0"
    },
    "io.modelcontextprotocol/clientCapabilities": {}
  },
  "ref": {
    "type": "ref/prompt",
    "name": "code_review"
  },
  "argument": {
    "name": "framework",
    "value": "fla"
  },
  "context": {
    "arguments": {
      "language": "python"
    }
  }
}
```

**`_meta: RequestMetaObject`**

Inherited from [RequestParams](#requestparams).[\_meta](#requestparams)

**`ref: PromptReference | ResourceTemplateReference`**

**`argument: { name: string; value: string }`**

The argument's information

Type Declaration

- name: string

  The name of the argument

- value: string

  The value of the argument to use for completion matching.

**`context?: { arguments?: { [key: string]: string } }`**

Additional, optional context for completions

Type Declaration

- `Optional` arguments?: { [key: string]: string }

  Previously-resolved variables in a URI template or prompt.

### `CompleteResultResponse`

```ts
interface CompleteResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: CompleteResult;
}
```

A successful response from the server for a [completion/complete](#completerequest) request.

**Example: Completion result response**

```json
{
  "jsonrpc": "2.0",
  "id": "completion-example",
  "result": {
    "resultType": "complete",
    "completion": {
      "values": ["flask"],
      "total": 1,
      "hasMore": false
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[jsonrpc](#jsonrpcresultresponse)

**`id: RequestId`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[id](#jsonrpcresultresponse)

**`result: CompleteResult`**

Overrides [JSONRPCResultResponse](#jsonrpcresultresponse).[result](#jsonrpcresultresponse)

### `CompleteResult`

```ts
interface CompleteResult {
  _meta?: ResultMetaObject;
  resultType: string;
  completion: { values: string[]; total?: number; hasMore?: boolean };
  [key: string]: unknown;
}
```

The result returned by the server for a [completion/complete](#completerequest) request.

**Example: Single completion value**

```json
{
  "resultType": "complete",
  "completion": {
    "values": ["flask"],
    "total": 1,
    "hasMore": false
  }
}
```

**Example: Multiple completion values with more available**

```json
{
  "resultType": "complete",
  "completion": {
    "values": ["python", "pytorch", "pyside"],
    "total": 10,
    "hasMore": true
  }
}
```

**`_meta?: ResultMetaObject`**

Inherited from [Result](#result).[\_meta](#result)

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from [Result](#result).[resultType](#result)

**`completion: { values: string[]; total?: number; hasMore?: boolean }`**

Type Declaration

- values: string[]

  An array of completion values. Must not exceed 100 items.

- `Optional` total?: number

  The total number of completion options available. This can exceed the number of values actually sent in the response.

- `Optional` hasMore?: boolean

  Indicates whether there are additional completion options beyond those provided in the current response, even if the exact total is unknown.

### `PromptReference`

```ts
interface PromptReference {
  name: string;
  title?: string;
  type: "ref/prompt";
}
```

Identifies a prompt.

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for [Tool](#tool), where `annotations.title` should be given precedence over using `name`, if present).

Inherited from BaseMetadata.title

**`type: "ref/prompt"`**

### `ResourceTemplateReference`

```ts
interface ResourceTemplateReference {
  type: "ref/resource";
  uri: string;
}
```

A reference to a resource or resource template definition.

**`type: "ref/resource"`**

**`uri: string`**

The URI or URI template of the resource.

## `elicitation/create`

### `ElicitRequest`

```ts
interface ElicitRequest {
  method: "elicitation/create";
  params: ElicitRequestParams;
}
```

A request from the server to elicit additional information from the user via the client.

**Example: Elicitation request**

```json
{
  "method": "elicitation/create",
  "params": {
    "mode": "form",
    "message": "Please provide your GitHub username",
    "requestedSchema": {
      "type": "object",
      "properties": {
        "name": {
          "type": "string",
          "title": "GitHub Username",
          "description": "Your GitHub username"
        }
      },
      "required": ["name"]
    }
  }
}
```

**`method: "elicitation/create"`**

**`params: ElicitRequestParams`**

### `ElicitRequestParams`

```ts
ElicitRequestParams: ElicitRequestFormParams | ElicitRequestURLParams
```

The parameters for a request to elicit additional information from the user via the client.

### `ElicitResult`

```ts
interface ElicitResult {
  action: "accept" | "decline" | "cancel";
  content?: { [key: string]: string | number | boolean | string[] };
  _meta?: MetaObject;
}
```

The result returned by the client for an [elicitation/create](#elicitrequest) request.

**Example: Input single field**

```json
{
  "action": "accept",
  "content": {
    "name": "octocat"
  }
}
```

**Example: Input multiple fields**

```json
{
  "action": "accept",
  "content": {
    "name": "Monalisa Octocat",
    "email": "octocat@github.com",
    "age": 30
  }
}
```

**Example: Input a fractional number**

```json
{
  "action": "accept",
  "content": {
    "temperature": 21.5
  }
}
```

**Example: Accept URL mode (no content)**

```json
{
  "action": "accept"
}
```

**`action: "accept" | "decline" | "cancel"`**

The user action in response to the elicitation.

- `"accept"`: User submitted the form/confirmed the action
- `"decline"`: User explicitly declined the action
- `"cancel"`: User dismissed without making an explicit choice

**`content?: { [key: string]: string | number | boolean | string[] }`**

The submitted form data, only present when action is `"accept"` and mode was `"form"`. Contains values matching the requested schema. Omitted for out-of-band mode responses.

**`_meta?: MetaObject`**

### `BooleanSchema`

```ts
interface BooleanSchema {
  type: "boolean";
  title?: string;
  description?: string;
  default?: boolean;
}
```

**Example: Boolean input schema**

```json
{
  "type": "boolean",
  "title": "Display Name",
  "description": "Description text",
  "default": false
}
```

**`type: "boolean"`**

**`title?: string`**

**`description?: string`**

**`default?: boolean`**

### `ElicitRequestFormParams`

```ts
interface ElicitRequestFormParams {
  mode?: "form";
  message: string;
  requestedSchema: {
    $schema?: string;
    type: "object";
    properties: { [key: string]: PrimitiveSchemaDefinition };
    required?: string[];
  };
  _meta?: MetaObject;
}
```

The parameters for a request to elicit non-sensitive information from the user via a form in the client.

**Example: Elicit single field**

```json
{
  "mode": "form",
  "message": "Please provide your GitHub username",
  "requestedSchema": {
    "type": "object",
    "properties": {
      "name": {
        "type": "string"
      }
    },
    "required": ["name"]
  }
}
```

**Example: Elicit multiple fields**

```json
{
  "mode": "form",
  "message": "Please provide your contact information",
  "requestedSchema": {
    "type": "object",
    "properties": {
      "name": {
        "type": "string",
        "description": "Your full name"
      },
      "email": {
        "type": "string",
        "format": "email",
        "description": "Your email address"
      },
      "age": {
        "type": "number",
        "minimum": 18,
        "description": "Your age"
      }
    },
    "required": ["name", "email"]
  }
}
```

**`mode?: "form"`**

The elicitation mode.

**`message: string`**

The message to present to the user describing what information is being requested.

**`requestedSchema: { $schema?: string; type: "object"; properties: { [key: string]: PrimitiveSchemaDefinition }; required?: string[]; }`**

A restricted subset of JSON Schema. Only top-level properties are allowed, without nesting.

**`_meta?: MetaObject`**

### `ElicitRequestURLParams`

```ts
interface ElicitRequestURLParams {
  mode: "url";
  message: string;
  url: string;
  _meta?: MetaObject;
}
```

The parameters for a request to elicit information from the user via a URL in the client.

**Example: Elicit sensitive data**

```json
{
  "mode": "url",
  "url": "https://mcp.example.com/ui/set_api_key",
  "message": "Please provide your API key to continue."
}
```

**`mode: "url"`**

The elicitation mode.

**`message: string`**

The message to present to the user explaining why the interaction is needed.

**`url: string`**

The URL that the user should navigate to.

**`_meta?: MetaObject`**

### `EnumSchema`

```ts
EnumSchema:
  | SingleSelectEnumSchema
  | MultiSelectEnumSchema
  | LegacyTitledEnumSchema
```

### `LegacyTitledEnumSchema`

```ts
interface LegacyTitledEnumSchema {
  type: "string";
  title?: string;
  description?: string;
  enum: string[];
  enumNames?: string[];
  default?: string;
}
```

Use [TitledSingleSelectEnumSchema](#titledsingleselectenumschema) instead. This interface will be removed in a future version.

**`type: "string"`**

**`title?: string`**

**`description?: string`**

**`enum: string[]`**

**`enumNames?: string[]`**

(Legacy) Display names for enum values. Non-standard according to JSON schema 2020-12.

**`default?: string`**

### `MultiSelectEnumSchema`

```ts
MultiSelectEnumSchema:
  | UntitledMultiSelectEnumSchema
  | TitledMultiSelectEnumSchema
```

### `NumberSchema`

```ts
interface NumberSchema {
  type: "number" | "integer";
  title?: string;
  description?: string;
  minimum?: number;
  maximum?: number;
  default?: number;
}
```

**Example: Number input schema**

```json
{
  "type": "number",
  "title": "Display Name",
  "description": "Description text",
  "minimum": 0,
  "maximum": 100,
  "default": 50
}
```

**`type: "number" | "integer"`**

**`title?: string`**

**`description?: string`**

**`minimum?: number`**

**`maximum?: number`**

**`default?: number`**

### `PrimitiveSchemaDefinition`

```ts
PrimitiveSchemaDefinition:
  | StringSchema
  | NumberSchema
  | BooleanSchema
  | EnumSchema
```

Restricted schema definitions for strings, numbers, booleans, and enums, without nested objects. The only arrays allowed are multi-select enums.

### `SingleSelectEnumSchema`

```ts
SingleSelectEnumSchema:
  | UntitledSingleSelectEnumSchema
  | TitledSingleSelectEnumSchema
```

### `StringSchema`

```ts
interface StringSchema {
  type: "string";
  title?: string;
  description?: string;
  minLength?: number;
  maxLength?: number;
  format?: "uri" | "email" | "date" | "date-time";
  default?: string;
}
```

**Example: Email input schema**

```json
{
  "type": "string",
  "title": "Display Name",
  "description": "Description text",
  "minLength": 3,
  "maxLength": 50,
  "format": "email",
  "default": "user@example.com"
}
```

**`type: "string"`**

**`title?: string`**

**`description?: string`**

**`minLength?: number`**

**`maxLength?: number`**

**`format?: "uri" | "email" | "date" | "date-time"`**

**`default?: string`**

### `TitledMultiSelectEnumSchema`

```ts
interface TitledMultiSelectEnumSchema {
  type: "array";
  title?: string;
  description?: string;
  minItems?: number;
  maxItems?: number;
  items: { anyOf: { const: string; title: string }[] };
  default?: string[];
}
```

Schema for multiple-selection enumeration with display titles for each option.

**Example: Titled color multi-select schema**

```json
{
  "type": "array",
  "title": "Color Selection",
  "description": "Choose your favorite colors",
  "minItems": 1,
  "maxItems": 2,
  "items": {
    "anyOf": [
      { "const": "#FF0000", "title": "Red" },
      { "const": "#00FF00", "title": "Green" },
      { "const": "#0000FF", "title": "Blue" }
    ]
  },
  "default": ["#FF0000", "#00FF00"]
}
```

**`type: "array"`**

**`title?: string`**

Optional title for the enum field.

**`description?: string`**

Optional description for the enum field.

**`minItems?: number`**

Minimum number of items to select.

**`maxItems?: number`**

Maximum number of items to select.

**`items: { anyOf: { const: string; title: string }[] }`**

Schema for array items with enum options and display labels.

Type Declaration

- anyOf: { const: string; title: string }[]

  Array of enum options with values and display labels.

**`default?: string[]`**

Optional default value.

### `TitledSingleSelectEnumSchema`

```ts
interface TitledSingleSelectEnumSchema {
  type: "string";
  title?: string;
  description?: string;
  oneOf: { const: string; title: string }[];
  default?: string;
}
```

Schema for single-selection enumeration with display titles for each option.

**Example: Titled color select schema**

```json
{
  "type": "string",
  "title": "Color Selection",
  "description": "Choose your favorite color",
  "oneOf": [
    { "const": "#FF0000", "title": "Red" },
    { "const": "#00FF00", "title": "Green" },
    { "const": "#0000FF", "title": "Blue" }
  ],
  "default": "#FF0000"
}
```

**`type: "string"`**

**`title?: string`**

Optional title for the enum field.

**`description?: string`**

Optional description for the enum field.

**`oneOf: { const: string; title: string }[]`**

Array of enum options with values and display labels.

Type Declaration

- const: string

  The enum value.

- title: string

  Display label for this option.

**`default?: string`**

Optional default value.

### `UntitledMultiSelectEnumSchema`

```ts
interface UntitledMultiSelectEnumSchema {
  type: "array";
  title?: string;
  description?: string;
  minItems?: number;
  maxItems?: number;
  items: { type: "string"; enum: string[] };
  default?: string[];
}
```

Schema for multiple-selection enumeration without display titles for options.

**Example: Color multi-select schema**

```json
{
  "type": "array",
  "title": "Color Selection",
  "description": "Choose your favorite colors",
  "minItems": 1,
  "maxItems": 2,
  "items": {
    "type": "string",
    "enum": ["Red", "Green", "Blue"]
  },
  "default": ["Red", "Green"]
}
```

**`type: "array"`**

**`title?: string`**

Optional title for the enum field.

**`description?: string`**

Optional description for the enum field.

**`minItems?: number`**

Minimum number of items to select.

**`maxItems?: number`**

Maximum number of items to select.

**`items: { type: "string"; enum: string[] }`**

Schema for the array items.

Type Declaration

- type: "string"

- enum: string[]

  Array of enum values to choose from.

**`default?: string[]`**

Optional default value.

### `UntitledSingleSelectEnumSchema`

```ts
interface UntitledSingleSelectEnumSchema {
  type: "string";
  title?: string;
  description?: string;
  enum: string[];
  default?: string;
}
```

Schema for single-selection enumeration without display titles for options.

**Example: Color select schema**

```json
{
  "type": "string",
  "title": "Color Selection",
  "description": "Choose your favorite color",
  "enum": ["Red", "Green", "Blue"],
  "default": "Red"
}
```

**`type: "string"`**

**`title?: string`**

Optional title for the enum field.

**`description?: string`**

Optional description for the enum field.

**`enum: string[]`**

Array of enum values to choose from.

**`default?: string`**

Optional default value.

## `notifications/cancelled`

### `CancelledNotification`

```ts
interface CancelledNotification {
  jsonrpc: "2.0";
  method: "notifications/cancelled";
  params: CancelledNotificationParams;
}
```

This notification is sent by the client to indicate that it is cancelling a request it previously issued.

On stdio, the server also sends this notification, solely to terminate a [subscriptions/listen](#subscriptionslistenrequest) stream: it references the ID of the `subscriptions/listen` request that opened the stream. Servers MUST NOT use this notification to cancel any other request.

The request SHOULD still be in-flight, but due to communication latency, it is always possible that this notification MAY arrive after the request has already finished.

This notification indicates that the result will be unused, so any associated processing SHOULD cease.

**Example: User-requested cancellation**

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/cancelled",
  "params": {
    "requestId": "123",
    "reason": "User requested cancellation"
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCNotification](#jsonrpcnotification).[jsonrpc](#jsonrpcnotification)

**`method: "notifications/cancelled"`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[method](#jsonrpcnotification)

**`params: CancelledNotificationParams`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[params](#jsonrpcnotification)

### `CancelledNotificationParams`

```ts
interface CancelledNotificationParams {
  _meta?: NotificationMetaObject;
  requestId: RequestId;
  reason?: string;
}
```

Parameters for a `notifications/cancelled` notification.

**Example: User-requested cancellation**

```json
{
  "requestId": "123",
  "reason": "User requested cancellation"
}
```

**`_meta?: NotificationMetaObject`**

Inherited from [NotificationParams](#notificationparams).[\_meta](#notificationparams)

**`requestId: RequestId`**

The ID of the request to cancel.

This MUST correspond to the ID of a request the client previously issued.

**`reason?: string`**

An optional string describing the reason for the cancellation. This MAY be logged or presented to the user.

## `notifications/message`

### `LoggingMessageNotification`

```ts
interface LoggingMessageNotification {
  jsonrpc: "2.0";
  method: "notifications/message";
  params: LoggingMessageNotificationParams;
}
```

JSONRPCNotification of a log message passed from server to client. The client opts in by setting `"io.modelcontextprotocol/logLevel"` in a request's `_meta`.

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**Example: Log database connection failed**

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/message",
  "params": {
    "level": "error",
    "logger": "database",
    "data": {
      "error": "Connection failed",
      "details": {
        "host": "localhost",
        "port": 5432
      }
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCNotification](#jsonrpcnotification).[jsonrpc](#jsonrpcnotification)

**`method: "notifications/message"`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[method](#jsonrpcnotification)

**`params: LoggingMessageNotificationParams`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[params](#jsonrpcnotification)

### `LoggingMessageNotificationParams`

```ts
interface LoggingMessageNotificationParams {
  _meta?: NotificationMetaObject;
  level: LoggingLevel;
  logger?: string;
  data: unknown;
}
```

Parameters for a `notifications/message` notification.

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**Example: Log database connection failed**

```json
{
  "level": "error",
  "logger": "database",
  "data": {
    "error": "Connection failed",
    "details": {
      "host": "localhost",
      "port": 5432
    }
  }
}
```

**`_meta?: NotificationMetaObject`**

Inherited from [NotificationParams](#notificationparams).[\_meta](#notificationparams)

**`level: LoggingLevel`**

The severity of this log message.

**`logger?: string`**

An optional name of the logger issuing this message.

**`data: unknown`**

The data to be logged, such as a string message or an object. Any JSON serializable type is allowed here.

## `notifications/progress`

### `ProgressNotification`

```ts
interface ProgressNotification {
  jsonrpc: "2.0";
  method: "notifications/progress";
  params: ProgressNotificationParams;
}
```

An out-of-band notification used to inform the receiver of a progress update for a long-running request.

**Example: Progress message**

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {
    "progressToken": "oivaizmir",
    "progress": 50,
    "total": 100,
    "message": "Reticulating splines..."
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCNotification](#jsonrpcnotification).[jsonrpc](#jsonrpcnotification)

**`method: "notifications/progress"`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[method](#jsonrpcnotification)

**`params: ProgressNotificationParams`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[params](#jsonrpcnotification)

### `ProgressNotificationParams`

```ts
interface ProgressNotificationParams {
  _meta?: NotificationMetaObject;
  progressToken: ProgressToken;
  progress: number;
  total?: number;
  message?: string;
}
```

Parameters for a [notifications/progress](#progressnotification) notification.

**Example: Progress message**

```json
{
  "progressToken": "oivaizmir",
  "progress": 50,
  "total": 100,
  "message": "Reticulating splines..."
}
```

**`_meta?: NotificationMetaObject`**

Inherited from [NotificationParams](#notificationparams).[\_meta](#notificationparams)

**`progressToken: ProgressToken`**

The progress token which was given in the initial request, used to associate this notification with the request that is proceeding.

**`progress: number`**

The progress thus far. This should increase every time progress is made, even if the total is unknown.

**`total?: number`**

Total number of items to process (or total progress required), if known.

**`message?: string`**

An optional message describing the current progress.

## `notifications/prompts/list_changed`

### `PromptListChangedNotification`

```ts
interface PromptListChangedNotification {
  jsonrpc: "2.0";
  method: "notifications/prompts/list_changed";
  params?: NotificationParams;
}
```

An optional notification from the server to the client, informing it that the list of prompts it offers has changed. This is only delivered on a [subscriptions/listen](#subscriptionslistenrequest) stream when the client requested it via the `promptsListChanged` filter field.

**Example: Prompts list changed**

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/prompts/list_changed",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/subscriptionId": "listen-1"
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCNotification](#jsonrpcnotification).[jsonrpc](#jsonrpcnotification)

**`method: "notifications/prompts/list_changed"`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[method](#jsonrpcnotification)

**`params?: NotificationParams`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[params](#jsonrpcnotification)

## `notifications/resources/list_changed`

### `ResourceListChangedNotification`

```ts
interface ResourceListChangedNotification {
  jsonrpc: "2.0";
  method: "notifications/resources/list_changed";
  params?: NotificationParams;
}
```

An optional notification from the server to the client, informing it that the list of resources or resource templates it can read from has changed. This is only delivered on a [subscriptions/listen](#subscriptionslistenrequest) stream when the client requested it via the `resourcesListChanged` filter field.

**Example: Resources list changed**

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/resources/list_changed",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/subscriptionId": "listen-1"
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCNotification](#jsonrpcnotification).[jsonrpc](#jsonrpcnotification)

**`method: "notifications/resources/list_changed"`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[method](#jsonrpcnotification)

**`params?: NotificationParams`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[params](#jsonrpcnotification)

## `notifications/resources/updated`

### `ResourceUpdatedNotification`

```ts
interface ResourceUpdatedNotification {
  jsonrpc: "2.0";
  method: "notifications/resources/updated";
  params: ResourceUpdatedNotificationParams;
}
```

A notification from the server to the client, informing it that a resource has changed and may need to be read again. This is only sent for resources the client opted in to via the `resourceSubscriptions` field of a [subscriptions/listen](#subscriptionslistenrequest) request.

**Example: File resource updated notification**

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/resources/updated",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/subscriptionId": "listen-1"
    },
    "uri": "file:///project/src/main.rs"
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCNotification](#jsonrpcnotification).[jsonrpc](#jsonrpcnotification)

**`method: "notifications/resources/updated"`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[method](#jsonrpcnotification)

**`params: ResourceUpdatedNotificationParams`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[params](#jsonrpcnotification)

### `ResourceUpdatedNotificationParams`

```ts
interface ResourceUpdatedNotificationParams {
  _meta?: NotificationMetaObject;
  uri: string;
}
```

Parameters for a `notifications/resources/updated` notification.

**Example: File resource updated**

```json
{
  "uri": "file:///project/src/main.rs"
}
```

**`_meta?: NotificationMetaObject`**

Inherited from [NotificationParams](#notificationparams).[\_meta](#notificationparams)

**`uri: string`**

The URI of the resource that has been updated. This might be a sub-resource of the one that the client actually subscribed to.

## `notifications/subscriptions/acknowledged`

### `SubscriptionsAcknowledgedNotification`

```ts
interface SubscriptionsAcknowledgedNotification {
  jsonrpc: "2.0";
  method: "notifications/subscriptions/acknowledged";
  params: SubscriptionsAcknowledgedNotificationParams;
}
```

Sent by the server to acknowledge that a [subscriptions/listen](#subscriptionslistenrequest) subscription has been established and to report which notification types it agreed to honor.

This notification MUST be the first message the server sends carrying the subscription's ID in `io.modelcontextprotocol/subscriptionId`. The server MUST NOT send any notification on the subscription before acknowledging it. On stdio, where every subscription shares one channel, this ordering is defined per subscription ID and not per channel: messages belonging to other subscriptions MAY be interleaved before it.

**Example: Listen acknowledged**

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/subscriptions/acknowledged",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/subscriptionId": "listen-1"
    },
    "notifications": {
      "toolsListChanged": true,
      "resourceSubscriptions": ["file:///project/config.json"]
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCNotification](#jsonrpcnotification).[jsonrpc](#jsonrpcnotification)

**`method: "notifications/subscriptions/acknowledged"`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[method](#jsonrpcnotification)

**`params: SubscriptionsAcknowledgedNotificationParams`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[params](#jsonrpcnotification)

### `SubscriptionsAcknowledgedNotificationParams`

```ts
interface SubscriptionsAcknowledgedNotificationParams {
  _meta?: NotificationMetaObject;
  notifications: SubscriptionFilter;
}
```

Parameters for a [notifications/subscriptions/acknowledged](#subscriptionsacknowledgednotification) notification.

**`_meta?: NotificationMetaObject`**

Inherited from [NotificationParams](#notificationparams).[\_meta](#notificationparams)

**`notifications: SubscriptionFilter`**

The subset of requested notification types the server agreed to honor. Only includes notification types the server actually supports; if the client requested an unsupported type (e.g., `promptsListChanged` when the server has no prompts), it is omitted from this set.

## `notifications/tools/list_changed`

### `ToolListChangedNotification`

```ts
interface ToolListChangedNotification {
  jsonrpc: "2.0";
  method: "notifications/tools/list_changed";
  params?: NotificationParams;
}
```

An optional notification from the server to the client, informing it that the list of tools it offers has changed. This is only delivered on a [subscriptions/listen](#subscriptionslistenrequest) stream when the client requested it via the `toolsListChanged` filter field.

**Example: Tools list changed**

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/tools/list_changed",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/subscriptionId": "listen-1"
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCNotification](#jsonrpcnotification).[jsonrpc](#jsonrpcnotification)

**`method: "notifications/tools/list_changed"`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[method](#jsonrpcnotification)

**`params?: NotificationParams`**

Overrides [JSONRPCNotification](#jsonrpcnotification).[params](#jsonrpcnotification)

## Multi Round-Trip

### `InputRequests`

```ts
InputRequests: any
```

A map of server-initiated requests that the client must fulfill. Keys are server-assigned identifiers; values are the request objects.

**Example: Elicitation and sampling input requests**

```json
{
  "github_login": {
    "method": "elicitation/create",
    "params": {
      "mode": "form",
      "message": "Please provide your GitHub username",
      "requestedSchema": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          }
        },
        "required": ["name"]
      }
    }
  },
  "capital_of_france": {
    "method": "sampling/createMessage",
    "params": {
      "messages": [
        {
          "role": "user",
          "content": {
            "type": "text",
            "text": "What is the capital of France?"
          }
        }
      ],
      "maxTokens": 100
    }
  }
}
```

### `InputRequiredResult`

```ts
interface InputRequiredResult {
  _meta?: ResultMetaObject;
  resultType: string;
  inputRequests?: InputRequests;
  requestState?: string;
  [key: string]: unknown;
}
```

An InputRequiredResult sent by the server to indicate that additional input is needed before the request can be completed.

At least one of `inputRequests` or `requestState` MUST be present.

**Example: InputRequiredResult with elicitation and sampling input requests and request state**

```json
{
  "resultType": "input_required",
  "inputRequests": {
    "github_login": {
      "method": "elicitation/create",
      "params": {
        "message": "Please provide your GitHub username",
        "requestedSchema": {
          "type": "object",
          "properties": {
            "name": {
              "type": "string"
            }
          },
          "required": ["name"]
        }
      }
    },
    "capital_of_france": {
      "method": "sampling/createMessage",
      "params": {
        "messages": [
          {
            "role": "user",
            "content": {
              "type": "text",
              "text": "What is the capital of France?"
            }
          }
        ],
        "maxTokens": 100
      }
    }
  },
  "requestState": "eyJsb2NhdGlvbiI6Ik5ldyBZb3JrIn0"
}
```

**Example: InputRequiredResult with request state only (load shedding)**

```json
{
  "resultType": "input_required",
  "requestState": "eyJwcm9ncmVzcyI6IjUwJSIsInN0YXRlIjoicHJvY2Vzc2luZyJ9"
}
```

**`_meta?: ResultMetaObject`**

Inherited from [Result](#result).[\_meta](#result)

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from [Result](#result).[resultType](#result)

**`inputRequests?: InputRequests`**

**`requestState?: string`**

### `InputResponses`

```ts
InputResponses: any
```

A map of client responses to server-initiated requests. Keys correspond to the keys in the [InputRequests](#inputrequests) map; values are the client's result for each request.

**Example: Elicitation and sampling input responses**

```json
{
  "github_login": {
    "action": "accept",
    "content": {
      "name": "octocat"
    }
  },
  "capital_of_france": {
    "role": "assistant",
    "content": {
      "type": "text",
      "text": "The capital of France is Paris."
    },
    "model": "claude-3-sonnet-20240307",
    "stopReason": "endTurn"
  }
}
```

## `prompts/get`

### `GetPromptRequest`

```ts
interface GetPromptRequest {
  jsonrpc: "2.0";
  id: RequestId;
  method: "prompts/get";
  params: GetPromptRequestParams;
}
```

Used by the client to get a prompt provided by the server.

**Example: Get prompt request**

```json
{
  "jsonrpc": "2.0",
  "id": "get-prompt-example",
  "method": "prompts/get",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    },
    "name": "code_review",
    "arguments": {
      "code": "def hello():\n    print('world')"
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[jsonrpc](#jsonrpcrequest)

**`id: RequestId`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[id](#jsonrpcrequest)

**`method: "prompts/get"`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[method](#jsonrpcrequest)

**`params: GetPromptRequestParams`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[params](#jsonrpcrequest)

### `GetPromptRequestParams`

```ts
interface GetPromptRequestParams {
  _meta: RequestMetaObject;
  inputResponses?: InputResponses;
  requestState?: string;
  name: string;
  arguments?: { [key: string]: string };
}
```

Parameters for a `prompts/get` request.

**Example: Get code review prompt**

```json
{
  "_meta": {
    "io.modelcontextprotocol/protocolVersion": "2026-07-28",
    "io.modelcontextprotocol/clientInfo": {
      "name": "ExampleClient",
      "version": "1.0.0"
    },
    "io.modelcontextprotocol/clientCapabilities": {}
  },
  "name": "code_review",
  "arguments": {
    "code": "def hello():\n    print('world')"
  }
}
```

**`_meta: RequestMetaObject`**

Inherited from [InputResponseRequestParams](#inputresponserequestparams).[\_meta](#inputresponserequestparams)

**`inputResponses?: InputResponses`**

Inherited from [InputResponseRequestParams](#inputresponserequestparams).[inputResponses](#inputresponserequestparams)

**`requestState?: string`**

Inherited from [InputResponseRequestParams](#inputresponserequestparams).[requestState](#inputresponserequestparams)

**`name: string`**

The name of the prompt or prompt template.

**`arguments?: { [key: string]: string }`**

Arguments to use for templating the prompt.

### `GetPromptResultResponse`

```ts
interface GetPromptResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: InputRequiredResult | GetPromptResult;
}
```

A successful response from the server for a [prompts/get](#getpromptrequest) request.

**Example: Get prompt result response**

```json
{
  "jsonrpc": "2.0",
  "id": "get-prompt-example",
  "result": {
    "resultType": "complete",
    "description": "Code review prompt",
    "messages": [
      {
        "role": "user",
        "content": {
          "type": "text",
          "text": "Please review this Python code:\ndef hello():\n    print('world')"
        }
      }
    ]
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[jsonrpc](#jsonrpcresultresponse)

**`id: RequestId`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[id](#jsonrpcresultresponse)

**`result: InputRequiredResult | GetPromptResult`**

Overrides [JSONRPCResultResponse](#jsonrpcresultresponse).[result](#jsonrpcresultresponse)

### `GetPromptResult`

```ts
interface GetPromptResult {
  _meta?: ResultMetaObject;
  resultType: string;
  description?: string;
  messages: PromptMessage[];
  [key: string]: unknown;
}
```

The result returned by the server for a [prompts/get](#getpromptrequest) request.

**Example: Code review prompt**

```json
{
  "resultType": "complete",
  "description": "Code review prompt",
  "messages": [
    {
      "role": "user",
      "content": {
        "type": "text",
        "text": "Please review this Python code:\ndef hello():\n    print('world')"
      }
    }
  ]
}
```

**`_meta?: ResultMetaObject`**

Inherited from [Result](#result).[\_meta](#result)

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from [Result](#result).[resultType](#result)

**`description?: string`**

An optional description for the prompt.

**`messages: PromptMessage[]`**

### `PromptMessage`

```ts
interface PromptMessage {
  role: Role;
  content: ContentBlock;
}
```

Describes a message returned as part of a prompt.

This is similar to [SamplingMessage](#samplingmessage), but also supports the embedding of resources from the MCP server.

**Example: User message with text content**

```json
{
  "role": "user",
  "content": {
    "type": "text",
    "text": "Please review this Python code:\ndef hello():\n    print('world')"
  }
}
```

**`role: Role`**

**`content: ContentBlock`**

## `prompts/list`

### `ListPromptsRequest`

```ts
interface ListPromptsRequest {
  jsonrpc: "2.0";
  id: RequestId;
  params: PaginatedRequestParams;
  method: "prompts/list";
}
```

Sent from the client to request a list of prompts and prompt templates the server has.

**Example: List prompts request**

```json
{
  "jsonrpc": "2.0",
  "id": "list-prompts-example",
  "method": "prompts/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from PaginatedRequest.jsonrpc

**`id: RequestId`**

Inherited from PaginatedRequest.id

**`params: PaginatedRequestParams`**

Inherited from PaginatedRequest.params

**`method: "prompts/list"`**

Overrides PaginatedRequest.method

### `ListPromptsResultResponse`

```ts
interface ListPromptsResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: ListPromptsResult;
}
```

A successful response from the server for a [prompts/list](#listpromptsrequest) request.

**Example: List prompts result response**

```json
{
  "jsonrpc": "2.0",
  "id": "list-prompts-example",
  "result": {
    "resultType": "complete",
    "prompts": [
      {
        "name": "code_review",
        "title": "Request Code Review",
        "description": "Asks the LLM to analyze code quality and suggest improvements",
        "arguments": [
          {
            "name": "code",
            "description": "The code to review",
            "required": true
          }
        ],
        "icons": [
          {
            "src": "https://example.com/review-icon.svg",
            "mimeType": "image/svg+xml",
            "sizes": ["any"]
          }
        ]
      }
    ],
    "nextCursor": "next-page-cursor",
    "ttlMs": 600000,
    "cacheScope": "public"
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[jsonrpc](#jsonrpcresultresponse)

**`id: RequestId`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[id](#jsonrpcresultresponse)

**`result: ListPromptsResult`**

Overrides [JSONRPCResultResponse](#jsonrpcresultresponse).[result](#jsonrpcresultresponse)

### `ListPromptsResult`

```ts
interface ListPromptsResult {
  _meta?: ResultMetaObject;
  resultType: string;
  nextCursor?: string;
  ttlMs: number;
  cacheScope: "public" | "private";
  prompts: Prompt[];
  [key: string]: unknown;
}
```

The result returned by the server for a [prompts/list](#listpromptsrequest) request.

**Example: Prompts list with cursor and TTL**

```json
{
  "resultType": "complete",
  "prompts": [
    {
      "name": "code_review",
      "title": "Request Code Review",
      "description": "Asks the LLM to analyze code quality and suggest improvements",
      "arguments": [
        {
          "name": "code",
          "description": "The code to review",
          "required": true
        }
      ],
      "icons": [
        {
          "src": "https://example.com/review-icon.svg",
          "mimeType": "image/svg+xml",
          "sizes": ["any"]
        }
      ]
    }
  ],
  "nextCursor": "next-page-cursor",
  "ttlMs": 600000,
  "cacheScope": "public"
}
```

**`_meta?: ResultMetaObject`**

Inherited from PaginatedResult.\_meta

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from PaginatedResult.resultType

**`nextCursor?: string`**

An opaque token representing the pagination position after the last returned result. If present, there may be more results available.

Inherited from PaginatedResult.nextCursor

**`ttlMs: number`**

A hint from the server indicating how long (in milliseconds) the client MAY cache this response before re-fetching. Semantics are analogous to HTTP Cache-Control max-age.

- If 0, The response SHOULD be considered immediately stale, The client MAY re-fetch every time the result is needed.
- If positive, the client SHOULD consider the result fresh for this many milliseconds after receiving the response.

Inherited from CacheableResult.ttlMs

**`cacheScope: "public" | "private"`**

Indicates the intended scope of the cached response, analogous to HTTP `Cache-Control: public` vs `Cache-Control: private`.

- `"public"`: The response does not contain user-specific data. Any client or intermediary (e.g., shared gateway, caching proxy) MAY cache the response and serve it across authorization contexts.
- `"private"`: The response MAY be cached and reused only within the same authorization context. Caches MUST NOT be shared across authorization contexts (e.g., a different access token requires a different cache).

Inherited from CacheableResult.cacheScope

**`prompts: Prompt[]`**

### `Prompt`

```ts
interface Prompt {
  icons?: Icon[];
  name: string;
  title?: string;
  description?: string;
  arguments?: PromptArgument[];
  _meta?: MetaObject;
}
```

A prompt or prompt template that the server offers.

**Example: Code review prompt with arguments**

```json
{
  "name": "code_review",
  "title": "Request Code Review",
  "description": "Asks the LLM to analyze code quality and suggest improvements",
  "arguments": [
    {
      "name": "code",
      "description": "The code to review",
      "required": true
    },
    {
      "name": "focus",
      "description": "Aspect of the code to focus on, such as security or performance",
      "required": false
    }
  ]
}
```

**`icons?: Icon[]`**

Optional set of sized icons that the client can display in a user interface.

Clients that support rendering icons MUST support at least the following MIME types:

- `image/png` - PNG images (safe, universal compatibility)
- `image/jpeg` (and `image/jpg`) - JPEG images (safe, universal compatibility)

Clients that support rendering icons SHOULD also support:

- `image/svg+xml` - SVG images (scalable but requires security precautions)
- `image/webp` - WebP images (modern, efficient format)

Inherited from Icons.icons

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for [Tool](#tool), where `annotations.title` should be given precedence over using `name`, if present).

Inherited from BaseMetadata.title

**`description?: string`**

An optional description of what this prompt provides

**`arguments?: PromptArgument[]`**

A list of arguments to use for templating the prompt.

**`_meta?: MetaObject`**

### `PromptArgument`

```ts
interface PromptArgument {
  name: string;
  title?: string;
  description?: string;
  required?: boolean;
}
```

Describes an argument that a prompt can accept.

**Example: Required argument with title**

```json
{
  "name": "code",
  "title": "Code",
  "description": "The code to review",
  "required": true
}
```

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for [Tool](#tool), where `annotations.title` should be given precedence over using `name`, if present).

Inherited from BaseMetadata.title

**`description?: string`**

A human-readable description of the argument.

**`required?: boolean`**

Whether this argument must be provided.

## `resources/list`

### `ListResourcesRequest`

```ts
interface ListResourcesRequest {
  jsonrpc: "2.0";
  id: RequestId;
  params: PaginatedRequestParams;
  method: "resources/list";
}
```

Sent from the client to request a list of resources the server has.

**Example: List resources request**

```json
{
  "jsonrpc": "2.0",
  "id": "list-resources-example",
  "method": "resources/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from PaginatedRequest.jsonrpc

**`id: RequestId`**

Inherited from PaginatedRequest.id

**`params: PaginatedRequestParams`**

Inherited from PaginatedRequest.params

**`method: "resources/list"`**

Overrides PaginatedRequest.method

### `ListResourcesResultResponse`

```ts
interface ListResourcesResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: ListResourcesResult;
}
```

A successful response from the server for a [resources/list](#listresourcesrequest) request.

**Example: List resources result response**

```json
{
  "jsonrpc": "2.0",
  "id": "list-resources-example",
  "result": {
    "resultType": "complete",
    "resources": [
      {
        "uri": "file:///project/src/main.rs",
        "name": "main.rs",
        "title": "Rust Software Application Main File",
        "description": "Primary application entry point",
        "mimeType": "text/x-rust",
        "icons": [
          {
            "src": "https://example.com/rust-file-icon.png",
            "mimeType": "image/png",
            "sizes": ["48x48"]
          }
        ]
      }
    ],
    "nextCursor": "eyJwYWdlIjogM30=",
    "ttlMs": 600000,
    "cacheScope": "private"
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[jsonrpc](#jsonrpcresultresponse)

**`id: RequestId`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[id](#jsonrpcresultresponse)

**`result: ListResourcesResult`**

Overrides [JSONRPCResultResponse](#jsonrpcresultresponse).[result](#jsonrpcresultresponse)

### `ListResourcesResult`

```ts
interface ListResourcesResult {
  _meta?: ResultMetaObject;
  resultType: string;
  nextCursor?: string;
  ttlMs: number;
  cacheScope: "public" | "private";
  resources: Resource[];
  [key: string]: unknown;
}
```

The result returned by the server for a [resources/list](#listresourcesrequest) request.

**Example: Resources list with cursor and TTL**

```json
{
  "resultType": "complete",
  "resources": [
    {
      "uri": "file:///project/src/main.rs",
      "name": "main.rs",
      "title": "Rust Software Application Main File",
      "description": "Primary application entry point",
      "mimeType": "text/x-rust",
      "icons": [
        {
          "src": "https://example.com/rust-file-icon.png",
          "mimeType": "image/png",
          "sizes": ["48x48"]
        }
      ]
    }
  ],
  "nextCursor": "eyJwYWdlIjogM30=",
  "ttlMs": 600000,
  "cacheScope": "private"
}
```

**`_meta?: ResultMetaObject`**

Inherited from PaginatedResult.\_meta

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from PaginatedResult.resultType

**`nextCursor?: string`**

An opaque token representing the pagination position after the last returned result. If present, there may be more results available.

Inherited from PaginatedResult.nextCursor

**`ttlMs: number`**

A hint from the server indicating how long (in milliseconds) the client MAY cache this response before re-fetching. Semantics are analogous to HTTP Cache-Control max-age.

- If 0, The response SHOULD be considered immediately stale, The client MAY re-fetch every time the result is needed.
- If positive, the client SHOULD consider the result fresh for this many milliseconds after receiving the response.

Inherited from CacheableResult.ttlMs

**`cacheScope: "public" | "private"`**

Indicates the intended scope of the cached response, analogous to HTTP `Cache-Control: public` vs `Cache-Control: private`.

- `"public"`: The response does not contain user-specific data. Any client or intermediary (e.g., shared gateway, caching proxy) MAY cache the response and serve it across authorization contexts.
- `"private"`: The response MAY be cached and reused only within the same authorization context. Caches MUST NOT be shared across authorization contexts (e.g., a different access token requires a different cache).

Inherited from CacheableResult.cacheScope

**`resources: Resource[]`**

### `Resource`

```ts
interface Resource {
  icons?: Icon[];
  name: string;
  title?: string;
  uri: string;
  description?: string;
  mimeType?: string;
  annotations?: Annotations;
  size?: number;
  _meta?: MetaObject;
}
```

A known resource that the server is capable of reading.

**Example: File resource with annotations**

```json
{
  "uri": "file:///project/README.md",
  "name": "README.md",
  "title": "Project Documentation",
  "mimeType": "text/markdown",
  "annotations": {
    "audience": ["user"],
    "priority": 0.8,
    "lastModified": "2025-01-12T15:00:58Z"
  }
}
```

**`icons?: Icon[]`**

Optional set of sized icons that the client can display in a user interface.

Clients that support rendering icons MUST support at least the following MIME types:

- `image/png` - PNG images (safe, universal compatibility)
- `image/jpeg` (and `image/jpg`) - JPEG images (safe, universal compatibility)

Clients that support rendering icons SHOULD also support:

- `image/svg+xml` - SVG images (scalable but requires security precautions)
- `image/webp` - WebP images (modern, efficient format)

Inherited from Icons.icons

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for [Tool](#tool), where `annotations.title` should be given precedence over using `name`, if present).

Inherited from BaseMetadata.title

**`uri: string`**

The URI of this resource.

**`description?: string`**

A description of what this resource represents.

This can be used by clients to improve the LLM's understanding of available resources. It can be thought of like a "hint" to the model.

**`mimeType?: string`**

The MIME type of this resource, if known.

**`annotations?: Annotations`**

Optional annotations for the client.

**`size?: number`**

The size of the raw resource content, in bytes (i.e., before base64 encoding or any tokenization), if known.

This can be used by Hosts to display file sizes and estimate context window usage.

**`_meta?: MetaObject`**

## `resources/read`

### `ReadResourceRequest`

```ts
interface ReadResourceRequest {
  jsonrpc: "2.0";
  id: RequestId;
  method: "resources/read";
  params: ReadResourceRequestParams;
}
```

Sent from the client to the server, to read a specific resource URI.

**Example: Read resource request**

```json
{
  "jsonrpc": "2.0",
  "id": "read-resource-example",
  "method": "resources/read",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    },
    "uri": "file:///project/src/main.rs"
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[jsonrpc](#jsonrpcrequest)

**`id: RequestId`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[id](#jsonrpcrequest)

**`method: "resources/read"`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[method](#jsonrpcrequest)

**`params: ReadResourceRequestParams`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[params](#jsonrpcrequest)

### `ReadResourceRequestParams`

```ts
interface ReadResourceRequestParams {
  _meta: RequestMetaObject;
  inputResponses?: InputResponses;
  requestState?: string;
  uri: string;
}
```

Parameters for a `resources/read` request.

**`_meta: RequestMetaObject`**

Inherited from [InputResponseRequestParams](#inputresponserequestparams).[\_meta](#inputresponserequestparams)

**`inputResponses?: InputResponses`**

Inherited from [InputResponseRequestParams](#inputresponserequestparams).[inputResponses](#inputresponserequestparams)

**`requestState?: string`**

Inherited from [InputResponseRequestParams](#inputresponserequestparams).[requestState](#inputresponserequestparams)

**`uri: string`**

The URI of the resource. The URI can use any protocol; it is up to the server how to interpret it.

Inherited from ResourceRequestParams.uri

### `ReadResourceResultResponse`

```ts
interface ReadResourceResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: InputRequiredResult | ReadResourceResult;
}
```

A successful response from the server for a [resources/read](#readresourcerequest) request.

**Example: Read resource result response**

```json
{
  "jsonrpc": "2.0",
  "id": "read-resource-example",
  "result": {
    "resultType": "complete",
    "contents": [
      {
        "uri": "file:///project/src/main.rs",
        "mimeType": "text/x-rust",
        "text": "fn main() {\n    println!(\"Hello world!\");\n}"
      }
    ]
  }
}
```

**Example: Read resource result response with TTL**

```json
{
  "jsonrpc": "2.0",
  "id": "read-resource-with-ttl-example",
  "result": {
    "resultType": "complete",
    "contents": [
      {
        "uri": "file:///project/src/main.rs",
        "mimeType": "text/x-rust",
        "text": "fn main() {\n    println!(\"Hello world!\");\n}"
      }
    ],
    "ttlMs": 60000,
    "cacheScope": "private"
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[jsonrpc](#jsonrpcresultresponse)

**`id: RequestId`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[id](#jsonrpcresultresponse)

**`result: InputRequiredResult | ReadResourceResult`**

Overrides [JSONRPCResultResponse](#jsonrpcresultresponse).[result](#jsonrpcresultresponse)

### `ReadResourceResult`

```ts
interface ReadResourceResult {
  _meta?: ResultMetaObject;
  resultType: string;
  ttlMs: number;
  cacheScope: "public" | "private";
  contents: (TextResourceContents | BlobResourceContents)[];
  [key: string]: unknown;
}
```

The result returned by the server for a [resources/read](#readresourcerequest) request.

**Example: File resource contents**

```json
{
  "resultType": "complete",
  "contents": [
    {
      "uri": "file:///project/src/main.rs",
      "mimeType": "text/x-rust",
      "text": "fn main() {\n    println!(\"Hello world!\");\n}"
    }
  ],
  "ttlMs": 60000,
  "cacheScope": "private"
}
```

**`_meta?: ResultMetaObject`**

Inherited from CacheableResult.\_meta

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from CacheableResult.resultType

**`ttlMs: number`**

A hint from the server indicating how long (in milliseconds) the client MAY cache this response before re-fetching. Semantics are analogous to HTTP Cache-Control max-age.

- If 0, The response SHOULD be considered immediately stale, The client MAY re-fetch every time the result is needed.
- If positive, the client SHOULD consider the result fresh for this many milliseconds after receiving the response.

Inherited from CacheableResult.ttlMs

**`cacheScope: "public" | "private"`**

Indicates the intended scope of the cached response, analogous to HTTP `Cache-Control: public` vs `Cache-Control: private`.

- `"public"`: The response does not contain user-specific data. Any client or intermediary (e.g., shared gateway, caching proxy) MAY cache the response and serve it across authorization contexts.
- `"private"`: The response MAY be cached and reused only within the same authorization context. Caches MUST NOT be shared across authorization contexts (e.g., a different access token requires a different cache).

Inherited from CacheableResult.cacheScope

**`contents: (TextResourceContents | BlobResourceContents)[]`**

## `resources/templates/list`

### `ListResourceTemplatesRequest`

```ts
interface ListResourceTemplatesRequest {
  jsonrpc: "2.0";
  id: RequestId;
  params: PaginatedRequestParams;
  method: "resources/templates/list";
}
```

Sent from the client to request a list of resource templates the server has.

**Example: List resource templates request**

```json
{
  "jsonrpc": "2.0",
  "id": "list-resource-templates-example",
  "method": "resources/templates/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from PaginatedRequest.jsonrpc

**`id: RequestId`**

Inherited from PaginatedRequest.id

**`params: PaginatedRequestParams`**

Inherited from PaginatedRequest.params

**`method: "resources/templates/list"`**

Overrides PaginatedRequest.method

### `ListResourceTemplatesResultResponse`

```ts
interface ListResourceTemplatesResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: ListResourceTemplatesResult;
}
```

A successful response from the server for a [resources/templates/list](#listresourcetemplatesrequest) request.

**Example: List resource templates result response**

```json
{
  "jsonrpc": "2.0",
  "id": "list-resource-templates-example",
  "result": {
    "resultType": "complete",
    "resourceTemplates": [
      {
        "uriTemplate": "file:///{path}",
        "name": "Project Files",
        "title": "Project Files",
        "description": "Access files in the project directory",
        "mimeType": "application/octet-stream",
        "icons": [
          {
            "src": "https://example.com/folder-icon.png",
            "mimeType": "image/png",
            "sizes": ["48x48"]
          }
        ]
      }
    ],
    "ttlMs": 3600000,
    "cacheScope": "public"
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[jsonrpc](#jsonrpcresultresponse)

**`id: RequestId`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[id](#jsonrpcresultresponse)

**`result: ListResourceTemplatesResult`**

Overrides [JSONRPCResultResponse](#jsonrpcresultresponse).[result](#jsonrpcresultresponse)

### `ListResourceTemplatesResult`

```ts
interface ListResourceTemplatesResult {
  _meta?: ResultMetaObject;
  resultType: string;
  nextCursor?: string;
  ttlMs: number;
  cacheScope: "public" | "private";
  resourceTemplates: ResourceTemplate[];
  [key: string]: unknown;
}
```

The result returned by the server for a [resources/templates/list](#listresourcetemplatesrequest) request.

**Example: Resource templates list with cursor and TTL**

```json
{
  "resultType": "complete",
  "resourceTemplates": [
    {
      "uriTemplate": "file:///{path}",
      "name": "Project Files",
      "title": "📁 Project Files",
      "description": "Access files in the project directory",
      "mimeType": "application/octet-stream",
      "icons": [
        {
          "src": "https://example.com/folder-icon.png",
          "mimeType": "image/png",
          "sizes": ["48x48"]
        }
      ]
    }
  ],
  "nextCursor": "next-page-cursor",
  "ttlMs": 3600000,
  "cacheScope": "public"
}
```

**`_meta?: ResultMetaObject`**

Inherited from PaginatedResult.\_meta

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from PaginatedResult.resultType

**`nextCursor?: string`**

An opaque token representing the pagination position after the last returned result. If present, there may be more results available.

Inherited from PaginatedResult.nextCursor

**`ttlMs: number`**

A hint from the server indicating how long (in milliseconds) the client MAY cache this response before re-fetching. Semantics are analogous to HTTP Cache-Control max-age.

- If 0, The response SHOULD be considered immediately stale, The client MAY re-fetch every time the result is needed.
- If positive, the client SHOULD consider the result fresh for this many milliseconds after receiving the response.

Inherited from CacheableResult.ttlMs

**`cacheScope: "public" | "private"`**

Indicates the intended scope of the cached response, analogous to HTTP `Cache-Control: public` vs `Cache-Control: private`.

- `"public"`: The response does not contain user-specific data. Any client or intermediary (e.g., shared gateway, caching proxy) MAY cache the response and serve it across authorization contexts.
- `"private"`: The response MAY be cached and reused only within the same authorization context. Caches MUST NOT be shared across authorization contexts (e.g., a different access token requires a different cache).

Inherited from CacheableResult.cacheScope

**`resourceTemplates: ResourceTemplate[]`**

### `ResourceTemplate`

```ts
interface ResourceTemplate {
  icons?: Icon[];
  name: string;
  title?: string;
  uriTemplate: string;
  description?: string;
  mimeType?: string;
  annotations?: Annotations;
  _meta?: MetaObject;
}
```

A template description for resources available on the server.

**Example: File resource template with annotations**

```json
{
  "uriTemplate": "file:///project/docs/{name}.md",
  "name": "project_docs",
  "title": "Project Documentation",
  "description": "Markdown documentation pages in the project directory",
  "mimeType": "text/markdown",
  "annotations": {
    "audience": ["user", "assistant"],
    "priority": 0.8
  }
}
```

**`icons?: Icon[]`**

Optional set of sized icons that the client can display in a user interface.

Clients that support rendering icons MUST support at least the following MIME types:

- `image/png` - PNG images (safe, universal compatibility)
- `image/jpeg` (and `image/jpg`) - JPEG images (safe, universal compatibility)

Clients that support rendering icons SHOULD also support:

- `image/svg+xml` - SVG images (scalable but requires security precautions)
- `image/webp` - WebP images (modern, efficient format)

Inherited from Icons.icons

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for [Tool](#tool), where `annotations.title` should be given precedence over using `name`, if present).

Inherited from BaseMetadata.title

**`uriTemplate: string`**

A URI template (according to RFC 6570) that can be used to construct resource URIs.

**`description?: string`**

A description of what this template is for.

This can be used by clients to improve the LLM's understanding of available resources. It can be thought of like a "hint" to the model.

**`mimeType?: string`**

The MIME type for all resources that match this template. This should only be included if all resources matching this template have the same type.

**`annotations?: Annotations`**

Optional annotations for the client.

**`_meta?: MetaObject`**

## `roots/list`

### `ListRootsRequest`

```ts
interface ListRootsRequest {
  method: "roots/list";
  params?: { _meta?: MetaObject };
}
```

Sent from the server to request a list of root URIs from the client. Roots allow servers to ask for specific directories or files to operate on. A common example for roots is providing a set of repositories or directories a server should operate on.

This request is typically used when the server needs to understand the file system structure or access specific locations that the client has permission to read from.

**Example: List roots request**

```json
{
  "id": "list-roots-example",
  "method": "roots/list"
}
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`method: "roots/list"`**

**`params?: { _meta?: MetaObject }`**

### `ListRootsResult`

```ts
interface ListRootsResult {
  roots: Root[];
  _meta?: MetaObject;
}
```

The result returned by the client for a [roots/list](#listrootsrequest) request. This result contains an array of [Root](#root) objects, each representing a root directory or file that the server can operate on.

**Example: Single root directory**

```json
{
  "roots": [
    {
      "uri": "file:///home/user/projects/myproject",
      "name": "My Project"
    }
  ]
}
```

**Example: Multiple root directories**

```json
{
  "roots": [
    {
      "uri": "file:///home/user/repos/frontend",
      "name": "Frontend Repository"
    },
    {
      "uri": "file:///home/user/repos/backend",
      "name": "Backend Repository"
    }
  ]
}
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`roots: Root[]`**

**`_meta?: MetaObject`**

### `Root`

```ts
interface Root {
  uri: string;
  name?: string;
  _meta?: MetaObject;
}
```

Represents a root directory or file that the server can operate on.

**Example: Project directory root**

```json
{
  "uri": "file:///home/user/projects/myproject",
  "name": "My Project"
}
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`uri: string`**

The URI identifying the root. This *must* start with `file://` for now. This restriction may be relaxed in future versions of the protocol to allow other URI schemes.

**`name?: string`**

An optional name for the root. This can be used to provide a human-readable identifier for the root, which may be useful for display purposes or for referencing the root in other parts of the application.

**`_meta?: MetaObject`**

## `sampling/createMessage`

### `CreateMessageRequest`

```ts
interface CreateMessageRequest {
  method: "sampling/createMessage";
  params: CreateMessageRequestParams;
}
```

A request from the server to sample an LLM via the client. The client has full discretion over which model to select. The client should also inform the user before beginning sampling, to allow them to inspect the request (human in the loop) and decide whether to approve it.

**Example: Sampling request**

```json
{
  "method": "sampling/createMessage",
  "params": {
    "messages": [
      {
        "role": "user",
        "content": {
          "type": "text",
          "text": "What is the capital of France?"
        }
      }
    ],
    "modelPreferences": {
      "hints": [
        {
          "name": "claude-3-sonnet"
        }
      ],
      "intelligencePriority": 0.8,
      "speedPriority": 0.5
    },
    "systemPrompt": "You are a helpful assistant.",
    "maxTokens": 100
  }
}
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`method: "sampling/createMessage"`**

**`params: CreateMessageRequestParams`**

### `CreateMessageRequestParams`

```ts
interface CreateMessageRequestParams {
  messages: SamplingMessage[];
  modelPreferences?: ModelPreferences;
  systemPrompt?: string;
  includeContext?: "none" | "thisServer" | "allServers";
  temperature?: number;
  maxTokens: number;
  stopSequences?: string[];
  metadata?: JSONObject;
  tools?: Tool[];
  toolChoice?: ToolChoice;
  _meta?: MetaObject;
}
```

Parameters for a `sampling/createMessage` request.

**Example: Basic request**

```json
{
  "messages": [
    {
      "role": "user",
      "content": {
        "type": "text",
        "text": "What is the capital of France?"
      }
    }
  ],
  "modelPreferences": {
    "hints": [
      {
        "name": "claude-3-sonnet"
      }
    ],
    "intelligencePriority": 0.8,
    "speedPriority": 0.5
  },
  "systemPrompt": "You are a helpful assistant.",
  "maxTokens": 100
}
```

**Example: Request with tools**

```json
{
  "messages": [
    {
      "role": "user",
      "content": {
        "type": "text",
        "text": "What's the weather like in Paris and London?"
      }
    }
  ],
  "tools": [
    {
      "name": "get_weather",
      "description": "Get current weather for a city",
      "inputSchema": {
        "type": "object",
        "properties": {
          "city": {
            "type": "string",
            "description": "City name"
          }
        },
        "required": ["city"]
      }
    }
  ],
  "toolChoice": {
    "mode": "auto"
  },
  "maxTokens": 1000
}
```

**Example: Follow-up request with tool results**

```json
{
  "messages": [
    {
      "role": "user",
      "content": {
        "type": "text",
        "text": "What's the weather like in Paris and London?"
      }
    },
    {
      "role": "assistant",
      "content": [
        {
          "type": "tool_use",
          "id": "call_abc123",
          "name": "get_weather",
          "input": { "city": "Paris" }
        },
        {
          "type": "tool_use",
          "id": "call_def456",
          "name": "get_weather",
          "input": { "city": "London" }
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "toolUseId": "call_abc123",
          "content": [
            {
              "type": "text",
              "text": "Weather in Paris: 18°C, partly cloudy"
            }
          ]
        },
        {
          "type": "tool_result",
          "toolUseId": "call_def456",
          "content": [
            {
              "type": "text",
              "text": "Weather in London: 15°C, rainy"
            }
          ]
        }
      ]
    }
  ],
  "tools": [
    {
      "name": "get_weather",
      "description": "Get current weather for a city",
      "inputSchema": {
        "type": "object",
        "properties": {
          "city": { "type": "string" }
        },
        "required": ["city"]
      }
    }
  ],
  "maxTokens": 1000
}
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`messages: SamplingMessage[]`**

**`modelPreferences?: ModelPreferences`**

The server's preferences for which model to select. The client MAY ignore these preferences.

**`systemPrompt?: string`**

An optional system prompt the server wants to use for sampling. The client MAY modify or omit this prompt.

**`includeContext?: "none" | "thisServer" | "allServers"`**

A request to include context from one or more MCP servers (including the caller), to be attached to the prompt. The client MAY ignore this request.

Default is `"none"`. The values `"thisServer"` and `"allServers"` are deprecated (SEP-2596): servers SHOULD omit this field or use `"none"`, and SHOULD only use the deprecated values if the client declares [ClientCapabilities.sampling.context](#clientcapabilities).

**`Deprecated`**

The `"thisServer"` and `"allServers"` values are deprecated as of protocol version 2025-11-25 (SEP-2596) and will be removed no later than the Sampling feature itself (SEP-2577). Omit this field or use `"none"`.

**`temperature?: number`**

**`maxTokens: number`**

The requested maximum number of tokens to sample (to prevent runaway completions).

The client MAY choose to sample fewer tokens than the requested maximum.

**`stopSequences?: string[]`**

**`metadata?: JSONObject`**

Optional metadata to pass through to the LLM provider. The format of this metadata is provider-specific.

**`tools?: Tool[]`**

Tools that the model may use during generation. Servers MUST NOT provide this field unless the client declares [ClientCapabilities.sampling.tools](#clientcapabilities).

**`toolChoice?: ToolChoice`**

Controls how the model uses tools. Servers MUST NOT provide this field unless the client declares [ClientCapabilities.sampling.tools](#clientcapabilities). Default is `{ mode: "auto" }`.

**`_meta?: MetaObject`**

### `CreateMessageResult`

```ts
interface CreateMessageResult {
  model: string;
  stopReason?: string;
  role: Role;
  content: SamplingMessageContentBlock | SamplingMessageContentBlock[];
  _meta?: MetaObject;
}
```

The result returned by the client for a [sampling/createMessage](#createmessagerequest) request. The client should inform the user before returning the sampled message, to allow them to inspect the response (human in the loop) and decide whether to allow the server to see it.

**Example: Text response**

```json
{
  "role": "assistant",
  "content": {
    "type": "text",
    "text": "The capital of France is Paris."
  },
  "model": "claude-3-sonnet-20240307",
  "stopReason": "endTurn"
}
```

**Example: Tool use response**

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "tool_use",
      "id": "call_abc123",
      "name": "get_weather",
      "input": {
        "city": "Paris"
      }
    },
    {
      "type": "tool_use",
      "id": "call_def456",
      "name": "get_weather",
      "input": {
        "city": "London"
      }
    }
  ],
  "model": "claude-3-sonnet-20240307",
  "stopReason": "toolUse"
}
```

**Example: Final response after tool use**

```json
{
  "role": "assistant",
  "content": {
    "type": "text",
    "text": "Based on the current weather data:\n\n- **Paris**: 18°C and partly cloudy - quite pleasant!\n- **London**: 15°C and rainy - you'll want an umbrella.\n\nParis has slightly warmer and drier conditions today."
  },
  "model": "claude-3-sonnet-20240307",
  "stopReason": "endTurn"
}
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`model: string`**

The name of the model that generated the message.

**`stopReason?: string`**

The reason why sampling stopped, if known.

Standard values:

- `"endTurn"`: Natural end of the assistant's turn
- `"stopSequence"`: A stop sequence was encountered
- `"maxTokens"`: Maximum token limit was reached
- `"toolUse"`: The model wants to use one or more tools

This field is an open string to allow for provider-specific stop reasons.

**`role: Role`**

Inherited from [SamplingMessage](#samplingmessage).[role](#samplingmessage)

**`content: SamplingMessageContentBlock | SamplingMessageContentBlock[]`**

Inherited from [SamplingMessage](#samplingmessage).[content](#samplingmessage)

**`_meta?: MetaObject`**

Inherited from [SamplingMessage](#samplingmessage).[\_meta](#samplingmessage)

### `ModelHint`

```ts
interface ModelHint {
  name?: string;
}
```

Hints to use for model selection.

Keys not declared here are currently left unspecified by the spec and are up to the client to interpret.

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`name?: string`**

A hint for a model name.

The client SHOULD treat this as a substring of a model name; for example:

- `claude-3-5-sonnet` should match `claude-3-5-sonnet-20241022`
- `sonnet` should match `claude-3-5-sonnet-20241022`, `claude-3-sonnet-20240229`, etc.
- `claude` should match any Claude model

The client MAY also map the string to a different provider's model name or a different model family, as long as it fills a similar niche; for example:

- `gemini-1.5-flash` could match `claude-3-haiku-20240307`

### `ModelPreferences`

```ts
interface ModelPreferences {
  hints?: ModelHint[];
  costPriority?: number;
  speedPriority?: number;
  intelligencePriority?: number;
}
```

The server's preferences for model selection, requested of the client during sampling.

Because LLMs can vary along multiple dimensions, choosing the "best" model is rarely straightforward. Different models excel in different areas—some are faster but less capable, others are more capable but more expensive, and so on. This interface allows servers to express their priorities across multiple dimensions to help clients make an appropriate selection for their use case.

These preferences are always advisory. The client MAY ignore them. It is also up to the client to decide how to interpret these preferences and how to balance them against other considerations.

**Example: With hints and priorities**

```json
{
  "hints": [
    { "name": "claude-3-sonnet" },
    { "name": "claude" }
  ],
  "costPriority": 0.3,
  "speedPriority": 0.8,
  "intelligencePriority": 0.5
}
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`hints?: ModelHint[]`**

Optional hints to use for model selection.

If multiple hints are specified, the client MUST evaluate them in order (such that the first match is taken).

The client SHOULD prioritize these hints over the numeric priorities, but MAY still use the priorities to select from ambiguous matches.

**`costPriority?: number`**

How much to prioritize cost when selecting a model. A value of 0 means cost is not important, while a value of 1 means cost is the most important factor.

**`speedPriority?: number`**

How much to prioritize sampling speed (latency) when selecting a model. A value of 0 means speed is not important, while a value of 1 means speed is the most important factor.

**`intelligencePriority?: number`**

How much to prioritize intelligence and capabilities when selecting a model. A value of 0 means intelligence is not important, while a value of 1 means intelligence is the most important factor.

### `SamplingMessage`

```ts
interface SamplingMessage {
  role: Role;
  content: SamplingMessageContentBlock | SamplingMessageContentBlock[];
  _meta?: MetaObject;
}
```

Describes a message issued to or received from an LLM API.

**Example: Single content block**

```json
{
  "role": "user",
  "content": {
    "type": "text",
    "text": "What is the capital of France?"
  }
}
```

**Example: Multiple content blocks**

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "toolUseId": "call_123",
      "content": [{ "type": "text", "text": "Result 1" }]
    },
    {
      "type": "tool_result",
      "toolUseId": "call_456",
      "content": [{ "type": "text", "text": "Result 2" }]
    }
  ]
}
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`role: Role`**

**`content: SamplingMessageContentBlock | SamplingMessageContentBlock[]`**

**`_meta?: MetaObject`**

### `SamplingMessageContentBlock`

```ts
SamplingMessageContentBlock:
  | TextContent
  | ImageContent
  | AudioContent
  | ToolUseContent
  | ToolResultContent
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

### `ToolChoice`

```ts
interface ToolChoice {
  mode?: "none" | "required" | "auto";
}
```

Controls tool selection behavior for sampling requests.

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`mode?: "none" | "required" | "auto"`**

Controls the tool use ability of the model:

- `"auto"`: Model decides whether to use tools (default)
- `"required"`: Model MUST use at least one tool before completing
- `"none"`: Model MUST NOT use any tools

### `ToolResultContent`

```ts
interface ToolResultContent {
  type: "tool_result";
  toolUseId: string;
  content: ContentBlock[];
  structuredContent?: unknown;
  isError?: boolean;
  _meta?: MetaObject;
}
```

The result of a tool use, provided by the user back to the assistant.

**Example: \`get_weather\` tool result**

```json
{
  "type": "tool_result",
  "toolUseId": "call_abc123",
  "content": [
    {
      "type": "text",
      "text": "Weather in Paris: 18°C, partly cloudy"
    }
  ]
}
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`type: "tool_result"`**

**`toolUseId: string`**

The ID of the tool use this result corresponds to.

This MUST match the ID from a previous [ToolUseContent](#toolusecontent).

**`content: ContentBlock[]`**

The unstructured result content of the tool use.

This has the same format as [CallToolResult.content](#calltoolresult) and can include text, images, audio, resource links, and embedded resources.

**`structuredContent?: unknown`**

An optional structured result value.

This can be any JSON value (object, array, string, number, boolean, or null). If the tool defined an [Tool.outputSchema](#tool), this SHOULD conform to that schema.

**`isError?: boolean`**

Whether the tool use resulted in an error.

If true, the content typically describes the error that occurred. Default: false

**`_meta?: MetaObject`**

Optional metadata about the tool result. Clients SHOULD preserve this field when including tool results in subsequent sampling requests to enable caching optimizations.

### `ToolUseContent`

```ts
interface ToolUseContent {
  type: "tool_use";
  id: string;
  name: string;
  input: { [key: string]: unknown };
  _meta?: MetaObject;
}
```

A request from the assistant to call a tool.

**Example: \`get_weather\` tool use**

```json
{
  "type": "tool_use",
  "id": "call_abc123",
  "name": "get_weather",
  "input": {
    "city": "Paris"
  }
}
```

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**`type: "tool_use"`**

**`id: string`**

A unique identifier for this tool use.

This ID is used to match tool results to their corresponding tool uses.

**`name: string`**

The name of the tool to call.

**`input: { [key: string]: unknown }`**

The arguments to pass to the tool, conforming to the tool's input schema.

**`_meta?: MetaObject`**

Optional metadata about the tool use. Clients SHOULD preserve this field when including tool uses in subsequent sampling requests to enable caching optimizations.

## `server/discover`

### `DiscoverRequest`

```ts
interface DiscoverRequest {
  jsonrpc: "2.0";
  id: RequestId;
  method: "server/discover";
  params: RequestParams;
}
```

A request from the client asking the server to advertise its supported protocol versions, capabilities, and other metadata. Servers **MUST** implement `server/discover`. Clients **MAY** call it but are not required to — version negotiation can also happen inline via per-request `_meta`.

**Example: Discover request**

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "method": "server/discover",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[jsonrpc](#jsonrpcrequest)

**`id: RequestId`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[id](#jsonrpcrequest)

**`method: "server/discover"`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[method](#jsonrpcrequest)

**`params: RequestParams`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[params](#jsonrpcrequest)

### `DiscoverResultResponse`

```ts
interface DiscoverResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: DiscoverResult;
}
```

A successful response from the server for a [server/discover](#discoverrequest) request.

**Example: Discover result response**

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "result": {
    "resultType": "complete",
    "supportedVersions": ["2026-07-28"],
    "capabilities": {
      "tools": {},
      "resources": {}
    },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "ExampleServer",
        "version": "1.0.0"
      }
    },
    "ttlMs": 3600000,
    "cacheScope": "public"
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[jsonrpc](#jsonrpcresultresponse)

**`id: RequestId`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[id](#jsonrpcresultresponse)

**`result: DiscoverResult`**

Overrides [JSONRPCResultResponse](#jsonrpcresultresponse).[result](#jsonrpcresultresponse)

### `DiscoverResult`

```ts
interface DiscoverResult {
  _meta?: ResultMetaObject;
  resultType: string;
  supportedVersions: string[];
  capabilities: ServerCapabilities;
  instructions?: string;
  ttlMs: number;
  cacheScope: "public" | "private";
  [key: string]: unknown;
}
```

The result returned by the server for a [server/discover](#discoverrequest) request.

**Example: Server capabilities discovery**

```json
{
  "resultType": "complete",
  "supportedVersions": ["2026-07-28"],
  "capabilities": {
    "tools": {},
    "resources": {}
  },
  "_meta": {
    "io.modelcontextprotocol/serverInfo": {
      "name": "ExampleServer",
      "version": "1.0.0"
    }
  },
  "instructions": "This server provides weather and resource utilities. Prefer `get_weather` for forecast lookups.",
  "ttlMs": 3600000,
  "cacheScope": "public"
}
```

**`_meta?: ResultMetaObject`**

Inherited from CacheableResult.\_meta

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from CacheableResult.resultType

**`supportedVersions: string[]`**

MCP Protocol Versions this server supports. The client should choose a version from this list for use in subsequent requests.

**`capabilities: ServerCapabilities`**

The capabilities of the server.

**`instructions?: string`**

Natural-language guidance describing the server and its features.

This can be used by clients to improve an LLM's understanding of available tools (e.g., by including it in a system prompt). It should focus on information that helps the model use the server effectively and should not duplicate information already in tool descriptions.

**`ttlMs: number`**

A hint from the server indicating how long (in milliseconds) the client MAY cache this response before re-fetching. Semantics are analogous to HTTP Cache-Control max-age.

- If 0, The response SHOULD be considered immediately stale, The client MAY re-fetch every time the result is needed.
- If positive, the client SHOULD consider the result fresh for this many milliseconds after receiving the response.

Inherited from CacheableResult.ttlMs

**`cacheScope: "public" | "private"`**

Indicates the intended scope of the cached response, analogous to HTTP `Cache-Control: public` vs `Cache-Control: private`.

- `"public"`: The response does not contain user-specific data. Any client or intermediary (e.g., shared gateway, caching proxy) MAY cache the response and serve it across authorization contexts.
- `"private"`: The response MAY be cached and reused only within the same authorization context. Caches MUST NOT be shared across authorization contexts (e.g., a different access token requires a different cache).

Inherited from CacheableResult.cacheScope

### `ClientCapabilities`

```ts
interface ClientCapabilities {
  experimental?: { [key: string]: JSONObject };
  roots?: {};
  sampling?: { context?: JSONObject; tools?: JSONObject };
  elicitation?: { form?: JSONObject; url?: JSONObject };
  extensions?: { [key: string]: JSONObject };
}
```

Capabilities a client may support. Known capabilities are defined here, in this schema, but this is not a closed set: any client can define its own, additional capabilities.

**`experimental?: { [key: string]: JSONObject }`**

Experimental, non-standard capabilities that the client supports.

**`roots?: {}`**

Present if the client supports listing roots.

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**Example: Roots — minimum baseline support**

```json
{
  "roots": {}
}
```

**`sampling?: { context?: JSONObject; tools?: JSONObject }`**

Present if the client supports sampling from an LLM.

Type Declaration

- `Optional` context?: [JSONObject](#jsonobject)

  Whether the client supports context inclusion via `includeContext` parameter. If not declared, servers SHOULD only use `includeContext: "none"` (or omit it).

- `Optional` tools?: [JSONObject](#jsonobject)

  Whether the client supports tool use via `tools` and `toolChoice` parameters.

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**Example: Sampling — minimum baseline support**

```json
{
  "sampling": {}
}
```

**Example: Sampling — tool use support**

```json
{
  "sampling": {
    "tools": {}
  }
}
```

**Example: Sampling — context inclusion support (deprecated)**

```json
{
  "sampling": {
    "context": {}
  }
}
```

**`elicitation?: { form?: JSONObject; url?: JSONObject }`**

Present if the client supports elicitation from the server.

**Example: Elicitation — form and URL mode support**

```json
{
  "elicitation": {
    "form": {},
    "url": {}
  }
}
```

**Example: Elicitation — form mode only (implicit)**

```json
{
  "elicitation": {}
}
```

**`extensions?: { [key: string]: JSONObject }`**

Optional MCP extensions that the client supports. Keys are extension identifiers (e.g., "io.modelcontextprotocol/oauth-client-credentials"), and values are per-extension settings objects. An empty object indicates support with no settings.

Keys MUST follow the [`_meta` key naming rules](#metaobject), with a mandatory prefix.

**Example: Extensions — MCP Apps (UI) extension with MIME type support**

```json
{
  "extensions": {
    "io.modelcontextprotocol/ui": {
      "mimeTypes": ["text/html;profile=mcp-app"]
    }
  }
}
```

### `Implementation`

```ts
interface Implementation {
  icons?: Icon[];
  name: string;
  title?: string;
  version: string;
  description?: string;
  websiteUrl?: string;
}
```

Describes the MCP implementation.

**Example: Server implementation with icon**

```json
{
  "name": "weather-server",
  "title": "Weather Server",
  "version": "1.0.0",
  "description": "Provides weather forecasts and alerts",
  "websiteUrl": "https://example.com/weather",
  "icons": [
    {
      "src": "https://example.com/weather-icon.png",
      "mimeType": "image/png",
      "sizes": ["48x48"]
    }
  ]
}
```

**`icons?: Icon[]`**

Optional set of sized icons that the client can display in a user interface.

Clients that support rendering icons MUST support at least the following MIME types:

- `image/png` - PNG images (safe, universal compatibility)
- `image/jpeg` (and `image/jpg`) - JPEG images (safe, universal compatibility)

Clients that support rendering icons SHOULD also support:

- `image/svg+xml` - SVG images (scalable but requires security precautions)
- `image/webp` - WebP images (modern, efficient format)

Inherited from Icons.icons

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for [Tool](#tool), where `annotations.title` should be given precedence over using `name`, if present).

Inherited from BaseMetadata.title

**`version: string`**

The version of this implementation.

**`description?: string`**

An optional human-readable description of what this implementation does.

This can be used by clients or servers to provide context about their purpose and capabilities. For example, a server might describe the types of resources or tools it provides, while a client might describe its intended use case.

**`websiteUrl?: string`**

An optional URL of the website for this implementation.

### `ServerCapabilities`

```ts
interface ServerCapabilities {
  experimental?: { [key: string]: JSONObject };
  logging?: JSONObject;
  completions?: JSONObject;
  prompts?: { listChanged?: boolean };
  resources?: { subscribe?: boolean; listChanged?: boolean };
  tools?: { listChanged?: boolean };
  extensions?: { [key: string]: JSONObject };
}
```

Capabilities that a server may support. Known capabilities are defined here, in this schema, but this is not a closed set: any server can define its own, additional capabilities.

**`experimental?: { [key: string]: JSONObject }`**

Experimental, non-standard capabilities that the server supports.

**`logging?: JSONObject`**

Present if the server supports sending log messages to the client.

**`Deprecated`**

Deprecated as of protocol version 2026-07-28 (SEP-2577). Remains in the specification for at least twelve months; see the deprecated features registry.

**Example: Logging — minimum baseline support**

```json
{
  "logging": {}
}
```

**`completions?: JSONObject`**

Present if the server supports argument autocompletion suggestions.

**Example: Completions — minimum baseline support**

```json
{
  "completions": {}
}
```

**`prompts?: { listChanged?: boolean }`**

Present if the server offers any prompt templates.

Type Declaration

- `Optional` listChanged?: boolean

  Whether this server supports notifications for changes to the prompt list.

**Example: Prompts — minimum baseline support**

```json
{
  "prompts": {}
}
```

**Example: Prompts — list changed notifications**

```json
{
  "prompts": {
    "listChanged": true
  }
}
```

**`resources?: { subscribe?: boolean; listChanged?: boolean }`**

Present if the server offers any resources to read.

Type Declaration

- `Optional` subscribe?: boolean

  Whether this server supports subscribing to resource updates.

- `Optional` listChanged?: boolean

  Whether this server supports notifications for changes to the resource list or the resource template list.

**Example: Resources — minimum baseline support**

```json
{
  "resources": {}
}
```

**Example: Resources — subscription to individual resource updates (only)**

```json
{
  "resources": {
    "subscribe": true
  }
}
```

**Example: Resources — list changed notifications (only)**

```json
{
  "resources": {
    "listChanged": true
  }
}
```

**Example: Resources — all notifications**

```json
{
  "resources": {
    "subscribe": true,
    "listChanged": true
  }
}
```

**`tools?: { listChanged?: boolean }`**

Present if the server offers any tools to call.

Type Declaration

- `Optional` listChanged?: boolean

  Whether this server supports notifications for changes to the tool list.

**Example: Tools — minimum baseline support**

```json
{
  "tools": {}
}
```

**Example: Tools — list changed notifications**

```json
{
  "tools": {
    "listChanged": true
  }
}
```

**`extensions?: { [key: string]: JSONObject }`**

Optional MCP extensions that the server supports. Keys are extension identifiers (e.g., "io.modelcontextprotocol/tasks"), and values are per-extension settings objects. An empty object indicates support with no settings.

Keys MUST follow the [`_meta` key naming rules](#metaobject), with a mandatory prefix.

**Example: Extensions — Tasks extension support**

```json
{
  "extensions": {
    "io.modelcontextprotocol/tasks": {}
  }
}
```

## `subscriptions/listen`

### `SubscriptionsListenRequest`

```ts
interface SubscriptionsListenRequest {
  jsonrpc: "2.0";
  id: RequestId;
  method: "subscriptions/listen";
  params: SubscriptionsListenRequestParams;
}
```

Sent from the client to open a long-lived channel for receiving notifications outside the context of a specific request. Replaces the previous HTTP GET endpoint and ensures consistent behavior between HTTP and STDIO.

**Example: Listen for tools and resource list changes**

```json
{
  "jsonrpc": "2.0",
  "id": "listen-1",
  "method": "subscriptions/listen",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    },
    "notifications": {
      "toolsListChanged": true,
      "resourceSubscriptions": ["file:///project/config.json"]
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[jsonrpc](#jsonrpcrequest)

**`id: RequestId`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[id](#jsonrpcrequest)

**`method: "subscriptions/listen"`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[method](#jsonrpcrequest)

**`params: SubscriptionsListenRequestParams`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[params](#jsonrpcrequest)

### `SubscriptionsListenRequestParams`

```ts
interface SubscriptionsListenRequestParams {
  _meta: RequestMetaObject;
  notifications: SubscriptionFilter;
}
```

Parameters for a [subscriptions/listen](#subscriptionslistenrequest) request.

**`_meta: RequestMetaObject`**

Inherited from [RequestParams](#requestparams).[\_meta](#requestparams)

**`notifications: SubscriptionFilter`**

The notifications the client opts in to on this stream. The server **MUST NOT** send notification types the client has not explicitly requested.

### `SubscriptionsListenResultResponse`

```ts
interface SubscriptionsListenResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: SubscriptionsListenResult;
}
```

A successful response from the server for a [subscriptions/listen](#subscriptionslistenrequest) request, sent when the server tears the subscription down gracefully.

**Example: Subscription closed gracefully response**

```json
{
  "jsonrpc": "2.0",
  "id": "listen-1",
  "result": {
    "resultType": "complete",
    "_meta": {
      "io.modelcontextprotocol/subscriptionId": "listen-1"
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[jsonrpc](#jsonrpcresultresponse)

**`id: RequestId`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[id](#jsonrpcresultresponse)

**`result: SubscriptionsListenResult`**

Overrides [JSONRPCResultResponse](#jsonrpcresultresponse).[result](#jsonrpcresultresponse)

### `SubscriptionsListenResult`

```ts
interface SubscriptionsListenResult {
  resultType: string;
  _meta: SubscriptionsListenResultMetaObject;
  [key: string]: unknown;
}
```

The response to a [subscriptions/listen](#subscriptionslistenrequest) request, signalling that the subscription has ended gracefully (for example, during server shutdown). Because the listen stream is long-lived, this result is sent only when the server tears the subscription down; an abrupt transport close carries no response. The result body is otherwise empty.

**Example: Subscription closed gracefully**

```json
{
  "resultType": "complete",
  "_meta": {
    "io.modelcontextprotocol/subscriptionId": "listen-1"
  }
}
```

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from [Result](#result).[resultType](#result)

**`_meta: SubscriptionsListenResultMetaObject`**

Overrides [Result](#result).[\_meta](#result)

### `SubscriptionFilter`

```ts
interface SubscriptionFilter {
  toolsListChanged?: boolean;
  promptsListChanged?: boolean;
  resourcesListChanged?: boolean;
  resourceSubscriptions?: string[];
}
```

The set of notification types a client may opt in to on a [subscriptions/listen](#subscriptionslistenrequest) request.

Each notification type is **opt-in**; the server **MUST NOT** send notification types the client has not explicitly requested here.

**`toolsListChanged?: boolean`**

If true, receive [notifications/tools/list_changed](#toollistchangednotification).

**`promptsListChanged?: boolean`**

If true, receive [notifications/prompts/list_changed](#promptlistchangednotification).

**`resourcesListChanged?: boolean`**

If true, receive [notifications/resources/list_changed](#resourcelistchangednotification).

**`resourceSubscriptions?: string[]`**

Subscribe to [notifications/resources/updated](#resourceupdatednotification) for these resource URIs. Replaces the former `resources/subscribe` RPC.

### `SubscriptionsListenResultMetaObject`

```ts
interface SubscriptionsListenResultMetaObject {
  "io.modelcontextprotocol/serverInfo"?: Implementation;
  "io.modelcontextprotocol/subscriptionId": RequestId;
  [key: string]: unknown;
}
```

Extends [ResultMetaObject](#resultmetaobject) with the subscription-stream identifier carried by a [SubscriptionsListenResult](#subscriptionslistenresult). All key naming rules from `MetaObject` apply.

**`See`**

[MetaObject](#metaobject) for key naming rules and reserved prefixes.

**`"io.modelcontextprotocol/serverInfo"?: Implementation`**

Identifies the server software producing the response. Servers SHOULD include this field on every response unless specifically configured not to do so.

The [Implementation](#implementation) schema requires `name` and `version`; other fields are optional.

The value is self-reported by the server and is not verified by the protocol. It is intended for display, logging, and debugging. Clients SHOULD NOT use it to change their behavior, and SHOULD NOT rely on it for security decisions.

Inherited from [ResultMetaObject](#resultmetaobject).[io.modelcontextprotocol/serverInfo](#resultmetaobject)

**`"io.modelcontextprotocol/subscriptionId": RequestId`**

Identifies the subscription stream this response closes, so the client can correlate it with the originating subscription — mirroring the same key on the stream's notifications. The value is the JSON-RPC ID of the `subscriptions/listen` request that opened the stream (and equals this response's `id`).

## `tools/call`

### `CallToolRequest`

```ts
interface CallToolRequest {
  jsonrpc: "2.0";
  id: RequestId;
  method: "tools/call";
  params: CallToolRequestParams;
}
```

Used by the client to invoke a tool provided by the server.

**Example: Call tool request**

```json
{
  "jsonrpc": "2.0",
  "id": "call-tool-example",
  "method": "tools/call",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    },
    "name": "get_weather",
    "arguments": {
      "location": "New York"
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[jsonrpc](#jsonrpcrequest)

**`id: RequestId`**

Inherited from [JSONRPCRequest](#jsonrpcrequest).[id](#jsonrpcrequest)

**`method: "tools/call"`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[method](#jsonrpcrequest)

**`params: CallToolRequestParams`**

Overrides [JSONRPCRequest](#jsonrpcrequest).[params](#jsonrpcrequest)

### `CallToolRequestParams`

```ts
interface CallToolRequestParams {
  _meta: RequestMetaObject;
  inputResponses?: InputResponses;
  requestState?: string;
  name: string;
  arguments?: { [key: string]: unknown };
}
```

Parameters for a `tools/call` request.

**Example: \`get_weather\` tool call params**

```json
{
  "_meta": {
    "io.modelcontextprotocol/protocolVersion": "2026-07-28",
    "io.modelcontextprotocol/clientInfo": {
      "name": "ExampleClient",
      "version": "1.0.0"
    },
    "io.modelcontextprotocol/clientCapabilities": {}
  },
  "name": "get_weather",
  "arguments": {
    "location": "New York"
  }
}
```

**Example: Tool call params with progress token**

```json
{
  "_meta": {
    "io.modelcontextprotocol/protocolVersion": "2026-07-28",
    "io.modelcontextprotocol/clientInfo": {
      "name": "ExampleClient",
      "version": "1.0.0"
    },
    "io.modelcontextprotocol/clientCapabilities": {},
    "progressToken": "oivaizmir"
  },
  "name": "build_simulation",
  "arguments": {
    "city": "Micropolis"
  }
}
```

**`_meta: RequestMetaObject`**

Inherited from [InputResponseRequestParams](#inputresponserequestparams).[\_meta](#inputresponserequestparams)

**`inputResponses?: InputResponses`**

Inherited from [InputResponseRequestParams](#inputresponserequestparams).[inputResponses](#inputresponserequestparams)

**`requestState?: string`**

Inherited from [InputResponseRequestParams](#inputresponserequestparams).[requestState](#inputresponserequestparams)

**`name: string`**

The name of the tool.

**`arguments?: { [key: string]: unknown }`**

Arguments to use for the tool call.

### `CallToolResultResponse`

```ts
interface CallToolResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: InputRequiredResult | CallToolResult;
}
```

A successful response from the server for a [tools/call](#calltoolrequest) request.

**Example: Call tool result response**

```json
{
  "jsonrpc": "2.0",
  "id": "call-tool-example",
  "result": {
    "resultType": "complete",
    "content": [
      {
        "type": "text",
        "text": "Current weather in New York:\nTemperature: 72°F\nConditions: Partly cloudy"
      }
    ],
    "isError": false
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[jsonrpc](#jsonrpcresultresponse)

**`id: RequestId`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[id](#jsonrpcresultresponse)

**`result: InputRequiredResult | CallToolResult`**

Overrides [JSONRPCResultResponse](#jsonrpcresultresponse).[result](#jsonrpcresultresponse)

### `CallToolResult`

```ts
interface CallToolResult {
  _meta?: ResultMetaObject;
  resultType: string;
  content: ContentBlock[];
  structuredContent?: unknown;
  isError?: boolean;
  [key: string]: unknown;
}
```

The result returned by the server for a [tools/call](#calltoolrequest) request.

**Example: Result with unstructured text**

```json
{
  "resultType": "complete",
  "content": [
    {
      "type": "text",
      "text": "Current weather in New York:\nTemperature: 72°F\nConditions: Partly cloudy"
    }
  ],
  "isError": false
}
```

**Example: Result with structured content**

```json
{
  "resultType": "complete",
  "content": [
    {
      "type": "text",
      "text": "{\"temperature\": 22.5, \"conditions\": \"Partly cloudy\", \"humidity\": 65}"
    }
  ],
  "structuredContent": {
    "temperature": 22.5,
    "conditions": "Partly cloudy",
    "humidity": 65
  }
}
```

**Example: Invalid tool input error**

```json
{
  "resultType": "complete",
  "content": [
    {
      "type": "text",
      "text": "Invalid departure date: must be in the future. Current date is 08/08/2025."
    }
  ],
  "isError": true
}
```

**Example: Missing required tool argument**

```json
{
  "resultType": "complete",
  "content": [
    {
      "type": "text",
      "text": "Invalid arguments for tool calculate: Missing required property 'expression'"
    }
  ],
  "isError": true
}
```

**`_meta?: ResultMetaObject`**

Inherited from [Result](#result).[\_meta](#result)

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from [Result](#result).[resultType](#result)

**`content: ContentBlock[]`**

A list of content objects that represent the unstructured result of the tool call.

**`structuredContent?: unknown`**

An optional JSON value that represents the structured result of the tool call.

This can be any JSON value (object, array, string, number, boolean, or null). If the tool defines an outputSchema, the value conforms to it unless `isError` is `true`.

**`isError?: boolean`**

Whether the tool call ended in an error.

If not set, this is assumed to be false (the call was successful).

Any errors that originate from the tool SHOULD be reported inside the result object, with `isError` set to true, *not* as an MCP protocol-level error response. Otherwise, the LLM would not be able to see that an error occurred and self-correct.

However, any errors in *finding* the tool, an error indicating that the server does not support tool calls, or any other exceptional conditions, should be reported as an MCP error response.

## `tools/list`

### `ListToolsRequest`

```ts
interface ListToolsRequest {
  jsonrpc: "2.0";
  id: RequestId;
  params: PaginatedRequestParams;
  method: "tools/list";
}
```

Sent from the client to request a list of tools the server has.

**Example: List tools request**

```json
{
  "jsonrpc": "2.0",
  "id": "list-tools-example",
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "ExampleClient",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from PaginatedRequest.jsonrpc

**`id: RequestId`**

Inherited from PaginatedRequest.id

**`params: PaginatedRequestParams`**

Inherited from PaginatedRequest.params

**`method: "tools/list"`**

Overrides PaginatedRequest.method

### `ListToolsResultResponse`

```ts
interface ListToolsResultResponse {
  jsonrpc: "2.0";
  id: RequestId;
  result: ListToolsResult;
}
```

A successful response from the server for a [tools/list](#listtoolsrequest) request.

**Example: List tools result response**

```json
{
  "jsonrpc": "2.0",
  "id": "list-tools-example",
  "result": {
    "resultType": "complete",
    "tools": [
      {
        "name": "get_weather",
        "title": "Weather Information Provider",
        "description": "Get current weather information for a location",
        "inputSchema": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "City name or zip code"
            }
          },
          "required": ["location"]
        },
        "icons": [
          {
            "src": "https://example.com/weather-icon.png",
            "mimeType": "image/png",
            "sizes": ["48x48"]
          }
        ]
      }
    ],
    "nextCursor": "next-page-cursor",
    "ttlMs": 3600000,
    "cacheScope": "public"
  }
}
```

**`jsonrpc: "2.0"`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[jsonrpc](#jsonrpcresultresponse)

**`id: RequestId`**

Inherited from [JSONRPCResultResponse](#jsonrpcresultresponse).[id](#jsonrpcresultresponse)

**`result: ListToolsResult`**

Overrides [JSONRPCResultResponse](#jsonrpcresultresponse).[result](#jsonrpcresultresponse)

### `ListToolsResult`

```ts
interface ListToolsResult {
  _meta?: ResultMetaObject;
  resultType: string;
  nextCursor?: string;
  ttlMs: number;
  cacheScope: "public" | "private";
  tools: Tool[];
  [key: string]: unknown;
}
```

The result returned by the server for a [tools/list](#listtoolsrequest) request.

**Example: Tools list with cursor and TTL**

```json
{
  "resultType": "complete",
  "tools": [
    {
      "name": "get_weather",
      "title": "Weather Information Provider",
      "description": "Get current weather information for a location",
      "inputSchema": {
        "type": "object",
        "properties": {
          "location": {
            "type": "string",
            "description": "City name or zip code"
          }
        },
        "required": ["location"]
      },
      "icons": [
        {
          "src": "https://example.com/weather-icon.png",
          "mimeType": "image/png",
          "sizes": ["48x48"]
        }
      ]
    }
  ],
  "nextCursor": "next-page-cursor",
  "ttlMs": 300000,
  "cacheScope": "public"
}
```

**`_meta?: ResultMetaObject`**

Inherited from PaginatedResult.\_meta

**`resultType: string`**

Indicates the type of the result, which allows the client to determine how to parse the result object.

Servers implementing this protocol version MUST include this field. For backward compatibility, when a client receives a result from a server implementing an earlier protocol version (which does not include `resultType`), the client MUST treat the absent field as `"complete"`.

Inherited from PaginatedResult.resultType

**`nextCursor?: string`**

An opaque token representing the pagination position after the last returned result. If present, there may be more results available.

Inherited from PaginatedResult.nextCursor

**`ttlMs: number`**

A hint from the server indicating how long (in milliseconds) the client MAY cache this response before re-fetching. Semantics are analogous to HTTP Cache-Control max-age.

- If 0, The response SHOULD be considered immediately stale, The client MAY re-fetch every time the result is needed.
- If positive, the client SHOULD consider the result fresh for this many milliseconds after receiving the response.

Inherited from CacheableResult.ttlMs

**`cacheScope: "public" | "private"`**

Indicates the intended scope of the cached response, analogous to HTTP `Cache-Control: public` vs `Cache-Control: private`.

- `"public"`: The response does not contain user-specific data. Any client or intermediary (e.g., shared gateway, caching proxy) MAY cache the response and serve it across authorization contexts.
- `"private"`: The response MAY be cached and reused only within the same authorization context. Caches MUST NOT be shared across authorization contexts (e.g., a different access token requires a different cache).

Inherited from CacheableResult.cacheScope

**`tools: Tool[]`**

### `Tool`

```ts
interface Tool {
  icons?: Icon[];
  name: string;
  title?: string;
  description?: string;
  inputSchema: { $schema?: string; type: "object"; [key: string]: unknown };
  outputSchema?: { $schema?: string; [key: string]: unknown };
  annotations?: ToolAnnotations;
  _meta?: MetaObject;
}
```

Definition for a tool the client can call.

**Example: With default 2020-12 input schema**

```json
{
  "name": "calculate_sum",
  "description": "Add two numbers",
  "inputSchema": {
    "type": "object",
    "properties": {
      "a": { "type": "number" },
      "b": { "type": "number" }
    },
    "required": ["a", "b"]
  }
}
```

**Example: With explicit draft-07 input schema**

```json
{
  "name": "calculate_sum",
  "description": "Add two numbers",
  "inputSchema": {
    "$schema": "http://json-schema.org/draft-07/schema#",
    "type": "object",
    "properties": {
      "a": { "type": "number" },
      "b": { "type": "number" }
    },
    "required": ["a", "b"]
  }
}
```

**Example: With no parameters**

```json
{
  "name": "get_current_time",
  "description": "Returns the current server time",
  "inputSchema": {
    "type": "object",
    "additionalProperties": false
  }
}
```

**Example: With a composition input schema**

```json
{
  "name": "find_resource",
  "title": "Resource Finder",
  "description": "Find a resource by ID or name",
  "inputSchema": {
    "type": "object",
    "properties": {
      "id": {
        "type": "string",
        "description": "Resource ID"
      },
      "name": {
        "type": "string",
        "description": "Resource name"
      }
    },
    "oneOf": [{ "required": ["id"] }, { "required": ["name"] }]
  }
}
```

**Example: With output schema for structured content**

```json
{
  "name": "get_weather_data",
  "title": "Weather Data Retriever",
  "description": "Get current weather data for a location",
  "inputSchema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "City name or zip code"
      }
    },
    "required": ["location"]
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "temperature": {
        "type": "number",
        "description": "Temperature in celsius"
      },
      "conditions": {
        "type": "string",
        "description": "Weather conditions description"
      },
      "humidity": {
        "type": "number",
        "description": "Humidity percentage"
      }
    },
    "required": ["temperature", "conditions", "humidity"]
  }
}
```

**Example: With an array output schema**

```json
{
  "name": "list_users",
  "title": "User List",
  "description": "Returns a list of all users",
  "inputSchema": {
    "type": "object",
    "properties": {}
  },
  "outputSchema": {
    "type": "array",
    "items": {
      "type": "object",
      "properties": {
        "id": {
          "type": "string",
          "description": "User ID"
        },
        "name": {
          "type": "string",
          "description": "User name"
        },
        "email": {
          "type": "string",
          "description": "User email"
        }
      },
      "required": ["id", "name", "email"]
    }
  }
}
```

**`icons?: Icon[]`**

Optional set of sized icons that the client can display in a user interface.

Clients that support rendering icons MUST support at least the following MIME types:

- `image/png` - PNG images (safe, universal compatibility)
- `image/jpeg` (and `image/jpg`) - JPEG images (safe, universal compatibility)

Clients that support rendering icons SHOULD also support:

- `image/svg+xml` - SVG images (scalable but requires security precautions)
- `image/webp` - WebP images (modern, efficient format)

Inherited from Icons.icons

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for Tool, where `annotations.title` should be given precedence over using `name`, if present).

Inherited from BaseMetadata.title

**`description?: string`**

A human-readable description of the tool.

This can be used by clients to improve the LLM's understanding of available tools. It can be thought of like a "hint" to the model.

**`inputSchema: { $schema?: string; type: "object"; [key: string]: unknown }`**

A JSON Schema object defining the expected parameters for the tool.

Tool arguments are always JSON objects, so `type: "object"` is required at the root. Beyond that, any JSON Schema 2020-12 keyword may appear alongside `type` — including composition keywords (`oneOf`, `anyOf`, `allOf`, `not`), conditional keywords (`if`/`then`/`else`), reference keywords (`$ref`, `$defs`, `$anchor`), and any other standard validation or annotation keywords.

When using composition keywords, declare `properties` at the schema root and keep the branches to presence assertions such as `required`. A subschema that fails on a type error is indistinguishable from one that does not apply, so type constraints placed inside `oneOf` branches are not enforced for whichever branch does not match.

Property schemas may carry an `x-mcp-header` annotation to mirror the argument value into an HTTP header on the Streamable HTTP transport. See the Streamable HTTP transport specification for the validity and extraction rules.

Defaults to JSON Schema 2020-12 when no explicit `$schema` is provided.

**`outputSchema?: { $schema?: string; [key: string]: unknown }`**

An optional JSON Schema object defining the structure of the tool's output returned in the structuredContent field of a [CallToolResult](#calltoolresult). This can be any valid JSON Schema 2020-12.

Defaults to JSON Schema 2020-12 when no explicit `$schema` is provided.

**`annotations?: ToolAnnotations`**

Optional additional tool information.

Display name precedence order is: `title`, `annotations.title`, then `name`.

**`_meta?: MetaObject`**

### `ToolAnnotations`

```ts
interface ToolAnnotations {
  title?: string;
  readOnlyHint?: boolean;
  destructiveHint?: boolean;
  idempotentHint?: boolean;
  openWorldHint?: boolean;
}
```

Additional properties describing a [Tool](#tool) to clients.

NOTE: all properties in `ToolAnnotations` are **hints**. They are not guaranteed to provide a faithful description of tool behavior (including descriptive properties like `title`).

Clients should never make tool use decisions based on `ToolAnnotations` received from untrusted servers.

**Example: Read-only tool**

```json
{
  "title": "Web Search",
  "readOnlyHint": true,
  "openWorldHint": true
}
```

**Example: Destructive, idempotent tool**

```json
{
  "title": "Delete File",
  "readOnlyHint": false,
  "destructiveHint": true,
  "idempotentHint": true,
  "openWorldHint": false
}
```

**`title?: string`**

A human-readable title for the tool.

**`readOnlyHint?: boolean`**

If true, the tool does not modify its environment.

Default: false

**`destructiveHint?: boolean`**

If true, the tool may perform destructive updates to its environment. If false, the tool performs only additive updates.

(This property is meaningful only when `readOnlyHint == false`)

Default: true

**`idempotentHint?: boolean`**

If true, calling the tool repeatedly with the same arguments will have no additional effect on its environment.

(This property is meaningful only when `readOnlyHint == false`)

Default: false

**`openWorldHint?: boolean`**

If true, this tool may interact with an "open world" of external entities. If false, the tool's domain of interaction is closed. For example, the world of a web search tool is open, whereas that of a memory tool is not.

Default: true
