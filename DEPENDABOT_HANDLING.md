# Dependency Update PR Handling Guide

This document describes how maintainers should handle Dependabot pull requests in this repository.

## Overview

Dependabot automatically creates PRs for dependency updates based on the configuration in `.github/dependabot.yml`. These PRs are created weekly on Mondays.

## PR Categories

### 1. Patch/Minor Updates (Auto-merge enabled)
- **Examples**: `numpy 1.24.3 → 1.24.4`, `pytest 7.4.0 → 7.4.1`
- **Action**: Auto-merged if all CI checks pass (Linux, Windows, macOS)
- **Maintainer action**: None required (monitor only)

### 2. Major Updates (Manual review required)
- **Examples**: `numpy 1.x → 2.x`, `tensorflow 2.x → 3.x`
- **Action**: **Not auto-merged** — maintainers must review
- **Maintainer action**: Required (see review checklist below)

### 3. GitHub Actions Updates
- **Examples**: `actions/checkout@v3 → v4`
- **Action**: Auto-merged for patch/minor, manual for major
- **Maintainer action**: Review workflow compatibility

### 4. Docker Base Image Updates
- **Examples**: `python:3.10-slim → python:3.11-slim`
- **Action**: Manual review required
- **Maintainer action**: Test build locally

## Review Checklist for Maintainers

### For ALL Dependabot PRs:
- [ ] CI passes on all platforms (Linux, Windows, macOS)
- [ ] No new security vulnerabilities introduced
- [ ] Changelog reviewed for breaking changes
- [ ] Version constraints still satisfied

### For MAJOR version updates:
- [ ] **Test locally** with the new version
- [ ] Check for **breaking API changes** in release notes
- [ ] Update **any incompatible code** in the codebase
- [ ] Verify **all tests pass** with new version
- [ ] Check **optional dependencies** (macos, cpu, gpu, gui, pipeline, dev)
- [ ] Consider **pinning** to last compatible version if migration is complex

### For GitHub Actions updates:
- [ ] Workflow syntax still valid
- [ ] Required inputs/outputs unchanged
- [ ] No deprecated features used
- [ ] Test workflow runs successfully

## Commands for Local Testing

```bash
# Fetch and test a Dependabot PR locally
git fetch origin pull/PR_NUMBER/head:dependabot-test
git checkout dependabot-test

# Install updated dependencies
pip install -e ".[dev]"

# Run full test suite
pytest tests/ -v

# Run linting
ruff check .
black --check .

# Test GUI (if applicable to BRL-CAD build)
# ./brlcad -g <test_case>
```

## Merging Strategy

| Update Type | Merge Method | When |
|-------------|--------------|------|
| Patch/Minor (auto) | Merge commit | CI passes on all platforms |
| Major (manual) | Squash and merge | After review + testing |
| GitHub Actions | Merge commit | After review |
| Docker | Squash and merge | After build test |

## Communication

- **Tag `@brlcad-maintainers`** for review on major updates
- **Comment on PR** with test results
- **Link related issues** if update fixes a bug
- **Document breaking changes** in release notes

## Emergency Procedures

If a Dependabot update **breaks production**:

1. **Revert** the merge immediately: `git revert MERGE_COMMIT`
2. **Pin** the dependency to last working version in appropriate config
3. **Open issue** to track proper migration
4. **Notify** team on appropriate channel (Slack/Discord/mailing list)

## Configuration Reference

The Dependabot config (`.github/dependabot.yml`) controls:
- **Schedule**: Weekly on Mondays
- **Ecosystems**: pip, github-actions, docker
- **Grouping**: Related packages batched together
- **Auto-merge**: Patch/minor only, not major
- **Reviewers/Assignees**: `@brlcad-maintainers` automatically assigned

To modify: Edit `.github/dependabot.yml` and push to main.

---

*Last updated: $(date)*
*Maintainer: @brlcad-maintainers*