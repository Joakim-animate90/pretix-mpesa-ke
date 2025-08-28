# CI/CD Pipeline Setup

This document explains the CI/CD pipeline configuration for the pretix-mpesa package.

## Overview

The CI/CD pipeline consists of several GitHub Actions workflows that automate testing, security scanning, dependency management, and publishing.

## Workflows

### 1. CI Workflow (`.github/workflows/ci.yml`)

**Triggers:**
- Push to `main`, `master`, or `develop` branches
- Pull requests to these branches

**Features:**
- Tests across Python versions 3.8, 3.9, 3.10, 3.11
- Code linting with flake8
- Package building
- Artifact upload for distribution files

### 2. Publish Workflow (`.github/workflows/publish.yml`)

**Triggers:**
- GitHub releases (when published)

**Features:**
- Automatic PyPI publishing using trusted publishing
- No API tokens required (uses OIDC)
- Builds and publishes both wheel and source distributions

### 3. Security Workflow (`.github/workflows/security.yml`)

**Triggers:**
- Push to main branches
- Pull requests
- Weekly schedule (Sundays)

**Features:**
- Dependency vulnerability scanning with `safety`
- Code security analysis with `bandit`
- Security report artifacts

### 4. Dependabot Configuration (`.github/dependabot.yml`)

**Features:**
- Weekly dependency updates for Python packages
- Weekly GitHub Actions updates
- Automatic PR creation for updates

## Setup Instructions

### 1. Repository Setup

1. Push your code to GitHub
2. Ensure the workflows are in `.github/workflows/`
3. The CI will run automatically on pushes and PRs

### 2. PyPI Trusted Publishing Setup

To enable automatic PyPI publishing:

1. Go to [PyPI](https://pypi.org) and log in
2. Navigate to your project settings
3. Go to "Publishing" tab
4. Add a new trusted publisher with:
   - **Owner**: Your GitHub username/organization
   - **Repository name**: `pretix-mpesa-ke`
   - **Workflow name**: `publish.yml`
   - **Environment name**: `release` (optional but recommended)

### 3. GitHub Environment (Optional but Recommended)

1. Go to your repository settings
2. Navigate to "Environments"
3. Create an environment named `release`
4. Add protection rules (e.g., required reviewers)

### 4. Creating Releases

To trigger automatic PyPI publishing:

1. Create a new tag: `git tag v1.0.3`
2. Push the tag: `git push origin v1.0.3`
3. Create a GitHub release from the tag
4. The publish workflow will automatically run

## File Structure

```
.github/
├── workflows/
│   ├── ci.yml              # Continuous Integration
│   ├── publish.yml         # PyPI Publishing
│   └── security.yml        # Security Scanning
├── dependabot.yml          # Dependency Updates
├── PULL_REQUEST_TEMPLATE.md
└── ISSUE_TEMPLATE/
    ├── bug_report.md
    └── feature_request.md
requirements.txt            # Project dependencies
```

## Benefits

- **Automated Testing**: Every change is tested across multiple Python versions
- **Security**: Regular vulnerability and security scans
- **Quality**: Code linting ensures consistent style
- **Automation**: Releases are automatically published to PyPI
- **Maintenance**: Dependencies are kept up-to-date automatically
- **Documentation**: Issue and PR templates guide contributors

## Monitoring

- Check the "Actions" tab in your GitHub repository
- Monitor PyPI for successful publications
- Review Dependabot PRs for dependency updates
- Check security scan results in workflow artifacts
