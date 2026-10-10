# Commands Reference

## Global options

All commands accept these flags:

| Flag | Default | Description |
|------|---------|-------------|
| `-c`, `--config <PATH>` | `config.yaml` | Path to the YAML configuration file |
| `--strict` | — | Treat validation warnings as errors |
| `--verbose`, `-v` | — | Enable debug log output |
| `--gcp-logs` | — | Output structured JSON logs for Google Cloud Logging (auto-enabled in Cloud Run) |
| `--log-file <PATH>` | — | Write logs to a file in addition to stdout |
| `--env-file <PATH>` | `.env` | Load environment variables from a `.env` file before reading config |

---

## `dns-sync validate`

Validates the config file and zone YAML files without making any network calls. Checks that:

- All providers are correctly configured
- All zone files parse without errors
- Zone references are consistent
- Zones discovered via `zone_groups` are also validated

```bash
dns-sync validate -c config.yaml
dns-sync validate -c config.yaml --strict   # warnings become errors
```

**Exit codes:**

| Code | Meaning |
|------|---------|
| `0` | Valid |
| `1` | Validation error |

---

## `dns-sync plan`

Reads the current state from all source and target providers, computes the diff, and prints what would change. Makes read-only API calls. Never writes anything.

```bash
dns-sync plan -c config.yaml
dns-sync plan -c config.yaml --wide
dns-sync plan -c config.yaml --output json
dns-sync plan -c config.yaml --exit-code
dns-sync plan -c config.yaml --include-apex-ns
dns-sync plan -c config.yaml --save-plan plan.yaml
dns-sync plan -c config.yaml --zone example.com.
```

**Flags:**

| Flag | Default | Description |
|------|---------|-------------|
| `-z`, `--zone <ZONE>` | — | Only process a single zone (e.g. `example.com.`) — skips all other zones and their providers |
| `-w`, `--wide` | — | Show record values on a second line without truncation |
| `-o`, `--output <FORMAT>` | `color` | Output format: `color` (ANSI), `plain` (no color), `diff` (GitHub diff syntax), `json` |
| `--exit-code` | — | Return exit code 2 when there are pending changes (Terraform-compatible) |
| `--include-apex-ns` | — | Include apex NS records in the diff (excluded by default to prevent registrar conflicts) |
| `--save-plan <PATH>` | — | Save the computed plan to a signed YAML file for later use with `apply --from-plan` |

**Exit codes:**

| Code | Meaning |
|------|---------|
| `0` | Success (no changes, or changes found but `--exit-code` not set) |
| `1` | Error (provider unreachable, config invalid, etc.) |
| `2` | Pending changes exist (only when `--exit-code` is set) |

**`--zone`**

Restricts the plan to a single zone. Useful when you want to test a change to one zone without waiting for pre-flight checks on all other providers.

```bash
dns-sync plan -c config.yaml --zone example.com.
```

The zone name must match exactly as declared in `zones:` or as discovered from `zone_groups:`, including the trailing dot.

**`--save-plan`**

Saves the full plan to a YAML file with an HMAC-SHA256 signature. The signature is keyed with the SHA256 of `config.yaml`, which ties the plan to the exact config version used at plan time.

```bash
dns-sync plan -c config.yaml --save-plan plan.yaml
```

