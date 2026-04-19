# dns-sync

**DNS as code. One binary.**

A fast, self-contained CLI for syncing DNS records across providers — inspired by OctoDNS, built in C# / .NET 10.

Define your DNS zones as YAML files, then let `dns-sync` keep your providers in sync.

```
dns-sync validate --config config.yaml                           # Validate config and zone files
dns-sync plan     --config config.yaml                           # Preview what would change
dns-sync apply    --config config.yaml                           # Apply changes
dns-sync import   --config config.yaml --provider porkbun --all  # Export provider DNS to YAML
```

---

## Pages

| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Installation, first config, first sync |
| [Configuration Reference](Configuration-Reference) | All `config.yaml` options |
| [Zone File Format](Zone-File-Format) | Writing zone YAML files (records, types, examples) |
| [CI/CD Integration](CI-CD-Integration) | GitHub Actions, GitLab CI, Cloud Run |

---

## Quick example

```yaml
# config.yaml
providers:
  zones:
    type: yaml
    directory: ./zones

  cloudflare:
    type: cloudflare
    api_token: ${CF_API_TOKEN}
    account_id: ${CF_ACCOUNT_ID}   # optional, recommended

  gcp:
    type: gcp_cloud_dns
    project: my-gcp-project        # optional, inferred from credentials
    credentials_file: /path/to/sa.json  # optional, falls back to ADC

zones:
  example.com.:
    source: zones
    targets:
      - cloudflare
      - gcp
```

```
$ dns-sync plan -c config.yaml --config-file .env --verbose
[DBG] Auto-detected .env in current directory (2 variable(s) set)
Loading config from config.yaml
✓ Config valid (2 zone(s), 2 provider(s))

Running pre-flight checks...
✓ Source provider 'source' reachable
[DBG] POST https://api.cloudflare.com/client/v4/zones
[DBG] ← 200 (312 bytes)
[INF] Cloudflare API authenticated successfully
✓ Target provider 'cloudflare' reachable

Zone: example.com. → cloudflare
  + example.com.                                  MX      3600
      10 mail.example.com., 20 mail2.example.com.
  + example.com.                                  TXT      600
      "v=spf1 include:_spf.google.com ~all"
  + www.example.com.                              CNAME    3600
      app.example.com.
  + api.example.com.                              A        300
      203.0.113.10, 203.0.113.11
  + _dmarc.example.com.                           TXT      600
      "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com"

  5 create(s)

5 total change(s) — run dns-sync apply to apply.
```

---

## Supported providers

| Provider | Read | Write |
|---|---|---|
| `yaml` | ✓ | ✓ |
| `cloudflare` | ✓ | ✓ |
| `gcp_cloud_dns` | ✓ | ✓ |
| `porkbun` | ✓ | ✓ |

## Supported record types

A, AAAA, CNAME, MX, TXT, NS, CAA, SRV

---

## Install

```bash
brew tap cl8dep/tap
brew install dns-sync
```

Or download a binary from the [releases page](https://github.com/cl8dep/dns-sync/releases).

---

## Source

[github.com/cl8dep/dns-sync](https://github.com/cl8dep/dns-sync) — MIT License
