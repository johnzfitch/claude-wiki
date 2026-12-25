---
title: "Schema Reference"
source_url: https://modelcontextprotocol.io/specification/2025-06-18/schema
description: "A response to a request that indicates an error occurred."
---

# Schema Reference

## JSON-RPC

### `JSONRPCError`

```ts
interface JSONRPCError {
  jsonrpc: "2.0";
  id: RequestId;
  error: { code: number; message: string; data?: unknown };
}
```

A response to a request that indicates an error occurred.

**`jsonrpc: "2.0"`**

**`id: RequestId`**

**`error: { code: number; message: string; data?: unknown }`**

Type Declaration

- code: number

  The error type that occurred.

- message: string

  A short description of the error. The message SHOULD be limited to a concise single sentence.

- `Optional` data?: unknown

  Additional information about the error. The value of this member is defined by the sender (e.g. detailed error information, nested errors etc.).

### `JSONRPCMessage`

```ts
JSONRPCMessage:
  | JSONRPCRequest
  | JSONRPCNotification
  | JSONRPCResponse
  | JSONRPCError
```

Refers to any valid JSON-RPC object that can be decoded off the wire, or encoded to be sent.

### `JSONRPCNotification`

```ts
interface JSONRPCNotification {
  method: string;
  params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown };
  jsonrpc: "2.0";
}
```

A notification which does not expect a response.

**`method: string`**

Inherited from Notification.method

**`params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown }`**

Type Declaration

- \[key: string]: unknown

- `Optional` \_meta?: { [key: string]: unknown }

  See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from Notification.params

**`jsonrpc: "2.0"`**

### `JSONRPCRequest`

```ts
interface JSONRPCRequest {
  method: string;
  params?: {
    _meta?: { progressToken?: ProgressToken; [key: string]: unknown };
    [key: string]: unknown;
  };
  jsonrpc: "2.0";
  id: RequestId;
}
```

A request that expects a response.

**`method: string`**

Inherited from Request.method

**`params?: { _meta?: { progressToken?: ProgressToken; [key: string]: unknown }; [key: string]: unknown; }`**

Type Declaration

- \[key: string]: unknown

