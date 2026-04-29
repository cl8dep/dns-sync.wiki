# Configuration Reference

The main config file (`config.yaml`) defines providers, zones, and zone groups.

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

zone_groups:           # optional — auto-discover zones from a provider
  <group-name>:
    source: <provider-name>
    targets:
      - <provider-name>
    include_pattern: ".*\\.com\\."   # optional regex filter
    exclude_pattern: "staging\\..*"  # optional regex filter
```

## Provider types

For full documentation on each provider — credentials, required permissions, and provider-specific notes — see [Providers](Providers).

Supported types: `yaml`, `cloudflare`, `gcp_cloud_dns`, `porkbun`, `route53`, `godaddy`.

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

## Zone groups

`zone_groups` lets you auto-discover all zones from a provider without listing each one explicitly. Useful when a single provider account holds dozens or hundreds of zones.

```yaml
zone_groups:
  all-cloudflare:
    source: yaml_source
    targets:
      - cloudflare
```

When `dns-sync plan`, `apply`, `drift`, or `validate` runs, the resolver calls `GetZonesAsync` on the source provider and treats every discovered zone as if it were declared under `zones:`.

**Precedence:** Explicit `zones:` entries always win over `zone_groups`. If the same zone name appears in both, the explicit `zones:` entry is used and a warning is shown.

### Regex filtering

Use `include_pattern` and `exclude_pattern` to narrow which discovered zones are included. Both are optional Go-compatible regular expressions matched against the full zone FQDN (e.g. `example.com.`).

```yaml
zone_groups:
  com-only:
    source: yaml_source
    targets:
      - cloudflare
    include_pattern: ".*\\.com\\.$"   # only .com zones
    exclude_pattern: "^staging\\."    # skip staging zones
```

- `include_pattern` — only zones matching this regex are included. If omitted, all discovered zones are candidates.
- `exclude_pattern` — zones matching this regex are excluded. Applied after `include_pattern`.
- Both patterns are case-insensitive.

### Multiple zone groups

You can define multiple groups, each with their own source and targets:

```yaml
zone_groups:
  prd-com:
    source: yaml_prd
    targets:
      - cloudflare_prd
    include_pattern: ".*\\.com\\.$"

  prd-net:
    source: yaml_prd
    targets:
      - cloudflare_prd
    include_pattern: ".*\\.net\\.$"
```

If the same zone appears in two groups, the first group wins (groups are processed in declaration order).

### Validation rules for zone_groups

- `source` must reference a provider defined in `providers:`
- Each entry in `targets` must reference a provider defined in `providers:`
- `source` and `targets` cannot be the same provider
- Readonly providers cannot be used as targets
- At least one of `zones:` or `zone_groups:` must be defined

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
- At least one of `zones:` or `zone_groups:` must be present
- `yaml` provider requires `directory`
- `cloudflare` provider requires `api_token`
- `porkbun` provider requires `api_key` and `secret_key`
- `route53` provider requires `access_key_id` and `secret_access_key` (config or env vars)
- `godaddy` provider requires `api_key` and `secret_key`
- Apex NS records are excluded from diffs by default (use `--include-apex-ns` to override)
