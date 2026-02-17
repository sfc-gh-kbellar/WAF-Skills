---
name: waf-security-governance
description: >
  Run the WAF Security & Governance pillar assessment.
  Use for Snowflake access control, RBAC, privacy, encryption, network security,
  data collaboration controls, governance policies, responsible AI, and auditability.
  Triggers: security pillar, governance pillar, RBAC review, masking policies,
  row access policies, encryption, key management, private connectivity, compliance.
parent_skill: waf-orchestrator
---
# WAF Pillar: Security & Governance

## Principles (from Official WAF)
1. **Secure the Perimeter** - Network, identity, and policy controls
2. **Governance** - Enforce, monitor, and audit data access and compliance
3. **Responsible AI** - Secure AI deployments and protect sensitive data in AI workloads
4. **Assume Breach** - Prepare for security events with CSIRP and monitoring

## When to Load
Load this skill after the orchestrator confirms:
- target account (account_id, deployment, assessment_mode)
- scope + goals/constraints
- user selected "Security & Governance"

## Inputs (from orchestrator context)
Use: account context, engagement_scope, workload_type, regulated_data, priority_goals.
If any are missing, request them and STOP.

## Workflow

### Step 1: Automated Data Collection
Run queries to gather objective metrics (do NOT ask user about these):

**If assessment_mode = "snowhouse":**
```sql
-- User & MFA analysis
SELECT COUNT(*) as TOTAL_USERS,
  SUM(CASE WHEN EXT_AUTHN_DUO_FLAG = TRUE THEN 1 ELSE 0 END) as MFA_USERS,
  SUM(CASE WHEN HAS_PASSWORD = TRUE THEN 1 ELSE 0 END) as PASSWORD_USERS,
  SUM(CASE WHEN SCIM_USER_NAME IS NOT NULL THEN 1 ELSE 0 END) as SCIM_PROVISIONED
FROM SNOWHOUSE.PRODUCT.ALL_LIVE_USERS
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.ALL_LIVE_USERS)
  AND DELETED_ON IS NULL;

-- User type breakdown
SELECT USER_TYPE, COUNT(*) as COUNT
FROM SNOWHOUSE.PRODUCT.ALL_LIVE_USERS
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.ALL_LIVE_USERS)
  AND DELETED_ON IS NULL
GROUP BY 1;

-- Role count
SELECT COUNT(*) as ROLE_COUNT
FROM SNOWHOUSE.PRODUCT.ALL_LIVE_ROLES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.ALL_LIVE_ROLES);

-- Policy & feature adoption
SELECT LIVE_COLUMN_MASKING_POLICIES, LIVE_ROW_MASKING_POLICIES, 
  LIVE_NETWORK_POLICIES, LIVE_POLICIES, AI_SERVICES_CREDITS
FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES
WHERE ACCOUNT_ID = :account_id AND DEPLOYMENT = :deployment
  AND DS = (SELECT MAX(DS) FROM SNOWHOUSE.PRODUCT.CUSTOMER_SEGMENT_FEATURES);
```

**If assessment_mode = "account_usage":**
```sql
SELECT COUNT(*) as TOTAL_USERS, SUM(CASE WHEN HAS_MFA='true' THEN 1 ELSE 0 END) as MFA_USERS
FROM SNOWFLAKE.ACCOUNT_USAGE.USERS WHERE DELETED_ON IS NULL;
SELECT COUNT(*) as MASKING_POLICY_COUNT FROM SNOWFLAKE.ACCOUNT_USAGE.MASKING_POLICIES WHERE DELETED IS NULL;
SELECT COUNT(*) as ROW_ACCESS_POLICY_COUNT FROM SNOWFLAKE.ACCOUNT_USAGE.ROW_ACCESS_POLICIES WHERE DELETED IS NULL;
```

Present findings summary to user before proceeding.

### Step 2: Targeted Discovery Questions (MANDATORY)
Ask ONLY about items NOT available in telemetry:

Answer what you can (unknown is fine):
	1. Network security (not in telemetry):
	• Private connectivity enforced (PrivateLink/PSC)? (Yes/No/Unknown)
	2. Key management (not in telemetry):
	• Customer-managed keys (CMK/Tri-Secret)? (Yes/No/Unknown)
	3. Role governance:
	• Functional role design standard in place? (Yes/No)
	4. Responsible AI:
	• Sensitive data exposure to AI workloads evaluated? (Yes/No/Unknown)
	5. Incident preparedness:
	• Security monitoring/SIEM integration? (Yes/No)
	• Incident response plan documented? (Yes/No)

**STOP** until user responds.

### Step 3: Assess against best-practice themes
Evaluate findings and mark data source:
- 🔹 **[Automated]** - User/MFA counts, policy counts, role counts, network policies
- 🔸 **[Self-Reported]** - Private Link, CMK, SIEM, incident response

Categories:
A) Authentication & Access Control - Least privilege, MFA enforcement, role design
B) Policy-Based Data Protection - Masking/row access policy coverage
C) Network Security / Zero Trust - Private connectivity, network policy posture
D) Encryption & Key Management - CMK/Tri-Secret, key rotation
E) Monitoring & Auditability - Audit data access, security monitoring
F) Responsible AI - AI workload governance, sensitive data in AI contexts
G) Incident Preparedness - CSIRP, assume breach readiness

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
A structured Security & Governance pillar assessment with prioritized recommendations.
