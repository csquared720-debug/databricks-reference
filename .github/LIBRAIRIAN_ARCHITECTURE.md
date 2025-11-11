# LibrAIrian System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DATABRICKS-REFERENCE REPOSITORY                   │
│                    (csquared720-debug/databricks-reference)         │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
        ┌───────────────────────┐   ┌───────────────────────┐
        │   FORK EVENT          │   │   PR EVENT            │
        │   User forks repo     │   │   User opens PR       │
        └───────────┬───────────┘   └───────────┬───────────┘
                    │                           │
                    ▼                           ▼
        ┌───────────────────────┐   ┌───────────────────────┐
        │  fork-welcome.yml     │   │  pr-review.yml        │
        │  ✅ Detect fork       │   │  ✅ Check author      │
        │  ✅ Create issue      │   │  ✅ Analyze files     │
        │  ✅ Welcome msg       │   │  ✅ Post review       │
        └───────────────────────┘   └───────────┬───────────┘
                                                │
                                                ▼
                                    ┌───────────────────────┐
                                    │  Is Owner PR?         │
                                    └───────────┬───────────┘
                                                │
                                ┌───────────────┴───────────────┐
                                │                               │
                        YES ◄───┤                               ├───► NO
                                │                               │
                    ┌───────────▼───────────┐       ┌───────────▼───────────┐
                    │  Auto-Approve         │       │  Quality Check        │
                    │  ✅ Trust owner       │       │  ⚙️ Run fork-sync    │
                    │  ✅ Skip checks       │       │  ⚙️ Enforcement       │
                    │  💬 Friendly msg      │       └───────────┬───────────┘
                    └───────────────────────┘                   │
                                                                │
                                            ┌───────────────────┴────────────────┐
                                            │                                    │
                                            ▼                                    ▼
                            ┌───────────────────────┐        ┌──────────────────────┐
                            │  BLOCK Mode           │        │  WARN_ONLY Mode      │
                            │  ❌ REQUEST_CHANGES  │        │  ⚠️ COMMENT          │
                            │  ❌ Fail workflow    │        │  ✅ Pass workflow    │
                            │  🚫 Prevent merge    │        │  ✅ Allow merge      │
                            └───────────────────────┘        └──────────────────────┘


┌─────────────────────────────────────────────────────────────────────┐
│                         DAILY MONITORING                             │
│                    (Runs at 2 AM UTC Daily)                         │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │  fork-sync.yml          │
                    │  🔍 List all forks      │
                    │  🔍 Check for critical  │
                    │     commits             │
                    └─────────────┬───────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
        ┌───────────────────────┐   ┌───────────────────────┐
        │ No Critical Updates   │   │ Critical Updates!     │
        │ ✅ Status: OK         │   │ 🚨 Create issue       │
        │ 💤 Sleep until next   │   │ 📧 Notify forks       │
        │    day                │   │ 📝 List changes       │
        └───────────────────────┘   └───────────────────────┘


┌─────────────────────────────────────────────────────────────────────┐
│                      CONFIGURATION SYSTEM                            │
└─────────────────────────────────────────────────────────────────────┘

    ┌────────────────────────────────────────────────────────────┐
    │  .librairian-config.yml (in fork or main repo)            │
    │                                                            │
    │  auto_engage: true | false                                │
    │  pr_reviews: auto | manual | disabled                     │
    │  fork_sync: auto | notify | disabled                      │
    │  quality_enforcement: block | warn_only | disabled        │
    │                                                            │
    │  review_focus:                                            │
    │    - databricks_best_practices                            │
    │    - pyspark_performance                                  │
    │    - sql_optimization                                     │
    │    - documentation_quality                                │
    └────────────────────────────────────────────────────────────┘
                                  │
                                  │ Controls ▼
                                  │
            ┌─────────────────────┴──────────────────────┐
            │                                            │
            ▼                                            ▼
    ┌──────────────────┐                    ┌──────────────────┐
    │  Workflow        │                    │  Review          │
    │  Behavior        │                    │  Content         │
    │                  │                    │                  │
    │  • When to run   │                    │  • Strictness    │
    │  • What to check │                    │  • Focus areas   │
    │  • How to report │                    │  • Notifications │
    └──────────────────┘                    └──────────────────┘


