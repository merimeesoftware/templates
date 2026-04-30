# Reusable Security & Quality Workflows

This repo contains reusable GitHub Action workflows for security and quality scanning across multiple projects.

## Quick Start

Copy this to your project's `.github/workflows/main.yml`:

```yaml
name: Security & Quality

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

env:
  TEMPLATE_REPO: ${{ vars.TEMPLATE_REPO || 'your-username/templates' }}

jobs:
  semgrep:
    uses: ${{ env.TEMPLATE_REPO }}/.github/workflows/semgrep.yml@main

  dependency-review:
    uses: ${{ env.TEMPLATE_REPO }}/.github/workflows/dependency-review.yml@main

  code-quality:
    uses: ${{ env.TEMPLATE_REPO }}/.github/workflows/code-quality.yml@main

  trivy:
    if: vars.ENABLE_TRIVY == 'true'
    uses: ${{ env.TEMPLATE_REPO }}/.github/workflows/trivy.yml@main

  sonarcloud:
    if: vars.ENABLE_SONARCLOUD == 'true'
    uses: ${{ env.TEMPLATE_REPO }}/.github/workflows/sonarcloud.yml@main
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    with:
      enable_sonarcloud: true
```

## Per-Repo Configuration

### Repository Variables (Settings → Variables → Actions variables)

| Variable | Purpose | Default |
|----------|---------|---------|
| `TEMPLATE_REPO` | Path to this template repo | - |
| `ENABLE_SONARCLOUD` | SonarCloud (gated by 50k line limit) | `false` |
| `ENABLE_TRIVY` | Container scanning | `true` |

### Repository Secrets (Settings → Secrets → Actions secrets)

| Secret | Required For | Notes |
|--------|--------------|-------|
| `SONAR_TOKEN` | SonarCloud | Get from sonarcloud.io |

## Workflow Inputs

### semgrep.yml
| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `checkout_credentials` | boolean | `false` | Persist credentials on checkout |

### sonarcloud.yml
| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `enable_sonarcloud` | boolean | `false` | Master gate |
| `python_version` | string | `'3.11'` | Python version |
| `sonar_project_key` | string | repo name | SonarCloud project key |

### trivy.yml
| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `enable_trivy` | boolean | `true` | Master gate |
| `docker_context` | string | `.` | Build context |
| `docker_file` | string | `Dockerfile` | Dockerfile path |
| `image_tag` | string | `github.sha` | Image tag |

### code-quality.yml
| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `python_version` | string | `'3.11'` | Python version |
| `ruff_args` | string | `.` | Args for ruff |
| `run_tests` | boolean | `true` | Run pytest |

## Line Limit Strategy

Since SonarCloud free tier is 50k lines:

1. **Set `ENABLE_SONARCLOUD=false`** for junk/experimental repos
2. **Set `ENABLE_SONARCLOUD=true`** only for active projects that need quality gates
3. **Exclude large directories** in sonarcloud.yml `args`:
   ```
   -Dsonar.exclusions=**/external/**,**/vendor/**,**/node_modules/**
   ```

## Example: Per-Project Control

### .github/workflows/main.yml (Full Control)

```yaml
name: Security & Quality

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  semgrep:
    uses: your-username/templates/.github/workflows/semgrep.yml@main

  dependency-review:
    uses: your-username/templates/.github/workflows/dependency-review.yml@main

  code-quality:
    uses: your-username/templates/.github/workflows/code-quality.yml@main
    with:
      python_version: '3.12'
      run_tests: false

  # Only enable for select repos via ENABLE_TRIVY variable
  trivy:
    if: vars.ENABLE_TRIVY == 'true'
    uses: your-username/templates/.github/workflows/trivy.yml@main
    with:
      docker_context: .
      docker_file: Dockerfile

  # Only enable for quality-gated repos via ENABLE_SONARCLOUD variable
  sonarcloud:
    if: vars.ENABLE_SONARCLOUD == 'true'
    uses: your-username/templates/.github/workflows/sonarcloud.yml@main
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    with:
      enable_sonarcloud: true
      sonar_project_key: my-important-project
```

## Dependabot

Copy `.github/dependabot.yml` to your repo to auto-update:
- Python packages (weekly)
- GitHub Actions (weekly)
