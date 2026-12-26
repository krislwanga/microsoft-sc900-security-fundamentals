# Module 3: Microsoft Entra Services and Identity Types

## Module Overview

This module documents Microsoft Entra services, identity types, authentication, authorization, and licensing fundamentals studied while preparing for Microsoft SC-900.

The objective is to understand how Microsoft Entra helps organizations securely manage identities and access to applications and resources.

## 1. What Is Microsoft Entra?

Microsoft Entra is a family of identity and network access solutions designed to help organizations manage and secure access to digital resources.

### Key Services

- Microsoft Entra ID: Cloud-based identity and access management.
- Microsoft Entra ID Governance: Identity lifecycle management, access reviews, and entitlement management.
- Microsoft Entra External ID: Identity solutions for external users and customers.
- Microsoft Entra Workload ID: Security and management capabilities for application and service identities.
- Microsoft Entra Private Access: Secure access to private applications.
- Microsoft Entra Internet Access: Identity-aware security for internet and SaaS access.

## 2. Identity Types

Microsoft Entra supports different types of identities.

### User Identities

Represent people who need access to applications and resources.

Examples:
- Employees
- Administrators
- External collaborators

### Device Identities

Represent devices registered or joined to Microsoft Entra ID.

Examples:
- Company laptops
- Mobile devices
- Windows workstations

### Workload Identities

Represent applications, services, and automated processes that need to authenticate and access resources.

Examples:
- Application registrations and service principals
- Managed identities
- Automated cloud workloads

## 3. Workload Identities

Workload identities allow applications and services to authenticate without using a human user's account.

### Real-World Example

An automated application needs to access Azure Storage.

Instead of signing in using an employee's username and password, the application authenticates using its own workload identity.

## 4. Managed Identities

Managed identities are identities managed by Azure that allow supported workloads to authenticate to other services without storing credentials in application code.

### Types of Managed Identities

#### System-Assigned Managed Identity

- Associated with one Azure resource.
- Created and managed with that resource.
- Deleted when the associated resource is deleted.

#### User-Assigned Managed Identity

- Created as a separate Azure resource.
- Can be assigned to multiple supported resources.
- Has a lifecycle independent of those resources.

### Real-World Example

An Azure application uses a managed identity to authenticate to Azure Key Vault and retrieve an authorized secret.

## 5. Authentication vs. Authorization

### Authentication

Verifies the identity of a user, device, or application.

Question: Who are you?

### Authorization

Determines what actions an authenticated identity is permitted to perform.

Question: What are you allowed to do?

### Real-World Example

An employee signs into Microsoft 365 using Microsoft Entra ID.

Authentication verifies the employee's identity.

Authorization determines whether the employee can access a particular SharePoint document.

## 6. Microsoft Entra Licensing Fundamentals

Microsoft Entra capabilities depend on the organization's licensing.

### Microsoft Entra ID Free

Provides foundational identity and access management capabilities.

### Microsoft Entra ID P1

Adds advanced capabilities such as Conditional Access.

### Microsoft Entra ID P2

Adds advanced identity protection and privileged identity management capabilities.

### Important Consideration

Some Microsoft Entra services require separate licenses or additional licensing beyond Entra ID Free, P1, or P2.

Organizations should verify licensing requirements before implementing advanced identity features.

## 7. Practical IAM Use Cases

### Employee Onboarding

Create user identities and assign appropriate access when employees join an organization.

### Employee Offboarding

Disable access and remove permissions when employees leave.

### Application Access

Use groups and role assignments to manage access to business applications.

### Secure Authentication

Use MFA and Conditional Access to strengthen authentication security.

### Application Security

Use managed identities to reduce the need for stored application credentials.

## 8. Key Takeaways

- Microsoft Entra provides identity and secure access solutions.
- Microsoft Entra ID manages cloud identities and access.
- User identities represent people.
- Device identities represent devices.
- Workload identities represent applications and services.
- Managed identities help supported workloads authenticate without storing credentials.
- Authentication verifies identity.
- Authorization determines access.
- Advanced Microsoft Entra capabilities may require additional licensing.

## Skills Being Developed

- Microsoft Entra Fundamentals
- Identity and Access Management
- User and Device Identity Concepts
- Workload Identities
- Managed Identities
- Authentication and Authorization
- Identity Licensing Fundamentals
- Technical Documentation

## Module Status

Documentation in progress.
