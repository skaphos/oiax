# Changelog

## [2.2.0](https://github.com/skaphos/oiax/compare/v2.1.2...v2.2.0) (2026-12-12)


### Features

* backflow conflict guidance on the failing run (spec 002) ([#160](https://github.com/skaphos/oiax/issues/160)) ([e90255d](https://github.com/skaphos/oiax/commit/e90255da5c596076d920c2f665507d1a67ab0cda))


### Bug Fixes

* **deps:** bump Go to 1.27.5 and update dependencies for the December 2026 security release ([#161](https://github.com/skaphos/oiax/issues/161)) ([9a67802](https://github.com/skaphos/oiax/commit/9a6780299511349bb8fe6bdd3069386f600bad06))
* **forge:** require author provenance to recognize a managed request ([#159](https://github.com/skaphos/oiax/issues/159)) ([fe3f6fa](https://github.com/skaphos/oiax/commit/fe3f6faa88cf17ac53ef6df5e71fcce7137c5a06))
* **release:** check every CHANGELOG entry in the published release notes ([#157](https://github.com/skaphos/oiax/issues/157)) ([da3a52b](https://github.com/skaphos/oiax/commit/da3a52b7f829477d6d47b39dff58377f40d03a36))
* **release:** publish the CHANGELOG notes and verify each published release ([#145](https://github.com/skaphos/oiax/issues/145)) ([d774e90](https://github.com/skaphos/oiax/commit/d774e90613ac4f103ab47a03355fe7a7eb40ea48))

## [2.1.2](https://github.com/skaphos/oiax/compare/v2.1.1...v2.1.2) (2026-11-22)


### Bug Fixes

* **backflow:** recognize a provenance line followed by Signed-off-by or other trailers ([#141](https://github.com/skaphos/oiax/issues/141)) ([fbf779c](https://github.com/skaphos/oiax/commit/fbf779ca0038b0c2214207d41fc500bb521299e2))
* **deps:** build with Go 1.27.4 for GO-2026-6859 ([#134](https://github.com/skaphos/oiax/issues/134)) ([3fa7530](https://github.com/skaphos/oiax/commit/3fa7530ed6a67dc6e6af91332ef6495775589dc2))
* **git:** plan against the fetched origin tip instead of a stale checked-out head ([#127](https://github.com/skaphos/oiax/issues/127)) ([02ba2f6](https://github.com/skaphos/oiax/commit/02ba2f69dd92d9e8df3e0a467e99eadc5d1ce8ad))
* **security:** tighten workflow tokens and refuse the IPv6 metadata address ([#136](https://github.com/skaphos/oiax/issues/136)) ([9058207](https://github.com/skaphos/oiax/commit/9058207c81687c1a700b732f393dd037e7c24e45))

## [2.1.1](https://github.com/skaphos/oiax/compare/v2.1.0...v2.1.1) (2026-11-06)


### Bug Fixes

* **deps:** update Go, actions, and modules for security fixes ([#110](https://github.com/skaphos/oiax/issues/110)) ([00d5bb1](https://github.com/skaphos/oiax/commit/00d5bb11f35e0a6589dd2dfeb1abca061037959e))

## [2.1.0](https://github.com/skaphos/oiax/compare/v2.0.2...v2.1.0) (2026-09-10)


### Features

* **cli:** add an audited recovery for an unreachable accepted config revision ([#103](https://github.com/skaphos/oiax/issues/103)) ([2d40abe](https://github.com/skaphos/oiax/commit/2d40abe206c0e9102cac474f0fcd77ad560d68eb))

## [2.0.2](https://github.com/skaphos/oiax/compare/v2.0.1...v2.0.2) (2026-09-10)


### Bug Fixes

* **backflow:** recognise cherry-pick returns that have promoted back onto the source ([#90](https://github.com/skaphos/oiax/issues/90)) ([24d495c](https://github.com/skaphos/oiax/commit/24d495c9c8f17a7daa6736605ee30c5be989fc87))
* **forge/github:** bound lifecycle discovery by its scan interval ([#102](https://github.com/skaphos/oiax/issues/102)) ([68e6562](https://github.com/skaphos/oiax/commit/68e656215f1999b9f7da454a01fa76b95f0e1f7c))
* **forge/github:** take request-created membership from the forge, not the body ([#104](https://github.com/skaphos/oiax/issues/104)) ([dd3d09b](https://github.com/skaphos/oiax/commit/dd3d09bcd759b69764e9c99f4dc94ca2fee0af5b)), closes [#96](https://github.com/skaphos/oiax/issues/96)
* **notification:** abandon permanently failing deliveries and bound the webhook envelope ([#101](https://github.com/skaphos/oiax/issues/101)) ([9c1be94](https://github.com/skaphos/oiax/commit/9c1be94f6992c6013f888a42417854b9ed2f09f2))
* **notifications:** render GitHub request-created commit membership from the verified origin ([#89](https://github.com/skaphos/oiax/issues/89)) ([6edb0ed](https://github.com/skaphos/oiax/commit/6edb0ed324567999b733e04f77f7b71add67f18d)), closes [#88](https://github.com/skaphos/oiax/issues/88)
* **notifications:** surface receiver status and batch ledger writes per run ([#92](https://github.com/skaphos/oiax/issues/92)) ([0351ca1](https://github.com/skaphos/oiax/commit/0351ca132240bb2f9148d0fe33656745916a51cd))

## [2.0.1](https://github.com/skaphos/oiax/compare/v2.0.0...v2.0.1) (2026-09-06)


### Bug Fixes

* **build:** carry the /v2 major-version suffix in the Go module path ([#82](https://github.com/skaphos/oiax/issues/82)) ([874d555](https://github.com/skaphos/oiax/commit/874d555f02073f89fc5b7a015ed58c93296c6d06))

## [2.0.0](https://github.com/skaphos/oiax/compare/v1.3.0...v2.0.0) (2026-09-05)


### ⚠ BREAKING CHANGES

* **platform:** support production automation on Linux only

### Features

* **notifications:** checkpoint notification delivery implementation ([#77](https://github.com/skaphos/oiax/issues/77)) ([d2ba384](https://github.com/skaphos/oiax/commit/d2ba384e316d2b74a61b78311eb0ffe316de64c9))
* **platform:** support production automation on Linux only ([ec43b8e](https://github.com/skaphos/oiax/commit/ec43b8ec87ab3d92a62ab6f2cba1be0ac9f06429))


### Migration Notes

* move standalone macOS/Windows automation to Linux; native binaries remain best-effort local tools ([ec43b8e](https://github.com/skaphos/oiax/commit/ec43b8ec87ab3d92a62ab6f2cba1be0ac9f06429))

## [1.3.0](https://github.com/skaphos/oiax/compare/v1.2.0...v1.3.0) (2026-07-29)


### Features

* **backflow:** squash-aware conflict handling + fix duplicate conflict artifacts ([#64](https://github.com/skaphos/oiax/issues/64)) ([2bf4112](https://github.com/skaphos/oiax/commit/2bf411288375c01f3ca4d194385f54ce11e0f831))
* detect and explain a repository that cannot host conflict artifacts ([#69](https://github.com/skaphos/oiax/issues/69)) ([5272f26](https://github.com/skaphos/oiax/commit/5272f265a021bae1be786ebb00f8a77eefdf4069))
* warn when the forge auto-deletes a promotion request's source branch ([#62](https://github.com/skaphos/oiax/issues/62)) ([05c7087](https://github.com/skaphos/oiax/commit/05c7087b66fd0f17662e594c79c2120b1eb906ed))


### Bug Fixes

* **backflow:** usable conflict-artifact guidance on the target repo ([#68](https://github.com/skaphos/oiax/issues/68)) ([1f0844d](https://github.com/skaphos/oiax/commit/1f0844dd3f35eac593fb76fab877cb9662df2071))

## [1.2.0](https://github.com/skaphos/oiax/compare/v1.1.0...v1.2.0) (2026-07-19)


### Features

* **api:** export Validate and Default on pkg/api/v1 ([#48](https://github.com/skaphos/oiax/issues/48)) ([e8340f9](https://github.com/skaphos/oiax/commit/e8340f957c2cc747ef67c5ec1431db2e0ce73e70))
* refuse shallow clones under CI — previously a warning, now a hard failure with no opt-out; set fetch-depth: 0 ([#50](https://github.com/skaphos/oiax/issues/50)) + cancel reconcile on SIGINT/SIGTERM ([#51](https://github.com/skaphos/oiax/issues/51)) ([28d3071](https://github.com/skaphos/oiax/commit/28d30718edfbb63cf9e592ebc5779908b2fadc1f))
* **templates:** templatable request titles/bodies and backflow merge message (SKA-54) ([#59](https://github.com/skaphos/oiax/issues/59)) ([2a6d9cb](https://github.com/skaphos/oiax/commit/2a6d9cbafb9779f2792a9132e553c1570c9a788c))


### Bug Fixes

* **reconcile:** make the divergence report obey ADR-0002 content detection ([#55](https://github.com/skaphos/oiax/issues/55)) ([e4ff7bf](https://github.com/skaphos/oiax/commit/e4ff7bfcd0dc4605c76b4dec915bdc640bbacf4b)), closes [#53](https://github.com/skaphos/oiax/issues/53)

## [1.1.0](https://github.com/skaphos/oiax/compare/v1.0.3...v1.1.0) (2026-07-18)


### Features

* **backflow:** durable forge-side conflict artifact (SKA-601) ([#37](https://github.com/skaphos/oiax/issues/37)) ([d67c70d](https://github.com/skaphos/oiax/commit/d67c70dfd645637dd2ffd1fa93fee166d314129f))
* **backflow:** merge-commit backflow strategy — foundation (SKA-599) ([#34](https://github.com/skaphos/oiax/issues/34)) ([9834101](https://github.com/skaphos/oiax/commit/9834101e813e319e28b662307cb39b3e168945cd))
* **backflow:** merge-commit execution, fences, and plan output (SKA-599) ([#35](https://github.com/skaphos/oiax/issues/35)) ([1c56544](https://github.com/skaphos/oiax/commit/1c56544ab65d2fe1109a8570eed9736226149a5c))
* **plan:** per-edge equivalence-ladder diagnostics in plan output (SKA-600) ([#30](https://github.com/skaphos/oiax/issues/30)) ([e9139e4](https://github.com/skaphos/oiax/commit/e9139e47730be62bccd998ce87a448665a904d12))
* run Oiax from Azure Pipelines + Azure DevOps forge provider (CI-neutral core, template, provider) ([#38](https://github.com/skaphos/oiax/issues/38)) ([2342c23](https://github.com/skaphos/oiax/commit/2342c23c1568e08c4483fc68a3bd0532ee59cf12))

## [1.0.3](https://github.com/skaphos/oiax/compare/v1.0.2...v1.0.3) (2026-07-13)


### Bug Fixes

* **reconcile:** resolve origin-tracking refs in backflow identity lookup ([83dda24](https://github.com/skaphos/oiax/commit/83dda24bd892702fd6e2e80f7878a0a9461dbac0))

## [1.0.2](https://github.com/skaphos/oiax/compare/v1.0.1...v1.0.2) (2026-07-13)


### Documentation

* **release:** document GitHub Marketplace publishing ([ea6f8f6](https://github.com/skaphos/oiax/commit/ea6f8f6802cf428f06eea4797df1a856cabc6721))

## [1.0.1](https://github.com/skaphos/oiax/compare/v1.0.0...v1.0.1) (2026-07-13)


### Bug Fixes

* **action:** satisfy GitHub Marketplace listing rules ([#20](https://github.com/skaphos/oiax/issues/20)) ([7f126a4](https://github.com/skaphos/oiax/commit/7f126a47710e69250cb56e2646c47f5a130ffb02))

## 1.0.0 (2026-07-12)


### ⚠ BREAKING CHANGES

* the Go import path pkg/api/v1alpha1 moves to pkg/api/v1. Existing .oiax.yaml files keep working (v1alpha1 is accepted as a deprecated alias); only Go programs importing the config types must update the path.

### Features

* **cli:** consistent output, aligned exit codes, and early validation ([#14](https://github.com/skaphos/oiax/issues/14)) ([2f74e46](https://github.com/skaphos/oiax/commit/2f74e4648c63ec282467c12c67b6df54cb2f8cc3))
* **cli:** default --config-ref to the repository default branch ([#5](https://github.com/skaphos/oiax/issues/5)) ([b9b0145](https://github.com/skaphos/oiax/commit/b9b0145a93d4bf83ba67cbc416a9de503b53c47e))
* config API v1 and Action ref resolution (SKA-544/545/546) ([#8](https://github.com/skaphos/oiax/issues/8)) ([410bdd7](https://github.com/skaphos/oiax/commit/410bdd7148aa74a77d11328665d91863d16fee2d))
* implement v0.1 core (SKA-538/539/540/541) ([#3](https://github.com/skaphos/oiax/issues/3)) ([f8fff29](https://github.com/skaphos/oiax/commit/f8fff295d702c7eef2f10233b3aa54c8554cf738))
* implement v0.2 backflow (SKA-542) ([#6](https://github.com/skaphos/oiax/issues/6)) ([74aca51](https://github.com/skaphos/oiax/commit/74aca519f5c6f43b1b0a7756503ba1a52f156127))
* mergeMethod repo-settings warning, harness hermeticity & 1.0 cleanups ([#16](https://github.com/skaphos/oiax/issues/16)) ([a6ba50f](https://github.com/skaphos/oiax/commit/a6ba50ffdbc99c64516347ae77836d28ead5ac1c))
* scaffold oiax repository ([#1](https://github.com/skaphos/oiax/issues/1)) ([0524a28](https://github.com/skaphos/oiax/commit/0524a28a5b43fbb72272878b26325280d2c0183a))


### Bug Fixes

* **action:** advertise Linux runner support only ([#18](https://github.com/skaphos/oiax/issues/18)) ([23e208d](https://github.com/skaphos/oiax/commit/23e208d6fb8aa21ec7353461e04d72d3577bc57d))
* **backflow:** robustness under shallow clone & concurrent target advance ([#15](https://github.com/skaphos/oiax/issues/15)) ([28f814f](https://github.com/skaphos/oiax/commit/28f814fb9decda1f1b8226c3f75f28fa429c4c4e))
* enforce git version floor and harden forge identity (SKA-551/553) ([#12](https://github.com/skaphos/oiax/issues/12)) ([66c11bf](https://github.com/skaphos/oiax/commit/66c11bfe00a8f392c2f6b24ef869f2705dc469b3))
* **forge:** harden GitHub provider — resilience, scale & security ([#13](https://github.com/skaphos/oiax/issues/13)) ([80710f1](https://github.com/skaphos/oiax/commit/80710f1965d2fbeab21ef43138789890c472e759))
* harden backflow against silent hotfix loss (SKA-547/549/550) ([#10](https://github.com/skaphos/oiax/issues/10)) ([f9f506e](https://github.com/skaphos/oiax/commit/f9f506e080f424f9f7c93eb61bc88c5e4e634c51))
* stabilize and document planFormatVersion:1 JSON contract (SKA-548/552) ([#11](https://github.com/skaphos/oiax/issues/11)) ([63d7728](https://github.com/skaphos/oiax/commit/63d7728aa563df696de22afe77196adc0857c752))

## Changelog
