# Permission Model

## Agent Identity Protocol (AIP)

### Specification Draft — v0.1

---

## 1. Purpose

The Permission Model defines how capabilities and operational limits are assigned to autonomous AI agents under the Agent Identity Protocol (AIP).

It ensures agents operate within explicitly authorized boundaries, enabling safe autonomy, accountability, and controlled interaction across systems.

Permissions determine **what an agent is allowed to do**, under what conditions, and within which constraints.

---

## 2. Design Principles

The permission system is built on the following principles:

- **Least Privilege** — Agents receive only the minimum permissions required
- **Explicit Authorization** — No implicit permissions
- **Capability-Based Control** — Permissions tied to actions, not roles
- **Context Awareness** — Permissions may vary by environment or task
- **Revocability** — Permissions can be modified or withdrawn at any time
- **Auditability** — All permission usage must be traceable

---

## 3. Permission Architecture

AIP uses a capability-based model where permissions are attached to the agent identity via a permission document referenced by `permissionsRoot`.

```
Agent Identity → permissionsRoot → Permission Document
```

The permission document defines allowed actions, constraints, and conditions.

---

## 4. Permission Structure

### 4.1 Canonical Format

```
PermissionSet := {
  capabilities: Capability[],
  constraints: Constraint[],
  validity: ValidityWindow,
  issuer: string,
  version: string,
  updatedAt: timestamp
}
```

---

## 5. Capability Model

### 5.1 Capability Definition

A capability represents a specific action the agent is authorized to perform.

```
Capability := {
  name: string,
  resource: string,
  actions: string[],
  conditions: Condition[]
}
```

---

### 5.2 Capability Examples

**Data Access**

```
{
  name: "read-customer-data",
  resource: "crm-system",
  actions: ["read"],
  conditions: ["masked-fields-only"]
}
```

**Transaction Execution**

```
{
  name: "issue-refund",
  resource: "payment-system",
  actions: ["execute"],
  conditions: ["max-amount-100"]
}
```

---

### 5.3 Composite Permission Example

A realistic permission set combining multiple constraints:

```
PermissionSet := {
  capabilities: [
    {
      name: "process-customer-orders",
      resource: "order-management-system",
      actions: ["read", "update"],
      conditions: [
        "data-classification:operational-only",
        "mask-pii-fields",
        "business-hours-only"
      ]
    },
    {
      name: "execute-payments",
      resource: "payment-gateway",
      actions: ["execute"],
      conditions: [
        "max-transaction-amount:500",
        "daily-limit:5000",
        "approved-merchants-only"
      ]
    }
  ],
  constraints: [
    { type: "spending-limit", value: "5000/month" },
    { type: "data-access", value: "operational-personal-classified" },
    { type: "geographic", value: "us-eu-only" }
  ],
  validity: {
    start: "2026-01-01T00:00:00Z",
    end: "2026-12-31T23:59:59Z"
  },
  issuer: "enterprise-issuer-id",
  version: "1.0"
}
```

This example demonstrates how data classification, economic limits, and contextual conditions combine to create a scoped permission set.

---

## 6. Constraint Model

Constraints limit how capabilities may be exercised.

```
Constraint := {
  type: string,
  value: string
}
```

Common constraint types:

- Financial limits
- Rate limits
- Geographic restrictions
- Time windows
- Resource quotas
- Approval requirements

---

## 7. Conditional Permissions

Permissions may depend on runtime context.

Examples:

- Only during business hours
- Only within a specific network
- Only for approved counterparties
- Only when supervised by another agent

This allows dynamic control without changing identity.

---

## 8. Permission Lifecycle

Permissions may evolve independently of identity.

### States

- Draft — defined but not active
- Active — enforceable
- Suspended — temporarily disabled
- Expired — validity window elapsed
- Revoked — permanently removed

---

## 9. Delegation and Escalation

AIP may support controlled delegation:

- Temporary permission grants
- Task-specific authority
- Approval-based escalation

Delegation must always be traceable to the original owner.

---

## 10. Enforcement

Participating systems must enforce permissions before allowing agent actions.

Enforcement steps:

1. Authenticate agent identity
2. Retrieve permission document
3. Validate capability
4. Check constraints and conditions
5. Approve or deny action

---

## 11. Monitoring and Audit

All permission usage should generate logs for:

- Compliance
- Anomaly detection
- Reputation scoring
- Forensic analysis

Repeated violations may trigger suspension or revocation.

---

## 12. Data Access Permissions

Permissions must account for data classification levels (Public, Operational, Personal, Sensitive, Restricted) as defined in the Data & Privacy Model. Access controls must enforce least-privilege principles, ensuring agents receive only the minimum data access necessary for their authorized capabilities.

Permission grants should specify data classification boundaries, field-level restrictions, and purpose limitations aligned with privacy requirements. Unauthorized access attempts to sensitive data must be denied and logged for audit purposes.

---

## 13. Economic Controls Integration

Permissions may integrate with financial controls such as:

- Spending caps
- Budget allocation
- Escrow requirements
- Transaction approvals

This prevents unrestricted economic activity by agents.

---

## 14. Future Extensions

Potential enhancements include:

- Machine-readable policy languages
- Cross-platform permission federation
- Adaptive permissions based on behavior
- AI-assisted policy enforcement

---

## 15. Status

This document defines the initial permission model for AIP and is subject to revision based on implementation feedback and evolving governance requirements.