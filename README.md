# gudron.vikunja_config

Ansible role that **generates Vikunja configuration files** from a single
set of variables:

- `config.yml` — main Vikunja configuration (service, database, auth,
  mailer sections);
- an optional env file with `VIKUNJA_*` variables for the container-based
  installation method.

The role contains **no Vikunja installation logic** — it only renders
files. It is normally invoked from the wrapper role `gudron.vikunja`
before the chosen installation-method role (`gudron.vikunja_app` or
`gudron.vikunja_docker`). The method roles consume the ready-made files
from the output directory (`vikunja_config_dest`) — e.g. by mounting it
into the container or copying the files next to the Vikunja binary.

Supported Vikunja major versions: **1, 2**. Other versions are rejected
by validation.

## Requirements

- Ansible >= 2.14.

## Role variables

### Core

| Variable | Default | Description |
|---|---|---|
| `vikunja_config_version` | `2` | Vikunja major version the configuration is generated for. Integer, one of `1`, `2`. Anything else fails validation. |
| `vikunja_config_dest` | `/opt/vikunja/config` | Output directory for all generated files. Created by the role if missing. Installation-method roles read the generated files from here. |

### Destination directory ownership

| Variable | Default | Description |
|---|---|---|
| `vikunja_config_dest_owner` | `root` | Owner of `vikunja_config_dest`. |
| `vikunja_config_dest_group` | `root` | Group of `vikunja_config_dest`. |
| `vikunja_config_dest_mode` | `'0755'` | Mode of `vikunja_config_dest`. |

### Generated file ownership

| Variable | Default | Description |
|---|---|---|
| `vikunja_config_file_owner` | `root` | Owner of `config.yml` and the env file. |
| `vikunja_config_file_group` | `root` | Group of the generated files. |
| `vikunja_config_file_mode` | `'0600'` | Mode of `config.yml` (may contain secrets). |

### Service settings

| Variable | Default | Description |
|---|---|---|
| `vikunja_config_listen_host` | `0.0.0.0` | Listen address, rendered together with the port as `service.interface`. |
| `vikunja_config_listen_port` | `3456` | Listen port, rendered as `service.interface`. |
| `vikunja_config_public_url` | `''` | Public URL (`service.publicurl`). Must start with `http://` or `https://`. When empty, the key is omitted. |
| `vikunja_config_registration_enabled` | `true` | Open registration (`service.enableregistration`). |
| `vikunja_config_jwt_secret` | `''` | JWT signing secret (`service.jwtsecret`, accepted by all supported versions and auto-migrated to `service.secret` by Vikunja >= 2.3). **Fill from ansible-vault.** When empty, the key is omitted and Vikunja generates a random secret at every startup (sessions are invalidated on restart). |

### Database settings

Rendered as the `database` section with `type: postgres`.

| Variable | Default | Description |
|---|---|---|
| `vikunja_config_database_host` | `localhost` | `database.host`. |
| `vikunja_config_database_port` | `5432` | `database.port`. |
| `vikunja_config_database_name` | `vikunja` | `database.database`. |
| `vikunja_config_database_user` | `vikunja` | `database.user`. |
| `vikunja_config_database_password` | `''` | `database.password`. **Fill from ansible-vault.** When empty, the key is omitted. |
| `vikunja_config_database_ssl_mode` | `disable` | `database.sslmode`. One of `disable`, `prefer`, `require`, `verify-ca`, `verify-full`. |

### Authentication

| Variable | Default | Description |
|---|---|---|
| `vikunja_config_auth_local_enabled` | `true` | Local (username/password) authentication (`auth.local.enabled`). |

### Mailer (SMTP)

The whole `mailer` section is omitted when the mailer is disabled.

| Variable | Default | Description |
|---|---|---|
| `vikunja_config_mailer_enabled` | `false` | Enable the mailer section. |
| `vikunja_config_mailer_host` | `''` | `mailer.host`. Required when the mailer is enabled. |
| `vikunja_config_mailer_port` | `587` | `mailer.port`. |
| `vikunja_config_mailer_username` | `''` | `mailer.username`. |
| `vikunja_config_mailer_password` | `''` | `mailer.password`. **Fill from ansible-vault.** When empty, the key is omitted. |
| `vikunja_config_mailer_from_email` | `''` | `mailer.fromemail`. Required when the mailer is enabled. |