The plan file is human-readable and can be reviewed before applying. See [`apply --from-plan`](#--from-plan) and the [CI/CD Integration](CI-CD-Integration#saved-plan-files-gitops-approval-workflow) guide for the full workflow.

---

## `dns-sync apply`

Reads the current state from all providers, computes the plan, and applies changes to all target providers. Prints the plan and asks for confirmation unless `--yes` is passed.

```bash
dns-sync apply -c config.yaml
dns-sync apply -c config.yaml --yes
dns-sync apply -c config.yaml --yes --max-changes 200
dns-sync apply -c config.yaml --yes --force
dns-sync apply -c config.yaml --from-plan plan.yaml --yes
dns-sync apply -c config.yaml --zone example.com. --yes
```

**Flags:**

| Flag | Default | Description |
|------|---------|-------------|
| `-z`, `--zone <ZONE>` | — | Only apply changes for a single zone — skips all other zones and their providers |
| `-y`, `--yes` | — | Skip interactive confirmation prompt (for CI/CD) |
| `-w`, `--wide` | — | Show record values on a second line without truncation |
| `--max-changes <N>` | `50` | Abort if the plan exceeds N changes — safety guard against runaway syncs |
| `-f`, `--force` | — | Override the `--max-changes` safety limit |
| `--include-apex-ns` | — | Include apex NS records in diff |
| `-o`, `--output <FORMAT>` | `color` | Output format: `color` (ANSI), `plain` (no color), `diff` (GitHub diff syntax), `json` |
| `--from-plan <PATH>` | — | Apply a previously saved plan file instead of re-reading providers |

**Exit codes:**

| Code | Meaning |
|------|---------|
| `0` | All changes applied successfully (or nothing to apply) |
| `1` | One or more changes failed, or apply was aborted |

**`--zone`**

Restricts the apply to a single zone. Pre-flight checks only contact the source and target providers for that zone.

```bash
dns-sync apply -c config.yaml --zone example.com. --yes
```

Cannot be combined with `--from-plan`.

**`--from-plan`**

Applies the changes recorded in a saved plan file without making any `GetZone` calls. Only target providers need to be reachable — the source provider is not contacted.

Before applying, `dns-sync` verifies the plan signature and aborts if:

- The config file has changed since the plan was generated
- Any content in the plan file was modified

```bash
dns-sync apply -c config.yaml --from-plan plan.yaml --yes
```

The `--max-changes` and `--force` flags still apply when using `--from-plan`.

---

## `dns-sync drift`

Detects DNS record drift from desired state without applying changes. Designed for automated, scheduled monitoring — cron jobs, CI pipelines, and alerting workflows. Unlike `plan`, which is verbose and always exits `0`, `drift` exits `1` when divergence is detected, making it suitable as a health check.

All zones declared in `zones:` and all zones discovered via `zone_groups:` are checked.

```bash
# Check all zones for drift
dns-sync drift -c config.yaml

# Ignore TTL-only differences
dns-sync drift -c config.yaml --ignore-ttl

# JSON output for downstream processing
dns-sync drift -c config.yaml --output json

# Silent — only the exit code matters (ideal for cron)
dns-sync drift -c config.yaml --output silent
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--ignore-ttl` | Ignore TTL-only differences when detecting drift |
| `--include-apex-ns` | Include apex NS records in the diff (excluded by default) |
| `-o`, `--output <FORMAT>` | Output format: `color` (default), `plain`, `json`, or `silent` |

**Output formats:**

- `color` / `plain` — one line per zone/target pair: `✓ in sync` or `✗ N change(s) (+creates ~updates -deletes)`
- `json` — array of objects with `zone`, `target`, `drift` (bool), `creates`, `updates`, `deletes`
- `silent` — no stdout; use the exit code only

**JSON output example:**

```json
[
  {
    "zone": "example.com.",
    "target": "cloudflare",
    "drift": true,
    "creates": 0,
    "updates": 2,
    "deletes": 1
  }
]
```

**GitHub Actions example:**

```yaml
- name: Check DNS drift
  run: dns-sync drift -c config.yaml --output json
```

**Notes:**

- `drift` is **read-only** — it never applies changes
- All zones and targets defined in `config.yaml` are checked, including zones discovered via `zone_groups:`
- Use `dns-sync plan` to see the full diff details after drift is detected

**Exit codes:**

| Code | Meaning |
|------|---------|
| `0` | All zones are in sync |
| `1` | Drift detected, or error (provider unreachable, auth failed, etc.) |

---

## `dns-sync diff`

Compares DNS state between two live providers directly — no YAML source needed. Useful for verifying migrations, auditing environments, or checking drift between two accounts.

```bash
# Compare all zones discoverable from the --from provider
dns-sync diff -c config.yaml --from cloudflare --to route53

# Compare a specific zone
dns-sync diff -c config.yaml --from cloudflare --to porkbun --zone example.com.

# JSON output (for CI/scripting)
dns-sync diff -c config.yaml --from cloudflare --to porkbun --output json

# Use exit code 2 when differences exist (Terraform-compatible)
dns-sync diff -c config.yaml --from cloudflare --to porkbun --exit-code
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--from <PROVIDER>` | Source provider to read from (required) |
| `--to <PROVIDER>` | Target provider to compare against (required) |
| `-z`, `--zone <ZONE>` | Compare a single zone — if omitted, discovers all zones from `--from` provider |
| `--include-apex-ns` | Include apex NS records in the diff (excluded by default) |
| `-w`, `--wide` | Show full record values (no truncation) |
| `-o`, `--output <FORMAT>` | Output format: `color` (default, ANSI), `plain` (no color), `diff` (GitHub diff syntax), `json` |
| `--exit-code` | Return exit code `2` when differences exist (compatible with Terraform/CI pipelines) |

**Output:** Same color-coded format as `dns-sync plan` — creates in green, updates in yellow, deletes in red. The diff reads `--from` as the "desired state" and `--to` as the "current state":

- `+` (create) — record exists in `--from` but not in `--to`
- `~` (update) — record differs between providers
- `-` (delete) — record exists in `--to` but not in `--from`

If a zone exists in `--from` but not in `--to`, all records appear as creates.

**Notes:**

- `diff` is **read-only** — it never applies changes
- Both providers must be defined in `config.yaml`
- `--from` and `--to` cannot be the same provider

**Exit codes:**

| Code | Meaning |
|------|---------|
| `0` | Providers are in sync (or `--exit-code` not set) |
| `1` | Error (provider unreachable, auth failed, etc.) |
| `2` | Differences found (only when `--exit-code` is set) |

---

## `dns-sync import`

Reads the current DNS state from a provider and writes it to YAML zone files. Useful for bootstrapping a new config from live data without manual copy-paste.

```bash
# Import all zones from a provider (also updates config.yaml automatically)
dns-sync import -c config.yaml --provider cloudflare --all

# Import a specific zone
dns-sync import -c config.yaml --provider cloudflare --zone example.com.

# Write to a custom directory (default: ./zones)
dns-sync import -c config.yaml --provider cloudflare --all --output ./imported

# Overwrite existing files
dns-sync import -c config.yaml --provider cloudflare --all --force

# Import without updating config.yaml
dns-sync import -c config.yaml --provider cloudflare --all --no-config-update
```

**Flags:**

| Flag | Description |
|------|-------------|
| `-p`, `--provider <NAME>` | Provider name as defined in `config.yaml` (required) |
| `-z`, `--zone <ZONE>` | Import a single named zone (must end with a trailing dot) |
| `-a`, `--all` | Import all zones discoverable from the provider |
| `-o`, `--output <DIR>` | Directory to write zone files to (default: `./zones`) |
| `-f`, `--force` | Overwrite existing zone files |
| `--no-config-update` | Skip automatically updating `config.yaml` with the imported zones |

**Notes:**

- `--zone` and `--all` are mutually exclusive
- Imported files include a comment header identifying the source provider and date (e.g. `# Imported from cloudflare by dns-sync on 2026-04-29`)
- By default, imported zones are automatically appended to `config.yaml` with `source` set to the provider and `targets: []`. Zones already present in the config are skipped
- Use `--no-config-update` if you want to manage the config file manually
- After importing, run `dns-sync validate` to verify the output is valid
- The provider must support `GetZonesAsync` for `--all` to work (all built-in providers do)
- Apex NS records are imported as-is; review them before syncing to another provider

**Exit codes:**

| Code | Meaning |
|------|---------|
| `0` | Import completed successfully |
| `1` | Error (provider unreachable, zone not found, file conflict without `--force`, etc.) |

---

## `dns-sync completions`

Prints a shell completion script for `bash` or `zsh`. It completes subcommands and each subcommand's flags, and falls back to file names after a flag that takes a value.

```bash
# Load for the current session
source <(dns-sync completions bash)
source <(dns-sync completions zsh)

# Keep it: add the matching line to ~/.bashrc or ~/.zshrc
```

The zsh script uses zsh's bash completion compatibility (`bashcompinit`), so flags are completed without descriptions.

**Exit codes:**

| Code | Meaning |
|------|---------|
| `0` | Script printed |
| `1` | Unsupported shell |

