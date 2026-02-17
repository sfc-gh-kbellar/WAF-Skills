---
name: waf-performance
description: >
  Run the WAF Performance Optimization pillar assessment.
  Use for query performance, warehouse sizing, clustering, caching,
  concurrency, resource optimization, SLOs, and workload management.
  Triggers: performance pillar, query optimization, warehouse sizing,
  clustering, caching, concurrency, slow queries, SLO, latency.
parent_skill: waf-orchestrator
---
# WAF Pillar: Performance Optimization

## Principles (from Official WAF)
1. **Establish and validate performance objectives** - Define SLOs as negotiable business metrics
2. **Optimize data architecture and access** - Efficient data models, clustering, indexing
3. **Architect for scalability and workload partitioning** - Elastic warehouses, workload isolation
4. **Implement continuous performance monitoring** - Identify bottlenecks, adapt over time

## Key Concept: Performance by Design
Performance is a cost-driven feature. Prioritize "as fast as necessary" over "as fast as possible".
Every performance requirement has a direct cost—treat latency/throughput as a business metric.

## When to Load
Load this skill after the orchestrator confirms:
- target account (account_id, deployment, assessment_mode)
- scope + goals/constraints
- user selected "Performance Optimization"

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

-- Job metrics and tool usage
SELECT TOOL, COUNT(*) as JOB_COUNT, SUM(CREDITS) as CREDITS
FROM SNOWHOUSE.PRODUCT.JOB_CREDITS
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND _JOB_END_TIME > DATEADD(day, -7, CURRENT_DATE())
GROUP BY 1 ORDER BY CREDITS DESC LIMIT 10;

-- Performance features adoption
SELECT LIVE_MATERIALIZED_VIEWS, SEARCH_OPTIMIZATION_INDICES,
  MULTICLUSTER_WAREHOUSE_HIGHWATER_MARK, SERVERLESS_TASK_CREDITS
FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES);
```

**If assessment_mode = "account_usage":**
```sql
SELECT WAREHOUSE_NAME, SUM(CREDITS_USED) as CREDITS
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE START_TIME > DATEADD(day, -7, CURRENT_TIMESTAMP()) GROUP BY 1;
```

Present findings summary to user before proceeding.

### Step 2: Targeted Discovery Questions (MANDATORY)
Ask ONLY about items NOT available in telemetry:

Answer what you can (unknown is fine):
	1. Performance objectives (not in telemetry):
	• SLOs defined for key workloads? (Yes/No)
	• Latency/throughput targets documented? (Yes/No)
	2. Query performance:
	• Known slow queries or bottlenecks? (Yes/No)
	• Query profiling/monitoring in place? (Yes/No)
	3. Data organization:
	• Clustering keys defined for large tables? (Yes/No)
	4. Concurrency:
	• Query queuing issues observed? (Yes/No)

**STOP** until user responds.

### Step 3: Assess against best-practice themes
Evaluate findings and mark data source:
- 🔹 **[Automated]** - Warehouse sizes, tool usage, materialized views, search optimization, multicluster
- 🔸 **[Self-Reported]** - SLOs, slow queries, clustering strategy, queuing issues

Categories:
A) Performance Objectives & SLOs - Defined targets, SLO as business metric
B) Warehouse Strategy & Sizing - Right-sizing, multi-cluster, auto-suspend
C) Query Performance & Optimization - Profiling, bottleneck identification
D) Data Organization & Clustering - Clustering keys, search optimization
E) Concurrency & Workload Management - Isolation, queue management
F) Performance Services - Query Acceleration, caching utilization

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
A structured Performance pillar assessment with prioritized recommendations.
