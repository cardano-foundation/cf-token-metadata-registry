# Changelog

## [2.0.3](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/2.0.2...2.0.3) (2026-12-18)


### Bug Fixes

* **deps:** upgrade yaci-store to 2.0.7.3 and yaci to 0.4.9 ([#196](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/196)) ([7feaa9d](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/7feaa9dca8eae5f2611288dc0699aec7f33d9b67))
* **docker:** require Temurin 25.0.5.1+2, which fixes CVE-2026-114938, and drop the JVM flag workaround ([#187](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/187)) ([#188](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/188)) ([a4ca948](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/a4ca94820f3e09c79148de966b045370dd8d9669))


### Documentation

* **website:** add the CF Token Metadata Registry site ([#179](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/179)) ([9368c3b](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/9368c3bf4602da3d639c3d3a691e4a41572df8d8))

## [2.0.2](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/2.0.1...2.0.2) (2026-11-18)


### Bug Fixes

* Base64Utils, no Guava, and JDK_JAVA_OPTIONS baked into images for reported CVE-2026-114938 ([#182](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/182)) ([f61fff2](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/f61fff2d85f26ce7eeff25c3e6f5ed67e4e58b25))

## [2.0.1](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/2.0.0...2.0.1) (2026-11-16)


### Bug Fixes

* **api:** a V2 batch query with no subjects returns an empty list, not 500 ([#163](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/163)) ([#167](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/167)) ([36b94bc](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/36b94bc670d8f763c92957bf429bd45bf12bee17))
* **api:** leave the Metadata.isEmpty() helper out of V2 responses and the spec ([#166](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/166)) ([22938c9](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/22938c9c8ca26618b4e7d3e16a256dbb6af87e77))
* **cip26:** check decimals against the range CIP-26 allows, 0 to 19 ([#147](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/147)) ([681e87f](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/681e87fd7f6d1a096eb2f1591db4d044822a3bef))
* **cip26:** serve and find a subject as the registry file writes it ([#144](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/144)) ([cfde139](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/cfde1391c84dd1511b7e89d859ebdf68b957eeec))
* **cip68:** a reference NFT indexed by an earlier transaction of the same block counts as indexed ([#145](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/145)) ([f35a927](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/f35a927d026b8b9c11b9490b2162eec56f624260))
* **cip68:** report a datum that is not constructor 0, and a uri list with an element that is not bytes ([#146](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/146)) ([59b62a6](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/59b62a60d3e4566b515c71cb4b1ae6a098ea5a68))
* **deps:** Bouncy Castle 1.86, JGit 7.1.1, and urllib3 2.8.0 and certifi 2026.10.23 for the regression tests ([#137](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/137)) ([caf26af](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/caf26afbe88ee67b4dd7fe2b95c364cdb7e291ff))
* **docker:** fail the image build on a trust store with the compromised eMudhra roots, and give native Temurin's ([#151](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/151)) ([ed944a6](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/ed944a63e4d64da77dea0d6d5262806415cc0c16))
* **docker:** give the read-only API the CIP-113 registry policy IDs; /apidocs is OpenAPI 3.1 ([#164](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/164)) ([#168](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/168)) ([aa94dd2](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/aa94dd2f470d0a4a154f6cfe78defb18030bc337))
* **docker:** use API_EXPOSED_PORT for API healthcheck instead of API_LOCAL_BIND_PORT ([#96](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/96)) ([9581bf9](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/9581bf968e832e294981ac9929c4110ede12fee3))
* **openapi:** give the V2 batch response its own schema, SubjectBatchResponse ([#161](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/161)) ([#165](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/165)) ([f3af37a](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/f3af37aaacc571ed842fc9de17b9587d05d0ef81))
* **openapi:** publish the CIP-113 script hashes as nullable ([#159](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/159)) ([#160](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/160)) ([0c906ff](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/0c906ffd5e3c54d03479b2e1436346b52585631b))


### Documentation

* ADR-023, blocks are indexed one at a time, in chain order ([#135](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/135)) ([41ce371](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/41ce371977782416633476f6d99a62ac6a4fd7ca))
* **skill:** use a neutral example SSH alias in the mainnet test skill ([#169](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/169)) ([#170](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/170)) ([6bb47f3](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/6bb47f3eba7452fc3e4a32324718c6be7c040f32))
* STRICT means no error from the checks the registry runs, not full CIP compliance ([#148](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/148)) ([3316b7a](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/3316b7ab7073a4a4f8ecfc074dd4e0bd985ca3e0))

## [2.0.0](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/1.7.0...2.0.0) (2026-10-29)


### ⚠ BREAKING CHANGES

* V2 returns tokens it used to answer 404 for (no name, no description, a version 0, ...), with validation_errors and metadata.valid false; a client that wants the old view asks with validation=MANDATORY_ONLY. A full resync is needed: tokens dropped before exist nowhere, and rows written before have no errors recorded.

### Features

* add CIP-113 programmable token support ([#68](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/68)) ([246052f](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/246052f5b8ae3ffd5bed9b3390bc0a602a622076))
* **cip68:** serve rich fungible tokens (label 444) from the V2 API ([#110](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/110)) ([c94703c](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/c94703c93046433b1aa59d8187020d5923635c1b))
* report validation errors instead of dropping tokens, as yaci-store does; invalid_token table, CIP-113 included ([#111](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/111)) ([90bdd91](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/90bdd913260083632e5302485fab9a63d1c5c5a0))


### Bug Fixes

* CIP-68 label checked when served, review fixes from yaci-store[#1220](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/1220), CIP-113 without companion served with a MANDATORY error ([#118](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/118)) ([149e43d](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/149e43d3ece33801e82719123a6fb800e438c7c6))
* **cip68:** backport token metadata hardening from yaci-store ([#105](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/105)) ([aa2d999](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/aa2d99999f6fdb626a59776e87b5043e35e5ec6d))
* **cip68:** skip an output whose indexing fails instead of stopping the sync, as yaci-store does ([#109](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/109)) ([49bd25b](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/49bd25bd0be0fac3aeff1aefd35ed9a4f5a3ef5c))
* **cip68:** validate CIP-68 datums per label as yaci-store does, drop invalid logos, reject undefined versions ([#107](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/107)) ([3a51bc5](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/3a51bc54b6d212328958e3ee647967e9f2f33d54))
* delete stale invalid_token rows outside a transaction, restart the database after a reboot ([#116](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/116)) ([f5dbf06](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/f5dbf0683e5586775745b276acd69801a71ea959))
* every problem with a present CIP-68 version is one code, invalid_version ([#123](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/123)) ([6feb500](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/6feb500598d7b5916707b3c50cd4a2a2cacd7da7))
* **metadata:** base64-encode logo in V2 metadata block (was hex) ([#88](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/88)) ([fa72e81](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/fa72e81ec8ba51e27ea9962623cd48cde8bd1fe0))
* serve chunked CIP-68 texts, one description error per label, skip non-metadata datums, CIP-26 url host and lower-case subjects ([#117](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/117)) ([134c709](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/134c709d7959182f41c56f7b9bfee314907fb095))
* store a CIP-68 datum without a user token in its transaction, whatever it looks like ([#121](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/121)) ([82d046f](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/82d046fc340363a68102d18a5527ef60e22dad51))
* the CIP-113 companion_metadata error says that name and description, mandatory in both CIP-26 and CIP-68, are missing ([#122](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/122)) ([6b65d5b](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/6b65d5b71e0e7dadd0a0520e2afaed29a0638c74))


### Documentation

* **adr:** ADR-017 serve the last valid CIP-68 datum ([e16d37a](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/e16d37a18b2206fcab298243ebd772a61d893ab7))


### Miscellaneous Chores

* release 1.8.0 ([d68f5f8](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/d68f5f8148c379fc14caacb2225073df0f5a7935))
* release 2.0.0 ([fc59553](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/fc59553961325103184561c3ee05143955a33da7))

## [1.7.0](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/1.6.0...1.7.0) (2026-09-21)


### Features

* attempt to trigger release ([0b78b99](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/0b78b99fc4f3f7f23557a84ca3f81359924fa39a))


### Bug Fixes

* **sync:** propagate CIP-26 token deletions from the upstream registry ([#98](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/98)) ([8e05677](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/8e05677bc1401451b438868ff82f37ef9377b2dc))

## [1.5.1](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/1.5.0...1.5.1) (2026-04-23)


### Bug Fixes

* **ci:** provide fallback tag when cf-gha-baseline returns empty ([#80](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/80)) ([ec80c70](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/ec80c7099b56682401b4df4a3e46925af415d181))
* **native:** register JGit CoreConfig enums for GraalVM reflection ([#79](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/79)) ([d4640d2](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/d4640d21cae380ada33d0b2c94b51da0ca90a1f3))


### Documentation

* **readme:** fix broken badges, promote native image to production-supported ([#81](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/81)) ([aa30cb9](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/aa30cb9b243e363ecbdef162d67edb1e391d2592))

## [1.5.0](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.4.4...v1.5.0) (2026-04-09)


### Features

* add Kubernetes liveness and readiness probes with Yaci Store health integration ([#58](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/58)) ([46521d4](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/46521d499ff7588a80a8a0fbc1f8a33cde548576))
* add startup probe, onchain sync progress health check, and separate health group concerns ([#63](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/63)) ([43e1374](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/43e137462e3b651993239f99fe19fc9c2c249d7c))
* add yaci-store admin UI dependency and configuration ([#66](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/66)) ([3acdacb](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/3acdacbf57de259a7326d3d7d1781dd974c2359b))


### Bug Fixes

* add mainClass and process-aot to native profile for GraalVM build ([17b5a27](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/17b5a2742e56a7e4def8ee334f0fe2f078b8baaf))
* liveness cannot monitor sync progress ([d2cacac](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/d2cacac1ecb04019d5bd18c561d99d199c11ee0d))
* pin third-party GitHub Actions to full SHA and add --ignore-scripts ([552cb9e](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/552cb9e385d10422a756e96f63c59dd001adb122))
* remove literal quotes from admin UI header text ([494d716](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/494d71669f0f323aaad801b8c530d60b00eb5efa))
* remove unused method parameters in MetadataCliApplication ([8ea757d](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/8ea757d542e9fafcf488428079b3e94918f42e10))
* replace @ConditionalOnProperty with runtime check for native image compatibility ([5676ece](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/5676ecead880b0f30c3a045a571e0069f2a59ff6))
* resolve 29 SonarCloud code smells ([dc41f4b](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/dc41f4bd2acbb8cda083a528219ce30f867cb43e))
* resolve GraalVM native image DNS failure in Docker and improve CI reliability ([842eab0](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/842eab05c110b854cde386cb114ba757ef73a7cf))
* resolve read-only mode startup crash and Dockerfile build failure ([#72](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/72)) ([bb3888e](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/bb3888ec3e66dca784398677a261f465fc28e117))
* resolve read-only mode startup crash by disabling admin-ui ([#73](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/73)) ([62737f9](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/62737f95cf2ab716cdd05ef760d1d8341319f514))
* resolve remaining Sonar blockers and minor issues ([b937446](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/b937446a2a5e337d256b58fe450ca8814e4b53bf))
* resolve remaining SonarCloud issues on develop branch ([413e3cc](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/413e3cc4f198ddd830e3ef902738b21ab9b8ed66))
* resolve Sonar code smells and improve test coverage ([3056b1d](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/3056b1d39e63ce611ec6f4ccbc9f4dcd55cb5ac3))
* resolve SonarCloud issues across codebase ([0ecb998](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/0ecb998913759ee82f6ab894ae958ace023a7e26))
* split onchain health into separate liveness and readiness indicators ([abd4df4](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/abd4df4dcefc07cbfeb30cadf5fa585a0b4007bd))
* update integration tests for renamed health indicators ([a75abaa](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/a75abaa15cf883c1ec46aa6c02735dde24cd6c0c))
* use CIP_26 priority in V2 CIP-26 test and update fixtures ([40b8490](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/40b84907215bc59167e4239f379693b14645af40))
* use recursive TreeWalk for root commit in batch mapping resolution ([1cbd787](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/1cbd7878bcc1d4477ce1dee1bfc384769d6f4566))
* use regex patterns for Flyway resource hints in native image ([a61fd98](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/a61fd98c2facfc62e3664184788d908d48ea2ab0))
* use relative imports for conftest in e2e tests ([056d8a8](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/056d8a88ac9f6bbf9d1c8bba808ab4c79bd90bf5))
* use relative imports for conftest in e2e tests ([97c55d2](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/97c55d2a33a4ed04bf22bd4933216b6f8b0598fe))
* V2 API required properties validation and AssetType crash on short units ([#62](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/62)) ([c481778](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/c4817789d7d88518bd5e935644feab22b7d30726))


### Performance Improvements

* add GraalVM native image optimization flags ([1dcc014](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/1dcc01449a1f8c4383adc6d79635907d75021aea))
* batch JGit history resolution for CIP-26 offchain sync ([2605524](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/2605524a962ddb676c9f7eb7fd0fdeeebcad3ee3))


### Documentation

* add Architecture Decision Records for key design choices ([#64](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/64)) ([7a0ba7b](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/7a0ba7b023647998795b248607699b4165c2c975))
* add Docker build and deployment guide to README ([23df9eb](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/23df9eb1fbb69ffd8e8cdb9d0dab4550fe6f45a0))
* add operational endpoints table to README ([8daea64](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/8daea64ad2e54acc231bc49a71e12baeddd397c2))
* comprehensive CLAUDE.md rewrite with CIP-68, ops endpoints, and conventions ([724d200](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/724d2003d9950c98c7a380289858be605a481f19))
* document API_DOCKERFILE env var for native image builds ([f8dc8db](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/f8dc8db615833f8d9268fa9da675c69e482c398b))
* improve README and add Scalar API reference ([#57](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/57)) ([199c557](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/199c5570f74cc58c0796a217c819ea7cb8ccb1e7))
* mark JVM as production variant, native as experimental ([e9f944b](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/e9f944bf951b42b9233625078a83a7daa313392a))

## [1.4.4](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.4.3...v1.4.4) (2026-03-19)


### Bug Fixes

* Build fail ([d06c9df](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/d06c9df4b86f8380c47ba0d6dd99892e03de80a7))
* Build fail ([d06c9df](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/d06c9df4b86f8380c47ba0d6dd99892e03de80a7))

## [1.4.3](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.4.2...v1.4.3) (2026-01-21)


### Bug Fixes

* return only the latest injested token metadata (CIP-68)) ([c14a1fb](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/c14a1fb23a1b7d0aa3f091ea2f30e5cc1daf3972))

## [1.4.2](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.4.1...v1.4.2) (2025-11-06)


### Bug Fixes

* updating to non alping ([c103eda](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/c103eda83ea851087976e9fdc727d52dc4786457))

## [1.4.1](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.4.0...v1.4.1) (2025-11-06)


### Bug Fixes

* fixed docker images FROM because openjdk is now deprecated ([f707393](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/f707393a355dfdf3c1bf6ea5843c7faad0b849a2))

## [1.4.0](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.3.1...v1.4.0) (2025-11-06)


### Features

* attempt to trigger release ([6ce9ad4](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/6ce9ad467a8e67c0dcfa0d316410e91a29a869ef))

## [1.3.1](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.3.0...v1.3.1) (2025-10-16)


### Bug Fixes

* **env varaible value:** use internal Postgres port (5432) for service connection ([bc8d964](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/bc8d964be46654b149611a5a3fc3764d5afc7c75))
* prevent invalid tokens, which are not passing validation from preprod repository from being submitted to the registry. ([d332b88](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/d332b8855e235174adda7c9a830ad8fe413acf36))

## [1.3.0](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.2.1...v1.3.0) (2025-09-24)


### Features

* attempt to trigger release ([5bd14c3](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/5bd14c31416f6d20101f90da91403218d1f75af4))

## [1.2.1](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.2.0...v1.2.1) (2025-09-16)


### Bug Fixes

* externalise environment variables and provide support for preprod token registry. ([#28](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/28)) ([814cfcd](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/814cfcdd743b87aae8f7236cca5b7874c6c09b30))

## [1.2.0](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.1.0...v1.2.0) (2025-06-26)


### Features

* bump minor ([208c5fe](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/208c5fe8072fe6a02cb6778c2bf987bb0cb37789))

## [1.1.0](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.0.2...v1.1.0) (2025-06-26)


### Features

* Add CIP-68 Support for the only Fungible Tokens ([#21](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/21)) ([a457c79](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/a457c798c2b024d01ae56f5ea4b5861bca30f4ab))
* added Health Endpoint returning sync status. ([#16](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/16)) ([c94e91e](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/c94e91ec66eecda17083082afa03a246b1ff6d85))

## [1.0.2](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.0.1...v1.0.2) (2024-02-21)


### Bug Fixes

* quick null check for nullable property ([e48a503](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/e48a50369b7328ad6281a9e65abc8843f4dcac52))

## [1.0.1](https://github.com/cardano-foundation/cf-token-metadata-registry/compare/v1.0.0...v1.0.1) (2024-02-21)


### Bug Fixes

* immediately return empty response for batch request with empty list of subjects ([#12](https://github.com/cardano-foundation/cf-token-metadata-registry/issues/12)) ([1d25b23](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/1d25b238a4671ca6630361b7d3cc1e02eb8eaf6d))

## 1.0.0 (2024-02-15)


### Features

* Implemented verification function ([54d19c9](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/54d19c9719265b47141f325c88c4a3d9d6deb5e5))


### Bug Fixes

* fixed spring configuration ([a53b761](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/a53b761a408eea7bc49da02a1f420dcdd42f785c))
* fixed tests configuration for entity manager ([85a286c](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/85a286cc7034351d929956b049ed56323c49660f))
* removed spring boot plugin for submodule common ([7b8f153](https://github.com/cardano-foundation/cf-token-metadata-registry/commit/7b8f1531dec2eaf646c0075e9a65021a0dddc34a))
