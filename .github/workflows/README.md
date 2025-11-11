# LibrAIrian GitHub Actions Integration

This directory contains GitHub Actions workflows that power **The LibrAIrian** - an AI-powered agent that automatically engages with repository users, reviews code, and enforces quality standards.

## 🤖 Overview

The LibrAIrian is a self-improving AI agent that:

- ✅ Automatically welcomes new forks with personalized guidance
- ✅ Reviews all Pull Requests for Databricks best practices
- ✅ Enforces quality standards on non-owner contributions
- ✅ Monitors forks for divergence and critical updates
- ✅ Blocks or warns about deprecated API usage
- ✅ Auto-labels PRs based on changed files

## 📁 Workflow Files

### 1. `librairian-fork-welcome.yml`

**Trigger:** When repository is forked  
**Purpose:** Create a welcome tracking issue and prepare fork engagement

**What it does:**
- Detects when someone forks the repository
- Creates a tracking issue in the original repo
- Generates a personalized welcome message with quick-start guide
- Activates LibrAIrian in the fork context

**Permissions Required:**
- `issues: write` - Create welcome tracking issues
- `contents: read` - Read repository content

### 2. `librairian-pr-review.yml`

**Trigger:** Pull requests (opened, synchronized, reopened)  
**Purpose:** Automatically review PRs for quality and best practices

**What it does:**
- Analyzes changed files (Python, SQL, Markdown)
- Provides context-aware review comments
- Auto-approves owner PRs
- Applies enforcement based on configuration
- Adds relevant labels to PRs

**Review Categories:**
- 📚 **Documentation:** Style guide compliance, link validity, cross-references
- 💻 **Python/PySpark:** Best practices, error handling, performance optimization
- 🗄️ **SQL:** Delta Lake patterns, query optimization, data quality

**Permissions Required:**
- `contents: read` - Read changed files
- `pull-requests: write` - Post review comments
- `issues: write` - Add labels

**Configuration:**
Create `.librairian-config.yml` to customize behavior:
```yaml
pr_reviews: auto  # auto, manual, disabled
quality_enforcement: warn_only  # block, warn_only, disabled
```

### 3. `librairian-fork-sync.yml`

**Trigger:** Daily schedule (2 AM UTC) or manual dispatch  
**Purpose:** Monitor forks and enforce quality standards

**What it does:**

#### Fork Monitoring:
- Lists all repository forks
- Checks for critical updates in main repo
- Creates notification issues for fork owners
- Tracks divergence from upstream

#### Quality Enforcement:
- Runs on PRs from non-owner contributors
- Checks Python formatting (Black)
- Runs linting (Flake8)
- Validates Markdown formatting
- Detects deprecated Databricks APIs

**Enforcement Modes:**
- `block` - Prevent merge until issues are fixed
- `warn_only` - Show warnings but allow merge
- `disabled` - Skip quality checks

**Permissions Required:**
- `contents: write` - Create sync PRs
- `pull-requests: write` - Post enforcement decisions
- `issues: write` - Create notification issues

**Manual Trigger:**
```bash
# From GitHub UI: Actions -> LibrAIrian Fork Sync -> Run workflow
# Choose enforcement mode: block | warn_only | disabled
```

## ⚙️ Configuration

### Repository Level

Configure LibrAIrian by creating `.librairian-config.yml` in your fork:

```yaml
# Auto-engagement
auto_engage: true

# PR review behavior
pr_reviews: auto  # auto | manual | disabled

# Fork sync notifications
fork_sync: notify  # auto | notify | disabled

# Quality enforcement strictness
quality_enforcement: warn_only  # block | warn_only | disabled

# Review focus areas
review_focus:
  - databricks_best_practices
  - pyspark_performance
  - sql_optimization
  - documentation_quality
  - code_style

# Notifications
notifications:
  fork_welcome: true
  critical_updates: true
  weekly_summary: false

# Learning mode
learning_mode:
  enabled: true
  propose_new_content: true
  auto_fix_minor_issues: true
  suggest_improvements: true
```

### Workflow Secrets

For the original repository (`csquared720-debug/databricks-reference`):

- `GITHUB_TOKEN` - Automatically provided (no setup needed)
- Optional: `PAT_TOKEN` - For advanced fork interactions (creating issues in forks)

## 🚀 How It Works

### For Fork Owners

1. **You fork the repository**
   - `librairian-fork-welcome.yml` triggers
   - Creates tracking issue in original repo
   - LibrAIrian activates in your fork context

2. **You create a PR**
   - `librairian-pr-review.yml` triggers
   - Reviews your changes
   - Posts suggestions and checklist
   - Adds relevant labels

3. **Daily sync check**
   - `librairian-fork-sync.yml` runs at 2 AM UTC
   - Checks for critical updates
   - Notifies you if sync needed

### For Repository Owner

1. **Owner creates PR**
   - Auto-approved by LibrAIrian
   - Quality checks skipped
   - Trusted contributor path

2. **External contributor creates PR**
   - Full review process activated
   - Quality checks enforced
   - Enforcement based on config

## 🛡️ Quality Checks

### Python Files
- **Formatting:** Black code style
- **Linting:** Flake8 with 120 char line limit
- **Best Practices:** PySpark patterns, error handling
- **Deprecated APIs:** Warns about old Databricks APIs

### SQL Files
- **Delta Lake:** MERGE, UPDATE, DELETE patterns
- **Optimization:** Z-ORDER, partitioning hints
- **Data Quality:** Validation patterns

### Markdown Files
- **Formatting:** Markdownlint rules
- **Links:** Validates internal references
- **Style:** Repository conventions

## 🔧 Maintenance

### Adding New Quality Checks

Edit `librairian-fork-sync.yml`:

```yaml
- name: Custom Quality Check
  run: |
    # Your custom validation logic
    echo "Running custom checks..."
```

### Updating Review Templates

Edit the review comment templates in `librairian-pr-review.yml`:

```javascript
const issues = [];
issues.push({
  file: file,
  type: 'custom',
  message: 'Your custom review message'
});
```

### Monitoring Fork Activity

View fork tracking issues:
- Label: `fork-tracking`
- Label: `librairian`

## 📊 Metrics & Insights

Track LibrAIrian's impact:

- **Fork Stats:** Check issues with `fork-tracking` label
- **PR Reviews:** Count PRs with `librairian-reviewed` label
- **Quality Blocks:** PRs with `REQUEST_CHANGES` from LibrAIrian
- **Auto-Fixes:** PRs created by LibrAIrian workflows

## 🐛 Troubleshooting

### LibrAIrian Not Reviewing PRs

**Check:**
1. `.librairian-config.yml` settings
2. Workflow permissions in repository settings
3. GitHub Actions enabled for repository
4. Review workflow logs in Actions tab

### Quality Checks Too Strict

**Solution:**
```yaml
# In .librairian-config.yml
quality_enforcement: warn_only
```

### Disable Auto-Engagement

**Solution:**
```yaml
# In .librairian-config.yml
auto_engage: false
pr_reviews: disabled
fork_sync: disabled
```

## 🤝 Contributing

To improve LibrAIrian workflows:

1. Test changes in a fork first
2. Ensure workflow syntax is valid
3. Update this README with changes
4. Submit PR with clear description

## 📚 Related Documentation

- [LibrAIrian Agent Definition](../LibrAIrian.agent.md)
- [Configuration Template](../../.librairian-config.yml.template)
- [GitHub Actions Docs](https://docs.github.com/en/actions)

---

**Questions?** Ask LibrAIrian by creating an issue with `@LibrAIrian` in the description!
