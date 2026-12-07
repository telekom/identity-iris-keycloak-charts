<!--
SPDX-FileCopyrightText: 2025 Deutsche Telekom AG

SPDX-License-Identifier: CC0-1.0    
-->

# [5.3.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/5.2.0...5.3.0) (2026-12-07)


### Features

* reintroduce separate hpa config ([#84](https://github.com/telekom/identity-iris-keycloak-charts/issues/84)) ([62416fb](https://github.com/telekom/identity-iris-keycloak-charts/commit/62416fb5dfe564d008139795f2b06c0b99513ed8))

# [5.2.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/5.1.0...5.2.0) (2026-12-02)


### Features

* upd image version which has a fix for  Java4Shell: CVE-2026-114938) ([c507c26](https://github.com/telekom/identity-iris-keycloak-charts/commit/c507c263e8d9fd89d6e185d307bedbe2323e4860))

# [5.1.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/5.0.0...5.1.0) (2026-11-27)


### Features

* add optional alternative hostname for admin ingress ([329a54f](https://github.com/telekom/identity-iris-keycloak-charts/commit/329a54fdf61c11f3947b4a77cb3ebc64944f80d4))

# [5.0.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/4.0.0...5.0.0) (2026-11-03)


### Bug Fixes

* admin hostname readme ([#81](https://github.com/telekom/identity-iris-keycloak-charts/issues/81)) ([8ee5bef](https://github.com/telekom/identity-iris-keycloak-charts/commit/8ee5befbe33041ff0bd30255dfe6d33cf12cd90d))
* refactor templating from values.yaml ([#82](https://github.com/telekom/identity-iris-keycloak-charts/issues/82)) ([e9b0516](https://github.com/telekom/identity-iris-keycloak-charts/commit/e9b05160a330fda363c8c9e887267fa9e1cd6cc9))


### Features

* add dedicated admin ingress with HAProxy guard ([#79](https://github.com/telekom/identity-iris-keycloak-charts/issues/79)) ([46b0203](https://github.com/telekom/identity-iris-keycloak-charts/commit/46b0203df53903dde8d82b9bdfe67aca6e950022))


### BREAKING CHANGES

* ingress values are restructured and the admin ingress is
enabled by default.
- ingress.{hostname,altHostname,ingressClassName,tls,annotations,paths}
  moved to ingress.default.*
- ingress.adminHostname is replaced by ingress.admin.hostname
- ingress.default.paths is now a Helm-templated string, not a YAML list
- public paths changed to /auth/realms/ (master realm denied); the admin
  console and master realm are no longer served on the public hostname
- KC_HOSTNAME is a full URL ending in /auth when the admin ingress is on

Migration: move ingress.* settings under ingress.default, set
ingress.admin.hostname, then set the master realm frontendUrl as described in
the README ("Admin Ingress Frontend URL").

* fix: use static haproxy config

# [4.0.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/3.2.0...4.0.0) (2026-08-27)


* feat!: use env vars for configuration for cache ([#77](https://github.com/telekom/identity-iris-keycloak-charts/issues/77)) ([6bcd06e](https://github.com/telekom/identity-iris-keycloak-charts/commit/6bcd06e8c5bab8355dea3f85abde4c5d7567b6fc))


### Features

* upgrade iris image to 1.6.0 ([#76](https://github.com/telekom/identity-iris-keycloak-charts/issues/76)) ([8017796](https://github.com/telekom/identity-iris-keycloak-charts/commit/80177960143d16f556ffbe03d10803236140b60f))
* upgrade postgresql to 18.6 ([#75](https://github.com/telekom/identity-iris-keycloak-charts/issues/75)) ([f1c1c78](https://github.com/telekom/identity-iris-keycloak-charts/commit/f1c1c78c113c45a963415c91b4db4c495e7032b3))


### BREAKING CHANGES

* remove the inline `infinispan.nativeConfig` values
configuration. Consumers using custom cache settings must migrate to the
new environment-variable-based configuration or the new custom configuration
field.

# [3.2.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/3.1.1...3.2.0) (2026-07-27)


### Features

* do expose http metrics optional ([#73](https://github.com/telekom/identity-iris-keycloak-charts/issues/73)) ([4a51ed6](https://github.com/telekom/identity-iris-keycloak-charts/commit/4a51ed6f0d6fb2706f598108e631a3dca08ffab8))
* upgrade iris keycloak to 1.5.2 ([#74](https://github.com/telekom/identity-iris-keycloak-charts/issues/74)) ([4cc5908](https://github.com/telekom/identity-iris-keycloak-charts/commit/4cc5908f84099b3e1c1379a52656e4aeadf63b9e))

## [3.1.1](https://github.com/telekom/identity-iris-keycloak-charts/compare/3.1.0...3.1.1) (2026-07-03)


### Bug Fixes

* configure ingress paths from values ([#72](https://github.com/telekom/identity-iris-keycloak-charts/issues/72)) ([b1a427e](https://github.com/telekom/identity-iris-keycloak-charts/commit/b1a427e583e301110af088c9e990fc79d66324de))

# [3.1.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/3.0.0...3.1.0) (2026-07-02)


### Bug Fixes

* optimize metrics ([#69](https://github.com/telekom/identity-iris-keycloak-charts/issues/69)) ([9bf06c6](https://github.com/telekom/identity-iris-keycloak-charts/commit/9bf06c649e37731828291b2fc6ebd8e11dfad00a))


### Features

* **postgres:** upgrade to 17.10 ([#70](https://github.com/telekom/identity-iris-keycloak-charts/issues/70)) ([0faa05f](https://github.com/telekom/identity-iris-keycloak-charts/commit/0faa05f7887b53583f8a6bbd51b6139cfbf6cca4))
* remove ha-proxy ([#71](https://github.com/telekom/identity-iris-keycloak-charts/issues/71)) ([b4f5c3f](https://github.com/telekom/identity-iris-keycloak-charts/commit/b4f5c3f1242382cec388abf4ffaf81cdfa7bed28))

### Note

* The Web UI is not available at the root path / by default. You can either configure a custom redirect rule or access it by appending /auth/ to the domain.

# [3.0.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/2.0.1...3.0.0) (2026-05-12)

### Features

* upgrade iris to 1.5.0 ([#66](https://github.com/telekom/identity-iris-keycloak-charts/issues/66)) ([746f778](https://github.com/telekom/identity-iris-keycloak-charts/commit/746f7782a4b9805990e8b3012aaf0c3466241b6c))
* use condition to generate postgresql resources ([#67](https://github.com/telekom/identity-iris-keycloak-charts/issues/67)) ([a802b6b](https://github.com/telekom/identity-iris-keycloak-charts/commit/a802b6b6cf7a8151ef87f01a7d9e81784cf3056a))


### BREAKING CHANGES

* if you use external database, postgresql.enabled has to
be set to false

## [2.0.1](https://github.com/telekom/identity-iris-keycloak-charts/compare/2.0.0...2.0.1) (2026-04-15)


### Bug Fixes

* upgrade iris keycloak to 1.4.1 ([#64](https://github.com/telekom/identity-iris-keycloak-charts/issues/64)) ([fa9a7d6](https://github.com/telekom/identity-iris-keycloak-charts/commit/fa9a7d6b3b58178fe3f023c38ab27cc20e21b026))

# [2.0.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/1.9.0...2.0.0) (2026-04-09)


### Bug Fixes

* remove helm.sh/chart label from pods ([#61](https://github.com/telekom/identity-iris-keycloak-charts/issues/61)) ([fa72618](https://github.com/telekom/identity-iris-keycloak-charts/commit/fa7261872cdaac96e471078cd46a7c9ddf7d37f8))


### Features

* enable to use custom triggers for keda ([#63](https://github.com/telekom/identity-iris-keycloak-charts/issues/63)) ([fab6689](https://github.com/telekom/identity-iris-keycloak-charts/commit/fab6689d8d6fe5d3dc27953867aba64c83604641))
* upgrade iris-keycloak to 1.4.0 ([#62](https://github.com/telekom/identity-iris-keycloak-charts/issues/62)) ([20ea5f5](https://github.com/telekom/identity-iris-keycloak-charts/commit/20ea5f540e6f70cfe2e6f0ad769a8ca5345c4b44))


### BREAKING CHANGES

* minimally PostgreSQL 13 is required

# [1.9.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/1.8.0...1.9.0) (2026-03-27)


### Features

* improve label selectors ([#59](https://github.com/telekom/identity-iris-keycloak-charts/issues/59)) ([489b283](https://github.com/telekom/identity-iris-keycloak-charts/commit/489b283ec2677c99772c69e4aca75c335620c032))
* migrate keda query to builtin metric ([#57](https://github.com/telekom/identity-iris-keycloak-charts/issues/57)) ([69a800d](https://github.com/telekom/identity-iris-keycloak-charts/commit/69a800d7db88cc1c56a96cabebc2864e80a39278))
* remove support for image < 1.1.2 ([258c97c](https://github.com/telekom/identity-iris-keycloak-charts/commit/258c97cd6360ed0a027b372d80cebd5b2efe1c3c))

# [1.8.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/1.7.0...1.8.0) (2026-03-06)


### Features

* force the Keycloak container to wait during shutdown ([#54](https://github.com/telekom/identity-iris-keycloak-charts/issues/54)) ([645781f](https://github.com/telekom/identity-iris-keycloak-charts/commit/645781f4a2f89456822e81bf9637e3e0828cfef5))
* improve high-availibility ([#55](https://github.com/telekom/identity-iris-keycloak-charts/issues/55)) ([31464cf](https://github.com/telekom/identity-iris-keycloak-charts/commit/31464cf7899488f101e3121b6af1505b837273ea)), closes [hi#availibility](https://github.com/hi/issues/availibility)

# [1.7.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/1.6.0...1.7.0) (2026-02-16)


### Bug Fixes

* added condition for servicemonitor targetLabels ([#49](https://github.com/telekom/identity-iris-keycloak-charts/issues/49)) ([97e0ab0](https://github.com/telekom/identity-iris-keycloak-charts/commit/97e0ab02387eca791923bce26518b2e107953ae8))


### Features

* enable extends keycloak env vars([#50](https://github.com/telekom/identity-iris-keycloak-charts/issues/50)) ([5f462fd](https://github.com/telekom/identity-iris-keycloak-charts/commit/5f462fd33fc54cedbabe0f61adcce2c96f920aee))

# [1.6.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/1.5.0...1.6.0) (2026-01-21)


### Features

* multiple alternative hostnames for ingress ([#48](https://github.com/telekom/identity-iris-keycloak-charts/issues/48)) ([5edb629](https://github.com/telekom/identity-iris-keycloak-charts/commit/5edb629ce6b061aa2320ebb88a942acedb2f2485))

# [1.5.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/1.4.2...1.5.0) (2025-12-11)


### Features

* **template:** add configuration option for revision history limit ([#47](https://github.com/telekom/identity-iris-keycloak-charts/issues/47)) ([d69f139](https://github.com/telekom/identity-iris-keycloak-charts/commit/d69f13907be000a91230b52a8ac0058308dc6c85))
* **template:** remove prometheus annotations ([#46](https://github.com/telekom/identity-iris-keycloak-charts/issues/46)) ([f7a5e93](https://github.com/telekom/identity-iris-keycloak-charts/commit/f7a5e93daffa8e9c8b254b329051bb9ce88b524c))

## [1.4.2](https://github.com/telekom/identity-iris-keycloak-charts/compare/1.4.1...1.4.2) (2025-12-05)


### Bug Fixes

* fix release workflow ([d0324ac](https://github.com/telekom/identity-iris-keycloak-charts/commit/d0324ac2cfd27cca227c69ad5664dfdd8c13c673))

## [1.4.1](https://github.com/telekom/identity-iris-keycloak-charts/compare/1.4.0...1.4.1) (2025-12-05)


### Bug Fixes

* correct indentation of monitor resources ([481fba2](https://github.com/telekom/identity-iris-keycloak-charts/commit/481fba2f08423cd28a0447f3f2578cdfb655cdf3))
* install helm plugin for release workflow ([ad13b9f](https://github.com/telekom/identity-iris-keycloak-charts/commit/ad13b9f213883dc79f66d2afbbd37df960cab289))

# [1.4.0](https://github.com/telekom/identity-iris-keycloak-charts/compare/1.3.1...1.4.0) (2025-11-28)


### Bug Fixes

* handle imagePullSecrets consitently ([#37](https://github.com/telekom/identity-iris-keycloak-charts/issues/37)) ([744a708](https://github.com/telekom/identity-iris-keycloak-charts/commit/744a7080f9f88d1fef8c3600b071a3ebf4ae9286))


### Features

* added metricRelabelings for monitoring resources ([#40](https://github.com/telekom/identity-iris-keycloak-charts/issues/40)) ([f35cf51](https://github.com/telekom/identity-iris-keycloak-charts/commit/f35cf51275d51f6fa4d90a283331548fda8ba4e7))
* support for builtin metrics ([#41](https://github.com/telekom/identity-iris-keycloak-charts/issues/41)) ([880c52b](https://github.com/telekom/identity-iris-keycloak-charts/commit/880c52becb60890ef5e55c771af1f0068cb3e5cb))
* update iris keycloak image to 1.1.3 ([#44](https://github.com/telekom/identity-iris-keycloak-charts/issues/44)) ([483f26f](https://github.com/telekom/identity-iris-keycloak-charts/commit/483f26f5fa9d1c3a7e2f3a0bb2cec86a797a5e6b))
* use postgres image instead of bitnami ([#36](https://github.com/telekom/identity-iris-keycloak-charts/issues/36)) ([cc5daf2](https://github.com/telekom/identity-iris-keycloak-charts/commit/cc5daf276e57b9345e866218880702a1d5ba089b))

## [1.3.1]
### Fixed
- Proper handling and documentation of the ssl mode of the db connection string
- Use release name for KEDA resource

## [1.3.0]
### Changed
- Autoscaling support based on KEDA instead of HPA

## [1.2.12]
### Fixed
- Specified global label values as objects in schemas

## [1.2.11]
### Fixed
- Add `PGPORT` env variable to make it configurable dynamically and check db init container
- Harmonize chart image tags with the corresponding repository of Iris images (from dash-based to dot-based names)

## [1.2.10]
### Fixed
- Make health endpoints routing backward compatible with images version <= 1.1.1

## [1.2.9]
### Fixed
- Fixed ports in probe config
- Updated probe values to be yaml instead of string

## [1.2.8]
### Fixed
- Route health endpoints to Keycloak management port (9000) via haproxy

## [1.2.7]
### Fixed
- Corrected `startup`, `readiness`, and `liveness` probe paths in `values.yaml` to match actual Keycloak health check endpoints.

## [1.2.6]
### Fixed
- Updated `values.yaml` to use a fixed Docker image tag for Keycloak instead of `latest`, improving reproducibility and clarity.

## [1.2.5]
### Refactored
- Replaced deprecated `JDBC_PARAMS` with `KC_DB_URL_PROPERTIES` for Keycloak external database SSL configuration

## [1.2.4]
### Refactored
- Removed platform-specific values files, refactored template configuration

## [1.2.3]
### Fixed
- Resolved issue with `401 Unauthorized` errors when running multiple Keycloak replicas:
    - Added `--cache-stack=kubernetes` to support JGroups-based Infinispan discovery in Kubernetes.

## [1.2.2]
### Changed
- Refactored Ingress TLS configuration to support flexible hostname management:
    - Introduced `ingress.tls.enabled`, `ingress.tls.hosts`, and `ingress.tls.secret` fields in `values.yaml`.
    - Deprecated `ingress.tlsSecret` in favor of `ingress.tls.secret`.
    - Updated templates to reflect new structure for improved flexibility and consistency.

## [1.2.1]
### Changed
- Updated deprecated environment variable `KEYCLOAK_ADMIN` to `KC_BOOTSTRAP_ADMIN_USERNAME`.
- Updated deprecated environment variable `KEYCLOAK_ADMIN_PASSWORD` to `KC_BOOTSTRAP_ADMIN_PASSWORD`.

## [1.2.0]
### Added
- Configuration for **HorizontalPodAutoscaler**.
- Support for **realm import** configuration.
- Generalized cache configuration for better flexibility.
- **Prometheus** support enhancements.
- Added common labels to the **PostgreSQL** template.
- Support for **AVP annotations** in templates.

### Changed
- Cleaned up redundant values in `values.yaml`, improved structure, and added comments.
- Updated **image definition** to reflect new best practices.

### Fixed
- Validated `apiVersion` in rendered templates to prevent compatibility issues.

### Removed
- Removed truststore-related functionality (not relevant for M2M authentication).

## [1.1.0]
### Added
- SecurityContext option to each container's template.

### Changed
- Updated password for PostgreSQL.
- Standardized Infinispan configuration.
- Enhanced Keycloak environment variables for compatibility with version 26.0.8.

### Fixed
- Corrected `check-database` init container image value reference.

### Removed
- Deprecated import of H2M realms (functionality was incomplete and not relevant).
- Removed AWS-specific `storageClassName` from general templates.

## [1.0.0] - Init
