---
name: waf-operational-excellence
description: >
  Run the WAF Operational Excellence pillar assessment.
  Use for monitoring, alerting, incident response, automation, CI/CD,
  change management, collaboration, AI/ML lifecycle, and operational maturity.
  Triggers: operational excellence pillar, monitoring, alerting, observability,
  incident response, automation, CI/CD, DevOps, change management, MLOps.
parent_skill: waf-orchestrator
---
# WAF Pillar: Operational Excellence

## Principles (from Official WAF)
1. **Ensure operational readiness & performance** - Define SLOs, test capacity, optimize
2. **Automate infrastructure & maintenance** - IaC, codified pipelines, built-in automation
3. **Enhance observability & issue resolution** - Telemetry, logs, traces, rapid diagnosis
4. **Manage incidents & problems** - AI-driven diagnostics, immutable backups, governance
5. **Enable collaboration & secure sharing** - Internal data marketplace, governed sharing
6. **Manage AI/ML software development lifecycle** - MLOps framework, model governance
7. **Continuously improve** - Proactive optimization, adapt to evolving requirements

## Phase-Based Structure
Each principle follows: **Prepare → Implement → Operate → Improve**

## When to Load
Load this skill after the orchestrator confirms:
- target account (account_id, deployment, assessment_mode)
- scope + goals/constraints
- user selected "Operational Excellence"

## Inputs (from orchestrator context)
Use: account context, engagement_scope, workload_type, regulated_data, priority_goals.
If any are missing, request them and STOP.

## Workflow

### Step 1: Automated Data Collection
Run queries to gather objective metrics (do NOT ask user about these):

**If assessment_mode = "snowhouse":**
```sql
-- Active tasks count and schedule types
SELECT ENABLED, COUNT(*) as TASK_COUNT
FROM SNOWHOUSE.PRODUCT.ALL_LIVE_USER_TASKS
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.ALL_LIVE_USER_TASKS)
GROUP BY 1;

-- Stored procedures count (automation indicator)
SELECT LIVE_SPROCS
FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES);

-- Stream count (event-driven automation)
SELECT COUNT(*) as STREAM_COUNT
FROM SNOWHOUSE.PRODUCT.ALL_LIVE_STREAMS
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.ALL_LIVE_STREAMS)
  AND DELETED_ON IS NULL;

-- Dynamic table adoption
SELECT LIVE_DYNAMIC_TABLES
FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES);
```

**If assessment_mode = "account_usage":**
```sql
SELECT COUNT(*) as TASK_COUNT FROM SNOWFLAKE.ACCOUNT_USAGE.TASKS WHERE DELETED_ON IS NULL;
SELECT COUNT(*) as STREAM_COUNT FROM SNOWFLAKE.ACCOUNT_USAGE.STREAMS WHERE DELETED IS NULL;
SELECT COUNT(*) as PROCEDURE_COUNT FROM SNOWFLAKE.ACCOUNT_USAGE.PROCEDURES WHERE DELETED IS NULL;
```

Present findings summary to user before proceeding.

### Step 2: Targeted Discovery Questions (MANDATORY)
Ask ONLY about items NOT available in telemetry:

Answer what you can (unknown is fine):
	1. Deployment practices (not in telemetry):
	• CI/CD pipeline for Snowflake changes? (Yes/No)
	• Git-based version control for SQL/config? (Yes/No)
	2. Environment management:
	• Dev/test/prod separation? (Yes/No)
	• Clone-based testing environments? (Yes/No)
	3. Monitoring:
	• Alerting configured (email, PagerDuty, etc.)? (Yes/No)
	• Dashboards for operational metrics? (Yes/No)
	4. Incident management:
	• Documented runbooks for common issues? (Yes/No)
	• Incident response process defined? (Yes/No)
	5. Change management:
	• Change approval process? (Yes/No)

**STOP** until user responds.

### Step 3: Assess against best-practice themes
Evaluate findings and mark data source:
- 🔹 **[Automated]** - Task count, stored procedures, streams, dynamic tables
- 🔸 **[Self-Reported]** - CI/CD, version control, alerting, runbooks, change management

Categories:
A) Operational Readiness - SLOs, capacity planning, warehouse strategy
B) Monitoring & Observability - Dashboard coverage, telemetry, integrations
C) Alerting & Incident Response - Alert configuration, process maturity, on-call
D) Automation & CI/CD - IaC adoption, pipeline automation, testing
E) Collaboration & Data Sharing - Internal marketplace, governed sharing
F) AI/ML Lifecycle Management - MLOps framework, model governance (if applicable)
G) Continuous Improvement - Review cadence, optimization practices

### Step 4: Findings format (R/Y/G)
For each category, classify: Red (material risk), Yellow (improvement area), Green (aligned).

### Step 5: Recommendations (Prioritized)
Provide: "Now (1-2 weeks)", "Next (30-60 days)", "Later (90+ days)".
Do NOT apply changes—only propose.

### Step 6: MANDATORY CHECKPOINT
Present: 3–5 key findings, top 5 actions, 1–3 automation opportunities.
**Note:** Use "Automation Opportunities" for customer output. PHC references are internal-only.
Ask: Approve these findings for inclusion in the consolidated WAF report? (Yes/No/Edits)
**STOP** until user responds.

## Output
A structured Operational Excellence pillar assessment with prioritized recommendations.
