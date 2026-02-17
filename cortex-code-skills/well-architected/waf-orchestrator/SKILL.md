---
name: waf-orchestrator
description: >
  Run a Snowflake Well-Architected Framework (WAF) engagement end-to-end.
  Use when users ask for: well-architected review, WAF assessment, best practices review,
  architecture assessment, health check, posture review, pillar review (security, reliability,
  performance, cost, operational excellence). Triggers: WAF, well architected, posture review,
  best practices assessment, architecture review.
---
# Snowflake Well-Architected Framework (WAF) Orchestrator
This skill runs a structured WAF engagement by:
1) selecting the target customer account,
2) scoping the engagement,
3) routing to pillar skills,
4) consolidating findings into a customer-ready output,
5) mapping items to automation candidates (PHC / Blueprints) when applicable.

## When to Use / Load
Use this skill when the user wants a WAF engagement, pillar assessment, or best-practices posture review.
Do NOT use for:
- single SQL tuning requests
- unrelated Snowflake feature Q&A

## Assessment Approach: Hybrid Model
Each pillar uses a **hybrid assessment approach**:

1. **Automated Data Collection** (SNOWHOUSE/ACCOUNT_USAGE)
   - Run queries first to gather objective telemetry
   - Covers: user counts, MFA status, policy counts, warehouse config, feature adoption
   
2. **Targeted Discovery Questions** (User Input)
   - Ask ONLY about items not available in telemetry
   - Covers: Private Link, CMK, DR drills, SLOs, process maturity

3. **Combined Assessment**
   - Findings are marked with data source for transparency:
     - 🔹 **[Automated]** - Backed by telemetry data
     - 🔸 **[Self-Reported]** - Based on user answers
     - ⚪ **[Not Assessed]** - Data unavailable, not asked

## Workflow

### Step 0: Select Target Account (MANDATORY)
Ask the user:
Which customer account should we assess?
Provide one of the following:
  • Account locator (e.g., FGB67992)
  • Account name
  • "current" to assess the currently connected account

**STOP** until user responds.

Once provided, resolve the account to ACCOUNT_ID and DEPLOYMENT:
```sql
-- For cross-account assessment via SNOWHOUSE:
SELECT ID as ACCOUNT_ID, DEPLOYMENT, NAME as ACCOUNT_LOCATOR
FROM SNOWHOUSE.PRODUCT.ALL_LIVE_ACCOUNTS
WHERE NAME = '<locator>' OR ID = <id>
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.ALL_LIVE_ACCOUNTS)
```

If "current" is selected, assessments will use SNOWFLAKE.ACCOUNT_USAGE views.
If a customer account is specified, assessments will use SNOWHOUSE cross-account tables.

Store the resolved account context for all pillar skills.

### Step 1: Capture scope (MANDATORY)
Ask the user:
What is the scope of the WAF engagement?
	1. Entire Snowflake account / platform posture
	2. Specific workload (e.g., ingestion, analytics, ML/GenAI, data sharing)
	3. Single pillar deep dive
Please select (1-3) and briefly describe the workload (if #2).

**STOP** until user responds.

### Step 2: Capture goals + constraints (MANDATORY)
Ask the user:
What are the top goals and constraints?
Goals (pick up to 3):
	• Reduce risk / improve security posture
	• Improve reliability / DR / recovery
	• Improve performance / concurrency
	• Reduce cost / improve FinOps
	• Improve operability (monitoring, incident response)
Constraints:
	• Regulated data? (Yes/No)
	• Multi-cloud / cross-region needs? (Yes/No)
	• Timeline: (weeks/months)

**STOP** until user responds.

### Step 3: Select pillars (MANDATORY)
Ask the user:
Which pillar(s) should we run?
	1. Security & Governance
	2. Reliability
	3. Performance Optimization
	4. Cost Optimization & FinOps
	5. Operational Excellence
Please select (1-5).

**STOP** until user responds.

### Step 4: Route to pillar skills (Intent Table)
Use a single routing table (keep routing logic centralized).
| Pillar | Load Skill Directory |
|---|---|
| 1 | well-architected/waf-security-governance |
| 2 | well-architected/waf-reliability |
| 3 | well-architected/waf-performance |
| 4 | well-architected/waf-cost-optimization |
| 5 | well-architected/waf-operational-excellence |

For each selected pillar:
1) **Load** the pillar skill.
2) Provide the shared context (see "Context Schema" below).
3) Run the pillar workflow and collect outputs.

### Step 5: Consolidate findings (MANDATORY)
Combine pillar outputs into:
- Executive summary (what matters + why)
- Key risks (top 3-5)
- Quick wins (1-2 week items)
- Strategic improvements (30-90 day items)
- Suggested next steps and owners (SE/TAM/PS/Partner)

