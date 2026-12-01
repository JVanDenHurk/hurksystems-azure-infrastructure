# 02 – Tenant Configuration

## Overview

This phase of the HurkSystems Azure infrastructure project focuses on configuring the Microsoft Entra ID tenant and establishing baseline identity security controls.

The tenant provides a central identity management platform for administrative accounts, organisational users and access to Azure resources.

## Objective

Establish a secure Microsoft Entra ID tenant for the HurkSystems Azure environment, implementing baseline identity security controls and least-privilege administrative access.

## Tenant Configuration

The Microsoft Entra ID tenant was configured to reflect the HurkSystems organisation and provide a central identity management platform for the Azure environment.

| Setting | Configuration |
|---|---|
| Tenant name | HurkSystems |
| Primary domain | `hurkssystems.onmicrosoft.com` |
| Tenant licence | Microsoft Entra ID Free |
| Identity model | Cloud-only |

An additional Microsoft-managed domain was configured and designated as the primary domain. Internal user accounts were updated to use the new domain.

The original Microsoft-managed domain remains associated with the tenant.

### Tenant Overview

![Tenant Overview](../screenshots/02-tenant-configuration/tenant-overview.png)

## Security Configuration

### Security Defaults

Security Defaults were verified as enabled within the HurkSystems Microsoft Entra ID tenant.

Security Defaults provide baseline identity security controls, including multifactor authentication requirements and protection against legacy authentication.

![Security Defaults](../screenshots/02-tenant-configuration/security-defaults.png)

### Multifactor Authentication

Microsoft Authenticator was registered as an authentication method for the daily administrator account.

Multifactor authentication provides an additional layer of identity protection beyond password-based authentication.

![Administrator MFA](../screenshots/02-tenant-configuration/admin-mfa-methods.png)

### Azure Resource Access Elevation

The Access management for Azure resources setting was verified as disabled for the daily administrator account.

Microsoft Entra directory roles and Azure role-based access control (RBAC) are separate authorisation systems.

Azure resource permissions are managed independently through Azure RBAC assignments, which are introduced during Phase 03 – Identity and Access Management.

## Administrative Access

### Daily Administrator

A dedicated administrative account was configured for routine identity management operations.

The following Microsoft Entra directory roles were assigned:

| Role | Purpose |
|---|---|
| User Administrator | Manage users, groups and supported password reset operations |
| Domain Name Administrator | Manage tenant domain names |

The daily administrator account does not hold the Global Administrator role.

This configuration follows the principle of least privilege by limiting administrative permissions to operational requirements.

![Administrator Roles](../screenshots/02-tenant-configuration/administrator-roles.png)

### Emergency Administrator

A dedicated emergency administrator account was created and assigned the Global Administrator role.

This account is intended for emergency tenant administration and recovery rather than routine administrative operations.

Separating emergency administrative access from routine administration reduces unnecessary use of highly privileged directory permissions.

![Emergency Administrator](../screenshots/02-tenant-configuration/emergency-admin-role.png)

## Design Decisions

### Cloud-Only Identity

A cloud-only identity model was selected to avoid unnecessary dependencies on on-premises Active Directory infrastructure.

This approach supports the independent management of identities within Microsoft Entra ID.

### Microsoft Entra ID Free

Microsoft Entra ID Free was selected to minimise licensing costs while providing the identity management capabilities required for the sandbox environment.

Premium identity security and privileged access management capabilities are outside the current licensing scope.

### Microsoft-Managed Domain

A Microsoft-managed domain was selected to establish a consistent organisational identity without requiring additional domain registration costs.

Internal user principal names were updated to align with the HurkSystems organisation.

### Security Defaults

Security Defaults were retained to provide baseline identity protection without requiring premium Microsoft Entra ID licensing.

This provides an appropriate starting point for the sandbox environment.

### Least-Privilege Administration

Dedicated administrative roles were assigned according to operational requirements rather than granting Global Administrator permissions for routine activities.

Identity administration and Azure resource administration are managed separately.

### Emergency Administrative Access

A dedicated emergency administrator account was established to provide an alternative privileged access path.

The account is reserved for emergency tenant administration and recovery.

## Validation

The following checks were performed:

- [x] Microsoft Entra tenant display name configured.
- [x] Additional Microsoft-managed domain configured.
- [x] Primary domain configuration verified.
- [x] Internal user principal names updated.
- [x] Cloud-only identity model established.
- [x] Security Defaults verified as enabled.
- [x] Daily administrator Microsoft Authenticator registration verified.
- [x] Daily administrator directory roles verified.
- [x] Emergency administrator Global Administrator role verified.
- [x] Azure resource access elevation setting verified as disabled.

## Limitations

Microsoft Entra ID Free provides baseline identity management and security capabilities but does not include all advanced identity protection and governance features.

The following limitations apply to the current environment:

- Custom Conditional Access policies are not implemented due to licensing limitations.
- Privileged Identity Management (PIM) is not implemented due to licensing limitations.
- Multifactor authentication registration has been evidenced for the daily administrator account but has not been independently validated for every user.
- Emergency administrator recovery procedures have not been formally tested.
- The emergency access configuration uses a single dedicated account rather than the multiple emergency access accounts recommended for production environments.

Security Defaults provide baseline protection but do not offer the granular policy configuration available through Conditional Access.

These limitations are accepted within the scope of the HurkSystems sandbox environment.

## AZ-104 Alignment

This phase supports the Manage Azure identities and governance objective of the Microsoft Azure Administrator (AZ-104) certification.

Relevant skills and concepts include:

- Managing Microsoft Entra ID users.
- Managing Microsoft Entra directory roles.
- Understanding Microsoft Entra ID tenant configuration.
- Managing organisational identity domains.
- Understanding identity security and multifactor authentication.
- Applying the principle of least privilege.
- Understanding the distinction between Microsoft Entra directory roles and Azure RBAC.
- Understanding Microsoft Entra ID licensing limitations.

## Outcome

A dedicated Microsoft Entra ID tenant was configured for the HurkSystems Azure environment.

Baseline identity security controls were established through Security Defaults, administrator multifactor authentication registration and least-privilege directory role assignments.

Routine administrative access was separated from emergency administrative access to reduce unnecessary use of Global Administrator permissions.

The tenant configuration provides the identity foundation for subsequent Azure role-based access control, governance and infrastructure deployment.

## Next Phase

[03 – Identity and Access Management](03-identity-and-access-management.md)