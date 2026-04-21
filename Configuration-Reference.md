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

### `yaml`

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
3. Well-known gcloud ADC file (`~/.config/gcloud/application_default_credentials.json`)
4. GCE/Cloud Run metadata server — works automatically in Cloud Run, GKE, GCE

**Required IAM roles** on the service account:
- `roles/dns.reader` — for `plan` and `validate`
- `roles/dns.admin` — for `apply`

### `porkbun`

```yaml
providers:
  porkbun:
    type: porkbun
    api_key: "${PORKBUN_API_KEY}"         # API key (required)
    secret_key: "${PORKBUN_SECRET_KEY}"   # secret key (required)
```

Get credentials at [porkbun.com/account/api](https://porkbun.com/account/api). Enable API access per-domain in the domain settings.

## Provider options

### `readonly`

Mark a provider as read-only to prevent it from ever being used as a sync target:

```yaml
providers:
  porkbun:
    type: porkbun
    api_key: "${PORKBUN_API_KEY}"
    secret_key: "${PORKBUN_SECRET_KEY}"
    readonly: true   # can be used as source, never as target
```

A readonly provider can still be used as a **source** — `GetZoneAsync` and `GetZonesAsync` work normally. `ApplyPlanAsync` throws an error. Config validation also rejects readonly providers listed as zone targets.

Useful when you want to read live DNS state from a provider (e.g. for `dns-sync import`) without any risk of accidental writes.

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
    source: yaml_source   # provider name
    targets:
      - cloudflare        # one or more target providers
      - gcp
```

## Multi-instance providers

You can define multiple instances of the same provider type under different names. This lets you manage zones spread across multiple accounts or projects from a single config file.

```yaml
providers:
  cf_org1:
    type: cloudflare
    api_token: "${CF_TOKEN_ORG1}"

  cf_org2:
    type: cloudflare
    api_token: "${CF_TOKEN_ORG2}"

zones:
  example.com.:
    source: yaml_source
    targets:
      - cf_org1          # synced to account 1

  other.com.:
    source: yaml_source
    targets:
      - cf_org2          # synced to account 2
```

### Cross-account sync

You can also read from one account and write to another:

```yaml
zones:
  mirror.example.com.:
    source: cf_org1      # read live DNS from account 1
    targets:
      - cf_org2          # write to account 2
```

This works for any provider type — multiple GCP projects, multiple Porkbun accounts, or any combination across providers.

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

## Validation rules

- Each zone must have exactly one source
- Source and target cannot be the same provider
- All referenced providers must be defined in `providers:`
- Readonly providers cannot be used as zone targets
- `yaml` provider requires `directory`
- `cloudflare` provider requires `api_token`
- `porkbun` provider requires `api_key` and `secret_key`
- Apex NS records are excluded from diffs by default (use `--include-apex-ns` to override)
