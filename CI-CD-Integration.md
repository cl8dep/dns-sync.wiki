# CI/CD Integration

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
