# Scalar Galaxy

This library provides convenient access to the Scalar Galaxy REST API from Swift.

The full API of this library can be found in [api.md](./api.md).

<br />

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [API Reference](./api.md)
- [Authentication](#authentication)
- [Errors](#errors)
- [Client Options](#client-options)
- [Request Options](#request-options)
- [Retries and Timeouts](#retries-and-timeouts)
- [Webhooks](#webhooks)
- [Helpers](#helpers)
- [Logging](#logging)
- [Requirements](#requirements)
- [Using the SDK in an app](#using-the-sdk-in-an-app)

<br />

## Installation

Add the package to the `dependencies` of your `Package.swift`:

```swift
.package(
    url: "https://github.com/amritk/dev-swift.git",
    from: "0.2.0-beta.1"  // x-release-please-version
)
```

Then add its `AmritkDevSwift` library product to the target that uses it:

```swift
.product(name: "AmritkDevSwift", package: "dev-swift")
```

To build the package on its own, run this from its root:

```sh
swift build
```

<br />

## Usage

```swift
import AmritkDevSwift
import Foundation

let client = ScalarGalaxyClient()

let listResponse = try await client.planets.list()
print(listResponse)
```

The examples in the following sections assume a `client` configured as shown above.

See the [API reference](./api.md) for every available operation.

<br />

## Authentication

Pass credentials to the client’s initializer, or to `ScalarGalaxyClient.Configuration`’s. One passed as `nil` is read from its environment variable on macOS and Linux; an empty value counts as unset. The exception is a basic-auth password passed as `""` in code, for an API keyed on the username alone; an empty or unset password variable still counts as unset. A request is sent with the credentials the client holds, so one whose credential is missing reaches the server without it and its refusal is thrown as `APIError`. A credential that resolves to an empty value is not sent (a basic pair is sent unless both halves are empty). A configured credential replaces a `defaultHeaders` field of the same name, and `RequestOptions` headers replace the credential. Every configured credential the operation’s security requirements name is sent, so a configured query-string credential is appended to every URL whose operation references it, and every configured `Credential(provider:)` among them is resolved for each request; configure only the credentials you mean to send.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `bearerAuth` | `String?` | - | JWT Bearer token authentication. Defaults to BEARER_AUTH. |
| `basicAuthUsername` | `String?` | - | The username for HTTP basic authentication. Defaults to BASIC_AUTH_USERNAME. |
| `basicAuthPassword` | `String?` | - | The password for HTTP basic authentication. Defaults to BASIC_AUTH_PASSWORD. |
| `apiKeyHeader` | `String?` | - | API key request header. Defaults to API_KEY_HEADER. |
| `apiKeyQuery` | `String?` | - | API key query parameter. Defaults to API_KEY_QUERY. |
| `apiKeyCookie` | `String?` | - | API key browser cookie. Defaults to API_KEY_COOKIE. |
| `oAuth2` | `String?` | - | OAuth 2.0 authentication. Defaults to O_AUTH2. |
| `openIDConnect` | `String?` | - | OpenID Connect Authentication. Defaults to OPEN_ID_CONNECT. |
| `webhookSecret` | `String?` | - | The secret the API signs webhook deliveries with, used to verify them. Defaults to SCALAR_BW0GP_WEBHOOK_SECRET. |

Declared schemes:

- `bearerAuth` bearer token
- `basicAuth` basic authentication
- `apiKeyHeader` API key in header `X-API-Key`
- `apiKeyQuery` API key in query `api_key`
- `apiKeyCookie` API key in cookie `api_key`
- `oAuth2` OAuth2/OpenID Connect
- `openIdConnect` OAuth2/OpenID Connect

<br />

## Errors

A failure status throws `APIError`, carrying the status code, the headers, the request id, the request’s method and URL (its user info, and the value of each query parameter that names a credential, masked as `***`), and the body: as JSON in `body`, and exactly as it arrived in `rawBody`. Its `kind` sorts the status into a fixed vocabulary — `.badRequest`, `.authentication`, `.permissionDenied`, `.notFound`, `.conflict`, `.unprocessableEntity`, `.rateLimit`, `.internalServer` or `.unexpectedStatus` — that matches in a `catch` clause (`catch APIError.rateLimit`), and `decodeBody(as:)` reads the body as a `Decodable` type of your choosing. A request that never produced a usable answer throws `ClientError` instead, so the two are caught apart by type. A `ClientError`’s `code` says what went wrong — `.connection`, `.timeout`, `.invalidURL`, `.encoding`, `.decoding`, or `.missingClientOption` for an operation whose path needs a client option the configuration does not hold, thrown before anything is sent — and matches in a `catch` clause the way a `URLError` code does (`catch ClientError.timeout`). Codes are an open set, so a `switch` over them needs a `default`.

```swift
do {
    let listResponse = try await client.planets.list()
    print(listResponse)
} catch let error as APIError where error.kind == .notFound {
    print("Not found:", error.body?["message"]?.stringValue ?? "no message")
} catch let error as APIError {
    print(error.statusCode, error.kind, error.requestID ?? "no request id")
} catch ClientError.timeout {
    print("Timed out; try again later.")
} catch let error as ClientError {
    print("No usable response:", error.code, error)
}
```

Documented error statuses: `400`, `401`, `403`, `404`, `409`, `422`.

<br />

## Client Options

Configure the generated client by setting any of these options when you create it.

```swift
let client = ScalarGalaxyClient(
    configuration: ScalarGalaxyClient.Configuration(
        environment: ScalarGalaxyClient.Environment.production,
        timeout: 30,
        maxRetries: 3
    )
)
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `environment` | `ScalarGalaxyClient.Environment?` | - | Where requests are sent: a named environment, or `ScalarGalaxyClient.Environment(baseURL:)` for any other. Passed, it wins over `SCALAR_BW0GP_BASE_URL`; unset, that variable is read, then the first environment listed. |
| `bearerAuth` | `String?` | - | JWT Bearer token authentication. Unset, `BEARER_AUTH` is read. |
| `basicAuthUsername` | `String?` | - | The username for HTTP basic authentication. Unset, `BASIC_AUTH_USERNAME` is read. |
| `basicAuthPassword` | `String?` | - | The password for HTTP basic authentication. Unset, `BASIC_AUTH_PASSWORD` is read. |
| `apiKeyHeader` | `String?` | - | API key request header. Unset, `API_KEY_HEADER` is read. |
| `apiKeyQuery` | `String?` | - | API key query parameter. Unset, `API_KEY_QUERY` is read. |
| `apiKeyCookie` | `String?` | - | API key browser cookie. Unset, `API_KEY_COOKIE` is read. |
| `oAuth2` | `String?` | - | OAuth 2.0 authentication. Unset, `O_AUTH2` is read. |
| `openIDConnect` | `String?` | - | OpenID Connect Authentication. Unset, `OPEN_ID_CONNECT` is read. |
| `webhookSecret` | `String?` | - | The secret the API signs webhook deliveries with, used to verify them. Unset, `SCALAR_BW0GP_WEBHOOK_SECRET` is read. |
| `timeout` | `TimeInterval` | `60` | Seconds without progress before an attempt gives up: an idle timeout for each attempt, not a deadline for the whole call. |
| `maxRetries` | `Int` | `2` | Retries after a failed attempt: a lost connection, or a 408, 409, 429 or 5xx status. |
| `defaultHeaders` | `HTTPHeaders` | `[:]` | Headers sent on every request; an operation or `RequestOptions` can replace them. `SCALAR_BW0GP_CUSTOM_HEADERS` adds more, one `Name: value` per line, beneath these. |
| `defaultQuery` | `[String: String]` | `[:]` | Query parameters sent on every request that does not already carry one of the same name. |
| `transport` | `any HTTPTransport` | `URLSessionTransport()` | Sends each request. Replace it to test without a network, or to log requests. A transport of your own returns a 3xx response as it is rather than following it: the client follows redirects itself, dropping credentials when one leaves the API’s origin. |

<br />

## Request Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `headers` | `HTTPHeaders` | - | Headers sent last, each replacing any header of the same name the request would carry. |
| `query` | `[String: String]` | - | Query parameters appended after the operation’s own, in key order. |
| `timeout` | `TimeInterval?` | - | Seconds without progress before each attempt of this request gives up. |
| `maxRetries` | `Int?` | - | Retries after this request’s first attempt. |
| `idempotencyKey` | `String?` | - | Sent in the idempotency header (`Idempotency-Key` unless the API names another), unchanged on every retry. |
| `recorder` | `ResponseRecorder?` | - | Records the raw response this call ends with, success or failure. |
| `removedHeaders` | `Set<String>` | - | Header names left off this request, whichever layer would set them; `URLSession` may add its own `User-Agent` in place of a removed one. |
| `removedQuery` | `Set<String>` | - | Query parameter names left off this request, whatever would send them. |
| `extraBody` | `[String: JSONValue]` | - | Members added to this request’s JSON object body, replacing any of the same name; sent as the body of one that has none, except a GET or HEAD. |

<br />

## Retries and Timeouts

Generated clients support request timeouts and retry temporary failures such as network errors, 408, 409, 429, and 5xx responses. Retry delays honor `Retry-After` headers when present. Tune the retry and timeout client options shown above, or override them per request.

<br />

## Webhooks

The webhook helper verifies the signature of each delivery your server receives, then decodes its body into a typed event. Pass it the request body exactly as it arrived, before any JSON parsing, together with the request headers: the signature covers the raw body, so one that was parsed and re-serialized fails verification. A delivery whose signature does not verify is rejected before it is decoded.

```swift
// `body` is the request body exactly as received, and `headers` its headers.
let event = try await client.webhooks.unwrap(body, headers: headers)
```

The signing secret comes from the client's `Configuration.webhookSecret` option, which defaults to the `SCALAR_BW0GP_WEBHOOK_SECRET` environment variable. Pass `secret` to use a different secret for one call.

The same resource also has:

- `client.webhooks.verifySignature(body, headers: headers)` checks a delivery's signature, and fails when it does not verify.
- `client.webhooks.parseUnsafe(body)` decodes a body into a typed event without checking its signature. Use it only for a body verified elsewhere, or in tests.

<br />

## Helpers

- Pass a `ResponseRecorder` in `RequestOptions(recorder:)` and read `await recorder.last` afterwards for the status, headers, request id and undecoded body of the response behind a result — or behind a thrown error.
- `APIError.rawBody`, and `ClientError.rawBody` for a body that did not decode, carry the body exactly as it arrived, so a field the SDK does not model is never lost.
- Set `ScalarGalaxyClient.Configuration.transport` to your own `HTTPTransport` to test code that uses the client without a network. The transport sees each request’s body, which a `URLProtocol` stub cannot reliably do.
- `Configuration` and `Environment` are nested in the client (`ScalarGalaxyClient.Configuration`, `ScalarGalaxyClient.Environment`), so they never clash with another SDK’s. The runtime’s types — `APIError`, `ClientError`, `RequestOptions`, `JSONValue` and the rest — are top-level in every generated SDK, as are this API’s own models: in a file that imports another SDK declaring a type of the same name, spell it through the module (`AmritkDevSwift.APIError`).

<br />

## Logging

- The SDK logs nothing itself. Wrap `URLSessionTransport` in an `HTTPTransport` of your own to log or trace each request and response.

<br />

## Requirements

- Swift 5.9 or newer.
- macOS 12, iOS 15, tvOS 15, visionOS 1, or Linux. watchOS is not supported.

<br />

## Using the SDK in an app

On iOS, tvOS and visionOS the client reads no environment variables: there they hold only what an Xcode scheme sets during development, so a key placed there would work in a debug run and vanish from the shipped app. Pass credentials explicitly instead. For a token that expires, assign a `Credential(provider:)` that reads it from the Keychain or fetches it from your backend; the client calls it before every request. Never ship a long-lived secret key inside an app, where it can be extracted: have your backend make those calls, or issue short-lived tokens.

```swift
var configuration = ScalarGalaxyClient.Configuration()
configuration.bearerAuth = Credential { try await tokenStore.currentToken() }
let client = ScalarGalaxyClient(configuration: configuration)
```

Powered by Scalar.
