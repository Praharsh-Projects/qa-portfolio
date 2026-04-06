# Test Cases - Login and Session Management

| TC-ID | Feature | Description | Preconditions | Steps | Expected Result | Actual Result | Status | Priority |
|---|---|---|---|---|---|---|---|---|
| TC-001 | Login | Valid login with known credentials | App reachable | 1. Open login page 2. Enter valid username/password 3. Click Login | Dashboard loads | Dashboard loaded | Pass | High |
| TC-002 | Login | Invalid password should reject | App reachable | 1. Enter valid username + invalid password 2. Click Login | Validation error shown | Error shown | Pass | High |
| TC-003 | Login | Invalid username should reject | App reachable | 1. Enter invalid username + valid password 2. Click Login | Validation error shown | Error shown | Pass | High |
| TC-004 | Login | Empty username and password | App reachable | 1. Leave fields empty 2. Click Login | Required-field errors | Error message generic, fields not individually highlighted | Fail | High |
| TC-005 | Login | Empty password only | App reachable | 1. Enter username 2. Leave password empty 3. Click Login | Password required error | Generic error only | Fail | High |
| TC-006 | Login | Empty username only | App reachable | 1. Enter password 2. Leave username empty 3. Click Login | Username required error | Username required shown | Pass | High |
| TC-007 | Login | Password masking | App reachable | 1. Type password | Characters masked | Masking works | Pass | Medium |
| TC-008 | Login | Trim whitespace in username | App reachable | 1. Enter valid username with leading/trailing spaces 2. Login | Whitespace trimmed and login accepted | Login accepted | Pass | Medium |
| TC-009 | Login | SQL-like input should be rejected safely | App reachable | 1. Enter `' OR 1=1 --` as username 2. Submit | Login rejected, no crash | Rejected cleanly | Pass | High |
| TC-010 | Session | Logout from active session | Logged in | 1. Click profile menu 2. Click Logout | Redirect to login page | Redirected to login page | Pass | High |
| TC-011 | Session | Back button after logout | Logged out from active session | 1. Press browser Back | Protected page inaccessible | Redirected to login | Pass | High |
| TC-012 | Session | Session timeout behavior | Logged in idle user | 1. Stay idle for timeout window 2. Attempt action | Redirect/login prompt | Session expired but message unclear | Fail | Medium |
