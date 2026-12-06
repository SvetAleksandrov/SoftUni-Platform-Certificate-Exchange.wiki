



# SecureCert Portal – Business and Technical Documentation

**Project:** SecureCert Portal  
**Author:** Svetoslav Aleksandrov  
**Educational Program:** SoftUni – ASP.NET Fundamentals & ASP.NET Advanced  
**Application Type:** Web-based Certificate Exchange and Management Platform  
**Technology:** ASP.NET Core MVC / .NET 8  

---

## Table of Contents

1. Executive Summary
2. Business Background
3. Business Problem
4. Proposed Solution
5. Project Scope
6. Stakeholders and User Roles
7. Business Requirements
8. Business Processes
9. Certificate Lifecycle
10. Functional Modules
11. Application Architecture
12. Technology Stack
13. Data Model
14. Application Security
15. Concurrency Management
16. Audit and Traceability
17. User Interface
18. Automated Testing and Quality Assurance
19. Continuous Integration
20. Local Development and Deployment
21. Operational Risks and Mitigation
22. Future Development Roadmap
23. Educational Objectives
24. Project Limitations
25. Demonstration Scenario
26. Conclusion

---

## 1. Executive Summary

SecureCert Portal is a web-based application designed to centralize, standardize, and improve the exchange of public SSL/TLS certificates between organizations.

The project originates from a real business requirement identified in a professional environment where organizations regularly exchange certificates to establish and maintain secure communication between information systems.

The application introduces a structured digital workflow for:

- Organization registration.
- Client user administration.
- Secure user onboarding.
- Certificate submission.
- Certificate validation.
- Administrative certificate review.
- Certificate lifecycle monitoring.
- Audit and operational traceability.

Although developed within the SoftUni educational program, the project is designed around practical business requirements rather than a purely theoretical scenario.

The long-term vision is to establish a foundation for an enterprise-grade certificate exchange and lifecycle management platform.

---

## 2. Business Background

Modern organizations rely on secure communication between internal systems, external partners, service providers, and third-party applications.

SSL/TLS certificates are commonly involved in establishing trusted and encrypted communication channels.

Typical business scenarios include:

- Business-to-business system integrations.
- Communication between financial institutions.
- External service provider integrations.
- API-based communication.
- Mutual TLS authentication.
- Communication between enterprise platforms.
- Certificate replacement and renewal activities.

Organizations must periodically exchange, validate, renew, and replace public certificates.

These activities often involve multiple business and technical stakeholders.

Without centralized management, certificate exchange becomes increasingly complex as the number of organizations, integrations, users, and certificates grows.

---

## 3. Business Problem

Traditional certificate exchange processes frequently depend on:

- Email communication.
- Shared network folders.
- Manual document exchange.
- Spreadsheet-based certificate inventories.
- Manual certificate validation.
- Individual employee knowledge.
- Unstructured approval processes.

### 3.1. Operational Challenges

The traditional approach creates several challenges:

- Limited visibility into certificate status.
- Difficulty identifying the latest submitted certificate.
- Inconsistent communication between organizations.
- Manual tracking of certificate expiration dates.
- Lack of centralized ownership.
- Increased administrative effort.
- Limited historical information.
- Dependency on individual employees.

### 3.2. Security and Compliance Challenges

Potential security and compliance concerns include:

- Unauthorized access to certificate information.
- Incorrect association between certificates and organizations.
- Missing approval history.
- Insufficient audit information.
- Accidental processing of incorrect certificate files.
- Inconsistent access control.
- Uncontrolled modification of business records.

### 3.3. Business Impact

These challenges may contribute to:

- Operational incidents.
- Delayed system integrations.
- Communication failures.
- Certificate expiration incidents.
- Increased operational costs.
- Reduced process transparency.
- Difficulties during internal and external audits.

---

## 4. Proposed Solution

SecureCert Portal introduces a centralized platform for managing the certificate exchange process.

Instead of relying on fragmented communication channels, organizations interact through a controlled web application.

### Traditional Process

    External Organization
            |
            v
          Email
            |
            v
    Manual Certificate Validation
            |
            v
    Spreadsheet / Shared Folder
            |
            v
    Internal Technical Processing

### Proposed Digital Process

    External Organization
            |
            v
    SecureCert Portal
            |
            v
    Certificate Submission
            |
            v
    Certificate Validation
            |
            v
    Administrative Review
            |
            v
    Recorded Decision and Audit History
            |
            v
    Internal Technical Processing

The proposed solution separates certificate exchange and administrative review from the technical deployment of certificates into production infrastructure.

---

## 5. Project Scope

### 5.1. In Scope

The current application covers:

- Organization management.
- Client user management.
- Authentication.
- Role-based authorization.
- Organization-level data isolation.
- Temporary password onboarding.
- Mandatory initial password change.
- Public certificate submission.
- Certificate metadata extraction.
- Certificate validation.
- Certificate review.
- Certificate status management.
- Audit information.
- Search, filtering, sorting, and grouping.
- Responsive user interfaces.
- Automated testing.
- Continuous integration.
- Optimistic concurrency management.
- Centralized reusable validation and application constants.

### 5.2. Out of Scope

The current implementation does not include:

