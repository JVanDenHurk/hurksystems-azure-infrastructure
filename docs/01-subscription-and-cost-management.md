# 01 – Subscription and Cost Management

## Overview

The initial phase of the HurkSystems Azure infrastructure project focuses on establishing an Azure subscription and implementing cost management controls before deploying cloud resources.

## Objective

Establish a dedicated sandbox subscription and implement cost monitoring to minimise the risk of unexpected Azure charges.

## Subscription Configuration

| Setting | Configuration |
|---|---|
| Subscription name | `sub-hurksystems-sandbox-001` |
| Subscription type | Pay-As-You-Go |
| Environment | Sandbox |
| Microsoft Entra tenant | HurkSystems |
| Billing agreement | Microsoft Customer Agreement |
| Subscription status | Active |

### Subscription Overview

![HurkSystems Azure Subscription](../screenshots/01-subscription-and-cost-management/subscription-overview.png)

## Naming Convention

The following naming convention has been adopted for Azure subscriptions:

`sub-<organisation>-<environment>-<instance>`

| Component | Description | Example |
|---|---|---|
| sub | Subscription identifier | sub |
| Organisation | Organisation name | hurksystems |
| Environment | Deployment environment | sandbox |
| Instance | Unique instance number | 001 |

This convention provides consistent identification and supports future expansion of the Azure environment.

## Budget Configuration

A monthly budget was configured to monitor Azure spending and provide notifications when defined expenditure thresholds are reached.

| Setting | Configuration |
|---|---|
| Budget name | `budget-hurksystems-sandbox` |
| Scope | Billing profile |
| Budget amount | A$1.00 |
| Currency | AUD |
| Reset period | Monthly |
| Alert type | Actual cost |
| Alert thresholds | 1%, 50%, 80%, 100% |
| Notification method | Email |

### Budget Configuration Evidence

![Azure Budget Configuration](../screenshots/01-subscription-and-cost-management/budget-configuration.png)

## Design Decisions

### Pay-As-You-Go Subscription

A Pay-As-You-Go subscription was selected to provide access to Azure services without requiring a fixed monthly commitment.

This model supports practical experimentation while allowing resources to be deployed and removed as required.

### Subscription Naming Convention

A structured naming convention was implemented to maintain consistency across the Azure environment.

The instance identifier `001` allows for future expansion if additional subscriptions are required.

### Cost Management

A low monthly budget was established to provide early notification of unexpected resource consumption.

The budget was configured at the billing profile scope to monitor expenditure across subscriptions associated with the billing profile.

Actual cost alerts were configured at multiple thresholds to provide progressive expenditure notifications.

Billing profile scope was selected to provide centralised cost monitoring rather than restricting the budget to an individual subscription.

## Validation

The following checks were performed:

- [x] Azure Pay-As-You-Go subscription created.
- [x] Subscription renamed according to the naming convention.
- [x] Subscription status verified as active.
- [x] Microsoft Entra tenant association verified.
- [x] Monthly budget configured.
- [x] Billing profile scope verified.
- [x] Budget currency verified as AUD.
- [x] Budget alert thresholds configured.
- [x] Email notification recipient configured.
- [x] Expenditure verified as A$0.00 at the time of validation.

### Budget List

![Azure Budget List](../screenshots/01-subscription-and-cost-management/budget-list.png)

### Billing Overview

![Azure Billing Overview](../screenshots/01-subscription-and-cost-management/billing-overview.png)

## Limitations

Azure budgets provide expenditure monitoring and notifications rather than hard spending limits.

Resources may continue to incur charges after the configured budget threshold has been exceeded.

Budget alerts are based on reported expenditure and may not reflect resource consumption in real time.

Budget notification delivery has not been tested.

The budget operates at billing profile scope rather than subscription scope. Access to subscription-level Cost Management does not automatically grant access to billing-profile budgets or billing information.

Additional governance controls will be introduced during Phase 04 – Azure Governance to help minimise the risk of unexpected expenditure.

## AZ-104 Alignment

This phase supports the Manage Azure identities and governance objective of the Microsoft Azure Administrator (AZ-104) certification.

Relevant skills include:

- Managing Azure subscriptions.
- Configuring Azure budgets.
- Monitoring Azure expenditure.
- Configuring cost management alerts.
- Understanding Azure billing and management scopes.
- Understanding the limitations of Azure cost management controls.

## Outcome

A dedicated Azure sandbox subscription was established with a consistent naming convention and baseline cost management controls.

The subscription configuration and monthly budget provide a foundation for controlled infrastructure deployment, identity management and cloud governance.

All planned configuration and validation activities for this phase have been completed. Budget notification delivery remains an acknowledged limitation.

## Next Phase

[02 – Tenant Configuration](02-tenant-configuration.md)