- `Optional` \_meta?: { progressToken?: [ProgressToken](#progresstoken); [key: string]: unknown }

  See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.
  - `Optional` progressToken?: [ProgressToken](#progresstoken)

    If specified, the caller is requesting out-of-band progress notifications for this request (as represented by notifications/progress). The value of this parameter is an opaque token that will be attached to any subsequent notifications. The receiver is not obligated to provide these notifications.

Inherited from Request.params

**`jsonrpc: "2.0"`**

**`id: RequestId`**

### `JSONRPCResponse`

```ts
interface JSONRPCResponse {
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

**`audience?: Role[]`**

Describes who the intended customer of this object or data is.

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

A response that indicates success but carries no data.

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

### `Result`

```ts
interface Result {
  _meta?: { [key: string]: unknown };
  [key: string]: unknown;
}
```

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

### `Role`

```ts
Role: "user" | "assistant"
```

The sender or recipient of messages and data in a conversation.

## Content

### `AudioContent`

```ts
interface AudioContent {
  type: "audio";
  data: string;
  mimeType: string;
  annotations?: Annotations;
  _meta?: { [key: string]: unknown };
}
```

Audio provided to or from an LLM.

**`type: "audio"`**

**`data: string`**

The base64-encoded audio data.

**`mimeType: string`**

The MIME type of the audio. Different providers may support different audio types.

**`annotations?: Annotations`**

Optional annotations for the client.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

### `BlobResourceContents`

```ts
interface BlobResourceContents {
  uri: string;
  mimeType?: string;
  _meta?: { [key: string]: unknown };
  blob: string;
}
```

**`uri: string`**

The URI of this resource.

Inherited from ResourceContents.uri

**`mimeType?: string`**

The MIME type of this resource, if known.

Inherited from ResourceContents.mimeType

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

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
  _meta?: { [key: string]: unknown };
}
```

The contents of a resource, embedded into a prompt or tool call result.

It is up to the client how best to render embedded resources for the benefit of the LLM and/or the user.

**`type: "resource"`**

**`resource: TextResourceContents | BlobResourceContents`**

**`annotations?: Annotations`**

Optional annotations for the client.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

### `ImageContent`

```ts
interface ImageContent {
  type: "image";
  data: string;
  mimeType: string;
  annotations?: Annotations;
  _meta?: { [key: string]: unknown };
}
```

An image provided to or from an LLM.

**`type: "image"`**

**`data: string`**

The base64-encoded image data.

**`mimeType: string`**

The MIME type of the image. Different providers may support different image types.

**`annotations?: Annotations`**

Optional annotations for the client.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

### `ResourceLink`

```ts
interface ResourceLink {
  name: string;
  title?: string;
  uri: string;
  description?: string;
  mimeType?: string;
  annotations?: Annotations;
  size?: number;
  _meta?: { [key: string]: unknown };
  type: "resource_link";
}
```

A resource that the server is capable of reading, included in a prompt or tool call result.

Note: resource links returned by tools are not guaranteed to appear in the results of `resources/list` requests.

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from [Resource](#resource).[name](#resource)

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for Tool, where `annotations.title` should be given precedence over using `name`, if present).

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

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from [Resource](#resource).[\_meta](#resource)

**`type: "resource_link"`**

### `TextContent`

```ts
interface TextContent {
  type: "text";
  text: string;
  annotations?: Annotations;
  _meta?: { [key: string]: unknown };
}
```

Text provided to or from an LLM.

**`type: "text"`**

**`text: string`**

The text content of the message.

**`annotations?: Annotations`**

Optional annotations for the client.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

### `TextResourceContents`

```ts
interface TextResourceContents {
  uri: string;
  mimeType?: string;
  _meta?: { [key: string]: unknown };
  text: string;
}
```

**`uri: string`**

The URI of this resource.

Inherited from ResourceContents.uri

**`mimeType?: string`**

The MIME type of this resource, if known.

Inherited from ResourceContents.mimeType

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from ResourceContents.\_meta

**`text: string`**

The text of the item. This must only be set if the item can actually be represented as text (not binary data).

## `completion/complete`

### `CompleteRequest`

```ts
interface CompleteRequest {
  method: "completion/complete";
  params: {
    ref: PromptReference | ResourceTemplateReference;
    argument: { name: string; value: string };
    context?: { arguments?: { [key: string]: string } };
  };
}
```

A request from the client to the server, to ask for completion options.

**`method: "completion/complete"`**

Overrides Request.method

**`params: { ref: PromptReference | ResourceTemplateReference; argument: { name: string; value: string }; context?: { arguments?: { [key: string]: string } }; }`**

Type Declaration

- ref: [PromptReference](#promptreference) | [ResourceTemplateReference](#resourcetemplatereference)

- argument: { name: string; value: string }

  The argument's information
  - name: string

    The name of the argument

  - value: string

    The value of the argument to use for completion matching.

- `Optional` context?: { arguments?: { [key: string]: string } }

  Additional, optional context for completions
  - `Optional` arguments?: { [key: string]: string }

    Previously-resolved variables in a URI template or prompt.

Overrides Request.params

### `CompleteResult`

```ts
interface CompleteResult {
  _meta?: { [key: string]: unknown };
  completion: { values: string[]; total?: number; hasMore?: boolean };
  [key: string]: unknown;
}
```

The server's response to a completion/complete request

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from [Result](#result).[\_meta](#result)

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

If not provided, the name should be used for display (except for Tool, where `annotations.title` should be given precedence over using `name`, if present).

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
  params: {
    message: string;
    requestedSchema: {
      type: "object";
      properties: { [key: string]: PrimitiveSchemaDefinition };
      required?: string[];
    };
  };
}
```

A request from the server to elicit additional information from the user via the client.

**`method: "elicitation/create"`**

Overrides Request.method

**`params: { message: string; requestedSchema: { type: "object"; properties: { [key: string]: PrimitiveSchemaDefinition }; required?: string[]; }; }`**

Type Declaration

- message: string

  The message to present to the user.

- requestedSchema: {  
  type: "object";  
  properties: { [key: string]: [PrimitiveSchemaDefinition](#primitiveschemadefinition) };  
  required?: string[];  
  }

  A restricted subset of JSON Schema. Only top-level properties are allowed, without nesting.

Overrides Request.params

### `ElicitResult`

```ts
interface ElicitResult {
  _meta?: { [key: string]: unknown };
  action: "accept" | "decline" | "cancel";
  content?: { [key: string]: string | number | boolean };
  [key: string]: unknown;
}
```

The client's response to an elicitation request.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from [Result](#result).[\_meta](#result)

**`action: "accept" | "decline" | "cancel"`**

The user action in response to the elicitation.

- "accept": User submitted the form/confirmed the action
- "decline": User explicitly declined the action
- "cancel": User dismissed without making an explicit choice

**`content?: { [key: string]: string | number | boolean }`**

The submitted form data, only present when action is "accept". Contains values matching the requested schema.

### `BooleanSchema`

```ts
interface BooleanSchema {
  type: "boolean";
  title?: string;
  description?: string;
  default?: boolean;
}
```

**`type: "boolean"`**

**`title?: string`**

**`description?: string`**

**`default?: boolean`**

### `EnumSchema`

```ts
interface EnumSchema {
  type: "string";
  title?: string;
  description?: string;
  enum: string[];
  enumNames?: string[];
}
```

**`type: "string"`**

**`title?: string`**

**`description?: string`**

**`enum: string[]`**

**`enumNames?: string[]`**

### `NumberSchema`

```ts
interface NumberSchema {
  type: "number" | "integer";
  title?: string;
  description?: string;
  minimum?: number;
  maximum?: number;
}
```

**`type: "number" | "integer"`**

**`title?: string`**

**`description?: string`**

**`minimum?: number`**

**`maximum?: number`**

### `PrimitiveSchemaDefinition`

```ts
PrimitiveSchemaDefinition:
  | StringSchema
  | NumberSchema
  | BooleanSchema
  | EnumSchema
```

Restricted schema definitions that only allow primitive types without nested objects or arrays.

### `StringSchema`

```ts
interface StringSchema {
  type: "string";
  title?: string;
  description?: string;
  minLength?: number;
  maxLength?: number;
  format?: "uri" | "email" | "date" | "date-time";
}
```

**`type: "string"`**

**`title?: string`**

**`description?: string`**

**`minLength?: number`**

**`maxLength?: number`**

**`format?: "uri" | "email" | "date" | "date-time"`**

## `initialize`

### `InitializeRequest`

```ts
interface InitializeRequest {
  method: "initialize";
  params: {
    protocolVersion: string;
    capabilities: ClientCapabilities;
    clientInfo: Implementation;
  };
}
```

This request is sent from the client to the server when it first connects, asking it to begin initialization.

**`method: "initialize"`**

Overrides Request.method

**`params: { protocolVersion: string; capabilities: ClientCapabilities; clientInfo: Implementation; }`**

Type Declaration

- protocolVersion: string

  The latest version of the Model Context Protocol that the client supports. The client MAY decide to support older versions as well.

- capabilities: [ClientCapabilities](#clientcapabilities)

- clientInfo: [Implementation](#implementation)

Overrides Request.params

### `InitializeResult`

```ts
interface InitializeResult {
  _meta?: { [key: string]: unknown };
  protocolVersion: string;
  capabilities: ServerCapabilities;
  serverInfo: Implementation;
  instructions?: string;
  [key: string]: unknown;
}
```

After receiving an initialize request from the client, the server sends this response.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from [Result](#result).[\_meta](#result)

**`protocolVersion: string`**

The version of the Model Context Protocol that the server wants to use. This may not match the version that the client requested. If the client cannot support this version, it MUST disconnect.

**`capabilities: ServerCapabilities`**

**`serverInfo: Implementation`**

**`instructions?: string`**

Instructions describing how to use the server and its features.

This can be used by clients to improve the LLM's understanding of available tools, resources, etc. It can be thought of like a "hint" to the model. For example, this information MAY be added to the system prompt.

### `ClientCapabilities`

```ts
interface ClientCapabilities {
  experimental?: { [key: string]: object };
  roots?: { listChanged?: boolean };
  sampling?: object;
  elicitation?: object;
}
```

Capabilities a client may support. Known capabilities are defined here, in this schema, but this is not a closed set: any client can define its own, additional capabilities.

**`experimental?: { [key: string]: object }`**

Experimental, non-standard capabilities that the client supports.

**`roots?: { listChanged?: boolean }`**

Present if the client supports listing roots.

Type Declaration

- `Optional` listChanged?: boolean

  Whether the client supports notifications for changes to the roots list.

**`sampling?: object`**

Present if the client supports sampling from an LLM.

**`elicitation?: object`**

Present if the client supports elicitation from the server.

### `Implementation`

```ts
interface Implementation {
  name: string;
  title?: string;
  version: string;
}
```

Describes the name and version of an MCP implementation, with an optional title for UI representation.

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for Tool, where `annotations.title` should be given precedence over using `name`, if present).

Inherited from BaseMetadata.title

**`version: string`**

### `ServerCapabilities`

```ts
interface ServerCapabilities {
  experimental?: { [key: string]: object };
  logging?: object;
  completions?: object;
  prompts?: { listChanged?: boolean };
  resources?: { subscribe?: boolean; listChanged?: boolean };
  tools?: { listChanged?: boolean };
}
```

Capabilities that a server may support. Known capabilities are defined here, in this schema, but this is not a closed set: any server can define its own, additional capabilities.

**`experimental?: { [key: string]: object }`**

Experimental, non-standard capabilities that the server supports.

**`logging?: object`**

Present if the server supports sending log messages to the client.

**`completions?: object`**

Present if the server supports argument autocompletion suggestions.

**`prompts?: { listChanged?: boolean }`**

Present if the server offers any prompt templates.

Type Declaration

- `Optional` listChanged?: boolean

  Whether this server supports notifications for changes to the prompt list.

**`resources?: { subscribe?: boolean; listChanged?: boolean }`**

Present if the server offers any resources to read.

Type Declaration

- `Optional` subscribe?: boolean

  Whether this server supports subscribing to resource updates.

- `Optional` listChanged?: boolean

  Whether this server supports notifications for changes to the resource list.

**`tools?: { listChanged?: boolean }`**

Present if the server offers any tools to call.

Type Declaration

- `Optional` listChanged?: boolean

  Whether this server supports notifications for changes to the tool list.

## `logging/setLevel`

### `SetLevelRequest`

```ts
interface SetLevelRequest {
  method: "logging/setLevel";
  params: { level: LoggingLevel };
}
```

A request from the client to the server, to enable or adjust logging.

**`method: "logging/setLevel"`**

Overrides Request.method

**`params: { level: LoggingLevel }`**

Type Declaration

- level: [LoggingLevel](#logginglevel)

  The level of logging that the client wants to receive from the server. The server should send all logs at this level and higher (i.e., more severe) to the client as notifications/message.

Overrides Request.params

## `notifications/cancelled`

### `CancelledNotification`

```ts
interface CancelledNotification {
  method: "notifications/cancelled";
  params: { requestId: RequestId; reason?: string };
}
```

This notification can be sent by either side to indicate that it is cancelling a previously-issued request.

The request SHOULD still be in-flight, but due to communication latency, it is always possible that this notification MAY arrive after the request has already finished.

This notification indicates that the result will be unused, so any associated processing SHOULD cease.

A client MUST NOT attempt to cancel its `initialize` request.

**`method: "notifications/cancelled"`**

Overrides Notification.method

**`params: { requestId: RequestId; reason?: string }`**

Type Declaration

- requestId: [RequestId](#requestid)

  The ID of the request to cancel.

  This MUST correspond to the ID of a request previously issued in the same direction.

- `Optional` reason?: string

  An optional string describing the reason for the cancellation. This MAY be logged or presented to the user.

Overrides Notification.params

## `notifications/initialized`

### `InitializedNotification`

```ts
interface InitializedNotification {
  params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown };
  method: "notifications/initialized";
}
```

This notification is sent from the client to the server after initialization has finished.

**`params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown }`**

Type Declaration

- \[key: string]: unknown

- `Optional` \_meta?: { [key: string]: unknown }

  See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from Notification.params

**`method: "notifications/initialized"`**

Overrides Notification.method

## `notifications/message`

### `LoggingMessageNotification`

```ts
interface LoggingMessageNotification {
  method: "notifications/message";
  params: { level: LoggingLevel; logger?: string; data: unknown };
}
```

Notification of a log message passed from server to client. If no logging/setLevel request has been sent from the client, the server MAY decide which messages to send automatically.

**`method: "notifications/message"`**

Overrides Notification.method

**`params: { level: LoggingLevel; logger?: string; data: unknown }`**

Type Declaration

- level: [LoggingLevel](#logginglevel)

  The severity of this log message.

- `Optional` logger?: string

  An optional name of the logger issuing this message.

- data: unknown

  The data to be logged, such as a string message or an object. Any JSON serializable type is allowed here.

Overrides Notification.params

## `notifications/progress`

### `ProgressNotification`

```ts
interface ProgressNotification {
  method: "notifications/progress";
  params: {
    progressToken: ProgressToken;
    progress: number;
    total?: number;
    message?: string;
  };
}
```

An out-of-band notification used to inform the receiver of a progress update for a long-running request.

**`method: "notifications/progress"`**

Overrides Notification.method

**`params: { progressToken: ProgressToken; progress: number; total?: number; message?: string; }`**

Type Declaration

- progressToken: [ProgressToken](#progresstoken)

  The progress token which was given in the initial request, used to associate this notification with the request that is proceeding.

- progress: number

  The progress thus far. This should increase every time progress is made, even if the total is unknown.

- `Optional` total?: number

  Total number of items to process (or total progress required), if known.

- `Optional` message?: string

  An optional message describing the current progress.

Overrides Notification.params

## `notifications/prompts/list_changed`

### `PromptListChangedNotification`

```ts
interface PromptListChangedNotification {
  params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown };
  method: "notifications/prompts/list_changed";
}
```

An optional notification from the server to the client, informing it that the list of prompts it offers has changed. This may be issued by servers without any previous subscription from the client.

**`params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown }`**

Type Declaration

- \[key: string]: unknown

- `Optional` \_meta?: { [key: string]: unknown }

  See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from Notification.params

**`method: "notifications/prompts/list_changed"`**

Overrides Notification.method

## `notifications/resources/list_changed`

### `ResourceListChangedNotification`

```ts
interface ResourceListChangedNotification {
  params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown };
  method: "notifications/resources/list_changed";
}
```

An optional notification from the server to the client, informing it that the list of resources it can read from has changed. This may be issued by servers without any previous subscription from the client.

**`params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown }`**

Type Declaration

- \[key: string]: unknown

- `Optional` \_meta?: { [key: string]: unknown }

  See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from Notification.params

**`method: "notifications/resources/list_changed"`**

Overrides Notification.method

## `notifications/resources/updated`

### `ResourceUpdatedNotification`

```ts
interface ResourceUpdatedNotification {
  method: "notifications/resources/updated";
  params: { uri: string };
}
```

A notification from the server to the client, informing it that a resource has changed and may need to be read again. This should only be sent if the client previously sent a resources/subscribe request.

**`method: "notifications/resources/updated"`**

Overrides Notification.method

**`params: { uri: string }`**

Type Declaration

- uri: string

  The URI of the resource that has been updated. This might be a sub-resource of the one that the client actually subscribed to.

Overrides Notification.params

## `notifications/roots/list_changed`

### `RootsListChangedNotification`

```ts
interface RootsListChangedNotification {
  params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown };
  method: "notifications/roots/list_changed";
}
```

A notification from the client to the server, informing it that the list of roots has changed. This notification should be sent whenever the client adds, removes, or modifies any root. The server should then request an updated list of roots using the ListRootsRequest.

**`params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown }`**

Type Declaration

- \[key: string]: unknown

- `Optional` \_meta?: { [key: string]: unknown }

  See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from Notification.params

**`method: "notifications/roots/list_changed"`**

Overrides Notification.method

## `notifications/tools/list_changed`

### `ToolListChangedNotification`

```ts
interface ToolListChangedNotification {
  params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown };
  method: "notifications/tools/list_changed";
}
```

An optional notification from the server to the client, informing it that the list of tools it offers has changed. This may be issued by servers without any previous subscription from the client.

**`params?: { _meta?: { [key: string]: unknown }; [key: string]: unknown }`**

Type Declaration

- \[key: string]: unknown

- `Optional` \_meta?: { [key: string]: unknown }

  See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from Notification.params

**`method: "notifications/tools/list_changed"`**

Overrides Notification.method

## `ping`

### `PingRequest`

```ts
interface PingRequest {
  params?: {
    _meta?: { progressToken?: ProgressToken; [key: string]: unknown };
    [key: string]: unknown;
  };
  method: "ping";
}
```

A ping, issued by either the server or the client, to check that the other party is still alive. The receiver must promptly respond, or else may be disconnected.

**`params?: { _meta?: { progressToken?: ProgressToken; [key: string]: unknown }; [key: string]: unknown; }`**

Type Declaration

- \[key: string]: unknown

- `Optional` \_meta?: { progressToken?: [ProgressToken](#progresstoken); [key: string]: unknown }

  See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.
  - `Optional` progressToken?: [ProgressToken](#progresstoken)

    If specified, the caller is requesting out-of-band progress notifications for this request (as represented by notifications/progress). The value of this parameter is an opaque token that will be attached to any subsequent notifications. The receiver is not obligated to provide these notifications.

Inherited from Request.params

**`method: "ping"`**

Overrides Request.method

## `prompts/get`

### `GetPromptRequest`

```ts
interface GetPromptRequest {
  method: "prompts/get";
  params: { name: string; arguments?: { [key: string]: string } };
}
```

Used by the client to get a prompt provided by the server.

**`method: "prompts/get"`**

Overrides Request.method

**`params: { name: string; arguments?: { [key: string]: string } }`**

Type Declaration

- name: string

  The name of the prompt or prompt template.

- `Optional` arguments?: { [key: string]: string }

  Arguments to use for templating the prompt.

Overrides Request.params

### `GetPromptResult`

```ts
interface GetPromptResult {
  _meta?: { [key: string]: unknown };
  description?: string;
  messages: PromptMessage[];
  [key: string]: unknown;
}
```

The server's response to a prompts/get request from the client.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from [Result](#result).[\_meta](#result)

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

This is similar to `SamplingMessage`, but also supports the embedding of resources from the MCP server.

**`role: Role`**

**`content: ContentBlock`**

## `prompts/list`

### `ListPromptsRequest`

```ts
interface ListPromptsRequest {
  params?: { cursor?: string };
  method: "prompts/list";
}
```

Sent from the client to request a list of prompts and prompt templates the server has.

**`params?: { cursor?: string }`**

Type Declaration

- `Optional` cursor?: string

  An opaque token representing the current pagination position. If provided, the server should return results starting after this cursor.

Inherited from PaginatedRequest.params

**`method: "prompts/list"`**

Overrides PaginatedRequest.method

### `ListPromptsResult`

```ts
interface ListPromptsResult {
  _meta?: { [key: string]: unknown };
  nextCursor?: string;
  prompts: Prompt[];
  [key: string]: unknown;
}
```

The server's response to a prompts/list request from the client.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from PaginatedResult.\_meta

**`nextCursor?: string`**

An opaque token representing the pagination position after the last returned result. If present, there may be more results available.

Inherited from PaginatedResult.nextCursor

**`prompts: Prompt[]`**

### `Prompt`

```ts
interface Prompt {
  name: string;
  title?: string;
  description?: string;
  arguments?: PromptArgument[];
  _meta?: { [key: string]: unknown };
}
```

A prompt or prompt template that the server offers.

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for Tool, where `annotations.title` should be given precedence over using `name`, if present).

Inherited from BaseMetadata.title

**`description?: string`**

An optional description of what this prompt provides

**`arguments?: PromptArgument[]`**

A list of arguments to use for templating the prompt.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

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

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for Tool, where `annotations.title` should be given precedence over using `name`, if present).

Inherited from BaseMetadata.title

**`description?: string`**

A human-readable description of the argument.

**`required?: boolean`**

Whether this argument must be provided.

## `resources/list`

### `ListResourcesRequest`

```ts
interface ListResourcesRequest {
  params?: { cursor?: string };
  method: "resources/list";
}
```

Sent from the client to request a list of resources the server has.

**`params?: { cursor?: string }`**

Type Declaration

- `Optional` cursor?: string

  An opaque token representing the current pagination position. If provided, the server should return results starting after this cursor.

Inherited from PaginatedRequest.params

**`method: "resources/list"`**

Overrides PaginatedRequest.method

### `ListResourcesResult`

```ts
interface ListResourcesResult {
  _meta?: { [key: string]: unknown };
  nextCursor?: string;
  resources: Resource[];
  [key: string]: unknown;
}
```

The server's response to a resources/list request from the client.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from PaginatedResult.\_meta

**`nextCursor?: string`**

An opaque token representing the pagination position after the last returned result. If present, there may be more results available.

Inherited from PaginatedResult.nextCursor

**`resources: Resource[]`**

### `Resource`

```ts
interface Resource {
  name: string;
  title?: string;
  uri: string;
  description?: string;
  mimeType?: string;
  annotations?: Annotations;
  size?: number;
  _meta?: { [key: string]: unknown };
}
```

A known resource that the server is capable of reading.

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for Tool, where `annotations.title` should be given precedence over using `name`, if present).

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

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

## `resources/read`

### `ReadResourceRequest`

```ts
interface ReadResourceRequest {
  method: "resources/read";
  params: { uri: string };
}
```

Sent from the client to the server, to read a specific resource URI.

**`method: "resources/read"`**

Overrides Request.method

**`params: { uri: string }`**

Type Declaration

- uri: string

  The URI of the resource to read. The URI can use any protocol; it is up to the server how to interpret it.

Overrides Request.params

### `ReadResourceResult`

```ts
interface ReadResourceResult {
  _meta?: { [key: string]: unknown };
  contents: (TextResourceContents | BlobResourceContents)[];
  [key: string]: unknown;
}
```

The server's response to a resources/read request from the client.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from [Result](#result).[\_meta](#result)

**`contents: (TextResourceContents | BlobResourceContents)[]`**

## `resources/subscribe`

### `SubscribeRequest`

```ts
interface SubscribeRequest {
  method: "resources/subscribe";
  params: { uri: string };
}
```

Sent from the client to request resources/updated notifications from the server whenever a particular resource changes.

**`method: "resources/subscribe"`**

Overrides Request.method

**`params: { uri: string }`**

Type Declaration

- uri: string

  The URI of the resource to subscribe to. The URI can use any protocol; it is up to the server how to interpret it.

Overrides Request.params

## `resources/templates/list`

### `ListResourceTemplatesRequest`

```ts
interface ListResourceTemplatesRequest {
  params?: { cursor?: string };
  method: "resources/templates/list";
}
```

Sent from the client to request a list of resource templates the server has.

**`params?: { cursor?: string }`**

Type Declaration

- `Optional` cursor?: string

  An opaque token representing the current pagination position. If provided, the server should return results starting after this cursor.

Inherited from PaginatedRequest.params

**`method: "resources/templates/list"`**

Overrides PaginatedRequest.method

### `ListResourceTemplatesResult`

```ts
interface ListResourceTemplatesResult {
  _meta?: { [key: string]: unknown };
  nextCursor?: string;
  resourceTemplates: ResourceTemplate[];
  [key: string]: unknown;
}
```

The server's response to a resources/templates/list request from the client.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from PaginatedResult.\_meta

**`nextCursor?: string`**

An opaque token representing the pagination position after the last returned result. If present, there may be more results available.

Inherited from PaginatedResult.nextCursor

**`resourceTemplates: ResourceTemplate[]`**

### `ResourceTemplate`

```ts
interface ResourceTemplate {
  name: string;
  title?: string;
  uriTemplate: string;
  description?: string;
  mimeType?: string;
  annotations?: Annotations;
  _meta?: { [key: string]: unknown };
}
```

A template description for resources available on the server.

**`name: string`**

Intended for programmatic or logical use, but used as a display name in past specs or fallback (if title isn't present).

Inherited from BaseMetadata.name

**`title?: string`**

Intended for UI and end-user contexts — optimized to be human-readable and easily understood, even by those unfamiliar with domain-specific terminology.

If not provided, the name should be used for display (except for Tool, where `annotations.title` should be given precedence over using `name`, if present).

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

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

## `resources/unsubscribe`

### `UnsubscribeRequest`

```ts
interface UnsubscribeRequest {
  method: "resources/unsubscribe";
  params: { uri: string };
}
```

Sent from the client to request cancellation of resources/updated notifications from the server. This should follow a previous resources/subscribe request.

**`method: "resources/unsubscribe"`**

Overrides Request.method

**`params: { uri: string }`**

Type Declaration

- uri: string

  The URI of the resource to unsubscribe from.

Overrides Request.params

## `roots/list`

### `ListRootsRequest`

```ts
interface ListRootsRequest {
  params?: {
    _meta?: { progressToken?: ProgressToken; [key: string]: unknown };
    [key: string]: unknown;
  };
  method: "roots/list";
}
```

Sent from the server to request a list of root URIs from the client. Roots allow servers to ask for specific directories or files to operate on. A common example for roots is providing a set of repositories or directories a server should operate on.

This request is typically used when the server needs to understand the file system structure or access specific locations that the client has permission to read from.

**`params?: { _meta?: { progressToken?: ProgressToken; [key: string]: unknown }; [key: string]: unknown; }`**

Type Declaration

- \[key: string]: unknown

- `Optional` \_meta?: { progressToken?: [ProgressToken](#progresstoken); [key: string]: unknown }

  See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.
  - `Optional` progressToken?: [ProgressToken](#progresstoken)

    If specified, the caller is requesting out-of-band progress notifications for this request (as represented by notifications/progress). The value of this parameter is an opaque token that will be attached to any subsequent notifications. The receiver is not obligated to provide these notifications.

Inherited from Request.params

**`method: "roots/list"`**

Overrides Request.method

### `ListRootsResult`

```ts
interface ListRootsResult {
  _meta?: { [key: string]: unknown };
  roots: Root[];
  [key: string]: unknown;
}
```

The client's response to a roots/list request from the server. This result contains an array of Root objects, each representing a root directory or file that the server can operate on.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from [Result](#result).[\_meta](#result)

**`roots: Root[]`**

### `Root`

```ts
interface Root {
  uri: string;
  name?: string;
  _meta?: { [key: string]: unknown };
}
```

Represents a root directory or file that the server can operate on.

**`uri: string`**

The URI identifying the root. This *must* start with file:// for now. This restriction may be relaxed in future versions of the protocol to allow other URI schemes.

**`name?: string`**

An optional name for the root. This can be used to provide a human-readable identifier for the root, which may be useful for display purposes or for referencing the root in other parts of the application.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

## `sampling/createMessage`

### `CreateMessageRequest`

```ts
interface CreateMessageRequest {
  method: "sampling/createMessage";
  params: {
    messages: SamplingMessage[];
    modelPreferences?: ModelPreferences;
    systemPrompt?: string;
    includeContext?: "none" | "thisServer" | "allServers";
    temperature?: number;
    maxTokens: number;
    stopSequences?: string[];
    metadata?: object;
  };
}
```

A request from the server to sample an LLM via the client. The client has full discretion over which model to select. The client should also inform the user before beginning sampling, to allow them to inspect the request (human in the loop) and decide whether to approve it.

**`method: "sampling/createMessage"`**

Overrides Request.method

**`params: { messages: SamplingMessage[]; modelPreferences?: ModelPreferences; systemPrompt?: string; includeContext?: "none" | "thisServer" | "allServers"; temperature?: number; maxTokens: number; stopSequences?: string[]; metadata?: object; }`**

Type Declaration

- messages: [SamplingMessage](#samplingmessage)[]

- `Optional` modelPreferences?: [ModelPreferences](#modelpreferences)

  The server's preferences for which model to select. The client MAY ignore these preferences.

- `Optional` systemPrompt?: string

  An optional system prompt the server wants to use for sampling. The client MAY modify or omit this prompt.

- `Optional` includeContext?: "none" | "thisServer" | "allServers"

  A request to include context from one or more MCP servers (including the caller), to be attached to the prompt. The client MAY ignore this request.

- `Optional` temperature?: number

- maxTokens: number

  The requested maximum number of tokens to sample (to prevent runaway completions).

  The client MAY choose to sample fewer tokens than the requested maximum.

- `Optional` stopSequences?: string[]

- `Optional` metadata?: object

  Optional metadata to pass through to the LLM provider. The format of this metadata is provider-specific.

Overrides Request.params

### `CreateMessageResult`

```ts
interface CreateMessageResult {
  _meta?: { [key: string]: unknown };
  model: string;
  stopReason?: string;
  role: Role;
  content: TextContent | ImageContent | AudioContent;
  [key: string]: unknown;
}
```

The client's response to a sampling/create_message request from the server. The client should inform the user before returning the sampled message, to allow them to inspect the response (human in the loop) and decide whether to allow the server to see it.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from [Result](#result).[\_meta](#result)

**`model: string`**

The name of the model that generated the message.

**`stopReason?: string`**

The reason why sampling stopped, if known.

**`role: Role`**

Inherited from [SamplingMessage](#samplingmessage).[role](#samplingmessage)

**`content: TextContent | ImageContent | AudioContent`**

Inherited from [SamplingMessage](#samplingmessage).[content](#samplingmessage)

### `ModelHint`

```ts
interface ModelHint {
  name?: string;
}
```

Hints to use for model selection.

Keys not declared here are currently left unspecified by the spec and are up to the client to interpret.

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
  content: TextContent | ImageContent | AudioContent;
}
```

