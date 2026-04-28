# CI/CD Integration

## Starter workflow

The repo ships a ready-to-use GitHub Actions workflow at [`examples/dns-sync-gitops.yml`](https://github.com/cl8dep/dns-sync/blob/main/examples/dns-sync-gitops.yml). Copy it to `.github/workflows/dns-sync.yml` in your repo and configure your provider secrets — no other changes needed.

**What it does:**

- On **pull request** to `main` (when `zones/**` or `config.yaml` change): runs `dns-sync plan`, saves a signed plan artifact, and posts the diff as a PR comment. The comment is updated (not duplicated) on every new push to the PR.
- On **merge to `main`**: downloads the saved plan artifact and applies it with `--from-plan`, so exactly what was reviewed gets applied. Falls back to a live `apply` if no artifact is found (e.g. direct push).

**Setup:**

1. Copy `examples/dns-sync-gitops.yml` → `.github/workflows/dns-sync.yml` in your repo
2. Replace the `CF_API_TOKEN` placeholder in both `env:` blocks with your provider's actual secret(s)
3. Add the secret(s) in your repo's **Settings → Secrets and variables → Actions**

**Pinning the action version:**

The starter workflow references the composite action as `uses: cl8dep/dns-sync@vX.Y.Z`. You can also use floating tags to receive updates automatically:

| Reference | Behavior |
|-----------|----------|
| `cl8dep/dns-sync@v0.6.7` | Exact version — never changes |
| `cl8dep/dns-sync@v0.6` | Latest patch in the `0.6` series — updated on every `v0.6.x` release |
| `cl8dep/dns-sync@v0` | Latest release in the `0.x` series — updated on every `v0.x.x` release |

For production DNS automation, pinning to an exact version (`@v0.6.7`) is recommended — unexpected updates to infrastructure tooling can cause unintended changes. Use `@v0.6` if you want to receive bug fixes automatically without manual updates.

**Example PR comment:**

When a PR modifies a zone file, the action posts a comment like this:

---

<!-- dns-sync-plan -->
## DNS Plan — ⚠️ Changes pending — review before merging

<details>
<summary>Full plan output</summary>

```diff
Loading config from config.yaml
✓ Config valid (3 zone(s), 2 provider(s))

Running pre-flight checks...
Checking source 'yaml_source'...
✓ Source provider 'yaml_source' reachable
Fetching example.com. from 'yaml_source'...
Checking target 'route53'...
✓ Target provider 'route53' reachable
Fetching example.com. from 'route53'...

# Zone: example.com. → route53
- mail._domainkey.example.com.                  CNAME      1  (ttl only)
+ mail._domainkey.example.com.                  CNAME   3600  (ttl only)
- smtp._domainkey.example.com.                  CNAME      1  (ttl only)
+ smtp._domainkey.example.com.                  CNAME   3600  (ttl only)
- app.example.com.                              A          1  (ttl only)
+ app.example.com.                              A       3600  (ttl only)
- api.example.com.                              A          1
-   203.0.113.42

# 3 update(s), 1 delete(s)

# Zone: staging.example.com. → route53
# No changes

# Zone: example.org. → cloudflare
# No changes

4 total change(s) — run dns-sync apply to apply.
✓ Plan saved to plan.yaml
```

</details>

---

## GitHub Actions

### Basic: plan on PR, apply on merge

```yaml
# .github/workflows/dns-sync.yml
name: Sync DNS

on:
  push:
    branches: [main]
    paths:
      - zones/**
      - config.yaml
  pull_request:
    paths:
      - zones/**
      - config.yaml

jobs:
  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Download dns-sync
        run: |
          curl -fsSL https://github.com/cl8dep/dns-sync/releases/latest/download/dns-sync-linux-x64 \
            -o /usr/local/bin/dns-sync && chmod +x /usr/local/bin/dns-sync

      - name: Plan
        run: dns-sync plan -c config.yaml --exit-code
        env:
          PORKBUN_API_KEY: ${{ secrets.PORKBUN_API_KEY }}
          PORKBUN_SECRET_KEY: ${{ secrets.PORKBUN_SECRET_KEY }}

  apply:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Download dns-sync
        run: |
          curl -fsSL https://github.com/cl8dep/dns-sync/releases/latest/download/dns-sync-linux-x64 \
            -o /usr/local/bin/dns-sync && chmod +x /usr/local/bin/dns-sync

      - name: Apply
        run: dns-sync apply -c config.yaml --yes
        env:
          PORKBUN_API_KEY: ${{ secrets.PORKBUN_API_KEY }}
          PORKBUN_SECRET_KEY: ${{ secrets.PORKBUN_SECRET_KEY }}
```

### GitOps: post plan as PR comment (Atlantis-style)

```yaml
jobs:
  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Download dns-sync
        run: |
          curl -fsSL https://github.com/cl8dep/dns-sync/releases/latest/download/dns-sync-linux-x64 \
            -o /usr/local/bin/dns-sync && chmod +x /usr/local/bin/dns-sync

      - name: Plan
        id: plan
        run: |
          dns-sync plan -c config.yaml --exit-code --wide 2>&1 | tee plan.txt
          echo "exit_code=${PIPESTATUS[0]}" >> $GITHUB_OUTPUT
        env:
          PORKBUN_API_KEY: ${{ secrets.PORKBUN_API_KEY }}
          PORKBUN_SECRET_KEY: ${{ secrets.PORKBUN_SECRET_KEY }}

      - name: Comment PR
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const plan = fs.readFileSync('plan.txt', 'utf8');
            const exitCode = '${{ steps.plan.outputs.exit_code }}';
            const status = exitCode === '0' ? '✅ No changes' : exitCode === '2' ? '⚠️ Changes pending' : '❌ Error';
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `## DNS Plan — ${status}\n\`\`\`\n${plan}\n\`\`\``
            });