- Certificate issuance.
- Certificate Authority functionality.
- Private key management.
- Automated certificate deployment.
- Automated configuration of external infrastructure.
- Active Directory integration.
- Corporate mail gateway integration.
- Enterprise Single Sign-On.
- Full-scale enterprise PKI management.

These capabilities may be considered in future development phases.

---

## 6. Stakeholders and User Roles

### 6.1. Business Stakeholders

Potential stakeholders in a real enterprise implementation include:

| Stakeholder | Responsibility |
|---|---|
| External Organization | Provides public certificates |
| Client User | Submits and monitors certificates |
| Platform Administrator | Manages organizations, users, and certificate reviews |
| IT Operations | Performs internal technical activities |
| Information Security | Defines security requirements |
| Risk and Compliance | Defines control and audit requirements |
| Business Process Owner | Owns the overall certificate exchange process |

The current application implements Administrator and Client User roles.

Other stakeholders represent potential participants in a wider enterprise operating model.

### 6.2. Administrator

The Administrator is responsible for platform management and administrative certificate processing.

Responsibilities include:

- Registering organizations.
- Managing organization information.
- Creating client user accounts.
- Associating users with organizations.
- Managing authorized user information.
- Reviewing submitted certificates.
- Recording certificate review decisions.
- Monitoring certificate status.
- Accessing relevant audit information.

### 6.3. Client User

The Client User represents a registered organization.

Responsibilities include:

- Authenticating using assigned credentials.
- Changing the temporary password.
- Submitting public SSL/TLS certificates.
- Providing required certificate information.
- Monitoring permitted certificate submissions.
- Reviewing available certificate status information.

Client users must not have access to administrative functionality or unauthorized data belonging to other organizations.

### 6.4. Responsibility Matrix

| Activity | Administrator | Client User |
|---|---|---|
| Create Organization | Yes | No |
| Manage Organizations | Yes | No |
| Create Client User | Yes | No |
| Associate Users with Organizations | Yes | No |
| Change Own Password | Yes | Yes |
| Submit Certificate | According to permissions | Yes |
| Review Certificate | Yes | No |
| Record Review Decision | Yes | No |
| View Authorized Certificate Information | Yes | Yes |
| Access Administrative Audit Information | Yes | No |
| Deploy Certificate to Infrastructure | Outside application scope | Outside application scope |

---

## 7. Business Requirements

### 7.1. Functional Requirements

| ID | Requirement |
|---|---|
| BR-001 | The system shall support organization registration. |
| BR-002 | The system shall support organization management. |
| BR-003 | Administrators shall be able to create client users. |
| BR-004 | Client users shall be associated with organizations. |
| BR-005 | New users shall receive temporary credentials. |
| BR-006 | New users shall change their temporary password during onboarding. |
| BR-007 | The system shall enforce authentication and authorization. |
| BR-008 | Client users shall be able to submit public SSL/TLS certificates. |
| BR-009 | The system shall process supported certificate files. |
| BR-010 | The system shall extract relevant certificate metadata. |
| BR-011 | Administrators shall be able to review submitted certificates. |
| BR-012 | The system shall record certificate review decisions. |
| BR-013 | Authorized users shall be able to monitor certificate information. |
| BR-014 | The system shall maintain relevant audit information. |
| BR-015 | Management screens shall support efficient information retrieval. |
| BR-016 | The system shall prevent unauthorized cross-organization access. |
| BR-017 | Protected records shall support optimistic concurrency management. |

### 7.2. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-001 | The application shall provide a responsive web interface. |
| NFR-002 | The application shall apply server-side validation. |
| NFR-003 | The application shall enforce role-based access control. |
| NFR-004 | Sensitive configuration shall be handled securely. |
| NFR-005 | The application shall provide controlled error handling. |
| NFR-006 | Core business functionality shall be covered by automated tests. |
| NFR-007 | The project shall support automated build and test execution. |
| NFR-008 | The source code shall be maintained through version control. |
| NFR-009 | The application shall support maintainable software architecture. |
| NFR-010 | The application shall provide technical and business documentation. |

---

## 8. Business Processes

### 8.1. Organization Registration

```mermaid
flowchart TD
    A[Administrator Login] --> B[Open Organizations]
    B --> C[Create Organization]
    C --> D[Enter Organization Information]
    D --> E{Information Valid?}
    E -->|No| D
    E -->|Yes| F[Save Organization]
    F --> G[Organization Available]
```

The administrator creates the organization before registering its client users.

The organization becomes the primary business entity used for associating users and certificate submissions.

### 8.2. Client User Onboarding

```mermaid
flowchart TD
    A[Administrator] --> B[Create Client User]
    B --> C[Associate User with Organization]
    C --> D[Generate Temporary Password]
    D --> E[Provide Initial Access Information]
    E --> F[Client User Login]
    F --> G[Mandatory Password Change]
    G --> H[Access Authorized Functionality]
```

Initial credentials are communicated through an approved process.

Automated delivery through a corporate email gateway is considered a future enhancement.

### 8.3. Certificate Submission

