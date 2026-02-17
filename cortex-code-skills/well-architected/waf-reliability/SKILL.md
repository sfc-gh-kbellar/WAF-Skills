---
name: waf-reliability
description: >
  Run the WAF Reliability pillar assessment.
  Use for disaster recovery, failover, business continuity, replication,
  data durability, data quality, fault tolerance, and recovery objectives (RTO/RPO).
  Triggers: reliability pillar, DR review, disaster recovery, failover,
  replication, business continuity, RTO, RPO, high availability, data quality.
parent_skill: waf-orchestrator
---
# WAF Pillar: Reliability

## Principles (from Official WAF)
1. **Ensure data is trustworthy and correct** - Data quality and integrity as ultimate measure
2. **Design systems to anticipate and withstand failure** - High availability, fault tolerance
3. **Automate recovery and operations** - Reduce human error with automation
4. **Continuously test and validate recovery procedures** - DR drills and simulations
5. **Clearly define shared responsibilities** - Document ownership at each layer

## When to Load
Load this skill after the orchestrator confirms:
- target account (account_id, deployment, assessment_mode)
- scope + goals/constraints
- user selected "Reliability"

## Inputs (from orchestrator context)
Use: account context, engagement_scope, workload_type, regulated_data, priority_goals.
If any are missing, request them and STOP.

## Workflow

### Step 1: Automated Data Collection
Run queries to gather objective metrics (do NOT ask user about these):

**If assessment_mode = "snowhouse":**
```sql
-- Warehouse configuration
SELECT WAREHOUSE_SIZE, COUNT(*) as WH_COUNT
FROM SNOWHOUSE.PRODUCT.ALL_LIVE_WAREHOUSES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.ALL_LIVE_WAREHOUSES)
  AND DELETED_ON IS NULL
GROUP BY 1;

-- Database count and replication status
SELECT COUNT(*) as DB_COUNT,
  SUM(CASE WHEN REPLICATION_GROUP IS NOT NULL THEN 1 ELSE 0 END) as REPLICATED_DBS
FROM SNOWHOUSE.PRODUCT.ALL_LIVE_DATABASES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.ALL_LIVE_DATABASES)
  AND DELETED_ON IS NULL;

-- Stream count (CDC reliability)
SELECT COUNT(*) as STREAM_COUNT
FROM SNOWHOUSE.PRODUCT.ALL_LIVE_STREAMS
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.ALL_LIVE_STREAMS)
  AND DELETED_ON IS NULL;

-- Storage metrics
SELECT DAILY_STORAGE_TB
FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES);
```

**If assessment_mode = "account_usage":**
```sql
SHOW FAILOVER GROUPS;
SELECT RETENTION_TIME, COUNT(*) FROM SNOWFLAKE.ACCOUNT_USAGE.DATABASES 
WHERE DELETED IS NULL GROUP BY 1;
```

Present findings summary to user before proceeding.

### Step 2: Targeted Discovery Questions (MANDATORY)
Ask ONLY about items NOT available in telemetry:

Answer what you can (unknown is fine):
	1. Recovery objectives (not in telemetry):
	• Defined RTO/RPO? (Yes/No/Values if known)
	2. Failover configuration (limited telemetry):
	• Failover groups configured and tested? (Yes/No)
	• Client redirect configured? (Yes/No)
	3. Data protection (not in telemetry):
	• Time Travel retention > 1 day? (Yes/No/Days)
	• Immutable snapshots (WORM) for compliance? (Yes/No)
	4. DR testing (not in telemetry):
	• DR drills performed regularly? (Yes/No/Frequency)
	• Recovery procedures automated? (Yes/No)
	5. Data quality:
	• Data validation/quality checks in place? (Yes/No)

**STOP** until user responds.

### Step 3: Assess against best-practice themes
Evaluate findings and mark data source:
- 🔹 **[Automated]** - Warehouse count, database count, replication status, streams, storage
- 🔸 **[Self-Reported]** - RTO/RPO, failover config, Time Travel, DR drills, data quality

Categories:
A) Data Trustworthiness & Quality - Data validation, contracts, integrity checks
B) Recovery Objectives & SLAs - RTO/RPO alignment with business needs
C) Replication & Failover Architecture - Failover groups, client redirect
D) Data Durability & Protection - Time Travel, Fail-safe, WORM/snapshots
E) DR Testing & Automation - Drill frequency, automated recovery
F) Shared Responsibility - Documented ownership, RACI clarity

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
A structured Reliability pillar assessment with prioritized recommendations.
