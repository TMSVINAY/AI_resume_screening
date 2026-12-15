# Phase N — <Phase Name>

**Phase ID:** PN  
**Depends on:** <phase or none>  
**Governing docs:** <list with sections>

## 1. Business Objective

<One or two sentences: what business outcome this phase delivers.>

## 2. Functional Scope

- <Feature 1 with requirement IDs>
- <Feature 2>

## 3. Technical Scope

<Modules, libraries, architecture touched. No new tech without ADR.>

## 4. Dependencies

<Previous phases, open questions that must be resolved, external inputs.>

## 5. Backend Requirements

1. <Specific, testable requirement with reference to API/FR IDs.>

## 6. Frontend Requirements

1. <Screen, states, validation, role visibility.>

## 7. Database Requirements

- Migration N: <tables, columns, constraints, indexes>.
- Seed data: <if any>.

## 8. API Requirements

<Endpoints and files from docs/04-api/ that must exist; OpenAPI snapshot.>

## 9. Security Requirements

<Auth, RBAC, scope, validation, audit events, security checklist IDs.>

## 10. Testing Requirements

<Unit, integration, API, frontend, E2E, evaluation, performance checks.>

## 11. Deliverables

<List of artifacts the phase must produce.>

## 12. Out of Scope

<Explicit list of later-phase items that must NOT be built.>

## 13. Acceptance Criteria

- [ ] <Observable, testable criterion.>
- [ ] <Criterion.>

## 14. Definition of Done

<Reusable DoD text: criteria checked, tests pass in CI, security items pass,
no PII/secrets, docs consistent, notes written, review recorded.>

## 15. Completion Notes (fill on completion)

```text
Status: done | partial | blocked
Tests: <command> — N passed, M failed
Security checklist: <pass/fail per item>
Known gaps:
Decisions made:
```
