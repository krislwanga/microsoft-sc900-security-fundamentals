# Module 2: Identity Principles and Concepts

## Module Overview

This module documents foundational identity and access management (IAM) concepts studied while preparing for Microsoft SC-900.

The objective is to understand how organizations manage digital identities, verify users, and control access to resources.

## 1. Identity Fundamentals

A digital identity represents a user, device, application, or service within an information system.

Examples include:

- Employee accounts
- Service accounts
- Devices
- Applications
- Managed identities

Identity and Access Management (IAM) helps organizations manage these identities and control access to resources.

## 2. Identity Providers

An identity provider (IdP) is a service that authenticates identities and provides authentication information to applications.

### Examples

- Microsoft Entra ID
- Active Directory Federation Services (AD FS)
- Okta

### Real-World Example

An employee signs into Microsoft 365 using their organizational account.

Microsoft Entra ID verifies the user's identity and enables access to authorized applications.

## 3. Authentication vs. Authorization

### Authentication

Authentication verifies an identity.

**Question:** Who are you?

Examples:

- Passwords
- Multi-Factor Authentication (MFA)
- Biometric authentication
- Passwordless authentication

### Authorization

Authorization determines what an identity is permitted to access or perform.

**Question:** What are you allowed to do?

Examples:

- Accessing SharePoint documents
- Managing Azure resources
- Resetting user passwords

## 4. Active Directory Domain Services (AD DS)

Active Directory Domain Services provides directory and identity services for traditional Windows domain environments.

### Capabilities

- Domain authentication
- Group Policy
- Computer and user management
- Organizational Units
- Kerberos authentication

### Real-World Example

An organization uses AD DS to manage employee accounts and Windows computers connected to its internal network.

## 5. Microsoft Entra ID

Microsoft Entra ID is Microsoft's cloud-based identity and access management service.

### Capabilities

- Cloud authentication
- Single Sign-On (SSO)
- Multi-Factor Authentication (MFA)
- Conditional Access
- User and group management
- Application identity management

### Real-World Example

An organization uses Microsoft Entra ID to manage employee access to Microsoft 365 and cloud applications.

## 6. Hybrid Identity

Hybrid identity combines on-premises identity systems with cloud identity services.

### Example

An organization maintains Active Directory Domain Services on-premises while synchronizing identities with Microsoft Entra ID.

This allows employees to use consistent identities across on-premises and cloud environments.

## 7. Federation

Federation establishes trust between identity systems so users can access resources across organizational or security boundaries.

### Real-World Example

An employee signs into an external application using their organization's identity provider rather than creating a separate password for that application.

## 8. Single Sign-On (SSO)

Single Sign-On allows users to authenticate once and access multiple connected applications without repeatedly entering credentials.

### Benefits

- Improved user experience
- Reduced password fatigue
- Centralized authentication

## 9. Multi-Factor Authentication (MFA)

Multi-Factor Authentication requires two or more authentication factors from different categories.

### Authentication Factors

- Something you know: Password or PIN
- Something you have: Security key or authenticator device
- Something you are: Fingerprint or facial recognition

### Real-World Example

An employee signs into Microsoft 365 using a password and approves an authentication request through Microsoft Authenticator.

## 10. Key Takeaways

- Identity represents users, devices, applications, and services.
- Authentication verifies identity.
- Authorization determines access permissions.
- Microsoft Entra ID provides cloud identity and access management.
- AD DS primarily supports traditional Windows domain environments.
- Hybrid identity connects on-premises and cloud identity systems.
- Federation enables trust between identity systems.
- SSO simplifies access to multiple applications.
- MFA strengthens authentication security.

## Skills Being Developed

- Identity and Access Management Fundamentals
- Microsoft Entra ID Concepts
- Authentication and Authorization
- Hybrid Identity
- Federation
- Single Sign-On
- Multi-Factor Authentication
- Technical Documentation

## Module Status

Documentation in progress.
