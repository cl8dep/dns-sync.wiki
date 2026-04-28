# Editor Setup

dns-sync publishes JSON Schemas for both zone files and the config file. Wiring them up gives you inline validation and autocompletion directly in your editor.

| Schema | File | URL |
|--------|------|-----|
| Zone file | `zones/*.yaml` | `schemas/zone.schema.json` |
| Config file | `config.yaml` | `schemas/config.schema.json` |

---

## Config file schema

Add a modeline at the top of your `config.yaml` for instant validation and autocomplete on provider types, fields, and zone mappings:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/cl8dep/dns-sync/main/schemas/config.schema.json
providers:
  cloudflare:
    type: cloudflare
    api_token: "${CF_API_TOKEN}"
zones:
  example.com.:
    source: yaml_source
    targets:
      - cloudflare
```

**VS Code workspace settings** — apply automatically to all config files:

```json
{
  "yaml.schemas": {
    "https://raw.githubusercontent.com/cl8dep/dns-sync/main/schemas/config.schema.json": "config*.yaml"
  }
}
```

---

## Zone file schema

## VS Code

Install the [YAML extension by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml), then either:

**Option A — per-file comment (recommended)**

Add a modeline comment at the top of each zone file (same approach works for `config.yaml` using the config schema URL above):

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/cl8dep/dns-sync/main/schemas/zone.schema.json

'':
  - type: A
    ttl: 3600
    values: [1.2.3.4]

www:
  type: CNAME
  ttl: 300
  value: example.com.
```

**Option B — workspace settings**

Create or edit `.vscode/settings.json` to apply schemas to all zone and config files automatically:

```json
{
  "yaml.schemas": {
    "https://raw.githubusercontent.com/cl8dep/dns-sync/main/schemas/zone.schema.json": "zones/**/*.yaml",
    "https://raw.githubusercontent.com/cl8dep/dns-sync/main/schemas/config.schema.json": "config*.yaml"
  }
}
```

Adjust the glob patterns to match your file layout.

## JetBrains IDEs (IntelliJ, GoLand, PyCharm, WebStorm, etc.)

1. Open **Settings → Languages & Frameworks → Schemas and DTDs → JSON Schema Mappings**
2. Click **+** to add a new mapping
3. Set **Schema file or URL** to:
   ```
   https://raw.githubusercontent.com/cl8dep/dns-sync/main/schemas/zone.schema.json
   ```
4. Set **Schema version** to **JSON Schema version 7**
5. Under **File path pattern**, add the glob for your zone files (e.g. `zones/*.yaml`)
6. Click **OK**

JetBrains will now validate and autocomplete zone files matching that pattern.

## What the schema covers

| Record type | Validated fields |
|-------------|-----------------|
| A | `type`, `ttl`, `values` / `value` (IPv4) |
| AAAA | `type`, `ttl`, `values` / `value` (IPv6) |
| CNAME | `type`, `ttl`, `value` / `target` (FQDN) |
| MX | `type`, `ttl`, `values[].preference`, `values[].exchange` |
| TXT | `type`, `ttl`, `values` / `value` (string or list) |
| NS | `type`, `ttl`, `values[]` (FQDN list) |
| CAA | `type`, `ttl`, `values[].flags`, `values[].tag`, `values[].value` |
| SRV | `type`, `ttl`, `values[].priority`, `values[].weight`, `values[].port`, `values[].target` |

The schema also validates:
- TTL range (0 – 2,147,483,647)
- CAA tag values (`issue`, `issuewild`, `iodef`)
- MX preference range (0 – 65,535)
- SRV port and priority range (0 – 65,535)
- Required vs optional fields per record type
- Single-record object vs list-of-records at the same subdomain

## Schema URLs

```
https://raw.githubusercontent.com/cl8dep/dns-sync/main/schemas/zone.schema.json
https://raw.githubusercontent.com/cl8dep/dns-sync/main/schemas/config.schema.json
```

Both schemas are versioned with the repository. To pin to a specific release, replace `main` with the tag (e.g. `v0.6.3`).
