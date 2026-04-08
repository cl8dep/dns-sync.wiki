# Configuration Reference

The main config file (`config.yaml`) defines providers and zones.

## Top-level structure

```yaml
providers:
  <provider-name>:
    type: <provider-type>
    # ...provider-specific options

zones:
  <zone-name>.:
    source: <provider-name>
    targets:
      - <provider-name>
```

## Provider types

### `yaml` (source only)

```yaml
providers:
  yaml_source:
    type: yaml
    directory: ./zones    # path to zone YAML files (required)
```

### `cloudflare`

```yaml
providers:
  cloudflare:
    type: cloudflare
    api_token: "${CF_API_TOKEN}"         # Zone:DNS:Edit scoped token (required)
    account_id: "${CF_ACCOUNT_ID}"       # optional — filters zones to this account
```

Create a scoped API token at [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) with:
- **Zone → DNS → Edit**
- Limit to specific zones if desired

### `gcp_cloud_dns`

```yaml
providers:
  gcp:
    type: gcp_cloud_dns
    project: my-gcp-project              # optional — inferred from credentials or env
    credentials_file: /path/to/sa.json   # optional — falls back to ADC
    private: false                        # optional — set true to use private zones only
```

**Authentication** (in order of precedence):

1. `credentials_file` — path to a service account JSON key file
2. `GOOGLE_APPLICATION_CREDENTIALS` environment variable — path to service account JSON
3. `GOOGLE_CLOUD_PROJECT` / `GCLOUD_PROJECT` / `GCP_PROJECT` — project ID only (uses metadata server for token)
4. Application Default Credentials (ADC) via GCP metadata server — works automatically in Cloud Run, GKE, GCE

**Required IAM roles** on the service account:
- `roles/dns.reader` — for `plan` and `validate`
- `roles/dns.admin` — for `apply`

## Environment variable interpolation

All `${VAR}` references are replaced at runtime from environment variables.

```yaml
api_token: "${CF_API_TOKEN}"
```

Throws an error at startup if the variable is not set. Never put secrets directly in config files.

## Zone configuration

```yaml
zones:
  example.com.:           # must end with a trailing dot
    source: yaml_source   # provider name (must be type: yaml for Phase 1)
    targets:
      - cloudflare        # one or more target providers
```

## .env file support

dns-sync can load environment variables from a `.env` file before reading the config:

```bash
# Explicit path
dns-sync plan --config config.yaml --env-file .env.production

# Auto-detected: looks for .env in the current directory (silent if not found)
dns-sync plan --config config.yaml
```

`.env` file format:

```bash
# Comments are ignored
CF_API_TOKEN=abc123
CF_ACCOUNT_ID="my-account-id"
export GCP_PROJECT=my-project    # export prefix is stripped
```

- Existing environment variables are **never overridden** (shell env takes precedence)
- Supports single/double quoted values, inline comments, and `export` prefix
- Logged at startup: explicit load at INFO level, auto-detection at DEBUG level (`--verbose`)

## Validation rules

- Each zone must have exactly one source
- Source and target cannot be the same provider
- All referenced providers must be defined in `providers:`
- `yaml` provider requires `directory`
- `cloudflare` provider requires `api_token`