```mermaid
flowchart TD
    A[Client User Login] --> B[Open Certificate Submission]
    B --> C[Enter Required Information]
    C --> D[Upload Public Certificate]
    D --> E{Validation Successful?}
    E -->|No| F[Display Validation Information]
    F --> C
    E -->|Yes| G[Save Certificate Submission]
    G --> H[Available for Administrative Review]
```

The system validates submitted information and processes the supported public certificate file.

Invalid submissions must not continue through the successful submission workflow.

### 8.4. Administrative Certificate Review

```mermaid
flowchart TD
    A[Administrator Login] --> B[Open Certificates]
    B --> C[Select Certificate Submission]
    C --> D[Review Certificate Information]
    D --> E{Review Decision}
    E -->|Approved| F[Record Approval]
    E -->|Rejected| G[Record Rejection]
    F --> H[Update Certificate Status]
    G --> H
    H --> I[Record Relevant Audit Information]
```

Administrative approval represents a recorded review decision.

It does not automatically deploy the certificate into external production infrastructure.

### 8.5. Certificate Replacement

Certificate replacement is a recurring business activity.

The conceptual process includes:

1. Identification of an expiring or replaced certificate.
2. Preparation of a new public certificate by the organization.
3. Submission of the replacement certificate.
4. Validation of the new certificate.
5. Administrative review.
6. Recording of the review decision.
7. Internal technical processing outside the application.

Automated expiration notifications and automated certificate deployment are planned future capabilities.

---

## 9. Certificate Lifecycle

The application supports the exchange and administrative management portions of the certificate lifecycle.

```mermaid
flowchart LR
    A[Certificate Preparation] --> B[Submission]
    B --> C[Validation]
    C --> D[Administrative Review]
    D --> E[Review Decision]
    E --> F[Lifecycle Monitoring]
    F --> G[Replacement]
    G --> B
```

### 9.1. Certificate Information

Relevant certificate metadata may include:

- Organization.
- Hostname.
- Subject.
- Issuer.
- Certificate thumbprint.
- Valid From.
- Valid To.
- Submission date.
- Certificate status.
- Review information.

### 9.2. Certificate Status Management

The business lifecycle distinguishes between:

- Newly submitted certificates.
- Certificates awaiting review.
- Administratively approved certificates.
- Administratively rejected certificates.
- Certificates approaching expiration.
- Expired certificates.

These are conceptual business states and lifecycle conditions.

The persisted `CertificateStatus` values are `Draft`, `Submitted`, `UnderReview`, `Approved`, and `Rejected`. Expiration is a validity-date condition rather than a separate persisted status.

Certificate validity and administrative approval are separate concepts.

An approved certificate may subsequently expire, and a technically valid certificate may still require administrative approval.

---

## 10. Functional Modules

### 10.1. Authentication and Identity

The authentication module manages application access through ASP.NET Core Identity.

Responsibilities include:

- User authentication.
- User session management.
- Password management.
- Role management.
- Access control.
- Mandatory initial password change.

### 10.2. Organization Management

Provides administrators with centralized organization management.

The module supports:

- Organization registration.
- Organization information management.
- Organization status management.
- Organization search.
- Filtering.
- Sorting.
- Grouping.
- User association.

### 10.3. User Management

Provides administrators with controlled management of client users.

Relevant user information includes:

- First Name.
- Last Name.
- Email.
- Phone.
- Department.
- Job Title.
- Organization.

The module supports administrator-managed onboarding and organization association.

### 10.4. Certificate Management

The Certificate Management module provides centralized access to submitted public certificates.

Responsibilities include:

- File submission.
- Certificate information processing.
- Certificate metadata extraction.
- Certificate validation.
- Certificate information presentation.
- Search and filtering.
- Certificate lifecycle visibility.

Management screens provide access to relevant certificate information, including validity dates and submission dates.

### 10.5. Certificate Review

Provides administrators with a structured process for reviewing certificate submissions.

Responsibilities include:

- Reviewing submitted certificate information.
- Making administrative review decisions.
- Recording review information.
- Updating the relevant certificate status.

### 10.6. Certificate Audit

Provides traceability for relevant certificate-related business activities.

Audit information supports:

- Historical review.
- Operational transparency.
- Accountability.
- Investigation of certificate-related activities.

### 10.7. Dashboard and Navigation

The application provides role-oriented access to relevant functionality.

Administrators and client users receive access to the functionality permitted by their assigned roles and authorization rules.

---

## 11. Application Architecture

### 11.1. Architectural Overview

SecureCert Portal follows the ASP.NET Core MVC architectural pattern.

```mermaid
flowchart TD
    A[Administrator] --> C[Web Browser]
    B[Client User] --> C

    C --> D[Razor Views and Bootstrap]
    D --> E[ASP.NET Core MVC Controllers]

    E --> F[Business Logic and Validation]
    E --> G[ASP.NET Core Identity]

    F --> H[Entity Framework Core]
    G --> H

    H --> I[Microsoft SQL Server]
    F --> J[Certificate File Storage]
```

The architecture separates user interaction, request processing, business rules, authentication, and persistence.

### 11.2. Presentation Layer

Technologies:

- Razor Views.
- HTML.
- CSS.
- Bootstrap.
- JavaScript.

Responsibilities:

- Rendering application pages.
- Presenting business information.
- Collecting user input.
- Displaying validation messages.
- Providing responsive navigation.
- Supporting search and filtering interactions.

