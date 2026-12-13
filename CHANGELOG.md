# Changelog

## [2.0.0](https://github.com/modelix/modelix.kubernetes/compare/1.7.0...2.0.0) (2026-12-13)


### ⚠ BREAKING CHANGES

* MPS 2024.1 and older are not supported anymore. Workspaces that have such an MPS version configured need to be changed to 2025.1.

### Features

* drop support for MPS 2024.1 ([eaa0f22](https://github.com/modelix/modelix.kubernetes/commit/eaa0f220ad38d8dcfd2996916c7e5db4ec72ce8b))

## [1.7.0](https://github.com/modelix/modelix.kubernetes/compare/1.6.0...1.7.0) (2026-10-16)


### Features

* **helm:** apply the realm configuration to existing Keycloak installations ([1eceb36](https://github.com/modelix/modelix.kubernetes/commit/1eceb3655a97cbe43e9cb1a3125b423fc0d8b79e))
* **helm:** increase the default database size to 20Gi ([94f42ad](https://github.com/modelix/modelix.kubernetes/commit/94f42ade74d01c020895608abe69a25521cc3fea))
* **helm:** sync the Keycloak realm on upgrades, external identity providers, 20Gi database ([9b003de](https://github.com/modelix/modelix.kubernetes/commit/9b003de5163774986c1fa20ca89e27d6b8d0c99a))