### Step 6: Automation mapping (Optional)
If the user asks, or if findings are repetitive/measurable:
- Flag items suitable for ongoing automated monitoring
- Flag items suitable for standardized defaults/accelerators
- **INTERNAL ONLY:** Map to PHC (Proactive Health Check) and Blueprint candidates

### Step 7: Present final deliverable (MANDATORY CHECKPOINT)
Present the final report in this structure:
1) Scope + goals
2) Pillar summaries (R/Y/G)
3) Prioritized backlog (Now / Next / Later)
4) Automation opportunities (use "Automation Opportunities" for customer output, "PHC/Blueprints" for internal only)
5) Proposed engagement plan (who does what)

**IMPORTANT:** When generating customer-ready output, do NOT reference "PHC" or "Proactive Health Check" - use "Automation Opportunities" instead. PHC references are internal-only.

**STOP** and ask:
Do you want this formatted as:
	1. Customer-ready summary
	2. Internal delivery plan (RACI)
	3. Both
Please select (1-3).

## Stopping Points
- After Step 1 scope selection
- After Step 2 goals/constraints
- After Step 3 pillar selection
- After Step 7 final deliverable (format confirmation)

## Context Schema (Orchestrator → Pillars)
```yaml
account:
  account_locator: <string>
  account_id: <number>
  deployment: <string>
  assessment_mode: <"snowhouse" | "account_usage">  # snowhouse = cross-account, account_usage = current account
engagement:
  engagement_id: <string>
  engagement_scope: <"account" | "workload" | "single_pillar">
  workload_type: <string | null>
  regulated_data: <"yes" | "no" | "unknown">
  multi_cloud_or_region: <"yes" | "no" | "unknown">
  timeline: <string | null>
goals:
  priority_goals: [<string>, ...]
  constraints: [<string>, ...]
artifacts:
  available_inputs: [<string>, ...]
```

## SNOWHOUSE Cross-Account Tables Reference
When assessment_mode = "snowhouse", pillar skills should query these tables:

### Core Tables
| Data Category | Table | Key Columns |
|---------------|-------|-------------|
| Users | `SNOWHOUSE.PRODUCT.ALL_LIVE_USERS` | ACCOUNT_ID, DEPLOYMENT, USER_TYPE, HAS_PASSWORD, EXT_AUTHN_DUO_FLAG, SCIM_USER_NAME, DEFAULT_MFA_TYPE_ID |
| Roles | `SNOWHOUSE.PRODUCT.ALL_LIVE_ROLES` | ACCOUNT_ID, DEPLOYMENT |
| Warehouses | `SNOWHOUSE.PRODUCT.ALL_LIVE_WAREHOUSES` | ACCOUNT_ID, DEPLOYMENT, WAREHOUSE_SIZE |
| Jobs/Queries | `SNOWHOUSE.PRODUCT.JOB_CREDITS` | ACCOUNT_ID, DEPLOYMENT, CREDITS, TOOL |
| Tasks | `SNOWHOUSE.PRODUCT.ALL_LIVE_USER_TASKS` | ACCOUNT_ID, DEPLOYMENT, ENABLED, SCHEDULE |
| Streams | `SNOWHOUSE.PRODUCT.ALL_LIVE_STREAMS` | ACCOUNT_ID, DEPLOYMENT |
| Databases | `SNOWHOUSE.PRODUCT.ALL_LIVE_DATABASES` | ACCOUNT_ID, DEPLOYMENT, REPLICATION_GROUP |

### Feature & Metrics Tables (Aggregated)
| Data Category | Table | Key Columns |
|---------------|-------|-------------|
| Feature Adoption | `SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES` | ACCOUNT_ID, DEPLOYMENT, LIVE_POLICIES, LIVE_COLUMN_MASKING_POLICIES, LIVE_ROW_MASKING_POLICIES, LIVE_NETWORK_POLICIES, LIVE_MATERIALIZED_VIEWS, LIVE_SPROCS, SERVERLESS_TASK_CREDITS, AI_SERVICES_CREDITS, DAILY_STORAGE_TB |
| Job Metrics | `SNOWHOUSE.PRODUCT.ACC_SNOWFLAKE_ACCOUNT_JOBS_METRICS` | ACCOUNT_ID, DEPLOYMENT, JOBS_1D, FAILED_JOBS_1D |
| User Metrics | `SNOWHOUSE.PRODUCT.ACC_SNOWFLAKE_ACCOUNT_USERS_METRICS` | ACCOUNT_ID, DEPLOYMENT, USERS_1D |

All queries should filter by `ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment`.

### Data NOT Available in SNOWHOUSE (Requires Discovery Questions)
- Private Link / Private Service Connect configuration
- Customer-managed keys (CMK/Tri-Secret)
- Failover group configuration (limited data)
- Time Travel retention settings per database
- Resource monitor configuration
- DR drill status and procedures

## Output
A structured WAF assessment with prioritized recommendations and optional mapping to PHC/Blueprint candidates.
