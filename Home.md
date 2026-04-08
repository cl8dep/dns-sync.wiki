# dns-sync

**DNS as code. One binary.**

A fast, self-contained CLI for syncing DNS records across providers — inspired by OctoDNS, built in C# / .NET 10.

Define your DNS zones as YAML files, then let `dns-sync` keep your providers in sync.

```
dns-sync validate --config config.yaml   # Validate config and zone files
dns-sync plan     --config config.yaml   # Preview what would change
dns-sync apply    --config config.yaml   # Apply changes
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
    api_token: ${CLOUDFLARE_API_TOKEN}
    account_id: ${CLOUDFLARE_ACCOUNT_ID}   # optional, recommended

  gcp:
    type: gcp_cloud_dns
    project: my-gcp-project                # optional, inferred from credentials
    credentials_file: /path/to/sa.json     # optional, falls back to ADC

zones:
  example.com.:
    source: zones
    targets:
      - cloudflare
      - gcp
```

```
$ dns-sync plan --config config.yaml

Zone: example.com. → cloudflare
  + api.example.com.                         A      300  1.2.3.4
  ~ _dmarc.example.com.                      TXT   3600
      before: "v=DMARC1; p=none"
      after:  "v=DMARC1; p=quarantine"
  - old.example.com.                         A     3600  5.6.7.8

  2 create(s), 1 update(s), 1 delete(s)
```

---

## Supported providers

| Provider | Read | Write |
|---|---|---|
| `yaml` | ✓ | — |
| `cloudflare` | ✓ | ✓ |
| `gcp_cloud_dns` | ✓ | ✓ |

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