### 11.3. Application Layer

The application layer is responsible for:

- HTTP request processing.
- Controller actions.
- Business workflow execution.
- Authorization enforcement.
- Input validation.
- Certificate processing.
- Application-level error handling.

### 11.4. Data Access Layer

Entity Framework Core provides access to the relational database.

Responsibilities include:

- Entity persistence.
- Entity relationships.
- Database queries.
- Database migrations.
- Data updates.
- Concurrency management.

### 11.5. Identity and Security Layer

ASP.NET Core Identity provides the foundation for:

- User accounts.
- Password hashing.
- Authentication.
- Role-based authorization.
- User session management.
- Identity-related data persistence.

### 11.6. Certificate Storage

Certificate file handling is separated from ordinary public web content.

The application is intended to process public certificate files rather than private cryptographic keys.

Access to certificate-related functionality must remain subject to authorization and validation rules.

### 11.7. Architectural Principles

The project follows these architectural objectives:

- Separation of concerns.
- Maintainability.
- Controlled data access.
- Secure-by-design principles.
- Testability.
- Extensibility.
- Business-oriented domain modeling.

### 11.8. Centralized Constants and Validation

The application introduces a centralized Common directory to improve maintainability, consistency, and code reusability.

#### Directory Structure

```text
Common/
├── ValidationConstants.cs
├── ValidationMessages.cs
└── ApplicationConstants.cs
```

#### Responsibilities

| Component | Responsibility |
|---|---|
| ValidationConstants | Shared validation limits and constraints |
| ValidationMessages | Reusable validation error messages |
| ApplicationConstants | Application roles and pagination settings |

#### Centralized Validation

Validation constants are referenced by Entity Models, ViewModels, Controllers, and Services where applicable.

The centralized approach includes:

- Minimum and maximum field lengths.
- Entity identifier ranges.
- Certificate file size limits.
- Supported certificate file extensions.
- Certificate hostname constraints.
- Password-related lengths.
- Audit field constraints.
- Shared validation messages.

Business validation logic remains within the corresponding application components. Entity Framework Core derives applicable database constraints from entity model attributes.

| Example constraint | Current value |
|---|---|
| Organization name | 3–150 characters |
| Certificate target hostname | Maximum 253 characters |
| Audit hostname | Maximum 255 characters |
| Certificate description | Maximum 500 characters |
| Review comment | Maximum 1000 characters |
| Certificate upload size | 256 KB (262,144 bytes) |
| Supported certificate extensions | `.cer`, `.crt`, `.pem` |
| New password form minimum | 12 characters |
| Generated temporary password | 20 characters |
| Default page size | 10 records |

Password-related constants do not replace the separate ASP.NET Core Identity password policy. Not every literal or validation rule is centralized.

#### Architectural Benefits

- Single source for shared validation values.
- Reduced code duplication.
- Reduced usage of Magic Numbers and Magic Strings.
- Improved maintainability.
- Consistent validation across application layers.
- Simplified future changes.
- Reduced risk of inconsistent validation limits.

Changes affecting database-backed constraints may require an Entity Framework Core migration.

The refactoring preserves existing validation limits, business functionality, and database structure.

### 11.9. Final User Interface Refinements

The application provides consistent styling for primary and secondary actions across business modules.

Final interface improvements include:

- Consistent outlined Cancel buttons.
- Improved text contrast.
- Improved button spacing.
- Consistent hover states.
- Keyboard focus visibility.
- Centralized CSS styling through portal-ui.css.

These improvements apply to organization, user, and certificate management forms.

The changes are presentation-related and do not modify business logic or database structure.

---

## 12. Technology Stack

| Technology | Purpose |
|---|---|
| C# | Application development |
| .NET 8 | Application runtime |
| ASP.NET Core MVC | Web application framework |
| ASP.NET Core Identity | Authentication and authorization |
| Entity Framework Core | Object-relational mapping |
| Microsoft SQL Server | Relational data storage |
| SQL Server LocalDB | Local development environment |
| Razor Views | Server-side page rendering |
| Bootstrap | Responsive user interface |
| JavaScript | Client-side interactions |
| xUnit | Automated .NET testing |
| Browser Automation | End-to-end user scenario testing |
| Git | Source code version control |
| GitHub | Source code repository |
| GitHub Actions | Continuous integration |
| Visual Studio | Development environment |

---

## 13. Data Model

### 13.1. Core Business Entities

| Entity | Description |
|---|---|
| Organization | Represents a registered organization |
| ApplicationUser | Represents an application user with an optional organization association |
| CertificateSubmission | Represents a certificate submission |
| CertificateReview | Represents certificate review information |
| CertificateAuditEvent | Represents a certificate-related audit event |

### 13.2. Conceptual Entity Relationships

```mermaid
erDiagram
    ORGANIZATION o|--o{ APPLICATION_USER : associates
    ORGANIZATION ||--o{ CERTIFICATE_SUBMISSION : owns
    CERTIFICATE_SUBMISSION ||--o| CERTIFICATE_REVIEW : reviewed_through
    CERTIFICATE_SUBMISSION o|--o{ CERTIFICATE_AUDIT_EVENT : tracked_by
```

