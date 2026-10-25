<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>SecureCert Portal — Wiki</span></h1><h2><span>1. Background: A Real Business Problem</span></h2><p><strong><span>SecureCert Portal originated from a real operational need in the organization where I work.</span></strong><span> As part of our business services and technical integrations, we need to receive public SSL/TLS certificates from clients and make them available for internal validation, review, and subsequent system configuration.</span></p><p><span>Collecting certificates through emails, attachments, and manual follow-ups can make it difficult to establish a consistent process: who submitted a certificate, which organization and hostname it belongs to, whether it has been checked, and what action remains outstanding.</span></p><p><span>I started building SecureCert Portal to introduce a </span><strong><span>structured, traceable, organization-based certificate exchange process</span></strong><span> for both clients and internal teams.</span></p><p><span>The same business need became the foundation for my </span><strong><span>SoftUni ASP.NET Fundamentals (September 2026)</span></strong><span> coursework. The repository contains the </span><strong><span>first working implementation within the course's scope</span></strong><span>, not the complete version required for a corporate deployment.</span></p><blockquote><p><strong><span>Implementation status:</span></strong><span> The core portal and review workflow are implemented. Corporate Active Directory (AD) integration, automated registration emails through the corporate Mail Gateway, and potentially broader certificate file-format support are planned, not currently implemented.</span></p></blockquote><h2><span>2. Business Objectives</span></h2><p><span>The intended service should:</span></p><ul><li><p><span>Give clients a designated place to submit public certificates instead of relying on email attachments.</span></p></li><li><p><span>Associate every submission with a specific </span><strong><span>client organization, hostname, uploader, and submission date</span></strong><span>.</span></p></li><li><p><span>Perform initial technical checks before an internal team processes a certificate.</span></p></li><li><p><span>Support a controlled </span><strong><span>approval or rejection</span></strong><span> decision with a visible status.</span></p></li><li><p><span>Make it easier for internal teams to find the right certificate and follow its processing history.</span></p></li><li><p><span>Provide a foundation for corporate identity and messaging integrations in a later release.</span></p></li></ul><p><strong><span>Business boundary:</span></strong><span> The current portal handles submission, technical validation, review, and authorized download. It does not automatically install certificates into internal target systems.</span></p><h2><span>3. Current Implementation vs. Planned Corporate Features</span></h2>
Capability | Current Version | Corporate Direction
-- | -- | --
Organization Management | Implemented | Retain and extend
Client User Management | Implemented | Corporate identity integration
First Login Password Change | Implemented | Adapt to enterprise identity flows
Certificate Upload | Implemented | Extend supported formats if needed
Certificate Validation | Implemented | Enhanced validation
Certificate Review | Implemented | Extend internal processing workflow
Role-Based Access | Implemented | Enterprise identity governance
Active Directory Integration | Not implemented | Planned
Registration Emails | Not implemented | Planned through Mail Gateway
Additional Certificate Formats | Under consideration | Future enhancement

