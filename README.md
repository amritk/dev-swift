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
- [Helpers](#helpers)
- [Logging](#logging)
- [Requirements](#requirements)

<br />

## Installation

Add the package to the `dependencies` of your `Package.swift`:

```swift
.package(
    url: "https://github.com/amritk/dev-swift.git",
    from: "0.1.0"  // x-release-please-version
)
```

Then add its `DevSwiftPkgTest` library product to the target that uses it:

```swift
.product(name: "DevSwiftPkgTest", package: "dev-swift")
```

To build the package on its own, run this from its root:

```sh
swift build
```

<br />

## Usage

```swift
import DevSwiftPkgTest
import Foundation

let client = ScalarGalaxyClient()

let planetListResponse = try await client.planets.list()
print(planetListResponse)
```

The examples in the following sections assume a `client` configured as shown above.

See the [API reference](./api.md) for every available operation.

<br />

## Authentication

Pass credentials to the generated client constructor. Environment variables are read automatically when supported by the target runtime.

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
| `webhookSecret` | `String?` | - | The secret the API signs webhook deliveries with, used to verify them. Defaults to SCALAR_BW0_GP_WEBHOOK_SECRET. |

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

A failure status throws `APIError`, carrying the status code, the headers, the request id, the undecoded body and — where the API documents one for that status — a typed `payload`. A request that never produced a usable answer throws `ClientError` instead, so the two are caught apart by type.

```swift
do {
    let planetListResponse = try await client.planets.list()
    print(planetListResponse)
} catch let error as APIError {
    print(error.statusCode, error.requestID ?? "no request id")
} catch let error as ClientError {
    print("No usable response:", error)
}
```

Documented error statuses: `400`, `401`, `403`, `404`, `409`, `422`.

<br />

## Client Options

Configure the generated client by setting any of these options when you create it.

```swift
let client = ScalarGalaxyClient(
    configuration: Configuration(
        environment: Configuration.Environment.production,
        timeout: 30,
        maxRetries: 3
    )
)
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `environment` | `Configuration.Environment?` | - | Where requests are sent: a named environment, or `Configuration.Environment(baseURL:)` for any other. Unset, `SCALAR_BW0_GP_BASE_URL` is read, then the first environment the API declares. |
| `bearerAuth` | `String?` | - | JWT Bearer token authentication. Unset, `BEARER_AUTH` is read. |
| `basicAuthUsername` | `String?` | - | The username for HTTP basic authentication. Unset, `BASIC_AUTH_USERNAME` is read. |
| `basicAuthPassword` | `String?` | - | The password for HTTP basic authentication. Unset, `BASIC_AUTH_PASSWORD` is read. |
| `apiKeyHeader` | `String?` | - | API key request header. Unset, `API_KEY_HEADER` is read. |
| `apiKeyQuery` | `String?` | - | API key query parameter. Unset, `API_KEY_QUERY` is read. |
| `apiKeyCookie` | `String?` | - | API key browser cookie. Unset, `API_KEY_COOKIE` is read. |
| `oAuth2` | `String?` | - | OAuth 2.0 authentication. Unset, `O_AUTH2` is read. |
| `openIDConnect` | `String?` | - | OpenID Connect Authentication. Unset, `OPEN_ID_CONNECT` is read. |
| `webhookSecret` | `String?` | - | The secret the API signs webhook deliveries with, used to verify them. Unset, `SCALAR_BW0_GP_WEBHOOK_SECRET` is read. |
| `timeout` | `TimeInterval` | `60` | Seconds without progress before a request gives up. |
| `maxRetries` | `Int` | `2` | Retries after a failed attempt: a lost connection, or a 408, 409, 429 or 5xx status. |
| `defaultHeaders` | `HTTPHeaders` | - | Headers sent on every request; an operation or `RequestOptions` can replace them. |
| `transport` | `any HTTPTransport` | `URLSessionTransport()` | Sends each request. Replace it to test without a network, or to log requests. |

<br />

## Request Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `headers` | `HTTPHeaders` | - | Headers sent last, each replacing any header of the same name the request would carry. |
| `query` | `[String: String]` | - | Query parameters appended after the operation’s own, in key order. |
| `timeout` | `TimeInterval?` | - | Seconds without progress before this request gives up. |
| `maxRetries` | `Int?` | - | Retries after this request’s first attempt. |
| `idempotencyKey` | `String?` | - | Sent in the idempotency header, unchanged on every retry. |
| `recorder` | `ResponseRecorder?` | - | Records the raw response this call ends with, success or failure. |

<br />

## Retries and Timeouts

Generated clients support request timeouts and retry temporary failures such as network errors, 408, 409, 429, and 5xx responses. Retry delays honor `Retry-After` headers when present. Tune the retry and timeout client options shown above, or override them per request.

<br />

## Helpers

- Pass a `ResponseRecorder` in `RequestOptions(recorder:)` and read `await recorder.last` afterwards for the status, headers, request id and undecoded body of the response behind a result — or behind a thrown error.
- `APIError.rawBody` and `ClientError.decoding(_:rawBody:)` carry the body exactly as it arrived, so a field the SDK does not model is never lost.
- Set `Configuration.transport` to your own `HTTPTransport` to test code that uses the client without a network. The transport sees each request’s body, which a `URLProtocol` stub cannot reliably do.

<br />

## Logging

- The SDK logs nothing itself. Wrap `URLSessionTransport` in an `HTTPTransport` of your own to log or trace each request and response.

<br />

## Requirements

- Swift 5.9 or newer.
- macOS 12, iOS 15, tvOS 15, watchOS 8, visionOS 1, or Linux.

Powered by Scalar.
