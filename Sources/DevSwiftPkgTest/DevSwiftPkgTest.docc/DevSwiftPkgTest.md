# ``DevSwiftPkgTest``

Convenient access to the ScalarGalaxy REST API from Swift.

## Overview

Create a ``ScalarGalaxyClient`` and call its operations with `async`/`await`. The settings a
client reads from the process environment, and the credentials it sends, are described on
``Configuration``; ``RequestOptions`` overrides them for a single call.

A failure status is thrown as ``APIError``, which carries the typed body the API documents for
that status. A request that never produced a usable response is thrown as ``ClientError``.

## Topics

### Essentials

- ``ScalarGalaxyClient``
- ``Configuration``
- ``RequestOptions``

### Errors

- ``APIError``
- ``ClientError``