┌─────────────────────────────────────────────────────────────────────┐
│                        INTERACTION FLOW                              │
└─────────────────────────────────────────────────────────────────────┘

    USER                           LIBRAIRIAN                   GITHUB
     │                                  │                          │
     │──── Forks repo ────────────────► │                          │
     │                                  │──── Creates welcome ───► │
     │ ◄──────────────────────────────  │      issue               │
     │                                  │                          │
     │──── Opens PR ──────────────────► │                          │
     │                                  │──── Analyzes files ─────►│
     │                                  │──── Posts review ───────►│
     │ ◄──────────────────────────────  │                          │
     │     Review comments              │                          │
     │                                  │                          │
     │──── Asks @LibrAIrian ──────────► │                          │
     │                                  │──── Generates answer ───►│
     │ ◄──────────────────────────────  │                          │
     │     Helpful response             │                          │
     │                                  │                          │
     │──── Pushes changes ────────────► │                          │
     │                                  │──── Re-reviews ─────────►│
     │                                  │──── Updates status ─────►│
     │ ◄──────────────────────────────  │                          │
     │     Approval/Changes requested   │                          │


┌─────────────────────────────────────────────────────────────────────┐
│                     FILE STRUCTURE                                   │
└─────────────────────────────────────────────────────────────────────┘

databricks-reference/
├── .github/
│   ├── LibrAIrian.agent.md              # Agent definition & capabilities
│   ├── LIBRAIRIAN_SETUP_COMPLETE.md     # Setup documentation
│   └── workflows/
│       ├── README.md                     # Workflow documentation
│       ├── librairian-fork-welcome.yml  # Fork detection & welcome
│       ├── librairian-pr-review.yml     # PR auto-review
│       └── librairian-fork-sync.yml     # Daily monitoring & enforcement
│
├── .librairian-config.yml.template      # Configuration template
├── LIBRAIRIAN_QUICK_REF.md              # Quick reference card
│
└── [Repository content - Databricks documentation & code]


┌─────────────────────────────────────────────────────────────────────┐
│                        KEY FEATURES                                  │
└─────────────────────────────────────────────────────────────────────┘

┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────┐
│  AUTO-WELCOME        │  │  SMART PR REVIEW     │  │  QUALITY GATES   │
│                      │  │                      │  │                  │
│  ✅ Detect forks    │  │  ✅ Context-aware   │  │  ✅ Block mode   │
│  ✅ Create issue    │  │  ✅ Best practices  │  │  ✅ Warn mode    │
│  ✅ Personalized    │  │  ✅ Auto-label      │  │  ✅ Disabled     │
│  ✅ Guide setup     │  │  ✅ Owner bypass    │  │  ✅ Custom rules │
└──────────────────────┘  └──────────────────────┘  └──────────────────┘

┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────┐
│  FORK MONITORING     │  │  SELF-IMPROVEMENT    │  │  CONFIGURABLE    │
│                      │  │                      │  │                  │
│  ✅ Daily checks    │  │  ✅ Learn patterns  │  │  ✅ Per-fork     │
│  ✅ Critical alerts │  │  ✅ Propose content │  │  ✅ YAML config  │
│  ✅ Sync notices    │  │  ✅ Auto-fix bugs   │  │  ✅ Granular     │
│  ✅ Track diverge   │  │  ✅ Gap detection   │  │  ✅ Override     │
└──────────────────────┘  └──────────────────────┘  └──────────────────┘
```

## Legend

- `✅` = Action completed successfully
- `❌` = Action blocked/failed
- `⚠️` = Warning issued
- `🚨` = Critical alert
- `💬` = Comment posted
- `🔍` = Scanning/checking
- `📧` = Notification sent
- `🚫` = Merge prevented
- `💤` = Idle/waiting
- `⚙️` = Processing

## Workflow Triggers

| Workflow | Trigger | Frequency |
|----------|---------|-----------|
| fork-welcome | `fork` event | On fork creation |
| pr-review | `pull_request` | On PR open/update |
| fork-sync | `schedule` | Daily at 2 AM UTC |
| fork-sync | `workflow_dispatch` | Manual trigger |

## Decision Trees

### PR Review Flow

```
PR Opened → Check Author
             │
             ├─ Is Owner? → YES → Auto-Approve ✅
             │
             └─ Is Owner? → NO → Check Config
                                  │
                                  ├─ pr_reviews=disabled? → YES → Skip ⏭️
                                  │
                                  └─ pr_reviews=auto? → YES → Review
                                                               │
                                                               ├─ Run Quality Checks
                                                               │
                                                               └─ Check Enforcement
                                                                   │
                                                                   ├─ block → ❌ Prevent Merge
                                                                   │
                                                                   └─ warn_only → ⚠️ Allow Merge
```

### Fork Sync Flow

```
Daily 2 AM → Check Last 24h Commits
             │
             ├─ Contains "CRITICAL"? → YES → 🚨 Alert All Forks
             │                               │
             │                               └─ Create Notification Issue
             │
             └─ Contains "CRITICAL"? → NO → 💤 Sleep Until Tomorrow
```
