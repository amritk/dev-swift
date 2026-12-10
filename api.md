# Scalar Galaxy Swift API

Complete reference of every operation, grouped by resource. See [the README](./README.md) for usage and configuration.

## Contents

- [`Planets`](#planets)
  - [Get all planets](#get-all-planets)
  - [Create a planet](#create-a-planet)
  - [Get a planet](#get-a-planet)
  - [Update a planet](#update-a-planet)
  - [Delete a planet](#delete-a-planet)
  - [Upload an image to a planet](#upload-an-image-to-a-planet)
- [`CelestialBodies`](#celestialbodies)
  - [Create a celestial body](#create-a-celestial-body)
- [`Authentication`](#authentication)
  - [Create a user](#create-a-user)
  - [Get a token](#get-a-token)
  - [Get authenticated user](#get-authenticated-user)

## Setup

```swift
import AmritkDevSwift
import Foundation

let client = ScalarGalaxyClient()
```

## `Planets`

Everything about planets

### Get all planets

It's easy to say you know them all, but do you really? Retrieve all the planets and check whether you missed one.

| Direction | Type |
| --- | --- |
| Request | [`PlanetsResource.ListParams`](./Sources/AmritkDevSwift/Resources/PlanetsResource.swift) |
| Response | [`PlanetsResource.ListResponse`](./Sources/AmritkDevSwift/Resources/PlanetsResource.swift) |

```swift
let listResponse = try await client.planets.list()
print(listResponse)
```

### Create a planet

Time to play god and create a new planet. What do you think? Ah, don't think too much. What could go wrong anyway?

| Direction | Type |
| --- | --- |
| Request | [`PlanetsResource.CreateParams`](./Sources/AmritkDevSwift/Resources/PlanetsResource.swift) |
| Response | [`Planet`](./Sources/AmritkDevSwift/Models/Planets/Planet.swift) |

```swift
let planet = try await client.planets.create(name: "Mars", type: Planet.PlanetType.terrestrial)
print(planet)
```

### Get a planet

You'll better learn a little bit more about the planets. It might come in handy once space travel is available for everyone.

| Direction | Type |
| --- | --- |
| Response | [`Planet`](./Sources/AmritkDevSwift/Models/Planets/Planet.swift) |

```swift
let planet = try await client.planets.retrieve(1)
print(planet)
```

### Update a planet

Sometimes you make mistakes, that's fine. No worries, you can update all planets.

| Direction | Type |
| --- | --- |
| Request | [`PlanetsResource.UpdateParams`](./Sources/AmritkDevSwift/Resources/PlanetsResource.swift) |
| Response | [`Planet`](./Sources/AmritkDevSwift/Models/Planets/Planet.swift) |

```swift
let planet = try await client.planets.update(1, name: "Mars", type: Planet.PlanetType.terrestrial)
print(planet)
```

### Delete a planet

This endpoint was used to delete planets. Unfortunately, that caused a lot of trouble for planets with life. So, this endpoint is now deprecated and should not be used anymore.

```swift
try await client.planets.delete(1)
```

### Upload an image to a planet

Got a crazy good photo of a planet? Share it with the world!

| Direction | Type |
| --- | --- |
| Request | [`PlanetsResource.UploadImageParams`](./Sources/AmritkDevSwift/Resources/PlanetsResource.swift) |
| Response | [`PlanetsResource.UploadImageResponse`](./Sources/AmritkDevSwift/Resources/PlanetsResource.swift) |

```swift
let uploadImageResponse = try await client.planets.uploadImage(
    1,
    image: FilePart(fileURL: URL(fileURLWithPath: "/path/to/file"))
)
print(uploadImageResponse)
```

## `CelestialBodies`

Celestial bodies are the planets and satellites in the Scalar Galaxy.

### Create a celestial body

| Direction | Type |
| --- | --- |
| Request | [`CelestialBodiesResource.CreateParams`](./Sources/AmritkDevSwift/Resources/CelestialBodiesResource.swift) |
| Response | [`CelestialBody`](./Sources/AmritkDevSwift/Models/CelestialBodies/CelestialBody.swift) |

```swift
let celestialBody = try await client.celestialBodies.create(
    body: CelestialBodyParam.planet(PlanetParam(name: "Mars", type: Planet.PlanetType.terrestrial))
)
print(celestialBody)
```

## `Authentication`

Some endpoints are public, but some require authentication. We provide all the required endpoints to create an account and authorize yourself.

### Create a user

Time to create a user account, eh?

| Direction | Type |
| --- | --- |
| Request | [`AuthenticationResource.CreateUserParams`](./Sources/AmritkDevSwift/Resources/AuthenticationResource.swift) |
| Response | [`User`](./Sources/AmritkDevSwift/Models/Authentication/User.swift) |

```swift
let user = try await client.authentication.createUser(
    name: "Marc",
    email: "marc@scalar.com",
    password: "i-love-scalar"
)
print(user)
```

### Get a token

Yeah, this is the boring security stuff. Just get your super secret token and move on.

| Direction | Type |
| --- | --- |
| Request | [`AuthenticationResource.CreateTokenParams`](./Sources/AmritkDevSwift/Resources/AuthenticationResource.swift) |
| Response | [`Token`](./Sources/AmritkDevSwift/Models/Authentication/Token.swift) |

```swift
let token = try await client.authentication.createToken(
    email: "marc@scalar.com",
    password: "i-love-scalar"
)
print(token)
```

### Get authenticated user

Find yourself they say. That's what you can do here.

| Direction | Type |
| --- | --- |
| Response | [`User`](./Sources/AmritkDevSwift/Models/Authentication/User.swift) |

```swift
let user = try await client.authentication.listMe()
print(user)
```
