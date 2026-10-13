# Definition of Done (DoD)

## Purpose

The Definition of Done (DoD) establishes the quality and completion criteria that must be satisfied before a software increment can be considered complete.

Its purpose is to ensure that delivered functionality meets the expected functional, technical, integration, and quality requirements.

The criteria below are consolidated from recurring acceptance criteria and verification requirements documented in the project's PBIs.

They are presented as a proposed project-level consolidation and should be validated by the development team before being adopted as the official Definition of Done.

## 1. User Story Definition of Done

### Functional Requirements

- [ ] All acceptance criteria have been implemented and demonstrated.
- [ ] The implemented functionality behaves as expected.
- [ ] The approved Figma design has been followed.
- [ ] Responsive behavior has been verified on desktop, tablet, and mobile devices.
- [ ] No unexpected horizontal scrolling or significant visual inconsistencies remain.

### Frontend Development

- [ ] Orquestra design system components are used where applicable.
- [ ] Existing components are reused rather than unnecessarily reimplemented.
- [ ] Internationalization is implemented for Spanish, English, and Brazilian Portuguese.
- [ ] No unused or orphaned translation keys remain.
- [ ] Angular project conventions are respected.
- [ ] SOLID principles and applicable reactive development patterns are followed.
- [ ] Signals, Angular control flow, and lifecycle management conventions are applied where appropriate.

### Code Quality

- [ ] The project builds successfully without TypeScript errors.
- [ ] Lint checks pass without errors.
- [ ] Unit tests have been added or updated for modified components, services, and adapters.
- [ ] All relevant unit tests pass.
- [ ] The MFE runs successfully in standalone mode when applicable.
- [ ] Code review has been completed and approved.
- [ ] No secrets, tokens, or credentials have been committed.

## 2. Feature Definition of Done

A Feature is considered complete when:

- [ ] All associated User Stories meet the User Story DoD.
- [ ] The complete functional flow has been verified.
- [ ] The relevant MFE has been integrated into the corresponding portal shells.
- [ ] Communication through the API Gateway works correctly.
- [ ] No CORS errors remain in the validated integration flows.
- [ ] Environment-based adapter switching has been verified where applicable.
- [ ] Related technical or functional documentation has been updated.

### Example

For document generation functionality, the complete flow should be validated:

**Consult → Select → Generate → Download**

## 3. Release Definition of Done

A release is considered ready when:

- [ ] Build, lint, and automated test checks pass in the delivery pipeline.
- [ ] Deployment has been verified in the target environment.
- [ ] API Gateway and proxy configuration correspond to the intended environment.
- [ ] Feature flags have been validated.
- [ ] Applicable authentication and anti-fraud checks have been verified.
- [ ] Required stakeholder or Product Owner approval has been obtained.

## 4. Relationship to Scrum

The Definition of Done provides a shared quality standard for the increment delivered during a sprint.

It supports transparency by ensuring that completed work has been validated consistently.

A work item being marked as completed in a tracking system does not automatically prove that every DoD requirement has been independently verified.

Evidence may include:

- Successful pipeline runs.
- Unit test results.
- Approved pull requests.
- Functional validation.
- Integration verification.
- Product Owner acceptance, when applicable.

## 5. Pending Quality Standards

The available documentation does not establish:

- A mandatory minimum unit-test coverage percentage.
- A formally approved accessibility (a11y) acceptance level.

These criteria should be established with the development team before being incorporated as mandatory requirements.