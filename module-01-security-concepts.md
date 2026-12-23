# Module 1: Security, Compliance, and Identity Concepts

## Module Overview

This module documents foundational security, compliance, and identity concepts studied while preparing for the Microsoft SC-900 certification.

The objective is to understand how organizations protect information, manage identities, control access, and reduce security risks.

## 1. Shared Responsibility Model

The Shared Responsibility Model defines how security responsibilities are divided between a cloud provider and its customers.

### Key Concepts

- Microsoft is responsible for securing the underlying cloud infrastructure.
- Customers remain responsible for their data, identities, and access configurations.
- Responsibilities vary depending on whether the service is IaaS, PaaS, or SaaS.

### Real-World Example

An organization hosts a virtual machine in Microsoft Azure.

Microsoft manages the physical datacenter and underlying infrastructure.

The organization is responsible for managing the virtual machine's operating system, applications, identities, and security configurations.

## 2. Zero Trust Principles

Zero Trust is a security strategy based on the principle of never automatically trusting users or devices.

### Core Principles

- Verify explicitly.
- Use least privilege access.
- Assume breach.

### Real-World Example

An employee attempts to access a confidential SharePoint document.

The organization verifies the employee's identity, evaluates access requirements, and grants only the permissions necessary.

## 3. Defense in Depth

Defense in Depth uses multiple layers of security controls to protect organizational resources.

### Common Security Layers

- Physical security
- Identity and access management
- Network security
- Application security
- Endpoint security
- Data protection

### Real-World Example

An organization protects sensitive information using MFA, firewalls, endpoint protection, encryption, and access controls.

If one security control fails, additional controls help reduce the risk of compromise.

## 4. CIA Triad

The CIA Triad represents three foundational information security principles.

### Confidentiality

Ensures sensitive information is accessible only to authorized individuals.

Example: Encrypting confidential financial documents.

### Integrity

Ensures information remains accurate and unauthorized modifications can be detected.

Example: Using cryptographic hashes or digital signatures to verify document integrity.

### Availability

Ensures systems and information remain accessible when authorized users need them.

Example: Using redundant infrastructure and backups to reduce service interruptions.

## 5. Encryption and Hashing

### Encryption

Encryption transforms readable information into ciphertext to protect confidentiality.

Common encryption approaches include:

- Symmetric encryption
- Asymmetric encryption

### Hashing

Hashing produces a fixed-length digest of data.

Cryptographic hashes can help detect changes when compared against a trusted reference value.

For stronger tamper verification, organizations can use HMACs or digital signatures.

### Key Difference

Encryption protects confidentiality.

Hashing supports integrity verification.

## 6. Governance, Risk, and Compliance

### Governance

Establishes organizational policies, responsibilities, and security standards.

### Risk Management

Identifies, evaluates, and addresses potential threats to organizational assets.

### Compliance

Ensures organizational practices meet applicable laws, regulations, standards, and contractual requirements.

### Real-World Example

An organization establishes access policies, evaluates cybersecurity risks, and reviews compliance requirements when storing sensitive information in Microsoft 365.

## 7. Identity Fundamentals

Digital identity represents a user, device, application, or service within an information system.

Identity management helps organizations securely administer identities and control access to resources.

### Examples

- Employee accounts
- Service accounts
- Devices
- Applications
- Security groups

## 8. Authentication vs. Authorization

### Authentication

Authentication verifies an identity.

Question: Who are you?

Examples:

- Passwords
- Multi-Factor Authentication
- Biometric authentication

### Authorization

Authorization determines which actions and resources an authenticated identity is permitted to access.

Question: What are you allowed to do?

Examples:

- Reading SharePoint documents
- Managing Azure resources
- Resetting user passwords

## 9. Active Directory vs. Microsoft Entra ID

### Active Directory Domain Services (AD DS)

Active Directory Domain Services provides identity and directory services primarily for traditional Windows domain environments.

Common capabilities include:

- Domain authentication
- Group Policy
- Computer management
- Organizational Units

### Microsoft Entra ID

Microsoft Entra ID is Microsoft's cloud-based identity and access management service.

Common capabilities include:

- Cloud authentication
- Single Sign-On
- Multi-Factor Authentication
- Conditional Access
- Application identity management

### Key Difference

Active Directory Domain Services primarily supports traditional domain-based environments.

Microsoft Entra ID supports cloud identity and access management.

Organizations can use both services together in hybrid identity environments.

## Skills Being Developed

- Security Fundamentals
- Zero Trust Principles
- Defense in Depth
- CIA Triad
- Encryption and Hashing
- Governance, Risk, and Compliance
- Identity Management
- Authentication and Authorization
- Microsoft Entra ID Fundamentals

## Module Status

Documentation in progress.

## Zero Trust and Defense in Depth Diagram

<img width="802" height="1041" alt="sc900-zero-trust-defense-in-depth drawio (1)" src="https://github.com/user-attachments/assets/a7096f2c-3d06-4316-8caf-e4f6cb9ac535" />