Describes a message issued to or received from an LLM API.

**`role: Role`**

**`content: TextContent | ImageContent | AudioContent`**

## `tools/call`

### `CallToolRequest`

```ts
interface CallToolRequest {
  method: "tools/call";
  params: { name: string; arguments?: { [key: string]: unknown } };
}
```

Used by the client to invoke a tool provided by the server.

**`method: "tools/call"`**

Overrides Request.method

**`params: { name: string; arguments?: { [key: string]: unknown } }`**

Overrides Request.params

### `CallToolResult`

```ts
interface CallToolResult {
  _meta?: { [key: string]: unknown };
  content: ContentBlock[];
  structuredContent?: { [key: string]: unknown };
  isError?: boolean;
  [key: string]: unknown;
}
```

The server's response to a tool call.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from [Result](#result).[\_meta](#result)

**`content: ContentBlock[]`**

A list of content objects that represent the unstructured result of the tool call.

**`structuredContent?: { [key: string]: unknown }`**

An optional JSON object that represents the structured result of the tool call.

**`isError?: boolean`**

Whether the tool call ended in an error.

If not set, this is assumed to be false (the call was successful).

Any errors that originate from the tool SHOULD be reported inside the result object, with `isError` set to true, *not* as an MCP protocol-level error response. Otherwise, the LLM would not be able to see that an error occurred and self-correct.

