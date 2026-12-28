## [7.1.2](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.1.1...V47.7.1.2) (2026-12-28)


### Bug Fixes

* **deps:** ship dependency updates ([#188](https://github.com/SkyeRangerDelta/LCARS47/issues/188)) ([580b793](https://github.com/SkyeRangerDelta/LCARS47/commit/580b793e473c600f67ccc9d66e68ff8411d57b5c))

## [7.1.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.1.0...V47.7.1.1) (2026-12-13)


### Bug Fixes

* **api:** require auth on stats and stop advertising routes anonymously ([dcc6f03](https://github.com/SkyeRangerDelta/LCARS47/commit/dcc6f03aebe093f48a0bb1e5db8a76940ace0cee))

## [7.1.1-E.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.1.0...V47.7.1.1-E.1) (2026-10-04)


### Bug Fixes

* **api:** require auth on stats and stop advertising routes anonymously ([dcc6f03](https://github.com/SkyeRangerDelta/LCARS47/commit/dcc6f03aebe093f48a0bb1e5db8a76940ace0cee))

# [7.1.0](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.0.1...V47.7.1.0) (2026-09-18)


### Bug Fixes

* Corrected album searches not queueing from JF ([15e5200](https://github.com/SkyeRangerDelta/LCARS47/commit/15e5200c043146b2a17540af6a473aaf73c9f61c))
* Corrected early return ([b63b53b](https://github.com/SkyeRangerDelta/LCARS47/commit/b63b53bd37eeb635d6532170b920ece7a2d89922))
* Corrected extra playing message on player stop ([1998d4f](https://github.com/SkyeRangerDelta/LCARS47/commit/1998d4f788bbe6add01adf34b53148275e2a1b31))
* Corrected interval delays with instance states ([348de90](https://github.com/SkyeRangerDelta/LCARS47/commit/348de9036cef4d85052219533968056aaa22aace))
* Corrected OpenAPI doc looking at bad path ([97c3e13](https://github.com/SkyeRangerDelta/LCARS47/commit/97c3e13deddcc524470975a941621839c999592b))
* Enhanced search function ([2675fe1](https://github.com/SkyeRangerDelta/LCARS47/commit/2675fe12c2f062c9a45d43a0c4d7b93ec54d0323))
* Patched unawaited message send and response ([f463b7b](https://github.com/SkyeRangerDelta/LCARS47/commit/f463b7b05bbb194a4f845b5419ba95665b692616))
* Prevent auto-resolution of Jellyfin albums ([6511e1d](https://github.com/SkyeRangerDelta/LCARS47/commit/6511e1d4d77dd1bb5077dbc2d0b04e4e730a6534))
* Prevent crash on unready bot status check ([06839f4](https://github.com/SkyeRangerDelta/LCARS47/commit/06839f41f40d42f428334efed7145161226bf27a))
* Reduce log noise on API doc navigation ([7c603bf](https://github.com/SkyeRangerDelta/LCARS47/commit/7c603bf6ad718709ecf0188881f2e186f6c19361))
* Removed extra V from status version ([fd689cb](https://github.com/SkyeRangerDelta/LCARS47/commit/fd689cb53bca95870475d96794736fca44dad0bc))
* Set Beszel to boot on start ([a2d1e50](https://github.com/SkyeRangerDelta/LCARS47/commit/a2d1e50421bdf84227e15a993317c1423a55249e))
* Various corrections, fixes, and tweaks ([19db87e](https://github.com/SkyeRangerDelta/LCARS47/commit/19db87e2ff0014ae2d1f6c4206fd909a2b5de0f1))


### Features

* Added Album artist if available to playing ([e0107a3](https://github.com/SkyeRangerDelta/LCARS47/commit/e0107a3a753a09ef35407a9ba2921703f6fa030c))
* Added AMP audit log to Engineering ([39643f5](https://github.com/SkyeRangerDelta/LCARS47/commit/39643f51e750ab9a172a47dcb5299dfa63f0282b))
* Added AMP crash alerts ([90dce0e](https://github.com/SkyeRangerDelta/LCARS47/commit/90dce0eba7b17a80b1bfbf2cc774b0ba3d589fd1))
* Added astrometrics ([60c585a](https://github.com/SkyeRangerDelta/LCARS47/commit/60c585a7082b6cc5f39bdac4d02b414ee2d82598)), closes [#78](https://github.com/SkyeRangerDelta/LCARS47/issues/78)
* Added Computer command ([50a122b](https://github.com/SkyeRangerDelta/LCARS47/commit/50a122b54a150d236ce1351965d0508cc14c36ff))
* Added filterable search controls ([d543c2b](https://github.com/SkyeRangerDelta/LCARS47/commit/d543c2be38a7c08f410ee231c702eb7d81ae24f2))
* Added Jellyfin-NAS media playback ([dbc0861](https://github.com/SkyeRangerDelta/LCARS47/commit/dbc08613e4f05ee67e3937be00ae4a0fda336114)), closes [#35](https://github.com/SkyeRangerDelta/LCARS47/issues/35)
* Added Lyric search capability for active playing track ([883bee3](https://github.com/SkyeRangerDelta/LCARS47/commit/883bee32391ce92799da7dab9adc1558fb8b4b78))
* Added role creator ([a46790e](https://github.com/SkyeRangerDelta/LCARS47/commit/a46790e10c37f843d25b4b34a27c1b934dd65fcd))
* Added thumbnails to Playing ([562310e](https://github.com/SkyeRangerDelta/LCARS47/commit/562310ee92e2c518af092fb00c8f521ccd36fd5f))
* Added To and Speed subcommands ([12cfaa8](https://github.com/SkyeRangerDelta/LCARS47/commit/12cfaa8ca64f7cb7500046a3631b739cbfecc0b9))
* Added to-the-second age data on server status ([b8f5059](https://github.com/SkyeRangerDelta/LCARS47/commit/b8f5059e689536344a8140be813651d216c9cf36))
* Added user stats ([0f9c1c1](https://github.com/SkyeRangerDelta/LCARS47/commit/0f9c1c1a5487cf2970d871386f0a0a726f600445)), closes [#81](https://github.com/SkyeRangerDelta/LCARS47/issues/81)
* Added YT playlist control ([7392de6](https://github.com/SkyeRangerDelta/LCARS47/commit/7392de6251d5c0c28a120d167ca1366ef49c2c96))
* Enhanced role selection system ([d12043e](https://github.com/SkyeRangerDelta/LCARS47/commit/d12043e18e2996b97d6f2c7b22bd0f5eb95061f9)), closes [#76](https://github.com/SkyeRangerDelta/LCARS47/issues/76)
* Implemented AMP command ([adc0501](https://github.com/SkyeRangerDelta/LCARS47/commit/adc050158a21c2189912169238f1dc2d71d20b08))
* Implemented Beszel realtime monitoring ([8c09ca3](https://github.com/SkyeRangerDelta/LCARS47/commit/8c09ca320daebfe295b9bbe5ad6e829f311732bf))
* Implemented eventsource to support Pocketbase realtime ([1ee758a](https://github.com/SkyeRangerDelta/LCARS47/commit/1ee758ae62bd0dcb551bc4fd138938e9614021d2))
* Introduced move command ([6f4aa67](https://github.com/SkyeRangerDelta/LCARS47/commit/6f4aa6719313ce349e7417e42a2a5dc08eeb85c5)), closes [#79](https://github.com/SkyeRangerDelta/LCARS47/issues/79)
* Introduced swagger docs ([a97ea44](https://github.com/SkyeRangerDelta/LCARS47/commit/a97ea4491a6f998775a1c159bffc0585f7d6aa4b)), closes [#127](https://github.com/SkyeRangerDelta/LCARS47/issues/127)


### Performance Improvements

* Improved command and event loader ([8bc0785](https://github.com/SkyeRangerDelta/LCARS47/commit/8bc078594cb47887c22adf1a0411dc44814b1b9d))
* Renew token pre-expiry ([5f339dd](https://github.com/SkyeRangerDelta/LCARS47/commit/5f339ddeeb9f8ea8b95cfd59b8659c309b6f8351))
* Reoptimized AMP login control ([6f8dfeb](https://github.com/SkyeRangerDelta/LCARS47/commit/6f8dfeb13b1bce601577a2eecc5de32d39d62769))

# [7.1.0-E.6](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.1.0-E.5...V47.7.1.0-E.6) (2026-09-18)


### Bug Fixes

* Various corrections, fixes, and tweaks ([19db87e](https://github.com/SkyeRangerDelta/LCARS47/commit/19db87e2ff0014ae2d1f6c4206fd909a2b5de0f1))


### Features

* Added role creator ([a46790e](https://github.com/SkyeRangerDelta/LCARS47/commit/a46790e10c37f843d25b4b34a27c1b934dd65fcd))
* Added user stats ([0f9c1c1](https://github.com/SkyeRangerDelta/LCARS47/commit/0f9c1c1a5487cf2970d871386f0a0a726f600445)), closes [#81](https://github.com/SkyeRangerDelta/LCARS47/issues/81)
* Enhanced role selection system ([d12043e](https://github.com/SkyeRangerDelta/LCARS47/commit/d12043e18e2996b97d6f2c7b22bd0f5eb95061f9)), closes [#76](https://github.com/SkyeRangerDelta/LCARS47/issues/76)

# [7.1.0-E.5](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.1.0-E.4...V47.7.1.0-E.5) (2026-08-28)


### Features

* Added astrometrics ([60c585a](https://github.com/SkyeRangerDelta/LCARS47/commit/60c585a7082b6cc5f39bdac4d02b414ee2d82598)), closes [#78](https://github.com/SkyeRangerDelta/LCARS47/issues/78)
* Added To and Speed subcommands ([12cfaa8](https://github.com/SkyeRangerDelta/LCARS47/commit/12cfaa8ca64f7cb7500046a3631b739cbfecc0b9))
* Introduced move command ([6f4aa67](https://github.com/SkyeRangerDelta/LCARS47/commit/6f4aa6719313ce349e7417e42a2a5dc08eeb85c5)), closes [#79](https://github.com/SkyeRangerDelta/LCARS47/issues/79)

# [7.1.0-E.4](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.1.0-E.3...V47.7.1.0-E.4) (2026-08-18)


### Bug Fixes

* Corrected early return ([b63b53b](https://github.com/SkyeRangerDelta/LCARS47/commit/b63b53bd37eeb635d6532170b920ece7a2d89922))
* Corrected interval delays with instance states ([348de90](https://github.com/SkyeRangerDelta/LCARS47/commit/348de9036cef4d85052219533968056aaa22aace))
* Corrected OpenAPI doc looking at bad path ([97c3e13](https://github.com/SkyeRangerDelta/LCARS47/commit/97c3e13deddcc524470975a941621839c999592b))
* Patched unawaited message send and response ([f463b7b](https://github.com/SkyeRangerDelta/LCARS47/commit/f463b7b05bbb194a4f845b5419ba95665b692616))
* Prevent crash on unready bot status check ([06839f4](https://github.com/SkyeRangerDelta/LCARS47/commit/06839f41f40d42f428334efed7145161226bf27a))
* Reduce log noise on API doc navigation ([7c603bf](https://github.com/SkyeRangerDelta/LCARS47/commit/7c603bf6ad718709ecf0188881f2e186f6c19361))
* Set Beszel to boot on start ([a2d1e50](https://github.com/SkyeRangerDelta/LCARS47/commit/a2d1e50421bdf84227e15a993317c1423a55249e))


### Features

* Added AMP audit log to Engineering ([39643f5](https://github.com/SkyeRangerDelta/LCARS47/commit/39643f51e750ab9a172a47dcb5299dfa63f0282b))
* Added AMP crash alerts ([90dce0e](https://github.com/SkyeRangerDelta/LCARS47/commit/90dce0eba7b17a80b1bfbf2cc774b0ba3d589fd1))
* Added to-the-second age data on server status ([b8f5059](https://github.com/SkyeRangerDelta/LCARS47/commit/b8f5059e689536344a8140be813651d216c9cf36))
* Implemented AMP command ([adc0501](https://github.com/SkyeRangerDelta/LCARS47/commit/adc050158a21c2189912169238f1dc2d71d20b08))
* Implemented Beszel realtime monitoring ([8c09ca3](https://github.com/SkyeRangerDelta/LCARS47/commit/8c09ca320daebfe295b9bbe5ad6e829f311732bf))
* Implemented eventsource to support Pocketbase realtime ([1ee758a](https://github.com/SkyeRangerDelta/LCARS47/commit/1ee758ae62bd0dcb551bc4fd138938e9614021d2))
* Introduced swagger docs ([a97ea44](https://github.com/SkyeRangerDelta/LCARS47/commit/a97ea4491a6f998775a1c159bffc0585f7d6aa4b)), closes [#127](https://github.com/SkyeRangerDelta/LCARS47/issues/127)


### Performance Improvements

* Improved command and event loader ([8bc0785](https://github.com/SkyeRangerDelta/LCARS47/commit/8bc078594cb47887c22adf1a0411dc44814b1b9d))
* Renew token pre-expiry ([5f339dd](https://github.com/SkyeRangerDelta/LCARS47/commit/5f339ddeeb9f8ea8b95cfd59b8659c309b6f8351))
* Reoptimized AMP login control ([6f8dfeb](https://github.com/SkyeRangerDelta/LCARS47/commit/6f8dfeb13b1bce601577a2eecc5de32d39d62769))

# [7.1.0-E.3](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.1.0-E.2...V47.7.1.0-E.3) (2026-06-25)


### Features

* Added filterable search controls ([d543c2b](https://github.com/SkyeRangerDelta/LCARS47/commit/d543c2be38a7c08f410ee231c702eb7d81ae24f2))
* Added Lyric search capability for active playing track ([883bee3](https://github.com/SkyeRangerDelta/LCARS47/commit/883bee32391ce92799da7dab9adc1558fb8b4b78))

# [7.1.0-E.2](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.1.0-E.1...V47.7.1.0-E.2) (2026-05-24)


### Features

* Added Computer command ([50a122b](https://github.com/SkyeRangerDelta/LCARS47/commit/50a122b54a150d236ce1351965d0508cc14c36ff))

# [7.1.0-E.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.0.1...V47.7.1.0-E.1) (2026-05-23)


### Bug Fixes

* Corrected album searches not queueing from JF ([15e5200](https://github.com/SkyeRangerDelta/LCARS47/commit/15e5200c043146b2a17540af6a473aaf73c9f61c))
* Corrected extra playing message on player stop ([1998d4f](https://github.com/SkyeRangerDelta/LCARS47/commit/1998d4f788bbe6add01adf34b53148275e2a1b31))
* Enhanced search function ([2675fe1](https://github.com/SkyeRangerDelta/LCARS47/commit/2675fe12c2f062c9a45d43a0c4d7b93ec54d0323))
* Prevent auto-resolution of Jellyfin albums ([6511e1d](https://github.com/SkyeRangerDelta/LCARS47/commit/6511e1d4d77dd1bb5077dbc2d0b04e4e730a6534))
* Removed extra V from status version ([fd689cb](https://github.com/SkyeRangerDelta/LCARS47/commit/fd689cb53bca95870475d96794736fca44dad0bc))


### Features

* Added Album artist if available to playing ([e0107a3](https://github.com/SkyeRangerDelta/LCARS47/commit/e0107a3a753a09ef35407a9ba2921703f6fa030c))
* Added Jellyfin-NAS media playback ([dbc0861](https://github.com/SkyeRangerDelta/LCARS47/commit/dbc08613e4f05ee67e3937be00ae4a0fda336114)), closes [#35](https://github.com/SkyeRangerDelta/LCARS47/issues/35)
* Added thumbnails to Playing ([562310e](https://github.com/SkyeRangerDelta/LCARS47/commit/562310ee92e2c518af092fb00c8f521ccd36fd5f))
* Added YT playlist control ([7392de6](https://github.com/SkyeRangerDelta/LCARS47/commit/7392de6251d5c0c28a120d167ca1366ef49c2c96))

## [7.0.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.0.0...V47.7.0.1) (2026-04-05)


### Bug Fixes

* Corrected a crash in docker healthcheck ([c3546d0](https://github.com/SkyeRangerDelta/LCARS47/commit/c3546d006caa8dd3c2125edee8a49cff3afd30b6))

## [7.0.1-E.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.0.0...V47.7.0.1-E.1) (2026-04-04)


### Bug Fixes

* Corrected a crash in docker healthcheck ([c3546d0](https://github.com/SkyeRangerDelta/LCARS47/commit/c3546d006caa8dd3c2125edee8a49cff3afd30b6))

# [7.0.0](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.3...V47.7.0.0) (2026-04-04)


### Bug Fixes

* Bro what's with these TypeScript fixes ([c901edf](https://github.com/SkyeRangerDelta/LCARS47/commit/c901edf54cd787cb2bbae7c968da0afd365e9fbe))
* Changed module resolution ([ff18a55](https://github.com/SkyeRangerDelta/LCARS47/commit/ff18a55373222edcb5b77939d07b24ab7408a332))
* Corrected a bug in conversion helper ([16a0224](https://github.com/SkyeRangerDelta/LCARS47/commit/16a022435e21c2fd268852e95c9561a76d3135d1))
* Corrected a dependency issue ([44c6775](https://github.com/SkyeRangerDelta/LCARS47/commit/44c67757e1e3105500ec65ca57ae09cf918dc7eb))
* Corrected a ytdlp stream issue ([9e04333](https://github.com/SkyeRangerDelta/LCARS47/commit/9e04333c6b1df20eb9de9142b1b570afa305cfc8))
* Corrected an issue with ytStream pipes ([aabdcfc](https://github.com/SkyeRangerDelta/LCARS47/commit/aabdcfc6bbe6f13c4403204726baa6245a05fe63))
* Corrected Autocomplete type evaluation ([b3f6ea9](https://github.com/SkyeRangerDelta/LCARS47/commit/b3f6ea9e02719b0a13b9b43a4d73cdf2266b94f0))
* Corrected body parsing middleware ([9ff67e3](https://github.com/SkyeRangerDelta/LCARS47/commit/9ff67e3ac0dc8623b9c95c0c60faabda2302a347))
* Corrected package version handling to use git ([dfceec8](https://github.com/SkyeRangerDelta/LCARS47/commit/dfceec87f80858edf9928c4ef2e29bfc2c1cd10e))
* Prevent error from being consumed in play ([dfc7743](https://github.com/SkyeRangerDelta/LCARS47/commit/dfc77438d021da7aed7105f5ae33af47990890f9))
* Reverted getVersion back to reading package in favor of environment agnostic limits ([a8f175e](https://github.com/SkyeRangerDelta/LCARS47/commit/a8f175e6bfa92006d3e7a90ab8ee3cf47ae41007))
* Typescript version change fixes ([1deb2a4](https://github.com/SkyeRangerDelta/LCARS47/commit/1deb2a4a84e00e916148f12be1e136f1ac3bfd9f))


### Features

* Added API auth token ([0b1b568](https://github.com/SkyeRangerDelta/LCARS47/commit/0b1b568a155e7ce02c1c5f48d7613908ec30a064))
* Added Beszel statistics logic ([670248d](https://github.com/SkyeRangerDelta/LCARS47/commit/670248dd81a8f1f3dbbd212f57d97bba8fb084ea))
* Added dependabot config ([1a8b165](https://github.com/SkyeRangerDelta/LCARS47/commit/1a8b165d038ca409aa67f046d2f256c119cc0da0))
* Added sendMessage endpoint ([536e88d](https://github.com/SkyeRangerDelta/LCARS47/commit/536e88dd85197c391797bee0629b438d88b70bc3))
* Added sendMessage logic ([2ea1a29](https://github.com/SkyeRangerDelta/LCARS47/commit/2ea1a294a43f4717b9576f8f4420eb5bfb664039))
* Added Stardate / Timestamp funcs ([a1fb29e](https://github.com/SkyeRangerDelta/LCARS47/commit/a1fb29eaae7152f474b9b52935c679aed7330ade))
* Added stardate and shipboard time to status ([976fd68](https://github.com/SkyeRangerDelta/LCARS47/commit/976fd689e7c838666e137cfdb2863c8990b6da9c))
* Adds the entirety of Dabo to LCARS ([3f32ff5](https://github.com/SkyeRangerDelta/LCARS47/commit/3f32ff5812ecd663ecae676a40cb06bf3e245b7d))
* Implement proper env checks ([543cf48](https://github.com/SkyeRangerDelta/LCARS47/commit/543cf48a2912b5fc6aa75f559f15f7cffbd358f1)), closes [#29](https://github.com/SkyeRangerDelta/LCARS47/issues/29)


### Performance Improvements

* Added validation race check on envs ([1e64642](https://github.com/SkyeRangerDelta/LCARS47/commit/1e646423091f55cf3e2ac6e5ba812d5f20315e13))

# [7.0.0-E.3](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.0.0-E.2...V47.7.0.0-E.3) (2026-04-04)


### Bug Fixes

* Corrected an issue with ytStream pipes ([aabdcfc](https://github.com/SkyeRangerDelta/LCARS47/commit/aabdcfc6bbe6f13c4403204726baa6245a05fe63))

# [7.0.0-E.2](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.7.0.0-E.1...V47.7.0.0-E.2) (2026-04-04)


### Bug Fixes

* Bro what's with these TypeScript fixes ([c901edf](https://github.com/SkyeRangerDelta/LCARS47/commit/c901edf54cd787cb2bbae7c968da0afd365e9fbe))
* Changed module resolution ([ff18a55](https://github.com/SkyeRangerDelta/LCARS47/commit/ff18a55373222edcb5b77939d07b24ab7408a332))
* Corrected a dependency issue ([44c6775](https://github.com/SkyeRangerDelta/LCARS47/commit/44c67757e1e3105500ec65ca57ae09cf918dc7eb))
* Typescript version change fixes ([1deb2a4](https://github.com/SkyeRangerDelta/LCARS47/commit/1deb2a4a84e00e916148f12be1e136f1ac3bfd9f))


### Features

* Added dependabot config ([1a8b165](https://github.com/SkyeRangerDelta/LCARS47/commit/1a8b165d038ca409aa67f046d2f256c119cc0da0))

# [7.0.0-E.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.1.0-E.2...V47.7.0.0-E.1) (2026-02-05)


### Bug Fixes

* Corrected body parsing middleware ([9ff67e3](https://github.com/SkyeRangerDelta/LCARS47/commit/9ff67e3ac0dc8623b9c95c0c60faabda2302a347))


### Features

* Added API auth token ([0b1b568](https://github.com/SkyeRangerDelta/LCARS47/commit/0b1b568a155e7ce02c1c5f48d7613908ec30a064))
* Added sendMessage endpoint ([536e88d](https://github.com/SkyeRangerDelta/LCARS47/commit/536e88dd85197c391797bee0629b438d88b70bc3))
* Added sendMessage logic ([2ea1a29](https://github.com/SkyeRangerDelta/LCARS47/commit/2ea1a294a43f4717b9576f8f4420eb5bfb664039))
* Adds the entirety of Dabo to LCARS ([3f32ff5](https://github.com/SkyeRangerDelta/LCARS47/commit/3f32ff5812ecd663ecae676a40cb06bf3e245b7d))

# [6.1.0-E.2](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.1.0-E.1...V47.6.1.0-E.2) (2026-01-24)


### Bug Fixes

* Corrected a bug in conversion helper ([16a0224](https://github.com/SkyeRangerDelta/LCARS47/commit/16a022435e21c2fd268852e95c9561a76d3135d1))

# [6.1.0-E.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.3...V47.6.1.0-E.1) (2026-01-22)


### Bug Fixes

* Corrected a ytdlp stream issue ([9e04333](https://github.com/SkyeRangerDelta/LCARS47/commit/9e04333c6b1df20eb9de9142b1b570afa305cfc8))
* Corrected Autocomplete type evaluation ([b3f6ea9](https://github.com/SkyeRangerDelta/LCARS47/commit/b3f6ea9e02719b0a13b9b43a4d73cdf2266b94f0))
* Corrected package version handling to use git ([dfceec8](https://github.com/SkyeRangerDelta/LCARS47/commit/dfceec87f80858edf9928c4ef2e29bfc2c1cd10e))
* Prevent error from being consumed in play ([dfc7743](https://github.com/SkyeRangerDelta/LCARS47/commit/dfc77438d021da7aed7105f5ae33af47990890f9))
* Reverted getVersion back to reading package in favor of environment agnostic limits ([a8f175e](https://github.com/SkyeRangerDelta/LCARS47/commit/a8f175e6bfa92006d3e7a90ab8ee3cf47ae41007))


### Features

* Added Beszel statistics logic ([670248d](https://github.com/SkyeRangerDelta/LCARS47/commit/670248dd81a8f1f3dbbd212f57d97bba8fb084ea))
* Added Stardate / Timestamp funcs ([a1fb29e](https://github.com/SkyeRangerDelta/LCARS47/commit/a1fb29eaae7152f474b9b52935c679aed7330ade))
* Added stardate and shipboard time to status ([976fd68](https://github.com/SkyeRangerDelta/LCARS47/commit/976fd689e7c838666e137cfdb2863c8990b6da9c))
* Implement proper env checks ([543cf48](https://github.com/SkyeRangerDelta/LCARS47/commit/543cf48a2912b5fc6aa75f559f15f7cffbd358f1)), closes [#29](https://github.com/SkyeRangerDelta/LCARS47/issues/29)


### Performance Improvements

* Added validation race check on envs ([1e64642](https://github.com/SkyeRangerDelta/LCARS47/commit/1e646423091f55cf3e2ac6e5ba812d5f20315e13))

# [6.1.0-Experimental.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.3...V47.6.1.0-Experimental.1) (2026-01-22)


### Bug Fixes

* Corrected a ytdlp stream issue ([9e04333](https://github.com/SkyeRangerDelta/LCARS47/commit/9e04333c6b1df20eb9de9142b1b570afa305cfc8))
* Corrected Autocomplete type evaluation ([b3f6ea9](https://github.com/SkyeRangerDelta/LCARS47/commit/b3f6ea9e02719b0a13b9b43a4d73cdf2266b94f0))
* Corrected package version handling to use git ([dfceec8](https://github.com/SkyeRangerDelta/LCARS47/commit/dfceec87f80858edf9928c4ef2e29bfc2c1cd10e))
* Prevent error from being consumed in play ([dfc7743](https://github.com/SkyeRangerDelta/LCARS47/commit/dfc77438d021da7aed7105f5ae33af47990890f9))
* Reverted getVersion back to reading package in favor of environment agnostic limits ([a8f175e](https://github.com/SkyeRangerDelta/LCARS47/commit/a8f175e6bfa92006d3e7a90ab8ee3cf47ae41007))


### Features

* Added Beszel statistics logic ([670248d](https://github.com/SkyeRangerDelta/LCARS47/commit/670248dd81a8f1f3dbbd212f57d97bba8fb084ea))
* Added Stardate / Timestamp funcs ([a1fb29e](https://github.com/SkyeRangerDelta/LCARS47/commit/a1fb29eaae7152f474b9b52935c679aed7330ade))
* Added stardate and shipboard time to status ([976fd68](https://github.com/SkyeRangerDelta/LCARS47/commit/976fd689e7c838666e137cfdb2863c8990b6da9c))
* Implement proper env checks ([543cf48](https://github.com/SkyeRangerDelta/LCARS47/commit/543cf48a2912b5fc6aa75f559f15f7cffbd358f1)), closes [#29](https://github.com/SkyeRangerDelta/LCARS47/issues/29)


### Performance Improvements

* Added validation race check on envs ([1e64642](https://github.com/SkyeRangerDelta/LCARS47/commit/1e646423091f55cf3e2ac6e5ba812d5f20315e13))

# [6.1.0-Experimental.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.3...V47.6.1.0-Experimental.1) (2025-11-16)


### Bug Fixes

* Corrected Autocomplete type evaluation ([b3f6ea9](https://github.com/SkyeRangerDelta/LCARS47/commit/b3f6ea9e02719b0a13b9b43a4d73cdf2266b94f0))


### Features

* Added Beszel statistics logic ([670248d](https://github.com/SkyeRangerDelta/LCARS47/commit/670248dd81a8f1f3dbbd212f57d97bba8fb084ea))

|| V47.${version} Changelog ||

## [6.0.3](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.2...V47.6.0.3) (2025-08-21)


### Bug Fixes

* Corrected the youtube media player ([6dbe2eb](https://github.com/SkyeRangerDelta/LCARS47/commit/6dbe2eb4c1329aa0a559bc46f8c3d6b73c757769))
* Updated ready event to clientReady ([b406358](https://github.com/SkyeRangerDelta/LCARS47/commit/b406358a951dfa773277c9b01bd50b9d8d21d563))

## [6.0.3-Experimental.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.2...V47.6.0.3-Experimental.1) (2025-08-21)


### Bug Fixes

* Corrected the youtube media player ([6dbe2eb](https://github.com/SkyeRangerDelta/LCARS47/commit/6dbe2eb4c1329aa0a559bc46f8c3d6b73c757769))
* Updated ready event to clientReady ([b406358](https://github.com/SkyeRangerDelta/LCARS47/commit/b406358a951dfa773277c9b01bd50b9d8d21d563))

## [6.0.2](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.1...V47.6.0.2) (2025-02-17)


### Bug Fixes

* Added error handling to player inactivity timeout ([ab53f9c](https://github.com/SkyeRangerDelta/LCARS47/commit/ab53f9c2dd32068806b590a2e51afa297601cd18))
* Fixed a type import ([2a35547](https://github.com/SkyeRangerDelta/LCARS47/commit/2a355477b024b666ab0a8a745207334163088a37))

## [6.0.2-Experimental.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.1...V47.6.0.2-Experimental.1) (2025-02-07)


### Bug Fixes

* Added error handling to player inactivity timeout ([ab53f9c](https://github.com/SkyeRangerDelta/LCARS47/commit/ab53f9c2dd32068806b590a2e51afa297601cd18))
* Fixed a type import ([2a35547](https://github.com/SkyeRangerDelta/LCARS47/commit/2a355477b024b666ab0a8a745207334163088a37))

## [6.0.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.0...V47.6.0.1) (2024-09-07)


### Build

* Changed `ytdl-core` to `@distube/ytdl-core` ([6834663](https://github.com/SkyeRangerDelta/LCARS47/commit/683466302e2f995ef4af64f772d1fee292b01475))
* Upgrade NPM modules ([09392f8](https://github.com/SkyeRangerDelta/LCARS47/commit/09392f84dd2fc635108bbf303dccdf40e6440820))

### ci

* Update for PRs ([f5843cd](https://github.com/SkyeRangerDelta/LCARS47/commit/f5843cd14fecff7281b8062db167a32e986a7ed8))

### Fix

* Fixed some bullshit ([f72a116](https://github.com/SkyeRangerDelta/LCARS47/commit/f72a1162b51dd5d0be642f0d034462c3ab5469e6))

## [6.0.1-Experimental.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.0...V47.6.0.1-Experimental.1) (2024-09-07)


### Build

* Changed `ytdl-core` to `@distube/ytdl-core` ([6834663](https://github.com/SkyeRangerDelta/LCARS47/commit/683466302e2f995ef4af64f772d1fee292b01475))
* Upgrade NPM modules ([09392f8](https://github.com/SkyeRangerDelta/LCARS47/commit/09392f84dd2fc635108bbf303dccdf40e6440820))

### ci

* Update for PRs ([f5843cd](https://github.com/SkyeRangerDelta/LCARS47/commit/f5843cd14fecff7281b8062db167a32e986a7ed8))

### Fix

* Fixed some bullshit ([f72a116](https://github.com/SkyeRangerDelta/LCARS47/commit/f72a1162b51dd5d0be642f0d034462c3ab5469e6))

# [6.0.0](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.5.0.0...V47.6.0.0) (2024-06-20)


### Breaking

* LCARS47 moved to its own Client class ([7f83ba7](https://github.com/SkyeRangerDelta/LCARS47/commit/7f83ba7ac59cd5d1273f2e5b820e427d64e14232))
* Rebuilt init process ([85f5f17](https://github.com/SkyeRangerDelta/LCARS47/commit/85f5f1725417b2485e41fe5224316fc46894514d))
* Remove Jellyfin ([d8d1caf](https://github.com/SkyeRangerDelta/LCARS47/commit/d8d1caf07955a75cc5218c567cb72651e11ef60f))
* Removed LCARSClient interface ([6a2bb09](https://github.com/SkyeRangerDelta/LCARS47/commit/6a2bb09573e65f46d9bf26b15d4db0c0219bb234))
* Song duration now looks nice ([61544da](https://github.com/SkyeRangerDelta/LCARS47/commit/61544dada11b0e24cc4f646dc12b510d918e6749))

### build

* Tweaked linting workflow ([a8e0743](https://github.com/SkyeRangerDelta/LCARS47/commit/a8e0743e7b5a06f6d525c82fff71b8a27be83d5c))
* Updates ENV in Build ([149aaa9](https://github.com/SkyeRangerDelta/LCARS47/commit/149aaa9e855734c162099f837c6be513156ed8c3))

### Build

* Add back in semantic release ([adaec44](https://github.com/SkyeRangerDelta/LCARS47/commit/adaec4442398de4d19153451599539f22d90c402))
* Change Release Deploy to run on completion ([72ca6a5](https://github.com/SkyeRangerDelta/LCARS47/commit/72ca6a5e8c25787c4d1dd50cc0ecd1209f519e5c))
* Change start scripts ([1eb8bb1](https://github.com/SkyeRangerDelta/LCARS47/commit/1eb8bb1ac8298a333d6c672237a9cb2f102a6dce))
* Changed node engine version to >=18.20 ([6645c11](https://github.com/SkyeRangerDelta/LCARS47/commit/6645c1105838b49cdff1b53803e39497fa768a4e))
* Cleaned package-lock ([cdec76d](https://github.com/SkyeRangerDelta/LCARS47/commit/cdec76d3cfad4d2ca69d90c3d7e1051e9a4c1d55))
* Edit triggers for release ([1d2a14a](https://github.com/SkyeRangerDelta/LCARS47/commit/1d2a14a0965e78cb78867f6e03ba4046e707ada4))
* Edits to linting workflow ([eb54ccb](https://github.com/SkyeRangerDelta/LCARS47/commit/eb54ccb592478679055f3d44f62454d8b03f20dc))
* Fix dependencies ([a036558](https://github.com/SkyeRangerDelta/LCARS47/commit/a036558c70dea43716225c95023d2dfb98b2fdc9))
* Fix deployment release ([004a826](https://github.com/SkyeRangerDelta/LCARS47/commit/004a8266cbc25584a1016ee78c0e4931f30ea0d4))
* Moved build to separate step ([550d4dc](https://github.com/SkyeRangerDelta/LCARS47/commit/550d4dced53edf41fd49a75584730ce002922c55))
* Removed 22 matrix requirement ([34fb88a](https://github.com/SkyeRangerDelta/LCARS47/commit/34fb88ad3e6e16cfb6ef11b85c69dd3aa0b43eae))
* Removed ts-node ([70784c2](https://github.com/SkyeRangerDelta/LCARS47/commit/70784c2530b2f5ff3cbd66227d848745adf9d7a1))
* Revert ESLint ([1a23df0](https://github.com/SkyeRangerDelta/LCARS47/commit/1a23df05566928061cf6b2f556c52b933d64a5bc))
* Rework ESLint configs ([1410ed4](https://github.com/SkyeRangerDelta/LCARS47/commit/1410ed476961ba0172caad83cb6cc86cf4c46fb9))
* Tweak all the pipelines ([0c78be9](https://github.com/SkyeRangerDelta/LCARS47/commit/0c78be9a94e3c07fcc6e86874cef4eca66b40007))
* Updated dependencies ([cc072c2](https://github.com/SkyeRangerDelta/LCARS47/commit/cc072c2a27948947f4fb5775a866b0cb99ac5cd8))
* Updated TypeScript packages ([c14af7b](https://github.com/SkyeRangerDelta/LCARS47/commit/c14af7bca48bdf84a7ebbffd1c22cda21a153612))
* Upgrade checkout action to v4 ([d1ae7b4](https://github.com/SkyeRangerDelta/LCARS47/commit/d1ae7b4398d053ee98d1ba1eedc8f2bbe19914f6))

### chore

* Added .github to ESLint Ignore ([0fdd0bc](https://github.com/SkyeRangerDelta/LCARS47/commit/0fdd0bc7304d5366a0cd93bc23fbe7e3f6fee4cd))
* bleh ([d1a1e30](https://github.com/SkyeRangerDelta/LCARS47/commit/d1a1e3096c35dda200d81248fa367a9d4ea9515a))
* Make testing not a problem anymore ([c8449bc](https://github.com/SkyeRangerDelta/LCARS47/commit/c8449bcadb6d5f1130926e9f42237316fb87115e))
* Removed big-refactor branch from codeql ([3280aaa](https://github.com/SkyeRangerDelta/LCARS47/commit/3280aaa49dc7a169750017a24156a9df51cc0da7))
* tweak test workflow ([6d2def4](https://github.com/SkyeRangerDelta/LCARS47/commit/6d2def45f3073f7d679bc20c2db16ff12214c422))

### Chore

* Adds rule for parenthesis spaces ([6d575e0](https://github.com/SkyeRangerDelta/LCARS47/commit/6d575e0c3c3e846dccf4f7ab9fc43e14e0da19ff))
* Fixed GPT responses not Buffering ([fef3392](https://github.com/SkyeRangerDelta/LCARS47/commit/fef339209e149247af893401900b662919a5ec0c)), closes [#18](https://github.com/SkyeRangerDelta/LCARS47/issues/18)
* Fixed more imports ([aa8a79b](https://github.com/SkyeRangerDelta/LCARS47/commit/aa8a79b3e44d0dc239d5293e51d6513406e203ad))
* Fixed the typo in dev script ([7cc59f7](https://github.com/SkyeRangerDelta/LCARS47/commit/7cc59f7e6f5d37a9014434ffd909b046cba1515f))
* JetBrains config updates ([092faa7](https://github.com/SkyeRangerDelta/LCARS47/commit/092faa72ce220c5d4df6484d056d21b8ce41834d))
* Re-enabled heartbeat ([e438159](https://github.com/SkyeRangerDelta/LCARS47/commit/e438159768efbcc2cd14dc50f0fa056a3105cf35))
* remove node 21 from builds ([8d85d17](https://github.com/SkyeRangerDelta/LCARS47/commit/8d85d17ab3ed194e386892ae5db99018f1870dc3))
* Rename step ([e235aab](https://github.com/SkyeRangerDelta/LCARS47/commit/e235aab9b119a04340f6952337fbebf2efab5d7b))
* Sets brace style to new line else ([d6dd58d](https://github.com/SkyeRangerDelta/LCARS47/commit/d6dd58d67f79f21749e75a1a6b9789559876b745))
* Tweak linter ([9e92ac8](https://github.com/SkyeRangerDelta/LCARS47/commit/9e92ac808ae075be2dff8f7f1f3be860e6f6692d))
* Tweak workflow...again ([98aabf8](https://github.com/SkyeRangerDelta/LCARS47/commit/98aabf8ebad26e8753f85911767695b76c520867))
* Tweaked GPT Core ([18a4a06](https://github.com/SkyeRangerDelta/LCARS47/commit/18a4a06005756c93f9c1f1ae013cd8e7694ce74d))
* Tweaks to workflow ([86cfef8](https://github.com/SkyeRangerDelta/LCARS47/commit/86cfef897eee7cbe999c2eedd0ee7c90393cbcd1))
* Updated .gitignore ([a0cee24](https://github.com/SkyeRangerDelta/LCARS47/commit/a0cee242cb4a3bd9d1d0a42563108dd07342c6c5))
* Updates to GPT psyche ([2c1d623](https://github.com/SkyeRangerDelta/LCARS47/commit/2c1d623652c24eb52340ed55de83816cbe1d751c)), closes [#23](https://github.com/SkyeRangerDelta/LCARS47/issues/23)

### ci

* Release pipeline now builds on release ([55c540d](https://github.com/SkyeRangerDelta/LCARS47/commit/55c540dc2458548bd6bfd0f8acb964812107bd1f))
* Rename pipeline ([c64f2ac](https://github.com/SkyeRangerDelta/LCARS47/commit/c64f2acc261760c648dae79f70b9dc5226cb2783))
* Renamed test pipeline ([1d2004d](https://github.com/SkyeRangerDelta/LCARS47/commit/1d2004d5ac57a28e880144ab56e05305c9f4220e))

### Docs

* Edit README ([5b746af](https://github.com/SkyeRangerDelta/LCARS47/commit/5b746af51f4bbd08a80e6e05018cae5441d0643e))
* Implement TypeDoc ([c83e342](https://github.com/SkyeRangerDelta/LCARS47/commit/c83e3427b587d3d4f54fc23bb479d4b38909f52d))

### Feat

* Add heartbeat functionality ([948ac72](https://github.com/SkyeRangerDelta/LCARS47/commit/948ac721357595bf6f6b3be2afbeea1b9ae47942))

### Fix

* Corrected versioning in ready event ([882b3c1](https://github.com/SkyeRangerDelta/LCARS47/commit/882b3c1879bbf8432affcfe1f7ad13e67315b149))
* Fix builds packaging package.json ([348dd06](https://github.com/SkyeRangerDelta/LCARS47/commit/348dd063b3dce6ac67be57da6408ad05ccee2f16))
* Fixed the addChoices in JWST ([891df6b](https://github.com/SkyeRangerDelta/LCARS47/commit/891df6bcd691527fd0a493c8a04781e1cd49250a))
* Fixes build workflow ([d1096ca](https://github.com/SkyeRangerDelta/LCARS47/commit/d1096cace247ad8ffd64995b79886b6d7d9adcbd))
* Moved dotenv config to top-level import ([26ba708](https://github.com/SkyeRangerDelta/LCARS47/commit/26ba708624fe2030be71b312f99936d4d6014b7b))
* remove rm command ([10ae339](https://github.com/SkyeRangerDelta/LCARS47/commit/10ae339789b35d0183e1e13c5bd99c4436ab043d))
* Swap SuperLinter for ESLint ([7ebd96c](https://github.com/SkyeRangerDelta/LCARS47/commit/7ebd96ccee3992b4c78c84c6bb7bd20681f08816))

### New

* Added Command and Event type interfaces ([689f33b](https://github.com/SkyeRangerDelta/LCARS47/commit/689f33b475238e726282e96b1ee359f263f88eaa))
* Missing optional ENV disables systems ([f0f48a0](https://github.com/SkyeRangerDelta/LCARS47/commit/f0f48a0d5d4e2c0f57b1d96bc371c6ff8f7fced6))

### Refactor

* a shitload of stuff ([4d6bfea](https://github.com/SkyeRangerDelta/LCARS47/commit/4d6bfeae15b0119d407946590f532db4e6380741))
* Align with ESLint ([09f1ba5](https://github.com/SkyeRangerDelta/LCARS47/commit/09f1ba53e448378ebfd66d7369e9da920c219449))
* big data ([8becbf3](https://github.com/SkyeRangerDelta/LCARS47/commit/8becbf3a78bce012a7e926943646d46a0b24f87a))
* Change import paths for interfaces ([3cd6724](https://github.com/SkyeRangerDelta/LCARS47/commit/3cd6724fe477b20297820422dc1e3f8d381b987b))
* Correct linting fix gitleaks ([cfe046a](https://github.com/SkyeRangerDelta/LCARS47/commit/cfe046a937230c4633b845e23e0b05c07a239967))
* Fixes GitLeak false positive for stats ([d36c305](https://github.com/SkyeRangerDelta/LCARS47/commit/d36c30554ec6baaede1eeac12e564feefd6affb5))
* Initial lint corrections for play ([a577be1](https://github.com/SkyeRangerDelta/LCARS47/commit/a577be1c190676c76eb7912c619259e318a18ab9))
* Lint corrections for JWST ([29b6eb3](https://github.com/SkyeRangerDelta/LCARS47/commit/29b6eb3c722970c2120916dedbab8132642f2af6))
* Linted commands ([55dc150](https://github.com/SkyeRangerDelta/LCARS47/commit/55dc1504f0689a7ff6c007bec3ba587519b9baeb))
* Linted core and messageCreate ([29565fe](https://github.com/SkyeRangerDelta/LCARS47/commit/29565feabca175aaa1b8cc1bc885b68a3b309898))
* Linted subsystems ([2a63cb4](https://github.com/SkyeRangerDelta/LCARS47/commit/2a63cb4d274b6f5f9402de757a20a5fb9697386c))
* Linting corrections for commands ([fb15697](https://github.com/SkyeRangerDelta/LCARS47/commit/fb1569756a4afb7993d4654e4a530d16a10e861c))
* Linting corrections for intCreate ([5a9adb4](https://github.com/SkyeRangerDelta/LCARS47/commit/5a9adb4a8f3c32cc65b6cd68ae04c07db8e3388f))
* Linting corrections for NoSong ([194e233](https://github.com/SkyeRangerDelta/LCARS47/commit/194e2338a0d71615b79d092a160815771ec47ef6))
* Linting corrections for Play ([d8de438](https://github.com/SkyeRangerDelta/LCARS47/commit/d8de438ec3f2dfa1d5a2784518c29ce7d2d3800f))
* Linting corrections for subsystems ([029d26c](https://github.com/SkyeRangerDelta/LCARS47/commit/029d26c2b1dc602c1b1fa962ed486935eee0c51f))
* Partial fix JWST ([2d4673c](https://github.com/SkyeRangerDelta/LCARS47/commit/2d4673c15b4298993466df716bf76aac47ce2c48))
* Rework spacing and indentation ([e505131](https://github.com/SkyeRangerDelta/LCARS47/commit/e50513117ada1533f3f3ff30e46cf6f625468844))
* Update output directory ([d1b5965](https://github.com/SkyeRangerDelta/LCARS47/commit/d1b5965559f9f8a8a85472e9ca4d78d812ff462c))

### Test

* Changed ESLint to trigger on master ([ec6b947](https://github.com/SkyeRangerDelta/LCARS47/commit/ec6b9475b98275420f23a479534b22e4cc3f0880))
* Edit test script ([9e2beb8](https://github.com/SkyeRangerDelta/LCARS47/commit/9e2beb841db44c5ada9db0373a73fe8d179810ef))
* Test script now runs after ESLint is successful ([c0a1f97](https://github.com/SkyeRangerDelta/LCARS47/commit/c0a1f971dabfb5aa2ec5551b443cb8495e7cf1fb))
* Unfuck the tests ([92a55cc](https://github.com/SkyeRangerDelta/LCARS47/commit/92a55ccd6f332a6740ce53f913ec7806d6cb16f0))
* Update ESLint workflow ([b3387eb](https://github.com/SkyeRangerDelta/LCARS47/commit/b3387ebde7a6ebaae4332041ce9f06dc6bceab36))
* Updated test workflow ([968eb64](https://github.com/SkyeRangerDelta/LCARS47/commit/968eb6418e312cf81631a0a5131189c7ae2385aa))

### Update

* Move adv. GPT to 4 turbo preview ([94c3558](https://github.com/SkyeRangerDelta/LCARS47/commit/94c3558a74b43376f01b68d5f42ec09d86757b26))
* Removed jellyfin command ([7be00e0](https://github.com/SkyeRangerDelta/LCARS47/commit/7be00e0a34d32cdfd5e3a2daf92dc390baf075df))

# [6.0.0-Experimental.2](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.6.0.0-Experimental.1...V47.6.0.0-Experimental.2) (2024-06-20)


### Breaking

* Song duration now looks nice ([61544da](https://github.com/SkyeRangerDelta/LCARS47/commit/61544dada11b0e24cc4f646dc12b510d918e6749))

### Build

* Cleaned package-lock ([cdec76d](https://github.com/SkyeRangerDelta/LCARS47/commit/cdec76d3cfad4d2ca69d90c3d7e1051e9a4c1d55))
* Edit triggers for release ([1d2a14a](https://github.com/SkyeRangerDelta/LCARS47/commit/1d2a14a0965e78cb78867f6e03ba4046e707ada4))
* Fix deployment release ([004a826](https://github.com/SkyeRangerDelta/LCARS47/commit/004a8266cbc25584a1016ee78c0e4931f30ea0d4))
* Moved build to separate step ([550d4dc](https://github.com/SkyeRangerDelta/LCARS47/commit/550d4dced53edf41fd49a75584730ce002922c55))
* Removed 22 matrix requirement ([34fb88a](https://github.com/SkyeRangerDelta/LCARS47/commit/34fb88ad3e6e16cfb6ef11b85c69dd3aa0b43eae))
* Removed ts-node ([70784c2](https://github.com/SkyeRangerDelta/LCARS47/commit/70784c2530b2f5ff3cbd66227d848745adf9d7a1))
* Revert ESLint ([1a23df0](https://github.com/SkyeRangerDelta/LCARS47/commit/1a23df05566928061cf6b2f556c52b933d64a5bc))
* Tweak all the pipelines ([0c78be9](https://github.com/SkyeRangerDelta/LCARS47/commit/0c78be9a94e3c07fcc6e86874cef4eca66b40007))
* Updated dependencies ([cc072c2](https://github.com/SkyeRangerDelta/LCARS47/commit/cc072c2a27948947f4fb5775a866b0cb99ac5cd8))

### chore

* Removed big-refactor branch from codeql ([3280aaa](https://github.com/SkyeRangerDelta/LCARS47/commit/3280aaa49dc7a169750017a24156a9df51cc0da7))

### Chore

* Rename step ([e235aab](https://github.com/SkyeRangerDelta/LCARS47/commit/e235aab9b119a04340f6952337fbebf2efab5d7b))
* Tweak workflow...again ([98aabf8](https://github.com/SkyeRangerDelta/LCARS47/commit/98aabf8ebad26e8753f85911767695b76c520867))

### ci

* Release pipeline now builds on release ([55c540d](https://github.com/SkyeRangerDelta/LCARS47/commit/55c540dc2458548bd6bfd0f8acb964812107bd1f))
* Rename pipeline ([c64f2ac](https://github.com/SkyeRangerDelta/LCARS47/commit/c64f2acc261760c648dae79f70b9dc5226cb2783))
* Renamed test pipeline ([1d2004d](https://github.com/SkyeRangerDelta/LCARS47/commit/1d2004d5ac57a28e880144ab56e05305c9f4220e))

### Docs

* Edit README ([5b746af](https://github.com/SkyeRangerDelta/LCARS47/commit/5b746af51f4bbd08a80e6e05018cae5441d0643e))

### Fix

* Corrected versioning in ready event ([882b3c1](https://github.com/SkyeRangerDelta/LCARS47/commit/882b3c1879bbf8432affcfe1f7ad13e67315b149))

### Test

* Changed ESLint to trigger on master ([ec6b947](https://github.com/SkyeRangerDelta/LCARS47/commit/ec6b9475b98275420f23a479534b22e4cc3f0880))
* Test script now runs after ESLint is successful ([c0a1f97](https://github.com/SkyeRangerDelta/LCARS47/commit/c0a1f971dabfb5aa2ec5551b443cb8495e7cf1fb))
* Unfuck the tests ([92a55cc](https://github.com/SkyeRangerDelta/LCARS47/commit/92a55ccd6f332a6740ce53f913ec7806d6cb16f0))

# [6.0.0-Experimental.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.5.0.0...V47.6.0.0-Experimental.1) (2024-05-08)


### Breaking

* LCARS47 moved to its own Client class ([7f83ba7](https://github.com/SkyeRangerDelta/LCARS47/commit/7f83ba7ac59cd5d1273f2e5b820e427d64e14232))
* Rebuilt init process ([85f5f17](https://github.com/SkyeRangerDelta/LCARS47/commit/85f5f1725417b2485e41fe5224316fc46894514d))
* Remove Jellyfin ([d8d1caf](https://github.com/SkyeRangerDelta/LCARS47/commit/d8d1caf07955a75cc5218c567cb72651e11ef60f))
* Removed LCARSClient interface ([6a2bb09](https://github.com/SkyeRangerDelta/LCARS47/commit/6a2bb09573e65f46d9bf26b15d4db0c0219bb234))

### build

* Tweaked linting workflow ([a8e0743](https://github.com/SkyeRangerDelta/LCARS47/commit/a8e0743e7b5a06f6d525c82fff71b8a27be83d5c))
* Updates ENV in Build ([149aaa9](https://github.com/SkyeRangerDelta/LCARS47/commit/149aaa9e855734c162099f837c6be513156ed8c3))

### Build

* Add back in semantic release ([adaec44](https://github.com/SkyeRangerDelta/LCARS47/commit/adaec4442398de4d19153451599539f22d90c402))
* Change Release Deploy to run on completion ([72ca6a5](https://github.com/SkyeRangerDelta/LCARS47/commit/72ca6a5e8c25787c4d1dd50cc0ecd1209f519e5c))
* Change start scripts ([1eb8bb1](https://github.com/SkyeRangerDelta/LCARS47/commit/1eb8bb1ac8298a333d6c672237a9cb2f102a6dce))
* Changed node engine version to >=18.20 ([6645c11](https://github.com/SkyeRangerDelta/LCARS47/commit/6645c1105838b49cdff1b53803e39497fa768a4e))
* Edits to linting workflow ([eb54ccb](https://github.com/SkyeRangerDelta/LCARS47/commit/eb54ccb592478679055f3d44f62454d8b03f20dc))
* Fix dependencies ([a036558](https://github.com/SkyeRangerDelta/LCARS47/commit/a036558c70dea43716225c95023d2dfb98b2fdc9))
* Rework ESLint configs ([1410ed4](https://github.com/SkyeRangerDelta/LCARS47/commit/1410ed476961ba0172caad83cb6cc86cf4c46fb9))
* Updated TypeScript packages ([c14af7b](https://github.com/SkyeRangerDelta/LCARS47/commit/c14af7bca48bdf84a7ebbffd1c22cda21a153612))

### chore

* Added .github to ESLint Ignore ([0fdd0bc](https://github.com/SkyeRangerDelta/LCARS47/commit/0fdd0bc7304d5366a0cd93bc23fbe7e3f6fee4cd))
* bleh ([d1a1e30](https://github.com/SkyeRangerDelta/LCARS47/commit/d1a1e3096c35dda200d81248fa367a9d4ea9515a))
* Make testing not a problem anymore ([c8449bc](https://github.com/SkyeRangerDelta/LCARS47/commit/c8449bcadb6d5f1130926e9f42237316fb87115e))
* tweak test workflow ([6d2def4](https://github.com/SkyeRangerDelta/LCARS47/commit/6d2def45f3073f7d679bc20c2db16ff12214c422))

### Chore

* Adds rule for parenthesis spaces ([6d575e0](https://github.com/SkyeRangerDelta/LCARS47/commit/6d575e0c3c3e846dccf4f7ab9fc43e14e0da19ff))
* Fixed GPT responses not Buffering ([fef3392](https://github.com/SkyeRangerDelta/LCARS47/commit/fef339209e149247af893401900b662919a5ec0c)), closes [#18](https://github.com/SkyeRangerDelta/LCARS47/issues/18)
* Fixed more imports ([aa8a79b](https://github.com/SkyeRangerDelta/LCARS47/commit/aa8a79b3e44d0dc239d5293e51d6513406e203ad))
* Fixed the typo in dev script ([7cc59f7](https://github.com/SkyeRangerDelta/LCARS47/commit/7cc59f7e6f5d37a9014434ffd909b046cba1515f))
* JetBrains config updates ([092faa7](https://github.com/SkyeRangerDelta/LCARS47/commit/092faa72ce220c5d4df6484d056d21b8ce41834d))
* Re-enabled heartbeat ([e438159](https://github.com/SkyeRangerDelta/LCARS47/commit/e438159768efbcc2cd14dc50f0fa056a3105cf35))
* remove node 21 from builds ([8d85d17](https://github.com/SkyeRangerDelta/LCARS47/commit/8d85d17ab3ed194e386892ae5db99018f1870dc3))
* Sets brace style to new line else ([d6dd58d](https://github.com/SkyeRangerDelta/LCARS47/commit/d6dd58d67f79f21749e75a1a6b9789559876b745))
* Tweak linter ([9e92ac8](https://github.com/SkyeRangerDelta/LCARS47/commit/9e92ac808ae075be2dff8f7f1f3be860e6f6692d))
* Tweaked GPT Core ([18a4a06](https://github.com/SkyeRangerDelta/LCARS47/commit/18a4a06005756c93f9c1f1ae013cd8e7694ce74d))
* Tweaks to workflow ([86cfef8](https://github.com/SkyeRangerDelta/LCARS47/commit/86cfef897eee7cbe999c2eedd0ee7c90393cbcd1))
* Updated .gitignore ([a0cee24](https://github.com/SkyeRangerDelta/LCARS47/commit/a0cee242cb4a3bd9d1d0a42563108dd07342c6c5))
* Updates to GPT psyche ([2c1d623](https://github.com/SkyeRangerDelta/LCARS47/commit/2c1d623652c24eb52340ed55de83816cbe1d751c)), closes [#23](https://github.com/SkyeRangerDelta/LCARS47/issues/23)

### Docs

* Implement TypeDoc ([c83e342](https://github.com/SkyeRangerDelta/LCARS47/commit/c83e3427b587d3d4f54fc23bb479d4b38909f52d))

### Feat

* Add heartbeat functionality ([948ac72](https://github.com/SkyeRangerDelta/LCARS47/commit/948ac721357595bf6f6b3be2afbeea1b9ae47942))

### Fix

* Fix builds packaging package.json ([348dd06](https://github.com/SkyeRangerDelta/LCARS47/commit/348dd063b3dce6ac67be57da6408ad05ccee2f16))
* Fixed the addChoices in JWST ([891df6b](https://github.com/SkyeRangerDelta/LCARS47/commit/891df6bcd691527fd0a493c8a04781e1cd49250a))
* Fixes build workflow ([d1096ca](https://github.com/SkyeRangerDelta/LCARS47/commit/d1096cace247ad8ffd64995b79886b6d7d9adcbd))
* Moved dotenv config to top-level import ([26ba708](https://github.com/SkyeRangerDelta/LCARS47/commit/26ba708624fe2030be71b312f99936d4d6014b7b))
* remove rm command ([10ae339](https://github.com/SkyeRangerDelta/LCARS47/commit/10ae339789b35d0183e1e13c5bd99c4436ab043d))
* Swap SuperLinter for ESLint ([7ebd96c](https://github.com/SkyeRangerDelta/LCARS47/commit/7ebd96ccee3992b4c78c84c6bb7bd20681f08816))

### New

* Added Command and Event type interfaces ([689f33b](https://github.com/SkyeRangerDelta/LCARS47/commit/689f33b475238e726282e96b1ee359f263f88eaa))
* Missing optional ENV disables systems ([f0f48a0](https://github.com/SkyeRangerDelta/LCARS47/commit/f0f48a0d5d4e2c0f57b1d96bc371c6ff8f7fced6))

### Refactor

* a shitload of stuff ([4d6bfea](https://github.com/SkyeRangerDelta/LCARS47/commit/4d6bfeae15b0119d407946590f532db4e6380741))
* Align with ESLint ([09f1ba5](https://github.com/SkyeRangerDelta/LCARS47/commit/09f1ba53e448378ebfd66d7369e9da920c219449))
* big data ([8becbf3](https://github.com/SkyeRangerDelta/LCARS47/commit/8becbf3a78bce012a7e926943646d46a0b24f87a))
* Change import paths for interfaces ([3cd6724](https://github.com/SkyeRangerDelta/LCARS47/commit/3cd6724fe477b20297820422dc1e3f8d381b987b))
* Correct linting fix gitleaks ([cfe046a](https://github.com/SkyeRangerDelta/LCARS47/commit/cfe046a937230c4633b845e23e0b05c07a239967))
* Fixes GitLeak false positive for stats ([d36c305](https://github.com/SkyeRangerDelta/LCARS47/commit/d36c30554ec6baaede1eeac12e564feefd6affb5))
* Initial lint corrections for play ([a577be1](https://github.com/SkyeRangerDelta/LCARS47/commit/a577be1c190676c76eb7912c619259e318a18ab9))
* Lint corrections for JWST ([29b6eb3](https://github.com/SkyeRangerDelta/LCARS47/commit/29b6eb3c722970c2120916dedbab8132642f2af6))
* Linted commands ([55dc150](https://github.com/SkyeRangerDelta/LCARS47/commit/55dc1504f0689a7ff6c007bec3ba587519b9baeb))
* Linted core and messageCreate ([29565fe](https://github.com/SkyeRangerDelta/LCARS47/commit/29565feabca175aaa1b8cc1bc885b68a3b309898))
* Linted subsystems ([2a63cb4](https://github.com/SkyeRangerDelta/LCARS47/commit/2a63cb4d274b6f5f9402de757a20a5fb9697386c))
* Linting corrections for commands ([fb15697](https://github.com/SkyeRangerDelta/LCARS47/commit/fb1569756a4afb7993d4654e4a530d16a10e861c))
* Linting corrections for intCreate ([5a9adb4](https://github.com/SkyeRangerDelta/LCARS47/commit/5a9adb4a8f3c32cc65b6cd68ae04c07db8e3388f))
* Linting corrections for NoSong ([194e233](https://github.com/SkyeRangerDelta/LCARS47/commit/194e2338a0d71615b79d092a160815771ec47ef6))
* Linting corrections for Play ([d8de438](https://github.com/SkyeRangerDelta/LCARS47/commit/d8de438ec3f2dfa1d5a2784518c29ce7d2d3800f))
* Linting corrections for subsystems ([029d26c](https://github.com/SkyeRangerDelta/LCARS47/commit/029d26c2b1dc602c1b1fa962ed486935eee0c51f))
* Partial fix JWST ([2d4673c](https://github.com/SkyeRangerDelta/LCARS47/commit/2d4673c15b4298993466df716bf76aac47ce2c48))
* Rework spacing and indentation ([e505131](https://github.com/SkyeRangerDelta/LCARS47/commit/e50513117ada1533f3f3ff30e46cf6f625468844))
* Update output directory ([d1b5965](https://github.com/SkyeRangerDelta/LCARS47/commit/d1b5965559f9f8a8a85472e9ca4d78d812ff462c))

### Test

* Edit test script ([9e2beb8](https://github.com/SkyeRangerDelta/LCARS47/commit/9e2beb841db44c5ada9db0373a73fe8d179810ef))
* Update ESLint workflow ([b3387eb](https://github.com/SkyeRangerDelta/LCARS47/commit/b3387ebde7a6ebaae4332041ce9f06dc6bceab36))
* Updated test workflow ([968eb64](https://github.com/SkyeRangerDelta/LCARS47/commit/968eb6418e312cf81631a0a5131189c7ae2385aa))

### Update

* Move adv. GPT to 4 turbo preview ([94c3558](https://github.com/SkyeRangerDelta/LCARS47/commit/94c3558a74b43376f01b68d5f42ec09d86757b26))
* Removed jellyfin command ([7be00e0](https://github.com/SkyeRangerDelta/LCARS47/commit/7be00e0a34d32cdfd5e3a2daf92dc390baf075df))

# [4.7.0-Experimental.2](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.4.7.0-Experimental.1...V47.4.7.0-Experimental.2) (2024-03-27)


### Build

* fix versioning and tests ([2eae750](https://github.com/SkyeRangerDelta/LCARS47/commit/2eae75071a09da230b01c13d6a420f5a20a0fde6))
* Include GitHub Packages in deployment ([cf0d415](https://github.com/SkyeRangerDelta/LCARS47/commit/cf0d415caab7508b992f7eeacf853a73beff63fb))
* repair tagging, disabled dry-runs ([d0ad94b](https://github.com/SkyeRangerDelta/LCARS47/commit/d0ad94b85112fa2f4beb5517f5bf33f2fb16cb14))
* update versioning and container config ([5915135](https://github.com/SkyeRangerDelta/LCARS47/commit/5915135efe9ca4ac3ec073728faa1a880a54de20))

### Fix

* add env for Registry ([b714ba0](https://github.com/SkyeRangerDelta/LCARS47/commit/b714ba02d8481a78cfe48283e840f2bbb3021550))
* change docker login action version ([78da1d6](https://github.com/SkyeRangerDelta/LCARS47/commit/78da1d6d640c63a38ef60dc0a97eb1689b1df191))
* fix the versioning fix ([896ba8f](https://github.com/SkyeRangerDelta/LCARS47/commit/896ba8f435d250614c784e344427402fba3dd530))
* patched workflow versioning and image name ([34e63ae](https://github.com/SkyeRangerDelta/LCARS47/commit/34e63ae6ade036900cd9234be547205bb549af28))
* remove interpolation ([0954d7e](https://github.com/SkyeRangerDelta/LCARS47/commit/0954d7e51271c5d19bd69c1776877130df2b5b24))
* Remove semi-colon maybe? ([97290fb](https://github.com/SkyeRangerDelta/LCARS47/commit/97290fb9155bd6ab00cd788db6e1c82500cfd485))
* repaired container deployment registry ([6923cc8](https://github.com/SkyeRangerDelta/LCARS47/commit/6923cc853fa1282edb58602c207b191c9e497f22))

# [4.7.0-Experimental.1](https://github.com/SkyeRangerDelta/LCARS47/compare/V47.1.0.0-Experimental.1...V47.4.7.0-Experimental.1) (2024-03-25)

# 1.0.0-Experimental.1 (2024-03-25)


### Features

* introduce alternating models ([ae02322](https://github.com/SkyeRangerDelta/LCARS47/commit/ae02322130cd675dbd32bfec32696a4075821b8b))
