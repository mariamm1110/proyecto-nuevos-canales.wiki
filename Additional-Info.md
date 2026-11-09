# Relevant Project Information

## 1. Technology Stack

### Frontend

| Category | Technologies and practices |
| --- | --- |
| Framework and components | Angular and standalone components |
| State and template control flow | Angular Signals, `@if`, and `@for` |
| Change detection and subscription cleanup | `ChangeDetectionStrategy.OnPush` and `takeUntilDestroyed` |
| Micro-frontend composition | Module Federation |
| Browser standards | Web Components and Shadow DOM |
| Internationalization | `ngx-translate` |

### Design System

The frontend uses **Orquestra**, the corporate design system and component library. Its reusable UI components help maintain a consistent experience across the portals.

### Backend

- Reactive backend services.
- Hexagonal Architecture and Clean Architecture principles.
- API Gateway for access to backend services.
- AWS Secrets Manager for secret management.

### External Integrations

- OYD / CGE.
- Unity / Accounts API.
- Enrolled Accounts.
- E-Divisas.

## 2. Glossary

| Term | Definition |
| --- | --- |
| MFE | Micro-frontend. An independently developed frontend application that a host shell integrates. |
| Shell | Host application that composes and manages micro-frontends. |
| Module Federation | Mechanism for integrating independently developed frontend modules into a host application. |
| Custody / Source | Business context that the shell passes to a micro-frontend so it can select the appropriate behavior. |
| Channel Middleware | Shared layer for security, administration, feature flags, and anti-fraud integration. |
| CGE | Global Entities Code. This term replaces the former OYD Code terminology. |
| Ports and Adapters | Architectural pattern that separates application logic from infrastructure and external integrations. |
| Strategy Pattern | Design pattern that selects an implementation based on the runtime context. |
| Orquestra | Corporate design system and reusable UI component library. |
| PBI | Product Backlog Item. An item in the Product Backlog. |
| DoD | Definition of Done. The quality criteria an Increment must meet to be considered complete. |

## 3. Repository Reference

- `Offshore-MFE-Documents-Colombia` — Documents micro-frontend for the Colombia offshore portal.

## 4. Security Practices

- Keep credentials and tokens out of source control.
- Use secret references to access values stored in the designated secret manager.
- Keep private infrastructure configurations and sensitive integration details within approved channels.
- Validate authentication and authorization behavior.
- Follow repository access and publication policies.

## 5. Continuous Improvement

- Design modular, reusable components and keep the source code maintainable.
- Test components independently and use automated quality checks.
- Integrate changes incrementally.
- Document technical decisions.