This diagram represents the conceptual business domain.

The implemented database schema, foreign keys, entity configuration, and migration history remain the authoritative technical definition.

### 13.3. Organization

Represents the registered business organization participating in the certificate exchange process.

Responsibilities include:

- Organization identification.
- Organization registration information.
- Organization status.
- Association with client users.
- Association with certificate submissions.

### 13.4. ApplicationUser

Extends the ASP.NET Core Identity user model with application-specific information.

Responsibilities include:

- User identity.
- Personal and professional information.
- Authentication.
- Role assignment.
- Organization association.
- User onboarding.

The organization association is implemented directly through `ApplicationUser.OrganizationId` and the `Organization` navigation property. The foreign key is nullable for internal users. There is no separate organization-user junction entity.

Certificate submissions also retain the submitting user identifier (`UploadedByUserId`); this is not shown as a configured foreign key in the ER diagram.

### 13.5. CertificateSubmission

Represents a submitted public SSL/TLS certificate.

Responsibilities include:

- Certificate identification.
- Organization association.
- Submission information.
- Certificate metadata.
- Certificate validity period.
- Certificate status.

### 13.6. CertificateReview

Represents administrative review information associated with certificate submissions.

Responsibilities include:

- Review decisions.
- Review information.
- Administrative accountability.
- Historical review information.

### 13.7. CertificateAuditEvent

Represents a relevant certificate-related business event.

Responsibilities include:

- Activity traceability.
- Historical information.
- Operational accountability.

---

## 14. Application Security

Security is a core design consideration because the application manages information associated with trusted system communication.

### 14.1. Authentication

The application uses ASP.NET Core Identity for user authentication.

Authentication establishes the identity of the user before access to protected functionality is granted.

### 14.2. Role-Based Authorization

Authorization separates administrative functionality from client user functionality.

```mermaid
flowchart TD
    A[Incoming Request] --> B{Authenticated?}
    B -->|No| C[Authentication Required]
    B -->|Yes| D{Required Permissions?}
    D -->|No| E[Access Denied]
    D -->|Yes| F{Organization Access Allowed?}
    F -->|No| E
    F -->|Yes| G[Execute Authorized Operation]
```

Role-based authorization must be enforced on the server side.

Hiding navigation elements alone is not considered a sufficient security control.

### 14.3. Organization-Level Data Isolation

Client users must only access organizational information permitted by their assigned associations and authorization rules.

The organization boundary is a fundamental security control.

It is intended to prevent:

- Unauthorized certificate access.
- Cross-organization information disclosure.
- Unauthorized record modification.
- Access through manually modified request parameters.

### 14.4. Password Security

The user onboarding process includes:

- Administrator-managed account creation.
- Random temporary password generation.
- Mandatory initial password change.
- Password management through ASP.NET Core Identity.

Passwords must not be stored as plaintext in the application database.

### 14.5. Certificate File Security

The application is intended for public SSL/TLS certificate exchange.

Certificate handling requires:

- File validation.
- Supported certificate format verification.
- Controlled file processing.
- Controlled access to certificate-related information.
- Protection against inappropriate file submissions.

Private key exchange is outside the application scope.

### 14.6. Request and Input Protection

Application protection includes:

- Server-side input validation.
- Anti-forgery protection where applicable.
- Authorization checks.
- Controlled request processing.
- Controlled error handling.

### 14.7. Configuration Security

Sensitive configuration must not be committed to the source code repository.

Examples include:

- Production database credentials.
- Administrative passwords.
- API secrets.
- External service credentials.
- Enterprise identity integration secrets.

Production environments should use appropriate secret management mechanisms.

### 14.8. Security Boundaries

```mermaid
flowchart LR
    A[External User] --> B[Authentication Boundary]
    B --> C[Authorization Boundary]
    C --> D[Organization Boundary]
    D --> E[Business Validation Boundary]
    E --> F[Authorized Data Access]
```

### 14.9. Enterprise Security Considerations

Before production deployment, additional evaluation would be required, including:

- Penetration testing.
- Security architecture review.
- Dependency vulnerability assessment.
- Infrastructure hardening.
- Centralized security monitoring.
- Backup and recovery validation.
- Corporate security policy compliance.
- Operational access management.

The educational implementation is not an independently certified production security solution.

---

## 15. Concurrency Management

In a multi-user application, multiple administrators may attempt to modify the same record simultaneously.

Without concurrency protection, one user's changes could overwrite another user's changes.

### 15.1. Example Scenario

1. Administrator A opens a protected record.
2. Administrator B opens the same record.
3. Administrator A saves a modification.
4. Administrator B attempts to save older information.
5. The system detects a concurrency conflict.
6. The application handles the conflict instead of silently overwriting the updated record.

### 15.2. Optimistic Concurrency

SecureCert Portal implements optimistic concurrency using Entity Framework Core and RowVersion for applicable protected records.

```mermaid
sequenceDiagram
    participant A as Administrator A
    participant B as Administrator B
    participant DB as Database

    A->>DB: Read record version 1
    B->>DB: Read record version 1
    A->>DB: Save using version 1
    DB-->>A: Success - version 2
    B->>DB: Save using version 1
    DB-->>B: Concurrency conflict
```

