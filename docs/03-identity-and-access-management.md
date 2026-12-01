# 03 – Identity and Access Management

## Overview

This phase establishes Azure role-based access control (RBAC) for administrative and Finance personnel within the HurkSystems sandbox subscription. It builds upon the Microsoft Entra tenant configuration completed in Phase 02.

## Objective

Implement least-privilege access, separation of duties and group-based permissions for Azure resources and cost reporting.

## User Configuration

| Setting | Configuration |
|---|---|
| Display name | Sarah Mitchell |
| Business function | Finance |
| User type | Member |
| Account status | Enabled |
| Required access | Read-only subscription cost reporting |

![Finance User Overview](../screenshots/03-identity-and-access-management/finance-user-overview.png)

## Security Group Configuration

| Setting | Configuration |
|---|---|
| Group name | `SG-Azure-Finance-RO` |
| Group type | Security |
| Membership type | Assigned |
| Source | Cloud |
| Direct member | Sarah Mitchell |
| Purpose | Read-only access to Azure Cost Management |

![Finance Security Group](../screenshots/03-identity-and-access-management/finance-security-group.png)

The group overview shows one direct user member and one owner. Sarah Mitchell was subsequently confirmed as a direct member.

![Finance Group Membership](../screenshots/03-identity-and-access-management/finance-group-members.png)

## Azure RBAC Configuration

Scope: `sub-hurksystems-sandbox-001` (subscription).

| Principal | Role | Purpose |
|---|---|---|
| Daily administrator | Contributor | Deploy and manage Azure infrastructure |
| Daily administrator | Role Based Access Control Administrator | Delegated role assignment management |
| `SG-Azure-Finance-RO` | Cost Management Reader | Read-only subscription cost reporting |

### Contributor

![Administrator Contributor Review](../screenshots/03-identity-and-access-management/administrator-contributor-review.png)

### Delegated Role Assignment Management

The configured condition excludes Owner, User Access Administrator and Role Based Access Control Administrator from delegated role assignment management. This is a sandbox delegation design, not a guarantee against every privilege escalation path.

![Administrator Rbac Review](../screenshots/03-identity-and-access-management/administrator-rbac-review.png)

### Finance Role Assignment

![Finance Rbac Assignment](../screenshots/03-identity-and-access-management/finance-rbac-assignment.png)

The review screens show the intended configuration before submission. The Finance group role assignment was subsequently confirmed at subscription scope in the group’s Azure role assignments blade. Both administrative assignments were subsequently confirmed in IAM.

## Design Decisions

- Microsoft Entra directory roles manage identity and directory services; Azure RBAC manages access to Azure resources.
- Contributor permits infrastructure management but does not permit Azure RBAC role assignments.
- Group-based Finance access simplifies onboarding and removal without individual role assignments.
- Subscription scope was selected for subscription-wide cost reporting. Billing profile access is separate.
- Privileged Identity Management is deferred due to the current Microsoft Entra ID Free licensing constraints.

## Validation

- [x] Finance member account created.
- [x] Finance security group created.
- [x] Administrative role assignment configurations prepared.
- [x] Finance account sign-in demonstrated.
- [x] Confirm Sarah is a direct member of the Finance security group.
- [x] Confirm Cost Management Reader assignment to the Finance group at subscription scope.
- [x] Verify subscription visibility as Sarah.
- [x] Verify successful access to subscription Cost Analysis.
- [x] Verify role assignment and custom role creation controls are disabled as Sarah.
- [x] Verify Sarah’s effective role using administrator Check access.
- [x] Verify final administrative role assignments and configured delegation condition in IAM.
- [x] Verify resource group creation restrictions without deploying billable resources.

### Troubleshooting and Resolution

Initially, Sarah could sign in to Azure but Cost Management showed no selected scope and Cost Analysis was unavailable.

![Initial Finance Access Issue](../screenshots/03-identity-and-access-management/finance-cost-access-pending.png)

Group membership and the subscription-level Cost Management Reader assignment were subsequently confirmed. Sarah was then able to access the subscription and open Cost Analysis. The exact cause of the initial access issue was not established.

### Cost Analysis Validation

![Finance Cost Analysis](../screenshots/03-identity-and-access-management/finance-cost-analysis.png)

The Accumulated costs view opened successfully under Sarah’s account. No costs were reported for the selected period. The existing A$1.00 budget is configured at billing profile scope, rather than subscription scope; the subscription view displays no budget. Access to billing-profile costs and budgets has not been validated.

### Restricted Administrative Access

![Finance Restricted Access](../screenshots/03-identity-and-access-management/finance-restricted-access.png)

The subscription IAM interface displayed disabled Add role assignment and Add custom role controls while signed in as Sarah. This demonstrates the portal-level restriction on these administrative operations; resource group creation restrictions were subsequently verified through portal validation.

### Effective permissions and delegation

Sarah’s own View my access screen could not read role assignments. Administrator Check access subsequently confirmed one assignment: Cost Management Reader through `SG-Azure-Finance-RO` at subscription scope.

![Finance IAM visibility](../screenshots/03-identity-and-access-management/finance-iam-visibility.png)

![Finance effective permissions](../screenshots/03-identity-and-access-management/finance-effective-permissions.png)

The daily administrator has two direct subscription assignments: Contributor and Role Based Access Control Administrator. The latter has a configured condition excluding Owner, User Access Administrator and Role Based Access Control Administrator.

![Administrator effective permissions](../screenshots/03-identity-and-access-management/administrator-effective-permissions.png)

![Administrator delegation condition](../screenshots/03-identity-and-access-management/administrator-rbac-condition.png)

### Resource creation restriction

Signed in as Sarah, the resource group creation wizard reported insufficient permissions for `rg-finance-access-test` in Australia Southeast. No deployment was submitted. This verifies portal-level resource group creation restrictions, not every possible resource write operation.

![Finance resource creation denied](../screenshots/03-identity-and-access-management/finance-resource-creation-denied.png)

## Outcome

Azure role-based access control was implemented within the HurkSystems sandbox subscription, establishing separation between administrative and Finance responsibilities.

Group-based access was configured to provide Finance personnel with read-only subscription cost reporting, while administrative permissions were delegated through controlled role assignments.

Validation confirmed that the Finance user could access subscription Cost Analysis and was restricted from creating resource groups through the Azure portal.

This configuration establishes the access management foundation for subsequent Azure governance, resource organisation and infrastructure deployment.

## Next Phase

[04 – Azure Governance](04-azure-governance.md)
