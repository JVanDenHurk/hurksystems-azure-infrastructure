# HurkSystems – Azure Cloud Infrastructure

## Project Overview

HurkSystems is a fictional organisation used to simulate the design, implementation and management of an enterprise Microsoft Azure environment.

The project demonstrates practical cloud engineering skills through the progressive implementation of cloud infrastructure, identity and access management, security, governance and infrastructure automation.

The environment is designed to support professional development, practical cloud engineering experience and hands-on learning aligned with the Microsoft Azure Administrator (AZ-104) certification.

## Project Objectives

- Establish a secure and scalable Azure environment.
- Implement cloud governance and cost management controls.
- Configure identity and access management using the principle of least privilege.
- Design and deploy Azure virtual networking.
- Deploy and manage compute and storage resources.
- Implement infrastructure monitoring and security controls.
- Automate infrastructure deployment using Terraform.
- Implement CI/CD pipelines for infrastructure deployment.
- Maintain professional technical documentation and supporting implementation evidence.

## Environment

| Component | Configuration |
|---|---|
| Organisation | HurkSystems |
| Cloud provider | Microsoft Azure |
| Environment | Sandbox |
| Subscription | `sub-hurksystems-sandbox-001` |
| Subscription type | Pay-As-You-Go |
| Billing agreement | Microsoft Customer Agreement |
| Identity provider | Microsoft Entra ID |
| Tenant licence | Microsoft Entra ID Free |
| Identity model | Cloud-only |

## Project Roadmap

The project is divided into phases, with each phase building upon the previous configuration.

Technical documentation includes implementation details, design decisions, configuration validation, supporting evidence and relevant limitations.

Each phase also identifies relevant skills and concepts aligned with the Microsoft Azure Administrator (AZ-104) certification.

| Phase | Documentation | Status |
|---|---|---|
| 01 | [Subscription and Cost Management](docs/01-subscription-and-cost-management.md) | Completed |
| 02 | [Tenant Configuration](docs/02-tenant-configuration.md) | Completed |
| 03 | [Identity and Access Management](docs/03-identity-and-access-management.md) | Completed |
| 04 | Azure Governance | Planned |
| 05 | Resource Organisation | Planned |
| 06 | Virtual Networking | Planned |
| 07 | Compute and Storage | Planned |
| 08 | Monitoring and Security | Planned |
| 09 | Infrastructure as Code | Planned |
| 10 | CI/CD and Automation | Planned |

## Technologies

The following technologies and services are implemented progressively throughout the project:

### Cloud Platform

- Microsoft Azure
- Microsoft Entra ID
- Azure Role-Based Access Control (RBAC)
- Azure Policy
- Azure Cost Management
- Azure Resource Groups
- Azure Virtual Network
- Azure Network Security Groups
- Azure Virtual Machines
- Azure Storage
- Azure Monitor

### Infrastructure Automation

- Terraform
- GitHub
- GitHub Actions

## Documentation

Technical documentation is maintained within the `docs/` directory, with supporting configuration and validation screenshots stored within the `screenshots/` directory.

Documentation follows a consistent structure covering:

- Overview and objectives.
- Technical configuration.
- Design decisions and rationale.
- Configuration validation.
- Troubleshooting and resolution, where applicable.
- Technical and licensing limitations.
- AZ-104 alignment.
- Implementation outcomes.

This approach provides a documented record of infrastructure decisions, implementation activities and validation throughout the project.

## Disclaimer

HurkSystems is a fictional organisation. This sandbox environment is intended for professional development, technical experimentation and demonstration purposes rather than production workloads.

Configuration decisions consider the cost, licensing and operational constraints of a personal Azure sandbox.

Sensitive account information and environment identifiers are redacted from publicly available documentation and screenshots.