# ``AmritkDevSwift``

Convenient access to the ScalarGalaxy REST API from Swift.

## Overview

Create a ``ScalarGalaxyClient`` and call its operations with `async`/`await`. The settings a
client reads from the process environment, and the credentials it sends, are described on
``ScalarGalaxyClient/Configuration``; ``RequestOptions`` overrides them for a single call.

In an app, pass credentials explicitly: on iOS, tvOS and visionOS the client reads no
environment variables. A ``Credential`` built with a provider closure is resolved before every
request, so it can read a token from the Keychain or fetch a short-lived one from a backend.
Never ship a long-lived secret key inside an app.

A failure status is thrown as ``APIError``, whose ``APIError/kind`` says what the status means and
whose ``APIError/decodeBody(as:)`` reads the body as a `Decodable` type of your choosing. A request
that never produced a usable response is thrown as ``ClientError``, whose ``ClientError/code`` says
why.

## Topics

### Essentials

- ``ScalarGalaxyClient``
- ``ScalarGalaxyClient/Configuration``
- ``ScalarGalaxyClient/Environment``
- ``Credential``
- ``RequestOptions``

### Errors

- ``APIError``
- ``ClientError``
