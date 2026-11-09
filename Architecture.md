# Software Architecture

## 1. Architecture Overview

Nuevos Canales uses a decoupled architecture that separates the frontend, channel middleware, backend services, and external integrations. On the frontend, portal shells use Module Federation to compose independently developed Angular micro-frontends (MFEs).

## 2. Architecture Diagram

![Nuevos Canales architecture showing portal shells, micro-frontends, channel middleware, backend services, and external integrations](https://github.com/user-attachments/assets/e6cb7dac-c8e5-4708-8d7c-a5ecd59aafd8)

The diagram shows how the frontend passes identity and context to the channel middleware and how the API Gateway routes requests to backend services. It also shows the separate frontend redirect to E-Divisas.

## 3. Frontend Architecture

### 3.1 Portal Shells

| Shell | Responsibility |
| --- | --- |
| `PortalClient` | Hosts the customer-facing digital portal. |
| `PortalAdmin` | Hosts the internal portal for Wealth Management teams and relationship managers (RMs). |

The shells compose micro-frontends, manage routing and breadcrumbs, and provide identity and custody context. They also configure local development proxies and support integration with backend services.

**PortalAdmin** is the current development focus. Users start by searching for a client. After selecting a client, they can navigate to Accounts and Subaccounts, Consolidated Position, Client Portfolio, E-Divisas, Documents, and Account Activity and Transactions.

### 3.2 Micro-frontends

| Frontend module | Responsibility |
| --- | --- |
| Authentication and Registration | Sign-in, registration, migration of existing users, password recovery, additional authentication factors, and acceptance of Terms and Conditions. |
| Documents MFE | Generation and download workflows for monthly statements, annual and customized tax certificates, and banking, brokerage, and fiduciary certifications. |
| History / Movements MFE | Transaction history, date filters, loading indicators, and download notifications. |
| Client Information | Client summary and account and subaccount selection. |

The **Documents MFE** uses Ports and Adapters to separate functional logic from backend communication. It uses mock adapters during development and HTTP adapters to connect to backend services. A Strategy pattern handles different custody contexts and defines safe fallback behavior when the source context is missing or invalid.

## 4. Channel Middleware

The channel middleware centralizes capabilities shared by the digital channels.

| Capability | Responsibility |
| --- | --- |
| Authentication and authorization | Centralizes shared security mechanisms and access control. |
| Administration | Provides shared administrative capabilities for the channels. |
| Feature flags | Enable or disable features according to configuration. |
| Anti-fraud integration | Connects authentication workflows to anti-fraud controls. |

## 5. Backend Architecture

### 5.1 API Gateway and Services

The frontend accesses backend services through an API Gateway. The documented integration includes local development proxy routes such as `/digital` and versioned API paths such as `/v1`.

| Service | Responsibility |
| --- | --- |
| Documents Service | Lists available documents, retrieves form data, and supports document generation and download. |
| Client Data Service | Provides client and account information. |

### 5.2 Backend Design Principles

The project's technical enablers describe Hexagonal Architecture and Clean Architecture principles. The design separates domain models and application use cases from entry points, driven adapters, and external integrations. Reactive web entry points and repository templates help standardize service development.

## 6. External Integrations

| Integration | Purpose |
| --- | --- |
| OYD / CGE | Global entity identification. |
| Unity / Accounts API | Client and account information. |
| Enrolled Accounts | Information about enrolled accounts. |
| AWS Secrets Manager | Secure management of application secrets. |
| E-Divisas | Access to external foreign-exchange functionality through a frontend redirect. |

## 7. Identity and Context Propagation

The portal shells provide identity and custody context to the micro-frontends they host. The documented frontend-to-backend integration carries user and administrative context through the following request headers.

| Header | Context |
| --- | --- |
| `X-User-UniqueCode` | Unique user code. |
| `X-User-TypeId` | User identification type. |
| `X-User-NumberId` | User identification number. |
| `X-Is-Admin` | Administrative context indicator. |

## 8. Architectural Principles

- Separate responsibilities so teams can develop and maintain components independently.
- Reuse frontend modules across shells and keep them independent of any single custody context.
- Use API-based communication and secure integrations with external systems.
- Keep components testable and maintain a consistent user experience across channels.