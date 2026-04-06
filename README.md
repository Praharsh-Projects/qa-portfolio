# Manual QA Test Portfolio - Simulated Software Testing Artefacts

This repository demonstrates practical manual QA execution discipline using industry-standard artefacts: test plan, structured test case suites, defect reports, regression checklist, and a summary report.

## What This Portfolio Demonstrates
- End-to-end manual QA workflow documentation
- Functional, negative, and boundary test design
- Defect reporting with severity/priority and reproducible steps
- Regression readiness for repeated build validation
- Traceability from test case to defect to release recommendation

## Applications Under Test
- OrangeHRM Demo (UI): https://opensource-demo.orangehrmlive.com/
- Restful-Booker API: https://restful-booker.herokuapp.com/apidoc/index.html
- Test cycle date: 2026-04-06

## Repository Structure

```text
qa-portfolio/
├── test_plan.md
├── test_cases/
│   ├── TC_login.md
│   ├── TC_user_management.md
│   └── TC_api_endpoints.md
├── defects/
│   ├── BUG-001.md
│   ├── BUG-002.md
│   ├── BUG-003.md
│   ├── BUG-004.md
│   ├── BUG-005.md
│   └── screenshots/
├── regression_checklist.md
├── test_summary_report.md
└── README.md
```

## Test Approach
- Manual functional testing of core flows
- Negative testing for invalid inputs and auth failures
- Boundary testing for field lengths and date constraints
- Regression checklist for repeatable release confidence

## Tools Used
- Browser-based execution (Chrome)
- Postman / curl for API requests
- Markdown artefact tracking (simulated ALM-style documentation)
- GitHub for versioned QA evidence

## Summary Metrics
- Total executed test cases: **38**
- Passed: **33**
- Failed: **5**
- Pass rate: **86.8%**
- Defects logged: **5**

## Defect Inventory
| Defect ID | Title | Severity | Priority | Status |
|---|---|---|---|---|
| BUG-001 | Empty credentials return generic error | High | P1 | Open |
| BUG-002 | Empty password path lacks field-specific validation | High | P1 | Open |
| BUG-003 | Session timeout lacks clear message | Medium | P2 | Open |
| BUG-004 | Missing required API field returns 500 | High | P1 | Open |
| BUG-005 | Invalid date range accepted by API | Medium | P2 | Open |

## Sample Defect Screenshot
![Sample Defect Screenshot](defects/screenshots/BUG-001.png)

## How to Review This Portfolio
1. Start with [test_plan.md](test_plan.md) for scope and methodology.
2. Review the case suites in [`test_cases/`](test_cases/).
3. Inspect logged defects in [`defects/`](defects/).
4. Use [regression_checklist.md](regression_checklist.md) as release gate.
5. Read [test_summary_report.md](test_summary_report.md) for metrics and recommendation.

## Notes
This is a simulated QA artefact project intended to demonstrate testing process quality and documentation standards for manual QA roles.
