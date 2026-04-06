# Test Cases - User Management

| TC-ID | Feature | Description | Preconditions | Steps | Expected Result | Actual Result | Status | Priority |
|---|---|---|---|---|---|---|---|---|
| TC-013 | User Mgmt | Open user management page | Admin logged in | 1. Navigate to Admin/User Management | User table appears | Table displayed | Pass | High |
| TC-014 | User Mgmt | Search by exact username | Admin logged in | 1. Enter existing username 2. Search | Matching user returned | Correct result | Pass | High |
| TC-015 | User Mgmt | Search by role filter | Admin logged in | 1. Select role 2. Search | Users in role listed | Correct list | Pass | Medium |
| TC-016 | User Mgmt | Search reset clears filters | Admin logged in | 1. Apply filters 2. Click Reset | Filters cleared | Filters cleared | Pass | Medium |
| TC-017 | User Mgmt | Add new user with valid data | Admin logged in | 1. Click Add 2. Fill required fields 3. Save | User created successfully | User created | Pass | High |
| TC-018 | User Mgmt | Add user with existing username | Admin logged in | 1. Try duplicate username 2. Save | Duplicate username validation | Validation shown | Pass | High |
| TC-019 | User Mgmt | Add user with short password | Admin logged in | 1. Enter weak/short password 2. Save | Password policy validation | Generic error, policy detail missing | Fail | Medium |
| TC-020 | User Mgmt | Cancel add user | Add user form open | 1. Fill form 2. Click Cancel | No data persisted | No user created | Pass | Low |
| TC-021 | User Mgmt | Disable user status | Existing active user | 1. Edit user 2. Set disabled 3. Save | User marked disabled | Disabled status saved | Pass | High |
| TC-022 | User Mgmt | Disabled user cannot login | Disabled user exists | 1. Attempt login as disabled user | Login denied with clear message | Denied; message unclear | Fail | High |
| TC-023 | User Mgmt | Pagination next page | Multiple users exist | 1. Click next page | Next page loads | Works correctly | Pass | Low |
| TC-024 | User Mgmt | Column sorting by username | Multiple users exist | 1. Click username column header | Asc/desc sort toggles | Works correctly | Pass | Low |
| TC-025 | User Mgmt | Delete user confirmation dialog | Existing user selected | 1. Delete user 2. Confirm dialog appears | Confirmation required before delete | Confirmation shown | Pass | High |
| TC-026 | User Mgmt | Delete user cancellation | Existing user selected | 1. Delete user 2. Cancel dialog | User not deleted | User retained | Pass | Medium |