### Escape hatch

| Variable | Default | Description |
|---|---|---|
| `vikunja_config_extra_settings` | `{}` | Arbitrary additional `config.yml` settings as a nested map (e.g. `service.maxitemsperpage`). Deep-merged on top of everything else, so user-supplied values win. |

### Version-dependent defaults

Per-major-version settings (see `vars/main.yml`) are merged under the
explicitly configured values and the extra settings. Currently Vikunja 2
adds `service.jwtttlshort: 600` (short-lived token TTL exists only in
2.x). The presence of a major version in `vars/main.yml` also defines
the set of supported versions.

### Env file for the container installation method

| Variable | Default | Description |
|---|---|---|
| `vikunja_config_env_file_enabled` | `false` | Whether to generate the env file. |
| `vikunja_config_env_file_required` | `false` | Forces env file generation regardless of `vikunja_config_env_file_enabled`. Used by the wrapper role for the docker installation method, where the container receives its configuration through `VIKUNJA_*` environment variables. |
| `vikunja_config_env_file_name` | `vikunja.env` | File name inside `vikunja_config_dest`. |
| `vikunja_config_env_file_mode` | `'0600'` | Mode of the env file (contains secrets). |
| `vikunja_config_env_extra` | `{}` | Extra `KEY=value` entries merged into the env file (e.g. `VIKUNJA_LOG_LEVEL`). |

The env file is derived from the same effective settings as `config.yml`:
nested keys are flattened into `VIKUNJA_*` variables (dots become
underscores, keys are uppercased), e.g. `database.host` →
`VIKUNJA_DATABASE_HOST`, `auth.local.enabled` →
`VIKUNJA_AUTH_LOCAL_ENABLED`. This is the naming scheme Vikunja itself
uses when reading configuration from the environment. Entries are
rendered sorted by key, so output is stable.

## Secrets

Secrets (`vikunja_config_jwt_secret`, `vikunja_config_database_password`,
`vikunja_config_mailer_password`) enter generated files **only via
variables intended to be filled from ansible-vault**. Never put real
secret values into `defaults/`, playbooks or inventory in plain text.
Store them vaulted in `group_vars` (e.g. a `vault_`-prefixed variable
referenced from a plain variable) and run playbooks with
`--ask-vault-pass` or `--vault-password-file`.

Both generated files are rendered with `no_log: true` and mode `0600` so
secrets do not leak into logs, diffs or world-readable files.

## Example playbook

```yaml
---
- name: Configure Vikunja
  hosts: vikunja_servers
  become: true
  vars:
    vikunja_config_version: 2
    vikunja_config_dest: /opt/vikunja/config
    vikunja_config_public_url: https://vikunja.example.com
    vikunja_config_database_host: postgres.internal
    vikunja_config_database_name: vikunja
    vikunja_config_database_user: vikunja
    vikunja_config_database_password: "{{ vault_vikunja_database_password }}"
    vikunja_config_jwt_secret: "{{ vault_vikunja_jwt_secret }}"
    vikunja_config_registration_enabled: false
    vikunja_config_extra_settings:
      service:
        maxitemsperpage: 100
    # Container method only:
    vikunja_config_env_file_enabled: true
    vikunja_config_env_extra:
      VIKUNJA_LOG_LEVEL: info
  roles:
    - role: gudron.vikunja_config
```

In the full ecosystem you normally do **not** call this role directly —
the wrapper role `gudron.vikunja` calls it first, then delegates to the
chosen installation-method role (`gudron.vikunja_app` or
`gudron.vikunja_docker`), which consumes the files from
`vikunja_config_dest`:

- `config.yml` — copied next to the Vikunja binary or bind-mounted into
  the container;
- `vikunja.env` — passed to the container runtime as `--env-file`.

## Testing

The role ships with a `molecule/default` scenario (Docker driver):

```bash
molecule converge      # apply the role to a test container
molecule idempotence   # verify a second run reports no changes
molecule verify        # assert file presence, modes and content
molecule destroy
```

## License

MIT
