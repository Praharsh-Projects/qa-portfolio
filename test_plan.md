# Test Plan - QA Portfolio (Simulated Manual Testing)

## 1. Document Control
- Project: Manual QA Test Portfolio
- Version: 1.0
- Author: Praharsh Chintu
- Date: 2026-04-06
- Test Type: Manual Functional, Negative, Boundary, and Regression

## 2. Objective
This test plan documents a structured manual QA process for a simulated software testing portfolio. The objective is to demonstrate end-to-end QA discipline across:
- test planning
- test case design
- execution tracking
- defect reporting
- regression readiness
- stakeholder-style summary reporting

## 3. Application Under Test (AUT)
Primary AUT used for execution examples:
- OrangeHRM Demo (web UI): https://opensource-demo.orangehrmlive.com/
- Restful-Booker API (API practice): https://restful-booker.herokuapp.com/apidoc/index.html

Note: This repository is an educational QA artefact set intended to simulate a realistic ALM workflow.

## 4. Scope
### In Scope
- Authentication and session management checks
- User management flows (create/search/update status)
- API endpoint validation for auth and booking CRUD
- Input validation and negative scenarios
- Boundary checks (length, required fields, invalid dates)

### Out of Scope
- Load/performance testing
- Security penetration testing
- Browser compatibility matrix beyond Chrome stable
- Mobile responsiveness validation

## 5. Test Approach
### Functional Testing
Validate expected behavior against business intent for core workflows.

### Negative Testing
Validate error handling for invalid data, unauthorized actions, and malformed requests.

### Boundary Testing
Validate behavior at value limits and date/field edge cases.

### Regression Testing
Maintain a checklist of critical workflows to execute on each build/release cycle.

## 6. Test Environment
- OS: Windows 11 / macOS 14 (simulated cross-check)
- Browser: Google Chrome 123+
- API Tooling: Postman 11.x and curl
- Documentation: Markdown-based artefacts in this repository
- Defect Evidence: Screenshot placeholders and request/response snippets

## 7. Test Data Strategy
- Dedicated valid credentials for demo login
- Invalid credentials set for negative testing
- API payload sets:
  - valid baseline booking payload
  - malformed payloads (missing fields, invalid date order)
  - token variants (valid, invalid, missing)

## 8. Entry Criteria
- AUT URL reachable
- Test data available
- Test environment configured
- Test case suite reviewed and baselined

## 9. Exit Criteria
- Planned high-priority test cases executed
- Critical and high defects logged with reproducible steps
- Regression checklist completed for core flow coverage
- Test summary report prepared with clear recommendation

## 10. Defect Severity and Priority Definitions
### Severity
- Critical: System crash/data loss/security blocker
- High: Core workflow broken, no workaround
- Medium: Partial feature impact, workaround exists
- Low: Cosmetic/minor usability issue

### Priority
- P1: Fix immediately for release
- P2: Fix in current sprint/release
- P3: Can defer if schedule constrained

## 11. Risks and Mitigations
- Risk: Demo environment instability may produce inconsistent failures.
  - Mitigation: Retest before logging and attach timestamped evidence.
- Risk: Shared test environment data changes unexpectedly.
  - Mitigation: Use isolated payload values and re-create preconditions per run.
- Risk: Ambiguous expected behavior in public demo apps.
  - Mitigation: Document assumptions in each test case/defect.

## 12. Deliverables
- `test_plan.md`
- `test_cases/TC_login.md`
- `test_cases/TC_user_management.md`
- `test_cases/TC_api_endpoints.md`
- `defects/BUG-001.md` to `defects/BUG-005.md`
- `regression_checklist.md`
- `test_summary_report.md`
- `README.md`

## 13. Approval and Sign-off (Simulated)
- QA Analyst: Completed
- QA Lead Review: Completed
- Release Recommendation: Conditional Go (pending high-priority defects)