<h2><span>11. Frequently Asked Questions</span></h2><p><strong><span>Why was SecureCert Portal created?</span></strong></p><p><span>The application was initiated to address a real certificate-collection and tracking problem in the organization where I work. The SoftUni course provided the opportunity to develop the first working version.</span></p><p><strong><span>Is SecureCert Portal already integrated with corporate Active Directory?</span></strong></p><p><span>No. AD integration is planned for the corporate implementation.</span></p><p><strong><span>Are registration emails automatically sent to clients?</span></strong></p><p><span>Not yet. Automatic onboarding emails through the corporate Mail Gateway are a planned feature.</span></p><p><strong><span>Will additional certificate file formats be supported?</span></strong></p><p><span>Possibly. The decision depends on business requirements and the necessary security controls.</span></p><p><strong><span>Can Clients access certificates belonging to other organizations?</span></strong></p><p><span>The current application is designed to restrict Client access to their assigned organization.</span></p><p><strong><span>Does Approved mean that a certificate is trusted by browsers?</span></strong></p><p><span>No. Approval represents an administrative decision. Complete certification-chain and revocation validation are not implemented.</span></p><p><strong><span>Where can I find installation and configuration instructions?</span></strong></p><p><span>See the </span><a href="https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange#readme"><span>project README</span></a><span>.</span></p><h2><span>12. Project Vision</span></h2><p><span>SecureCert Portal is intended to evolve from its initial ASP.NET Core coursework implementation into a more comprehensive corporate service for exchanging and reviewing client certificates.</span></p><p><span>The initial version establishes the essential organization, user, certificate upload, validation, and approval workflows.</span></p><p><span>Future development will focus on connecting these workflows to the existing corporate environment, reducing manual onboarding activities, and extending the platform according to operational business requirements.</span></p><div><hr></div><p><strong><span>Project Repository:</span></strong><span> </span><a href="https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange"><span>SoftUni Platform Certificate Exchange</span></a></p><p><strong><span>Current Milestone:</span></strong><span> Working ASP.NET Fundamentals coursework implementation.</span></p><p><strong><span>Long-Term Objective:</span></strong><span> A corporate certificate exchange and review service addressing an existing operational business need.</span></p></body></html><!--EndFragment-->
</body>
</html># SecureCert Portal — Wiki

## 1. Background: A Real Business Problem

**SecureCert Portal originated from a real operational need in the organization where I work.** As part of our business services and technical integrations, we need to receive public SSL/TLS certificates from clients and make them available for internal validation, review, and subsequent system configuration.

Collecting certificates through emails, attachments, and manual follow-ups can make it difficult to establish a consistent process: who submitted a certificate, which organization and hostname it belongs to, whether it has been checked, and what action remains outstanding.

I started building SecureCert Portal to introduce a **structured, traceable, organization-based certificate exchange process** for both clients and internal teams.

The same business need became the foundation for my **SoftUni ASP.NET Fundamentals (September 2026)** coursework. The repository contains the **first working implementation within the course's scope**, not the complete version required for a corporate deployment.

> **Implementation status:** The core portal and review workflow are implemented. Corporate Active Directory (AD) integration, automated registration emails through the corporate Mail Gateway, and potentially broader certificate file-format support are planned, not currently implemented.

## 2. Business Objectives

The intended service should:

- Give clients a designated place to submit public certificates instead of relying on email attachments.
- Associate every submission with a specific **client organization, hostname, uploader, and submission date**.
- Perform initial technical checks before an internal team processes a certificate.
- Support a controlled **approval or rejection** decision with a visible status.
- Make it easier for internal teams to find the right certificate and follow its processing history.
- Provide a foundation for corporate identity and messaging integrations in a later release.

**Business boundary:** The current portal handles submission, technical validation, review, and authorized download. It does not automatically install certificates into internal target systems.

## 3. Current Implementation vs. Planned Corporate Features

| Capability | Current Version | Corporate Direction |
|---|---|---|
| Organization Management | Implemented | Retain and extend |
| Client User Management | Implemented | Corporate identity integration |
| First Login Password Change | Implemented | Adapt to enterprise identity flows |
| Certificate Upload | Implemented | Extend supported formats if needed |
| Certificate Validation | Implemented | Enhanced validation |
| Certificate Review | Implemented | Extend internal processing workflow |
| Role-Based Access | Implemented | Enterprise identity governance |
| Active Directory Integration | Not implemented | Planned |
| Registration Emails | Not implemented | Planned through Mail Gateway |
| Additional Certificate Formats | Under consideration | Future enhancement |

The corporate identity architecture must distinguish between **internal employees** and **external client users**. The exact AD integration and external client authentication approach will be determined during enterprise implementation.

## 4. Application Workflow

The core business process follows these steps:

1. An Administrator creates a client organization.
2. The Administrator registers a Client user.
3. The Client receives temporary credentials through the current onboarding process.
4. The Client signs in and changes the temporary password.
5. The Client uploads a public certificate for a specific hostname.
6. SecureCert Portal performs technical validation.
7. The submission is recorded with status **Submitted**.
8. An Administrator reviews the submission.
9. The Administrator approves or rejects it.
10. The Client can view the resulting status and download an authorized certificate.

