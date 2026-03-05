# CLAUDE.md - dokku-postgres plugin

## Project Overview

Official Dokku PostgreSQL service plugin. Manages PostgreSQL databases as Docker containers with full lifecycle support (create, link, backup, upgrade, destroy). Written entirely in **Bash**.

- **Version:** 1.47.0 (see `plugin.toml`)
- **Base image:** `postgres:18.2` (defined in `Dockerfile`)
- **License:** See `LICENSE.txt`

## Project Structure

```
├── config                  # Plugin configuration (image, ports, paths, constants)
├── commands                # Main CLI command dispatcher
├── common-functions        # Shared utilities (~1056 lines)
├── functions               # Core service implementation (~336 lines)
├── help-functions          # Help text generation (~320 lines)
├── Dockerfile              # Single-line base image definition
├── plugin.toml             # Plugin metadata (version)
├── Makefile                # Build/test/lint orchestration
├── install                 # Plugin installation hook (pulls images, sets up dirs)
├── pre-delete              # Unlinks services when app is deleted
├── pre-start               # Ensures linked services run before app starts
├── pre-restore             # Ensures linked services run before app restore
├── post-app-clone-setup    # Maintains links when app is cloned
├── post-app-rename-setup   # Updates links when app is renamed
├── subcommands/            # 36 individual command scripts
├── scripts/                # SSL certificate helpers
├── tests/                  # BATS test suite (20 files)
├── bin/generate            # Auto-generates README.md from code
├── docs/                   # Additional documentation
└── .github/workflows/      # CI (ci.yml) and release (tagged-release.yml)
```

## Key Architecture Patterns

### Command Structure
Each subcommand in `subcommands/` follows this pattern:
1. `#!/usr/bin/env bash`
2. Source `config`
3. `set -eo pipefail; [[ $DOKKU_TRACE ]] && set -x`
4. Source `common-functions` and optionally `functions`
5. Define `service-<action>-cmd()` function
6. Call the function with `"$@"`

### Data Storage
Services store data in `$PLUGIN_DATA_ROOT/$SERVICE/` (typically `/var/lib/dokku/services/postgres/$SERVICE/`):
- `ID` - Docker container ID
- `PASSWORD` - Auto-generated 16-byte hex password
- `DATABASE_NAME` - Sanitized DB name
- `IMAGE`, `IMAGE_VERSION` - Container image info
- `LINKS` - One app name per line (tracks linked apps)
- `ENV` - Custom environment variables
- `PORT` - Exposed port (if any)
- `CONFIG_OPTIONS`, `SERVICE_MEMORY`, `SHM_SIZE` - Container options

### Naming Conventions
- **Files:** kebab-case (`backup-auth`, `post-app-clone-setup`)
- **Functions:** snake_case (`service_create`, `service_start`)
- **Env vars:** UPPER_SNAKE_CASE (`POSTGRES_IMAGE`, `PLUGIN_DATA_ROOT`)
- **Service names validated against:** `^[A-Za-z0-9_-]+$`

### Docker Images Used
- `postgres:{version}` - Main database
- `busybox:1.37.0-uclibc` - File operations
- `dokku/ambassador:0.8.2` - Port exposure/forwarding
- `dokku/s3backup:0.18.0` - S3 backup operations
- `dokku/wait:0.9.3` - Health checks/readiness

## Building & Testing

### Prerequisites
- BATS (Bash Automated Testing System)
- ShellCheck (shell linting)
- shfmt (shell formatting)

### Commands
```bash
make setup              # Install CI dependencies
make test               # Run lint + unit tests
make lint               # ShellCheck validation (outputs JUnit XML)
make unit-tests         # Run BATS test suite
make generate           # Regenerate README.md from code
```

### Test Organization
Tests are in `tests/*.bats` (20 files). Key test helpers:
- `tests/setup.sh` - Installs Dokku and registers the plugin
- `tests/test_helper.bash` - Assert functions (assert_success, assert_failure, assert_contains, assert_output)

### CI/CD
- **ci.yml:** Tests on Ubuntu 24.04 against Dokku master and v0.19.0. Validates README generation. Uploads artifacts on failure.
- **tagged-release.yml:** Creates GitHub Release on tag push.
- **Dependabot:** Daily checks for Docker base image and GitHub Actions updates.

### ShellCheck Exclusions
SC1090, SC1091 (non-constant source), SC2034 (unused vars), SC2155 (declare+assign), SC2206, SC2207 (word splitting), SC2220 (invalid flags), SC2230 (which vs command -v)

## Plugin Lifecycle

### Hook Execution Flow
```
install       → Pull images, create dirs, setup sudoers, migrate legacy config
pre-start     → Auto-start linked services before app starts
pre-restore   → Auto-start linked services before app restore
pre-delete    → Remove app from all service LINKS files
post-app-clone-setup  → Copy links to cloned app
post-app-rename-setup → Update links for renamed app
```

### Service Lifecycle
```
create → start → link (to app) → [run] → pause/restart → stop → destroy
```

### Trigger System
The plugin emits plugn triggers at key points:
- `pre-create` / `post-create` / `post-create-complete`
- `pre-delete` / `post-delete`
- `pre-link` / `post-link` / `post-link-complete`
- `pre-unlink` / `post-unlink` / `post-unlink-complete`
- `user-auth-service` (permission checks)

### Property System
Managed via Dokku's `fn-plugin-property-*` functions:
- `initial-network` - Network at creation time
- `post-create-network` - Networks added after creation
- `post-start-network` - Networks added after start

## Custom Features (vs upstream dokku-postgres)

This fork adds **SSL support** via scripts in `scripts/`:
- `create_ssl_certs.sh` - Generates SSL certificates
- `enable_ssl.sh` - Enables SSL in PostgreSQL config
- Certificates stored in `/var/lib/postgresql/certs`
- Enabled automatically during service creation

## Key Environment Variables

| Variable | Purpose |
|----------|---------|
| `POSTGRES_DISABLE_PULL` | Skip Docker image pulls |
| `POSTGRES_IMAGE` | Override default image |
| `POSTGRES_IMAGE_VERSION` | Override default version |
| `POSTGRES_CONFIG_OPTIONS` | Default PostgreSQL config |
| `DOKKU_TRACE` | Enable bash trace (`set -x`) |

## Important Notes

- `update` is a symlink to `install`
- README.md is auto-generated — edit `bin/generate` and `help-functions` instead
- Database names sanitize `-` and `.` to `_`
- `pg_dump -Fc --no-acl --no-owner` for exports; `pg_restore -cO --if-exists` for imports
- Destructive operations require `--force` flag or interactive confirmation
- Linked services block deletion (must unlink first)
