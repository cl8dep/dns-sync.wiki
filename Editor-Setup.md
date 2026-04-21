# Editor Setup

dns-sync publishes a [JSON Schema](https://github.com/cl8dep/dns-sync/blob/main/schemas/zone.schema.json) for zone files. Wiring it up gives you inline validation and autocompletion for every record type directly in your editor.

## VS Code

Install the [YAML extension by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml), then either:

**Option A — per-file comment (recommended)**

Add a modeline comment at the top of each zone file:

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

Create or edit `.vscode/settings.json` to apply the schema to all zone files automatically:

```json
{
  "yaml.schemas": {
    "https://raw.githubusercontent.com/cl8dep/dns-sync/main/schemas/zone.schema.json": "zones/**/*.yaml"
  }
}
```

Adjust the glob pattern to match your zone file directory.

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

## Schema URL

```
https://raw.githubusercontent.com/cl8dep/dns-sync/main/schemas/zone.schema.json
```

The schema is versioned with the repository. If you need to pin to a specific release, replace `main` with the tag (e.g. `v0.6.0`).
