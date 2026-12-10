---
name: scalar-galaxy-swift-sdk
description: "Swift SDK for Scalar Galaxy API. Use when writing Swift code that calls Scalar Galaxy API with the AmritkDevSwift package: installing it, constructing and authenticating the client, and calling API operations."
---

# Scalar Galaxy Swift SDK

Generated Swift client for Scalar Galaxy API, published as `AmritkDevSwift`. Use the generated client instead of hand-writing HTTP requests.

## Install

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

## Client setup and authentication

```swift
import AmritkDevSwift
import Foundation

let client = ScalarGalaxyClient()
```

Pass credentials to the client’s initializer, or to `ScalarGalaxyClient.Configuration`’s. One passed as `nil` is read from its environment variable on macOS and Linux; an empty value counts as unset. The exception is a basic-auth password passed as `""` in code, for an API keyed on the username alone; an empty or unset password variable still counts as unset. A request is sent with the credentials the client holds, so one whose credential is missing reaches the server without it and its refusal is thrown as `APIError`. A credential that resolves to an empty value is not sent (a basic pair is sent unless both halves are empty). A configured credential replaces a `defaultHeaders` field of the same name, and `RequestOptions` headers replace the credential. Every configured credential the operation’s security requirements name is sent, so a configured query-string credential is appended to every URL whose operation references it, and every configured `Credential(provider:)` among them is resolved for each request; configure only the credentials you mean to send.

- `bearerAuth` (env: `BEARER_AUTH`) — JWT Bearer token authentication.
- `basicAuthUsername` (env: `BASIC_AUTH_USERNAME`) — The username for HTTP basic authentication.
- `basicAuthPassword` (env: `BASIC_AUTH_PASSWORD`) — The password for HTTP basic authentication.
- `apiKeyHeader` (env: `API_KEY_HEADER`) — API key request header.
- `apiKeyQuery` (env: `API_KEY_QUERY`) — API key query parameter.
- `apiKeyCookie` (env: `API_KEY_COOKIE`) — API key browser cookie.
- `oAuth2` (env: `O_AUTH2`) — OAuth 2.0 authentication.
- `openIDConnect` (env: `OPEN_ID_CONNECT`) — OpenID Connect Authentication.
- `webhookSecret` (env: `SCALAR_BW0GP_WEBHOOK_SECRET`) — The secret the API signs webhook deliveries with, used to verify them.

## Calling operations

```swift
import AmritkDevSwift
import Foundation

let client = ScalarGalaxyClient()

let listResponse = try await client.planets.list()
print(listResponse)
```

Method names, parameter shapes, and response types are generated from the API description — do not guess them. Look up the exact call signature in [api.md](../../../api.md) before writing a call.

## Error handling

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

## Requirements

- Swift 5.9 or newer.
- macOS 12, iOS 15, tvOS 15, visionOS 1, or Linux. watchOS is not supported.

## Reference files

- [README.md](../../../README.md) — full feature tour: client options, request options, retries and timeouts, webhooks, logging.
- [api.md](../../../api.md) — complete catalogue of every operation with request and response types.
