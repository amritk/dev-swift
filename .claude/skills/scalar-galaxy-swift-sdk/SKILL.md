---
name: scalar-galaxy-swift-sdk
description: "Swift SDK for Scalar Galaxy API. Use when writing Swift code that calls Scalar Galaxy API with the DevSwiftPkgTest package: installing it, constructing and authenticating the client, and calling API operations."
---

# Scalar Galaxy Swift SDK

Generated Swift client for Scalar Galaxy API, published as `DevSwiftPkgTest`. Use the generated client instead of hand-writing HTTP requests.

## Install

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

## Client setup and authentication

```swift
import DevSwiftPkgTest
import Foundation

let client = ScalarGalaxyClient()
```

Provide credentials using the options below. Environment variables are read automatically when the target runtime supports them:

- `bearerAuth` (env: `BEARER_AUTH`) — JWT Bearer token authentication.
- `basicAuthUsername` (env: `BASIC_AUTH_USERNAME`) — The username for HTTP basic authentication.
- `basicAuthPassword` (env: `BASIC_AUTH_PASSWORD`) — The password for HTTP basic authentication.
- `apiKeyHeader` (env: `API_KEY_HEADER`) — API key request header.
- `apiKeyQuery` (env: `API_KEY_QUERY`) — API key query parameter.
- `apiKeyCookie` (env: `API_KEY_COOKIE`) — API key browser cookie.
- `oAuth2` (env: `O_AUTH2`) — OAuth 2.0 authentication.
- `openIDConnect` (env: `OPEN_ID_CONNECT`) — OpenID Connect Authentication.
- `webhookSecret` (env: `SCALAR_BW0_GP_WEBHOOK_SECRET`) — The secret the API signs webhook deliveries with, used to verify them.

## Calling operations

```swift
import DevSwiftPkgTest
import Foundation

let client = ScalarGalaxyClient()

let planetListResponse = try await client.planets.list()
print(planetListResponse)
```

Method names, parameter shapes, and response types are generated from the API description — do not guess them. Look up the exact call signature in [api.md](../../../api.md) before writing a call.

## Error handling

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

## Requirements

- Swift 5.9 or newer.
- macOS 12, iOS 15, tvOS 15, watchOS 8, visionOS 1, or Linux.

## Reference files

- [README.md](../../../README.md) — full feature tour: client options, request options, retries and timeouts, logging.
- [api.md](../../../api.md) — complete catalogue of every operation with request and response types.