### 15.3. Business Benefits

Concurrency management improves:

- Data consistency.
- Administrative reliability.
- Protection against lost updates.
- Multi-user workflow integrity.
- Predictability of administrative operations.

---

## 16. Audit and Traceability

Audit functionality provides historical visibility into relevant certificate-related business activities.

### 16.1. Audit Objectives

- Identify relevant business activities.
- Support historical investigation.
- Improve operational accountability.
- Provide visibility into certificate processing.
- Support administrative review.

### 16.2. Conceptual Audit Information

Depending on the recorded event, relevant audit information may include:

- Event type.
- Event date and time.
- Related certificate.
- Associated organization.
- Performing user.
- Related business activity.
- Additional event information.

### 16.3. Audit Architecture

```mermaid
flowchart TD
    A[Certificate Activity] --> B[Business Operation]
    B --> C[Application Processing]
    C --> D[Audit Event]
    D --> E[Persistent Audit Information]
    E --> F[Authorized Historical Review]
```

### 16.4. Audit Limitations

Application audit functionality does not replace:

- Enterprise security monitoring.
- Infrastructure logging.
- Centralized SIEM platforms.
- Regulatory audit solutions.
- Tamper-resistant enterprise audit storage.

These capabilities would require additional enterprise-level controls.

---

## 17. User Interface

The user interface is designed primarily for business and technical users who regularly work with structured information.

### 17.1. Design Principles

- Clear navigation.
- Consistent visual language.
- Readable information.
- Efficient administrative workflows.
- Reduced visual complexity.
- Responsive layouts.
- Predictable user interactions.

### 17.2. Organization Management Screen

Provides structured access to organization information.

Relevant functionality includes:

- Organization search.
- Registration information filtering.
- Status filtering.
- Column sorting.
- Grouping.
- Organization creation.

### 17.3. User Management Screen

Provides structured access to client user information.

The interface presents relevant personal, professional, and organizational information.

Search and sorting support efficient administration.

### 17.4. Certificate Management Screen

Provides visibility into:

- Organization.
- Hostname.
- Certificate validity dates.
- Submission date.
- Certificate information.
- Certificate status.
- Available actions.

### 17.5. Responsive Design

The application aims to display management information efficiently across different screen sizes.

Responsive tables, structured layouts, and consistent page spacing improve usability without introducing unnecessary visual complexity.

### 17.6. User Experience Objectives

The interface is intended to support professional operational activities rather than consumer-oriented visual effects.

The primary objectives are:

- Efficiency.
- Accuracy.
- Clarity.
- Predictability.
- Accessibility of relevant information.

---

## 18. Automated Testing and Quality Assurance

Automated testing is an important part of the development approach.

The project combines automated .NET tests with browser-based verification.

### 18.1. Automated .NET Tests

Automated tests focus on relevant application behavior, including:

- Business rules.
- Validation.
- Organization management.
- User management.
- Certificate management.
- Certificate review.
- Authorization.
- Organization-level access control.
- Authentication-related workflows.
- Concurrency behavior.

### 18.2. Browser-Based Testing

Browser-based testing verifies application behavior from the user's perspective.

Relevant scenarios include:

- User authentication.
- Logout.
- Navigation.
- Administrative functionality.
- Client user functionality.
- Certificate-related workflows.
- Password change workflows.
- Access restrictions.
- User interface interactions.

### 18.3. Testing Strategy

```mermaid
flowchart TD
    A[Source Code Changes] --> B[Build Verification]
    B --> C[Automated .NET Tests]
    C --> D[Browser-Based Tests]
    D --> E{Verification Successful?}
    E -->|No| F[Investigate and Correct]
    F --> A
    E -->|Yes| G[Verified Application Version]
```

### 18.4. Quality Objectives

The testing approach aims to:

- Detect regressions.
- Verify business functionality.
- Verify security-related behavior.
- Improve application reliability.
- Support maintainable development.
- Reduce dependency on manual testing.

### 18.5. Test Execution Results

The authoritative source for automated test execution results is the GitHub Actions history.

[GitHub Actions – SecureCert Portal](https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange/actions)

Test results are maintained through automated execution rather than static documentation that may become outdated.

---

## 19. Continuous Integration

GitHub Actions supports automated application verification.

### 19.1. Continuous Integration Process

```mermaid
flowchart LR
    A[Developer] --> B[Git Commit]
    B --> C[GitHub Push]
    C --> D[GitHub Actions]
    D --> E[Restore Dependencies]
    E --> F[Build]
    F --> G[Automated Tests]
    G --> H[Verification Results]
```

### 19.2. Benefits

Continuous integration provides:

- Consistent verification.
- Early detection of build errors.
- Automated regression testing.
- Improved development confidence.
- Traceable verification results.
- Reduced manual verification effort.

Continuous integration does not automatically imply production deployment.

Enterprise deployment automation remains a separate future development opportunity.

---

## 20. Local Development and Deployment

### 20.1. Development Environment

Required components:

- Visual Studio.
- .NET 8 SDK.
- Microsoft SQL Server or SQL Server LocalDB.
- Git.
- Required browser testing dependencies.

### 20.2. Repository Setup

