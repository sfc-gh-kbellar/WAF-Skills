---
name: waf-cost-optimization
description: >
  Run the WAF Cost Optimization & FinOps pillar assessment.
  Use for credit consumption, warehouse spend, storage costs, cost allocation,
  budget management, resource governance, ROI alignment, and FinOps practices.
  Triggers: cost pillar, FinOps, credit usage, warehouse costs, storage costs,
  cost optimization, budget, spend analysis, chargeback, ROI.
parent_skill: waf-orchestrator
---
# WAF Pillar: Cost Optimization & FinOps

## Principles (from Official WAF)
1. **Business Impact** - Align cost with business value, quantify ROI, cost as design constraint
2. **Visibility** - Understand and contextualize consumption footprint
3. **Control** - Establish guardrails, budgets, and governance
4. **Optimize** - Maximize efficiency and value continuously

## Key Concept: Cost-Aware Architecting
Embed financial accountability into architecture from the start. Every performance requirement
has a direct cost—shift from "maximize speed" to "achieve necessary speed."

## When to Load
Load this skill after the orchestrator confirms:
- target account (account_id, deployment, assessment_mode)
- scope + goals/constraints
- user selected "Cost Optimization & FinOps"

## Inputs (from orchestrator context)
Use: account context, engagement_scope, workload_type, regulated_data, priority_goals.
If any are missing, request them and STOP.

## Workflow

### Step 1: Automated Data Collection
Run queries to gather objective metrics (do NOT ask user about these):

**If assessment_mode = "snowhouse":**
```sql
-- Credit usage by service type (last 30 days)
SELECT SERVICE_TYPE, SUM(CREDITS_USED) as TOTAL_CREDITS
FROM SNOWHOUSE.PRODUCT.METERING_DAILY_HISTORY
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND USAGE_DATE > DATEADD(day, -30, CURRENT_DATE())
GROUP BY 1 ORDER BY TOTAL_CREDITS DESC;

-- Storage metrics
SELECT DAILY_STORAGE_TB, DAILY_FAILSAFE_TB
FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES);

-- Warehouse count by size
SELECT WAREHOUSE_SIZE, COUNT(*) as COUNT
FROM SNOWHOUSE.PRODUCT.ALL_LIVE_WAREHOUSES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.ALL_LIVE_WAREHOUSES)
  AND DELETED_ON IS NULL
GROUP BY 1;

-- Feature adoption relevant to cost
SELECT SERVERLESS_TASK_CREDITS, MATERIALIZED_VIEW_REFRESH_CREDITS
FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES);
```

**If assessment_mode = "account_usage":**
```sql
SELECT WAREHOUSE_NAME, SUM(CREDITS_USED) as CREDITS
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE START_TIME > DATEADD(day, -30, CURRENT_TIMESTAMP()) GROUP BY 1;
```

Present findings summary to user before proceeding.

### Step 2: Targeted Discovery Questions (MANDATORY)
Ask ONLY about items NOT available in telemetry:

Answer what you can (unknown is fine):
	1. Cost management process (not in telemetry):
	• Resource monitors configured? (Yes/No)
	• Budget thresholds defined? (Yes/No)
	2. Governance:
	• Cost allocation by team/project in place? (Yes/No)
	• Showback/chargeback model? (Yes/No)
	3. Optimization practices:
	• Regular cost reviews? (Yes/No/Frequency)
	• Auto-suspend configured on all warehouses? (Yes/No)
	4. Commitment:
	• Capacity commitment (Reserved) in place? (Yes/No)

**STOP** until user responds.

### Step 3: Assess against best-practice themes
Evaluate findings and mark data source:
- 🔹 **[Automated]** - Credit usage by service, storage TB, warehouse counts, serverless usage
- 🔸 **[Self-Reported]** - Resource monitors, budgets, chargeback model, auto-suspend, capacity commitment

Categories:
A) Business Value Alignment - ROI measurement, unit economics, cost as design constraint
B) Cost Visibility & Attribution - Dashboards, consumption tracking, tagging
C) Resource Governance & Controls - Resource monitors, budgets, guardrails
D) Compute Efficiency - Warehouse optimization, serverless adoption
E) Storage Efficiency - Retention policies, cleanup processes
F) FinOps Maturity - Chargeback models, organizational practices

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
A structured Cost Optimization pillar assessment with prioritized recommendations.