However, any errors in *finding* the tool, an error indicating that the server does not support tool calls, or any other exceptional conditions, should be reported as an MCP error response.

## `tools/list`

### `ListToolsRequest`

```ts
interface ListToolsRequest {
  params?: { cursor?: string };
  method: "tools/list";
}
```

Sent from the client to request a list of tools the server has.

**`params?: { cursor?: string }`**

Type Declaration

- `Optional` cursor?: string

  An opaque token representing the current pagination position. If provided, the server should return results starting after this cursor.

Inherited from PaginatedRequest.params

**`method: "tools/list"`**

Overrides PaginatedRequest.method

### `ListToolsResult`

```ts
interface ListToolsResult {
  _meta?: { [key: string]: unknown };
  nextCursor?: string;
  tools: Tool[];
  [key: string]: unknown;
}
```

The server's response to a tools/list request from the client.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

Inherited from PaginatedResult.\_meta

**`nextCursor?: string`**

An opaque token representing the pagination position after the last returned result. If present, there may be more results available.

Inherited from PaginatedResult.nextCursor

**`tools: Tool[]`**

### `Tool`

```ts
interface Tool {
  name: string;
  title?: string;
  description?: string;
  inputSchema: {
    type: "object";
    properties?: { [key: string]: object };
    required?: string[];
  };
  outputSchema?: {
    type: "object";
    properties?: { [key: string]: object };
    required?: string[];
  };
  annotations?: ToolAnnotations;
  _meta?: { [key: string]: unknown };
}
```

