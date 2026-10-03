# Providers

dns-sync supports multiple DNS provider backends. Each provider can be used as a **source** (read live DNS state) or a **target** (apply changes), depending on how it's wired in `config.yaml`.

For configuration syntax, see [Configuration Reference](Configuration-Reference).

---

## `yaml` — Local YAML files

```yaml
providers:
  yaml_source:
    type: yaml
    directory: ./zones    # path to zone YAML files (required)
```

The YAML provider reads zone data from `.yaml` files on disk. It is **always read-only** — it cannot be used as a sync target. Use it as a source to drive other providers.

Zone files live at `<directory>/<zone-name>.yaml` (e.g. `zones/example.com.yaml`).

See [Zone File Format](Zone-File-Format) for the full schema.

---

## `cloudflare` — Cloudflare DNS

```yaml
providers:
  cloudflare:
    type: cloudflare
    api_token: "${CF_API_TOKEN}"         # Zone:DNS:Edit scoped token (required)
    account_id: "${CF_ACCOUNT_ID}"       # optional — filters zones to this account
```

**Credentials** — Create a scoped API token at [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) with:
- **Zone → DNS → Edit**
- Limit to specific zones if desired

**Notes:**
- `account_id` is optional but recommended when your token has access to multiple accounts — it narrows the zone lookup and avoids ambiguity
- TXT record values are normalized internally (quoted RFC 4408 multi-chunk values like `"chunk1" "chunk2"` are joined before comparison)
- A, AAAA and CNAME records can be proxied with `proxied: true` in the zone file — see [Zone File Format](Zone-File-Format#cloudflare-proxy-proxied)

---

## `gcp_cloud_dns` — Google Cloud DNS

```yaml
providers:
  gcp:
    type: gcp_cloud_dns
    project: my-gcp-project              # optional — inferred from credentials or env
    credentials_file: /path/to/sa.json   # optional — falls back to ADC
    private: false                        # optional — set true to use private zones only
```

**Authentication** (in order of precedence):

0. `GOOGLE_OAUTH_ACCESS_TOKEN` environment variable — a ready OAuth2 access token, used as is and never refreshed. This is how to run from GitHub Actions with Workload Identity Federation and no key file (see [CI/CD Integration](CI-CD-Integration#gcp-cloud-dns-from-github-actions-workload-identity))
1. `credentials_file` — path to a service account JSON key file
2. `GOOGLE_APPLICATION_CREDENTIALS` environment variable
3. Well-known gcloud ADC file (`~/.config/gcloud/application_default_credentials.json`)
4. GCE/Cloud Run metadata server — works automatically in Cloud Run, GKE, GCE

**Required IAM roles** on the service account:
- `roles/dns.reader` — for `plan` and `validate`
- `roles/dns.admin` — for `apply`

**Notes:**
- Set `private: true` to restrict to private (internal) managed zones only
- `project` is inferred from the credentials file or `GOOGLE_CLOUD_PROJECT` env var if omitted

---

## `porkbun` — Porkbun DNS

```yaml
providers:
  porkbun:
    type: porkbun
    api_key: "${PORKBUN_API_KEY}"         # API key (required)
    secret_key: "${PORKBUN_SECRET_KEY}"   # secret key (required)
```

**Credentials** — Get credentials at [porkbun.com/account/api](https://porkbun.com/account/api). Enable API access per-domain in the domain settings (it is off by default).

**Notes:**
- TXT record values returned by the Porkbun API may include escaped semicolons (`\;`) — these are normalized to plain `;` before comparison
- The API does not support bulk record changes; each record is applied individually, so a failure on one record does not block the rest

---

## `route53` — Amazon Route 53

```yaml
providers:
  route53:
    type: route53
    access_key_id: "${AWS_ACCESS_KEY_ID}"             # required (or env var)
    secret_access_key: "${AWS_SECRET_ACCESS_KEY}"     # required (or env var)
    hosted_zone_id: "${R53_ZONE_ID}"                  # optional — skips zone lookup by name
    region: us-east-1                                 # optional — defaults to us-east-1
```

**Authentication** (in order of precedence):

1. `access_key_id` + `secret_access_key` in config
2. `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` environment variables
3. `AWS_SESSION_TOKEN` environment variable — supported for temporary credentials (IAM roles, SSO)

**`hosted_zone_id`** — if set, skips the `ListHostedZonesByName` lookup and uses the zone ID directly. Recommended for production use. Accepts both `Z1234567890ABC` and `/hostedzone/Z1234567890ABC` formats.

**Required IAM permissions:**
- `route53:ListHostedZones` — for zone lookup
- `route53:ListResourceRecordSets` — for `plan` and `import`
- `route53:ChangeResourceRecordSets` — for `apply`

**Notes:**
- Route 53 is a global service — `region` is required by the AWS SDK for request signing but does not affect which zone is accessed
- TXT record values longer than 255 bytes (e.g. DKIM keys) are automatically split into 255-byte chunks as required by RFC 1035
- Each record change is submitted as an individual `ChangeResourceRecordSets` request

---

## `godaddy` — GoDaddy DNS

```yaml
providers:
  godaddy:
    type: godaddy
    api_key: "${GODADDY_API_KEY}"         # API key (required)
    secret_key: "${GODADDY_SECRET_KEY}"   # secret key (required)
```

**Credentials** — Create an API key at [developer.godaddy.com/keys](https://developer.godaddy.com/keys). Use the **Production** environment key for live domains.

**Notes:**
- Authentication uses the `sso-key KEY:SECRET` header scheme
- Rate limit: 60 requests per minute per endpoint
- DNS record changes use `PUT /v1/domains/{domain}/records/{type}/{name}`, which **replaces the entire RRset atomically** — safer and simpler than per-record editing
- API access requires an account with at least one active domain registered with GoDaddy
- OTE (sandbox) environment available at `api.ote-godaddy.com` for testing — use OTE keys from the developer portal

---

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

A readonly provider can still be used as a **source** — `GetZoneAsync` and `GetZonesAsync` work normally. `ApplyPlanAsync` throws an error, and config validation also rejects readonly providers listed as zone targets.

Useful when you want to read live DNS state from a provider (e.g. for `dns-sync import`) without any risk of accidental writes.

---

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
      - cf_org1

  other.com.:
    source: yaml_source
    targets:
      - cf_org2
```

### Cross-account sync

Read from one account and write to another:

```yaml
zones:
  mirror.example.com.:
    source: cf_org1      # read live DNS from account 1
    targets:
      - cf_org2          # write to account 2
```

This works for any provider type — multiple GCP projects, multiple Porkbun accounts, or any combination across providers.

---

## Unsupported providers

Some providers were evaluated and discarded. They are listed here to avoid reopening the same discussion.

| Provider | Reason |
|---|---|
| Bluehost | ¹ No public DNS API |

---

¹ **Bluehost** — Bluehost does not expose a DNS API of any kind. While it runs cPanel internally, shared hosting accounts do not have access to cPanel's UAPI (port 2083 is blocked). The only way to manage DNS is through their web panel, which would require fragile web scraping and violates their Terms of Service. A generic `cpanel` provider (for hosts that do expose cPanel UAPI) is a better long-term solution and may be added in the future.
