# Changelog

## [0.2.0-beta.1](https://github.com/amritk/dev-swift/compare/v0.2.0-beta...v0.2.0-beta.1) (2026-12-18)


### Chores

* **api:** update generated SDK content ([e91bb47](https://github.com/amritk/dev-swift/commit/e91bb4770342b34bbf134d1eeac2fc54071d6647))
* **api:** update SDK repository content ([0278e79](https://github.com/amritk/dev-swift/commit/0278e79d1f6acad10f6a80c68db0f2ad7646290f))
* **api:** update SDK repository content ([3358f14](https://github.com/amritk/dev-swift/commit/3358f142211f886ca6f08554ea244abb94c96572))
* **api:** update SDK repository content ([b84096d](https://github.com/amritk/dev-swift/commit/b84096dc8bbc7518c78b6f0817d3197c8a9c6cbf))

## [0.2.0-beta](https://github.com/amritk/dev-swift/compare/v0.1.0...v0.2.0-beta) (2026-12-10)


### ⚠ BREAKING CHANGES

* **api:** 4 breaking changes to the SDK surface.
    - types `ScalarGalaxyTestSupport.MockTransport` — actor only in before (breaking: the new snapshot no longer has it)
    - types `ScalarGalaxyTestSupport.MockTransport.NoReplyQueued` — struct only in before (breaking: the new snapshot no longer has it)
    - types `ScalarGalaxyTestSupport.MockTransport.Reply` — struct only in before (breaking: the new snapshot no longer has it)
    - …and 1 more breaking change (see the commit body)
* **api:** 74 breaking changes to the SDK surface.
    - types `APIError.Payload` — enum only in before (breaking: removed; Kind appeared in its place, likely a rename)
    - types `AuthenticationCreateUserBody` — struct only in before (breaking: removed; CelestialBodyParam, SatelliteParam, PlanetParam (and 2 more) appeared in its place, likely a rename)
    - types `BadRequestError` — struct only in before (breaking: removed; SatelliteParam, CelestialBodyParam, PlanetParam (and 2 more) appeared in its place, likely a rename)
    - …and 71 more breaking changes (see the commit body)
* **api:** Renamed SDK from `DemoApiScalarGalaxy` to `ScalarGalaxy`.

### Features

* **api:** initial SDK generation ([4649de5](https://github.com/amritk/dev-swift/commit/4649de5b2493539bc1e2e8a0a810880c815c1a55))
* **api:** remove types `APIError.Payload` (+152 more changes) ([7d3828b](https://github.com/amritk/dev-swift/commit/7d3828b990b010ca6690b4657d0bbbd1c8f8ba84))
* **api:** update SDK name (+1 more change) ([fca618f](https://github.com/amritk/dev-swift/commit/fca618f0353360fab31dd350ae242ec980c91305))
* **api:** update SDK surface (7 changes) ([7969690](https://github.com/amritk/dev-swift/commit/796969011201e6146ffc11bc172bb203001b7196))


### Chores

* **api:** regenerate SDK ([4c49678](https://github.com/amritk/dev-swift/commit/4c49678f7977965843c39438d9c6d7a9a12ef494))
* **api:** regenerate SDK ([5b2a9b5](https://github.com/amritk/dev-swift/commit/5b2a9b56f4141a9a0d834f94d65ab8c5787869c1))
* **api:** update generated SDK content ([5dd5b34](https://github.com/amritk/dev-swift/commit/5dd5b34d37c09c5da5bf19a81e0ac3e99bf93641))
* **api:** update generated SDK content ([061fd80](https://github.com/amritk/dev-swift/commit/061fd8034a41cd29a86e382650afaa044a315a34))
* **api:** update SDK repository content ([52b8fcd](https://github.com/amritk/dev-swift/commit/52b8fcd791e2a0efe0225cf2e564e2c9a3e485c0))

## Changelog

Each release adds a section here, newest first.
