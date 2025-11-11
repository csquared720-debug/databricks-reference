# LibrAIrian Quick Reference Card

## 🤖 What is LibrAIrian?

An AI-powered agent embedded in this repository that automatically helps, reviews, and guides you through Databricks development.

## ⚡ Quick Commands

### In Pull Requests
```
@LibrAIrian, review this change
@LibrAIrian, explain why you flagged [file/line]
@LibrAIrian, suggest a better approach
@LibrAIrian, is this following best practices?
```

### In Issues
```
@LibrAIrian, help me with [topic]
@LibrAIrian, show me an example of [pattern]
@LibrAIrian, where is documentation for [feature]?
@LibrAIrian, generate code for [use case]
```

### In Discussions
```
@LibrAIrian, I need a learning path for [role]
@LibrAIrian, compare [approach A] vs [approach B]
@LibrAIrian, what are best practices for [scenario]?
```

## 📋 Auto-Engagement

LibrAIrian automatically:
- ✅ Welcomes new forks
- ✅ Reviews all pull requests
- ✅ Validates code quality
- ✅ Adds relevant labels
- ✅ Detects deprecated APIs
- ✅ Suggests improvements

## ⚙️ Configuration

Create `.librairian-config.yml` to customize:

```yaml
# Minimal config
auto_engage: true
pr_reviews: auto
quality_enforcement: warn_only

# Full control
pr_reviews: auto | manual | disabled
fork_sync: auto | notify | disabled
quality_enforcement: block | warn_only | disabled
```

## 🎯 What LibrAIrian Knows

- **Databricks:** Architecture, Unity Catalog, clusters
- **PySpark:** DataFrames, UDFs, optimization
- **SQL:** Delta Lake, DML, advanced functions
- **R:** SparkR, sparklyr, distributed computing
- **Power BI:** DirectQuery, DAX, integration
- **DevOps:** GitHub Actions, CI/CD, automation
- **Architecture:** Medallion, lakehouse, data governance

## 🚦 Enforcement Modes

| Mode | Behavior | Use When |
|------|----------|----------|
| `block` | ❌ Prevents merge if issues found | Production, strict compliance |
| `warn_only` | ⚠️ Shows warnings but allows merge | Learning, flexible development |
| `disabled` | 🔕 No quality checks | Personal forks, experiments |

## 📊 Quality Checks

### Python Files
- Black formatting
- Flake8 linting
- Deprecated API detection
- Best practices validation

### SQL Files
- Delta Lake patterns
- Query optimization
- Data quality checks

### Markdown Files
- Markdownlint rules
- Link validation
- Style consistency

## 🏷️ Auto-Applied Labels

PRs automatically get tagged:
- `librairian-reviewed`
- `python`, `sql`, `documentation`
- `pillar-i`, `pillar-ii`, `pillar-iii`, `pillar-iv`

## 🔧 Disable LibrAIrian

Temporarily turn off:

```yaml
# .librairian-config.yml
auto_engage: false
pr_reviews: disabled
fork_sync: disabled
quality_enforcement: disabled
```

## 💡 Tips

1. **Ask specific questions** - LibrAIrian knows the entire repository
2. **Reference files** - Mention specific paths for context
3. **Use code blocks** - Format code for better analysis
4. **Be patient** - First response may take a moment
5. **Iterate** - Ask follow-up questions to refine answers

## 🆘 Common Issues

### LibrAIrian not responding?
- Check GitHub Actions are enabled
- Verify workflow permissions
- Check `.librairian-config.yml` settings

### Too many review comments?
```yaml
quality_enforcement: warn_only
pr_reviews: manual
```

### Want less frequent notifications?
```yaml
notifications:
  fork_welcome: false
  weekly_summary: false
```

## 📚 Learn More

- **Full guide:** `.github/LIBRAIRIAN_SETUP_COMPLETE.md`
- **Agent details:** `.github/LibrAIrian.agent.md`
- **Workflows:** `.github/workflows/README.md`
- **Config template:** `.librairian-config.yml.template`

---

**Questions?** Just ask: `@LibrAIrian, [your question here]`