```bash
git clone https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange.git
```

Restore project dependencies:

```bash
dotnet restore
```

### 20.3. Database Configuration

Configure the DefaultConnection connection string for the local development environment.

Sensitive configuration should be managed using appropriate development secret management mechanisms.

Apply Entity Framework Core migrations through the Visual Studio Package Manager Console:

```powershell
Update-Database
```

### 20.4. Application Build

```bash
dotnet build
```

### 20.5. Application Execution

Open the solution in Visual Studio and run the web application.

Use the configured administrator account to initialize the business environment.

### 20.6. Automated Testing

```bash
dotnet test
```

Browser-based testing may require additional setup according to the test project and GitHub Actions configuration.

### 20.7. Conceptual Production Architecture

```mermaid
flowchart TD
    A[External Organizations] --> B[HTTPS]
    B --> C[Enterprise Reverse Proxy or WAF]
    C --> D[SecureCert Portal Application]
    D --> E[SQL Server Database]
    D --> F[Controlled Certificate Storage]
    D -.-> G[Enterprise Identity Provider]
    D -.-> H[Corporate Mail Gateway]
    D -.-> I[Monitoring and Logging]
```

This diagram represents a potential future enterprise deployment architecture.

The enterprise infrastructure and integrations shown are not part of the current educational implementation.

---

## 21. Operational Risks and Mitigation

| Risk | Potential Impact | Mitigation Approach |
|---|---|---|
| Certificate Expiration | Communication interruption | Validity date visibility and future automated reminders |
| Incorrect Certificate | Integration failure | Certificate validation and administrative review |
| Unauthorized Access | Information disclosure | Authentication and authorization |
| Cross-Organization Access | Data confidentiality violation | Organization-level access control |
| Accidental Data Overwrite | Data inconsistency | Optimistic concurrency |
| Missing Review Information | Reduced accountability | Recorded review information |
| Missing Historical Information | Investigation difficulties | Certificate audit functionality |
| Invalid File Submission | Processing or security issues | Controlled file validation |
| Temporary Password Misuse | Unauthorized account access | Mandatory password change and controlled onboarding |
| Software Regression | Functional disruption | Automated testing and continuous integration |
| Database Failure | Data unavailability | Future production backup and recovery controls |
| Infrastructure Failure | Application unavailability | Future enterprise resilience architecture |

Risk mitigation is an ongoing activity and requires additional controls before production deployment.

---

## 22. Future Development Roadmap

The current application establishes a foundation for further development beyond the educational program.

### Phase 1 – Core Certificate Exchange

Scope:

- Organization management.
- Client user management.
- Certificate submission.
- Certificate validation.
- Certificate review.
- Certificate information management.

Status: Implemented within the educational project.

### Phase 2 – Application Quality and Security

Scope:

- Improved authorization.
- Organization-level data isolation.
- Controlled user onboarding.
- Mandatory initial password change.
- Automated testing.
- Browser-based testing.
- Continuous integration.
- Optimistic concurrency.
- User interface improvements.
- Centralized validation and application constants.

Status: Implemented within the Advanced development phase, subject to the latest verification results.

### Phase 3 – Enterprise Identity Integration

Potential enhancements:

- Active Directory integration.
- Microsoft Entra ID integration.
- Single Sign-On.
- Corporate identity federation.
- Centralized identity lifecycle management.
- Enterprise role mapping.

Status: Planned future development.

### Phase 4 – Communication and Notifications

Potential enhancements:

- Corporate mail gateway integration.
- Automated user onboarding notifications.
- Certificate submission notifications.
- Certificate review notifications.
- Certificate expiration reminders.
- Configurable notification policies.

Status: Planned future development.

### Phase 5 – Extended Certificate Management

Potential enhancements:

- Additional certificate file format support.
- Improved certificate chain analysis.
- Certificate replacement workflows.
- Automated certificate lifecycle monitoring.
- Advanced reporting.
- Operational dashboards.
- Certificate inventory management.

Status: Planned future development.

### Phase 6 – Enterprise Integration

Potential enhancements:

- REST API integration.
- Integration with external business systems.
- Integration with infrastructure management platforms.
- Certificate deployment automation.
- Event-driven integration.
- Enterprise monitoring.

Status: Planned future development.

### Phase 7 – Production Infrastructure

Potential enhancements:

- Containerization.
- Automated deployment pipelines.
- Production environment separation.
- High availability.
- Backup and disaster recovery.
- Centralized logging.
- Security monitoring.
- Infrastructure automation.

Status: Planned future development.

### Roadmap Overview

```mermaid
flowchart TD
    A[Phase 1 - Core Certificate Exchange] --> B[Phase 2 - Quality and Security]
    B --> C[Phase 3 - Enterprise Identity]
    C --> D[Phase 4 - Communication and Notifications]
    D --> E[Phase 5 - Extended Certificate Management]
    E --> F[Phase 6 - Enterprise Integration]
    F --> G[Phase 7 - Production Infrastructure]

    style A fill:#d1fae5,stroke:#059669,color:#064e3b
    style B fill:#d1fae5,stroke:#059669,color:#064e3b
    style C fill:#e0e7ff,stroke:#6366f1,color:#312e81
    style D fill:#e0e7ff,stroke:#6366f1,color:#312e81
    style E fill:#e0e7ff,stroke:#6366f1,color:#312e81
    style F fill:#e0e7ff,stroke:#6366f1,color:#312e81
    style G fill:#e0e7ff,stroke:#6366f1,color:#312e81
```