Definition for a tool the client can call.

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

**`inputSchema: { type: "object"; properties?: { [key: string]: object }; required?: string[]; }`**

A JSON Schema object defining the expected parameters for the tool.

**`outputSchema?: { type: "object"; properties?: { [key: string]: object }; required?: string[]; }`**

An optional JSON Schema object defining the structure of the tool's output returned in the structuredContent field of a CallToolResult.

**`annotations?: ToolAnnotations`**

Optional additional tool information.

Display name precedence order is: title, annotations.title, then name.

**`_meta?: { [key: string]: unknown }`**

See [General fields: `_meta`](basic.md#_meta) for notes on `_meta` usage.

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

Additional properties describing a Tool to clients.

NOTE: all properties in ToolAnnotations are **hints**. They are not guaranteed to provide a faithful description of tool behavior (including descriptive properties like `title`).

Clients should never make tool use decisions based on ToolAnnotations received from untrusted servers.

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

If true, calling the tool repeatedly with the same arguments will have no additional effect on the its environment.

(This property is meaningful only when `readOnlyHint == false`)

Default: false

**`openWorldHint?: boolean`**

If true, this tool may interact with an "open world" of external entities. If false, the tool's domain of interaction is closed. For example, the world of a web search tool is open, whereas that of a memory tool is not.

Default: true