In the planned corporate version, **automated client-registration emails through the Mail Gateway** will replace or improve the manual notification step.

A secure activation or password-setting link is preferable to sending passwords in plaintext email.

## 5. User Roles and Permissions

| Operation | Administrator | Client |
|---|---|---|
| Access Dashboard | Yes | Yes |
| Manage Organizations | Yes | No |
| Create Client Users | Yes | No |
| Edit Eligible Client Users | Yes | No |
| View Certificates | All Organizations | Assigned Organization |
| Upload Public Certificates | Yes | Assigned Organization |
| Approve / Reject | Yes | No |
| Download Authorized Certificates | Yes | Yes |

**Organization isolation:** Client certificate access is restricted using the organization assigned to the authenticated user. Authorization is enforced on the server, not only through the interface.

## 6. Administrator Guide

### 6.1 Organization Management

**Navigation:** `/Organizations`

1. Open Organizations from the header.
2. Select **Create Organization**.
3. Enter the organization name, registration information, and status.
4. Save the new organization.
5. Use the table to search, sort, or group organizations.
6. Use row-level actions to inspect associated users, edit an organization, or delete it where permitted.

### 6.2 User Management

**Navigation:** `/Users`

1. Open Users.
2. Select **Create Client User**.
3. Enter the user's first name, last name, email, and optional contact details.
4. Assign the user to the correct organization.
5. Create the account.
6. Securely communicate the one-time temporary credentials.

The Users table contains:

**First Name | Last Name | Email | Phone | Department | Job Title | Organization | Action**

Available actions include:

- **Edit:** Update permitted client information.
- **Delete:** Remove eligible client accounts without protected certificate submission or review history.

Administrator accounts cannot be edited or deleted through the Client User management actions.

### 6.3 Certificate Management

**Navigation:** `/Certificates`

Administrators can view submissions from all organizations.

To review a certificate:

1. Open Certificates.
2. Find the submission using Organization, Hostname, Status, or Date filters.
3. Open Details.
4. Inspect the certificate information.
5. Choose Approve or Reject.
6. Save the review decision.

An approved submission represents an internal processing decision. It does not mean that the certificate has passed a complete PKI trust assessment.

### 6.4 Administrator Dashboard

**Navigation:** `/`

The Dashboard includes:

- Total Organizations
- Assigned Users
- Total Certificates
- Pending Certificates
- Approved Certificates
- Rejected Certificates
- Recent Certificate Submissions

## 7. Client User Guide

### 7.1 First Login

Client accounts are created by an Administrator. Public self-registration is not available.

In the current implementation, a Client signs in using a temporary password and is required to change it before accessing the normal application features.

### 7.2 Certificate Submission

1. Open Certificates.
2. Select the upload/create action.
3. Enter the target hostname.
4. Choose the public X.509 certificate file.
5. Provide a description if needed.
6. Submit the certificate.
7. Review the recorded submission status.

Current supported extensions:

- `.cer`
- `.crt`
- `.pem`

**Maximum upload size:** 256 KB.

**Important:** Never upload private keys, `.key`, `.pfx`, `.p12`, passwords, or files containing private-key material.

### 7.3 Certificate Tracking

Clients can track submissions belonging to their assigned organization.

The Certificates table includes:

- Organization
- Hostname
- Valid From
- Valid To
- Status
- Submitted At
- Actions

The table supports Live Search, date filtering, sorting, and grouping.

Authorized users can open certificate details and download the corresponding public certificate through the application.

### 7.4 Editing and Deleting Submissions

Editing and deletion are restricted to eligible submissions that have not been reviewed.

Once a review has been recorded, subsequent modifications are restricted to preserve processing history.

## 8. Certificate Validation and Technical Limitations

The current technical validation process includes:

- File extension and size checks.
- Public X.509 certificate parsing.
- Certificate validity date checks.
- Hostname matching.
- Server authentication usage checks where applicable.
- Extraction of certificate metadata, including Subject, Issuer, and Thumbprint.

