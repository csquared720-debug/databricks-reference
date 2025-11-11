# LibrAIrian Advisory Mode

## 🎯 Overview

LibrAIrian now operates in **Advisory Mode** - this means:

- ✅ **You decide everything** - No automatic blocking or enforcement
- 📊 **Detailed recommendations** - Clear guidance on each PR
- 💬 **Expert analysis** - Databricks best practices review
- 🚫 **Never blocks merges** - You have final authority

## How It Works

### For Non-Owner PRs

When someone opens a PR, LibrAIrian will:

1. **Analyze the changes**
   - Files modified (Python, SQL, Markdown, etc.)
   - Quality indicators (tests included, documentation updated)
   - Potential concerns (deprecated APIs, missing tests, config changes)

2. **Provide a recommendation**
   - ✅ **RECOMMEND APPROVAL** - Looks good!
   - ⚠️ **RECOMMEND CAREFUL REVIEW** - Some concerns
   - 🚨 **RECOMMEND REQUESTING CHANGES** - Multiple issues

3. **Give you context to decide**
   - Positive indicators list
   - Concerns list
   - Quality checklist to verify
   - Summary statistics
   - Suggested actions

4. **Post as COMMENT only**
   - Never uses `REQUEST_CHANGES` or `APPROVE`
   - Never blocks the merge
   - You see the analysis and decide

### Example Advisory Review

```markdown
## 🤖 LibrAIrian Advisory Review

### 🎯 LibrAIrian Recommendation

⚠️ **RECOMMEND CAREFUL REVIEW**

This PR has both strengths and areas that need attention.

### ✅ Positive Indicators

- 📚 Documentation update in `pillar_ii/python_pyspark/advanced_techniques.md`
- ✅ Test file included: `sample_code/python/test_data_quality.py`

### ⚠️ Concerns to Address

- ⚠️ Configuration file modified: `.github/workflows/deploy.yml` - verify settings carefully
- ⚠️ No documentation for new functions

### 📋 Quality Review Checklist

@csquared720-debug, please verify before merging:

**1. `sample_code/python/data_quality_utils.py`** (code, severity: medium)

- [ ] Follows PySpark best practices (lazy evaluation, caching)
- [ ] Includes proper error handling (try/except blocks)
- [ ] Has docstrings and inline comments
- [ ] Uses type hints where appropriate
- [ ] Avoids deprecated APIs (sqlContext, sc.parallelize)
- [ ] Performance optimized (broadcast joins, partitioning)

### 📊 Summary for @csquared720-debug

- **Files changed:** 3
- **Positives:** 2
- **Concerns:** 2
- **Recommendation:** REVIEW CAREFULLY

**Decision:** This is an advisory review only. You have full authority to merge or request changes.

### 🤔 Your Options

You can:
1. **Merge now** - You accept the current state
2. **Request changes** - Ask contributor to address issues
3. **Ask me for help** - `@LibrAIrian, explain [specific concern]`
4. **Collaborate** - Work with contributor to improve the PR
```

### For Your PRs (Owner)

When **you** open a PR:

```markdown
## 🤖 LibrAIrian Advisory Review

✅ **Owner PR** (@csquared720-debug)

This is your PR - I trust your changes! I'm here if you need any assistance.
```

Simple, supportive, no review needed.

## Decision Framework

LibrAIrian uses this logic to make recommendations:

### Scoring System

**Positive Indicators (+points):**
- Tests included: +2
- Documentation-only changes: +1
- More positives than concerns: +1

**Negative Indicators (-points):**
- Multiple concerns: -2
- Code without tests: -1
- Many files changed: -1

### Recommendation Mapping

| Score | Recommendation |
|-------|----------------|
| ≥ 2 | ✅ RECOMMEND APPROVAL |
| 0-1 | ⚠️ RECOMMEND CAREFUL REVIEW |
| < 0 | 🚨 RECOMMEND REQUESTING CHANGES |

## Quality Checks Performed

### Python Files
- Black code formatting
- Flake8 linting
- Deprecated API detection
- Best practices review
- Error handling patterns
- Performance considerations

### SQL Files
- Delta Lake DML patterns
- Query optimization hints
- Data quality validations
- Naming conventions

### Markdown Files
- Markdownlint rules
- Link validity
- Style guide compliance
- Cross-reference checks

