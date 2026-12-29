# caddy-proxy-manager

## 4.0.5

### Patch Changes

- caddy-proxy-manager 4.0.5 raises the minimum versions of chalk to 6.0.1, commander to 15.1.0 and js-yaml to 4.3.3, with no API changes.

## 4.0.4

### Patch Changes

- Update maintenance dependencies and migrate npm publishing to trusted publishing.

## 4.0.2

### Patch Changes

- Update runtime dependency: js-yaml 4.3.1 → 4.3.2.

## 4.0.1

### Patch Changes

- Update runtime dependencies: chalk 5 → 6, js-yaml 4.2 → 4.3, ora 9.4.0 → 9.4.1.

## 4.0.0

### Major Changes

- Raise minimum Node.js to 22.12 (required by commander 15).

  Runtime dependency upgrades: commander 11 -> 15, ora 7 -> 9, shelljs 0.8 -> 0.10,
  js-yaml 4.2. Dev tooling: eslint 10, jest 30, commitlint 21, lint-staged 17.
  Add a tag-triggered GitHub Actions workflow that publishes to npm with provenance.

## 3.0.0

### Major Changes

- Initial v2.0.0 release of caddy-proxy-manager CLI tool for managing local reverse proxies using Caddy.

  Features:
  - Add and remove proxy configurations
  - SSL certificate management with mkcert
  - Server management (start/stop/status)
  - Log viewing and management
  - Backup and restore configurations
  - Bulk operations
  - Shell completion support
  - macOS and Linux support

## 2.0.0

### Major Changes

- 8aefe42: Initial v1.0.0 release of caddy-proxy-manager CLI tool for managing local reverse proxies using Caddy.
