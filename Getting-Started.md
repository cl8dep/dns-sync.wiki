# Getting Started

## Prerequisites

No runtime required. Just download the binary.

## 1. Install

**macOS — Homebrew (recommended)**

```bash
brew tap cl8dep/tap
brew install dns-sync
```

**macOS — manual download**

```bash
# Apple Silicon
curl -L https://github.com/cl8dep/dns-sync/releases/latest/download/dns-sync-darwin-arm64 \
  -o /usr/local/bin/dns-sync && chmod +x /usr/local/bin/dns-sync

# Intel
curl -L https://github.com/cl8dep/dns-sync/releases/latest/download/dns-sync-darwin-x64 \
  -o /usr/local/bin/dns-sync && chmod +x /usr/local/bin/dns-sync
```

**Linux x64**

```bash
curl -L https://github.com/cl8dep/dns-sync/releases/latest/download/dns-sync-linux-x64 \
  -o /usr/local/bin/dns-sync && chmod +x /usr/local/bin/dns-sync
```

Verify:

```bash
dns-sync --version
```

## 2. Create your config

```bash
cp config.example.yaml config.yaml
```

Edit `config.yaml` and set your provider credentials via environment variables:

```bash
export CF_API_TOKEN=your_cloudflare_zone_dns_edit_token
```

## 3. Write your first zone file

Create `zones/example.com.yaml`:

```yaml
'':
  - type: A
    ttl: 3600
    values:
      - 203.0.113.1

www:
  type: CNAME
  ttl: 300
  value: example.com.

_dmarc:
  type: TXT
  ttl: 3600
  value: "v=DMARC1; p=reject; rua=mailto:dmarc@example.com"
```

## 4. Validate

```bash
dns-sync validate --config config.yaml
```

## 5. Preview changes

```bash
dns-sync plan --config config.yaml
```

## 6. Apply

```bash
dns-sync apply --config config.yaml
```

Type `y` to confirm, or use `--yes` for CI/CD.

---

## Command reference

### Global options (all commands)

| Flag | Description |
|------|-------------|
| `--config <PATH>` | Path to config file (default: `config.yaml`) |
| `--strict` | Treat validation warnings as errors |
| `--verbose` | Enable debug log output |
| `--no-color` | Disable ANSI colors (also via `NO_COLOR` env var) |
| `--gcp-logs` | Structured JSON logs for Google Cloud Logging |
| `--log-file <PATH>` | Write logs to a file |
| `--env-file <PATH>` | Load a `.env` file (default: auto-detects `.env` in current directory) |

### `dns-sync validate`

Validates config structure and zone YAML files without making any network calls.

```bash
dns-sync validate --config config.yaml
dns-sync validate --config config.yaml --strict   # warnings become errors
```

### `dns-sync plan`

Shows what changes would be applied. Makes read-only API calls. Never writes anything.

```bash
dns-sync plan --config config.yaml
dns-sync plan --config config.yaml --wide               # show full values on a second line
dns-sync plan --config config.yaml --output json        # machine-readable output
dns-sync plan --config config.yaml --exit-code          # exits 2 if there are pending changes
dns-sync plan --config config.yaml --include-apex-ns    # include apex NS records in diff
dns-sync plan --config config.yaml --save-plan plan.yaml  # save signed plan for later apply
```

| Flag | Description |
|------|-------------|
| `--wide` | Show record values on a second line without truncation |
| `--output <FORMAT>` | `text` (default) or `json` |
| `--exit-code` | Return exit code 2 when there are pending changes (Terraform-compatible) |
| `--include-apex-ns` | Include apex NS records in the diff (excluded by default to prevent registrar conflicts) |
| `--save-plan <PATH>` | Save the computed plan to a signed YAML file for use with `apply --from-plan` |

When `--save-plan` is used, the output file contains the full list of intended changes plus an HMAC-SHA256 signature. The signature ties the plan to the exact version of `config.yaml` used at plan time. See [CI/CD Integration](CI-CD-Integration#saved-plan-files-gitops-approval-workflow) for the full GitOps workflow.

### `dns-sync apply`

Applies the plan to all target providers. Asks for confirmation unless `--yes` is passed.

```bash
dns-sync apply --config config.yaml
dns-sync apply --config config.yaml --yes                  # skip confirmation (CI/CD)
dns-sync apply --config config.yaml --wide                 # show full values in plan summary
dns-sync apply --config config.yaml --max-changes 200      # raise safety limit
dns-sync apply --config config.yaml --force                # bypass --max-changes limit
dns-sync apply --config config.yaml --from-plan plan.yaml --yes  # apply a saved plan
```

| Flag | Default | Description |
|------|---------|-------------|
| `--yes`, `-y` | — | Skip interactive confirmation |
| `--wide` | — | Show record values on a second line without truncation |
| `--max-changes <N>` | `50` | Abort if plan exceeds N changes |
| `--force` | — | Override `--max-changes` safety limit |
| `--include-apex-ns` | — | Include apex NS records in diff |
| `--exit-code` | — | Return exit code 2 if there were pending changes |
| `--output <FORMAT>` | `text` | `text` or `json` |
| `--from-plan <PATH>` | — | Apply a saved plan file instead of re-reading providers |

When `--from-plan` is used, `dns-sync` skips `GetZone` calls entirely and applies exactly the changes recorded in the plan file. The signature is verified before any changes are made — if the config has changed or the file was modified, the apply aborts. Only target providers (not the source) need to be reachable.

### `dns-sync import`

Exports the current DNS state from a provider into YAML zone files. Useful for bootstrapping a new config from live data.

```bash
# Import all zones from a provider
dns-sync import --config config.yaml --provider porkbun --all

# Import a specific zone
dns-sync import --config config.yaml --provider porkbun --zone example.com.

# Write to a custom directory (default: ./zones)
dns-sync import --config config.yaml --provider porkbun --all --output ./imported

# Overwrite existing files
dns-sync import --config config.yaml --provider porkbun --all --force
```

| Flag | Description |
|------|-------------|
| `--provider <NAME>` | Provider name from config to import from (required) |
| `--zone <ZONE>` | Import a single zone |
| `--all` | Import all zones from the provider |
| `--output <DIR>` | Output directory for zone files (default: `./zones`) |
| `--force` | Overwrite existing zone files |

Imported files include a comment header with the timestamp and source provider. After importing, run `dns-sync validate` to verify the zone files are valid.

---

Next: [Configuration Reference](Configuration-Reference)