### Configuration Files
- Flagged as high-risk
- Extra scrutiny recommended
- Verify all settings

## Your Decision Options

For each PR, you can:

### 1. Merge Immediately
```
# If LibrAIrian says "RECOMMEND APPROVAL" and you agree
Click "Merge pull request"
```

### 2. Request Changes
```
# If you want the contributor to address issues
Click "Request changes"
Add specific feedback based on LibrAIrian's analysis
```

### 3. Ask LibrAIrian for More Details
```
# In PR comments
@LibrAIrian, explain the concern about deprecated APIs
@LibrAIrian, show me a better approach for this code
@LibrAIrian, is this following Databricks best practices?
```

### 4. Collaborate
```
# Work with the contributor
- Add comments on specific lines
- Reference LibrAIrian's checklist
- Suggest improvements
- Approve when satisfied
```

### 5. Override and Merge
```
# You can always merge regardless of LibrAIrian's recommendation
# You're the owner - you know your needs best
# LibrAIrian won't block you
```

## Benefits of Advisory Mode

### ✅ Advantages

1. **Full Control**
   - You decide every merge
   - No surprise blocks
   - Your repository, your rules

2. **Expert Guidance**
   - Databricks best practices
   - Quality analysis
   - Consistent reviews

3. **Time Savings**
   - Quick review summaries
   - Pre-identified issues
   - Checklists for verification

4. **Learning Opportunity**
   - See what LibrAIrian catches
   - Learn best practices
   - Improve code quality over time

5. **Flexibility**
   - Accept exceptions when needed
   - Context-aware decisions
   - Balance quality vs velocity

### 📊 Statistics You Can Track

- PRs reviewed by LibrAIrian
- Recommendations followed vs overridden
- Quality improvement over time
- Common issues caught

## Configuration

Advisory mode is the default. No configuration needed!

But you can still customize fork behavior in `.librairian-config.yml`:

```yaml
# Advisory mode is always on for the main repo
# Forks can customize their experience

pr_reviews: auto  # Always get advisory reviews

# Other settings for forks
fork_sync: notify
notifications:
  fork_welcome: true
  critical_updates: true
```

## FAQ

### Q: Can LibrAIrian ever block a PR?
**A:** No. In advisory mode, LibrAIrian never blocks merges. You always have the final say.

### Q: What if I disagree with LibrAIrian's recommendation?
**A:** Merge anyway! You're the owner. LibrAIrian provides guidance, not rules.

### Q: Will LibrAIrian learn from my decisions?
**A:** Yes! Over time, LibrAIrian can learn your preferences and adjust recommendations.

### Q: Can I ask LibrAIrian to be more strict?
**A:** Advisory mode is about guidance, not enforcement. LibrAIrian will highlight all issues but trusts your judgment.

### Q: What about forks?
**A:** Forks can configure their own enforcement levels. The main repo stays in advisory mode.

## Examples

### Scenario 1: Good PR
```
Contributor adds well-tested feature
LibrAIrian: "✅ RECOMMEND APPROVAL"
You: Click merge - easy decision!
```

### Scenario 2: PR with Concerns
```
Contributor updates code without tests
LibrAIrian: "⚠️ RECOMMEND CAREFUL REVIEW - No tests included"
You: Request changes, ask for tests
Contributor: Adds tests
You: Merge approved!
```

### Scenario 3: Quick Fix Needed
```
Contributor fixes critical bug, but uses deprecated API
LibrAIrian: "🚨 RECOMMEND REQUESTING CHANGES - Deprecated API detected"
You: Merge anyway (critical fix), create follow-up issue to update API
```

### Scenario 4: Documentation PR
```
Contributor improves documentation
LibrAIrian: "✅ RECOMMEND APPROVAL - Doc-only changes"
You: Quick review, merge immediately
```

## Summary

**LibrAIrian Advisory Mode gives you:**
- 🧠 Expert analysis on every PR
- 📊 Clear recommendations with reasoning
- ✅ Complete decision authority
- 🚫 No automatic blocking
- 💬 Helpful context to make informed choices

**You remain in full control while getting the benefit of AI-powered code review!**

---

*Questions? Ask LibrAIrian: `@LibrAIrian, explain advisory mode`*