```

The `--exit-code` flag returns `2` when there are pending changes and `0` when everything is in sync.

## Saved plan files (GitOps approval workflow)

`dns-sync` supports a two-phase workflow where the plan is saved as a signed artifact and applied later — without re-reading providers. This closes the gap between what was reviewed and what gets applied.

```bash
# Phase 1 — generate and save the plan
dns-sync plan -c config.yaml --save-plan plan.yaml

# Phase 2 — apply exactly what was planned (skips GetZone, verifies signature)
dns-sync apply -c config.yaml --from-plan plan.yaml --yes
```

### Plan file format

The plan file is human-readable YAML. You can open it to review every intended change before approving:

```yaml
plan:
  version: 1
  created_at: "2024-01-15T10:30:00Z"
  config_hash: "sha256:3a7bd3e2..."   # SHA256 of config.yaml at plan time
  zones:
    - zone: example.com.
      target: cloudflare
      changes:
        - type: create
          name: www.example.com.
          record_type: A
          after:
            ttl: 300
            values: [1.2.3.4]

        - type: update
          name: example.com.
          record_type: MX
          before:
            ttl: 3600
            values: ["10 mail.example.com."]
          after:
            ttl: 300
            values: ["10 mail.example.com."]

        - type: delete
          name: old.example.com.
          record_type: TXT
          before:
            ttl: 3600
            values: ["v=spf1 ~all"]

signature: "sha256:9f86d081..."       # HMAC-SHA256 of the plan block above
```

**Value encoding by record type:**

| Type | Format |
|------|--------|
| A / AAAA | one IP per entry: `[1.2.3.4, 5.6.7.8]` |
| CNAME / NS | target FQDN: `[cname.example.com.]` |
| TXT | raw string per entry: `["v=spf1 ~all"]` |
| MX | `"priority exchange"`: `["10 mail.example.com."]` |
| SRV | `"priority weight port target"`: `["10 20 443 sip.example.com."]` |
| CAA | `"flags tag value"`: `["0 issue letsencrypt.org"]` |

### Signature verification

The `signature` field is an HMAC-SHA256 of the `plan` block, keyed with the SHA256 of your `config.yaml`. `apply --from-plan` rejects the file if:

- **Config changed** — `config.yaml` was modified after the plan was saved (different `config_hash`)
- **Plan tampered** — any field in the `plan` block was edited after saving (signature mismatch)

In both cases the apply aborts before touching any provider.

### GitHub Actions: plan artifact → apply on approval

```yaml
jobs:
  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Download dns-sync
        run: |
          curl -fsSL https://github.com/cl8dep/dns-sync/releases/latest/download/dns-sync-linux-x64 \
            -o /usr/local/bin/dns-sync && chmod +x /usr/local/bin/dns-sync

      - name: Plan and save
        run: dns-sync plan -c config.yaml --save-plan plan.yaml --exit-code
        env:
          CF_API_TOKEN: ${{ secrets.CF_API_TOKEN }}

      - name: Upload plan artifact
        uses: actions/upload-artifact@v4
        with:
          name: dns-plan-${{ github.sha }}
          path: plan.yaml

  apply:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Download dns-sync
        run: |
          curl -fsSL https://github.com/cl8dep/dns-sync/releases/latest/download/dns-sync-linux-x64 \
            -o /usr/local/bin/dns-sync && chmod +x /usr/local/bin/dns-sync

      - name: Download plan artifact
        uses: actions/download-artifact@v4
        with:
          name: dns-plan-${{ github.sha }}

      - name: Apply from saved plan
        run: dns-sync apply -c config.yaml --from-plan plan.yaml --yes
        env:
          CF_API_TOKEN: ${{ secrets.CF_API_TOKEN }}
```

The plan artifact is tied to the exact commit SHA, so the `apply` job always applies what was reviewed on the PR — even if zone files changed on `main` in the meantime.

## GCP Cloud Run Jobs

Run dns-sync as a scheduled Cloud Run Job with auto-detected structured logging:

```bash
gcloud run jobs create dns-sync \
  --image ghcr.io/cl8dep/dns-sync:latest \
  --region us-central1 \
  --set-env-vars CF_API_TOKEN=your-token \
  --args="apply,--config,/config/config.yaml,--yes"
```

The `K_SERVICE` environment variable is automatically set in Cloud Run, which enables JSON structured logging compatible with Google Cloud Logging. Use `--gcp-logs` to force it locally.

## Docker

```bash
docker run --rm \
  -e CF_API_TOKEN=your-token \
  -v $(pwd)/config.yaml:/app/config.yaml \
  -v $(pwd)/zones:/app/zones \
  ghcr.io/cl8dep/dns-sync:latest \
  apply --config /app/config.yaml --yes
```

## Tips for CI/CD

- Always use `--yes` to skip interactive confirmation
- Use `--max-changes 200` if you expect large initial syncs (default safety limit is 50)
- Use `--force` to bypass the limit entirely if needed
- Use `validate` as a separate step before `apply` to catch errors early
- Store API tokens in CI secrets, never in the config file
- Use `--log-file /tmp/dns-sync.log` to capture logs as a CI artifact
- Use `--exit-code` on `plan` to fail CI when there are unapplied changes