Green phases represent the current educational development scope.

Blue phases represent potential future development.

---

## 23. Educational Objectives

The project demonstrates the practical application of knowledge acquired through the SoftUni ASP.NET Fundamentals and ASP.NET Advanced educational program.

### 23.1. Software Development Competencies

- C# application development.
- ASP.NET Core MVC.
- Razor Views.
- Relational database design.
- Entity Framework Core.
- Database migrations.
- Domain modeling.
- Business workflow implementation.
- Input validation.
- File handling.
- Responsive web design.

### 23.2. Security Competencies

- Authentication.
- Authorization.
- Role-based access control.
- Organization-level data isolation.
- Password management.
- Controlled user onboarding.
- Secure configuration principles.
- Server-side validation.

### 23.3. Advanced Development Competencies

- Automated testing.
- Browser-based testing.
- Regression testing.
- Optimistic concurrency.
- Continuous integration.
- Application maintainability.
- Version control.
- Technical documentation.

### 23.4. Business Analysis Competencies

The project also demonstrates:

- Business problem identification.
- Business requirement definition.
- Stakeholder analysis.
- Process modeling.
- Functional scope definition.
- Risk identification.
- Solution design.
- Future roadmap development.

---

## 24. Project Limitations

SecureCert Portal is an educational application designed around a real business requirement.

The application is not intended to replace:

- A Certificate Authority.
- An enterprise PKI platform.
- A private key management system.
- A Hardware Security Module.
- An enterprise secrets management platform.
- A complete certificate deployment automation solution.
- An enterprise SIEM platform.

The application currently focuses on public certificate exchange, administrative review, and related information management.

Production adoption would require:

- Formal security assessment.
- Infrastructure preparation.
- Operational procedures.
- Business ownership.
- Enterprise governance.
- Regulatory and compliance assessment where applicable.
- Additional resilience and monitoring controls.

---

## 25. Demonstration Scenario

The following scenario can be used to demonstrate the application during the SoftUni project defense.

### Step 1 – Project Introduction

Explain:

- The real business problem.
- The limitations of email-based certificate exchange.
- The purpose of SecureCert Portal.
- The current project scope.

### Step 2 – Administrator Authentication

Demonstrate:

- Administrator login.
- Administrator dashboard.
- Role-oriented navigation.

### Step 3 – Organization Management

Demonstrate:

- Organization creation.
- Organization information.
- Search and filtering.
- Sorting and grouping.

### Step 4 – Client User Management

Demonstrate:

- Client user creation.
- Organization association.
- Temporary password generation.
- Available user management functionality.

### Step 5 – Client User Onboarding

Demonstrate:

- Login using temporary credentials.
- Mandatory password change.
- Access to client functionality.

### Step 6 – Certificate Submission

Demonstrate:

- Certificate submission.
- File validation.
- Certificate metadata.
- Certificate validity information.

### Step 7 – Administrative Certificate Review

Demonstrate:

- Administrator access to the submitted certificate.
- Review information.
- Administrative review decision.
- Certificate status.

### Step 8 – Audit and Traceability

Demonstrate available audit information related to certificate activities.

### Step 9 – Application Security

Explain:

- Role-based authorization.
- Organization-level data isolation.
- Password management.
- Server-side validation.
- Optimistic concurrency.

### Step 10 – Automated Testing

Present:

- Automated .NET test projects.
- Browser-based tests.
- GitHub Actions.
- Latest available verification results.

### Step 11 – Architecture

Explain:

- ASP.NET Core MVC.
- Entity Framework Core.
- ASP.NET Core Identity.
- Database relationships.
- Certificate storage.
- Separation of application responsibilities.
- Shared constants in the Common directory.

### Step 12 – Future Development

Present:

- Active Directory integration.
- Corporate email integration.
- Certificate expiration notifications.
- Extended certificate management.
- Enterprise infrastructure integration.
- Production deployment opportunities.

---

## 26. Conclusion

SecureCert Portal demonstrates how a real-world operational requirement can be transformed into a structured software solution.

The project combines:

- Business analysis.
- Software engineering.
- Database management.
- Application security.
- User experience design.
- Automated testing.
- Continuous integration.
- Technical documentation.

The current implementation provides a foundation for centralized public certificate exchange and administrative certificate management.

The project was intentionally developed with future enterprise expansion in mind while maintaining a manageable educational scope.

Its long-term potential extends beyond the educational program into enterprise certificate lifecycle management, system integration, operational automation, and secure business-to-business communication.

---

## Project Resources

- [GitHub Repository](https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange)
- [Project README](https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange#readme)
- [GitHub Actions](https://github.com/SvetAleksandrov/SoftUni-Platform-Certificate-Exchange/actions)

---

**Author:** Svetoslav Aleksandrov

**Project:** SecureCert Portal

**Developed as part of the SoftUni ASP.NET Fundamentals and ASP.NET Advanced Course.**