### Current limitations

The application does not currently implement:

- Full certification-chain validation against trusted Certificate Authorities.
- CRL/OCSP revocation verification.
- Automated certificate installation in internal systems.
- A complete production PKI lifecycle management solution.

Certificate files are stored outside the public `wwwroot` directory. Certificate metadata and review information are stored in SQL Server through Entity Framework Core.

Downloads are handled through authorized controller actions.

## 9. Planned Corporate Integration

### 9.1 Active Directory Integration

The corporate version is expected to integrate with the organization's Active Directory and identity-management environment.

The implementation must determine how internal employees authenticate and how external client identities are created, authenticated, and governed.

**Status: Planned — not implemented in the current coursework version.**

### 9.2 Automatic Registration Emails via Mail Gateway

One of the next planned features is the **automatic sending of registration/onboarding emails when an administrator creates a new client account**.

The intended workflow is:

1. Administrator creates a Client user.
2. The application prepares a registration notification.
3. The notification is delivered through the corporate Mail Gateway.
4. The Client receives instructions for secure account activation or first login.
5. The registration and delivery result can be tracked.

The corporate implementation should address secure activation links, expiration, delivery failures, and appropriate logging.

**Status: Next planned feature.**

### 9.3 Additional Certificate File Formats

The current portal supports `.cer`, `.crt`, and `.pem`.

Based on business requirements, additional public certificate formats or encodings may be supported in later versions.

Any extension of supported formats must include technical parsing support, validation rules, and security controls.

Support for additional formats does not imply acceptance of private-key material.

**Status: Under consideration.**

### 9.4 Production Readiness

Before corporate deployment, additional work may be necessary in areas such as:

- Audit logging and operational monitoring.
- Corporate identity integration.
- Security hardening.
- Data retention and access governance.
- Backup and recovery.
- File security and content validation.
- Integration with downstream internal systems.

## 10. Technology Stack

| Component | Technology |
|---|---|
| Framework | ASP.NET Core MVC / .NET 8 |
| Programming Language | C# |
| Views | Razor Views |
| Frontend | Bootstrap, HTML, CSS, JavaScript |
| Authentication | ASP.NET Core Identity |
| Authorization | Admin and Client roles |
| ORM | Entity Framework Core 8 |
| Development Database | SQL Server LocalDB |
| Certificates | .NET X.509 APIs |

## 11. Frequently Asked Questions

**Why was SecureCert Portal created?**

The application was initiated to address a real certificate-collection and tracking problem in the organization where I work. The SoftUni course provided the opportunity to develop the first working version.

**Is SecureCert Portal already integrated with corporate Active Directory?**

No. AD integration is planned for the corporate implementation.

**Are registration emails automatically sent to clients?**

Not yet. Automatic onboarding emails through the corporate Mail Gateway are a planned feature.

**Will additional certificate file formats be supported?**

Possibly. The decision depends on business requirements and the necessary security controls.

**Can Clients access certificates belonging to other organizations?**

The current application is designed to restrict Client access to their assigned organization.

**Does Approved mean that a certificate is trusted by browsers?**

No. Approval represents an administrative decision. Complete certification-chain and revocation validation are not implemented.

**Where can I find installation and configuration instructions?**

See the [[project README](https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange#readme)](https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange#readme).

## 12. Project Vision

SecureCert Portal is intended to evolve from its initial ASP.NET Core coursework implementation into a more comprehensive corporate service for exchanging and reviewing client certificates.

The initial version establishes the essential organization, user, certificate upload, validation, and approval workflows.

Future development will focus on connecting these workflows to the existing corporate environment, reducing manual onboarding activities, and extending the platform according to operational business requirements.

---

**Project Repository:** [[SoftUni Platform Certificate Exchange](https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange)](https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange)

**Current Milestone:** Working ASP.NET Fundamentals coursework implementation.

**Long-Term Objective:** A corporate certificate exchange and review service addressing an existing operational business need.