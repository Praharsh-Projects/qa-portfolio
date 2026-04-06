# Test Cases - API Endpoint Validation (Restful-Booker)

| TC-ID | Feature | Description | Preconditions | Steps | Expected Result | Actual Result | Status | Priority |
|---|---|---|---|---|---|---|---|---|
| TC-027 | Auth API | Generate token with valid credentials | API reachable | 1. POST `/auth` with valid payload | 200 + token | Token returned | Pass | High |
| TC-028 | Auth API | Invalid credentials rejected | API reachable | 1. POST `/auth` invalid payload | 200 with reason or 4xx reject per spec | 200 with "Bad credentials" | Pass | High |
| TC-029 | Booking API | Create booking valid payload | API reachable | 1. POST `/booking` with full payload | 200 + bookingid | Booking created | Pass | High |
| TC-030 | Booking API | Get booking by id | Existing booking id | 1. GET `/booking/{id}` | 200 + stored payload | Payload returned | Pass | High |
| TC-031 | Booking API | Update booking with valid token | Existing booking + token | 1. PUT `/booking/{id}` with token | 200 + updated payload | Updated payload returned | Pass | High |
| TC-032 | Booking API | Delete booking with valid token | Existing booking + token | 1. DELETE `/booking/{id}` | 201/200 success | 201 returned | Pass | High |
| TC-033 | Booking API | Update booking without token | Existing booking id | 1. PUT without auth | 403/401 unauthorized | 403 returned | Pass | High |
| TC-034 | Booking API | Delete booking with invalid token | Existing booking id | 1. DELETE with fake token | Unauthorized | 403 returned | Pass | High |
| TC-035 | Booking API | Create booking missing required field | API reachable | 1. POST payload without `lastname` | 4xx validation error | 500 returned | Fail | High |
| TC-036 | Booking API | Create booking with checkout before checkin | API reachable | 1. POST invalid date range | Validation error expected | Booking accepted | Fail | Medium |
| TC-037 | Booking API | Large name boundary value | API reachable | 1. POST 255-char `firstname` | Either accepted or clear validation | Accepted and retrievable | Pass | Low |
| TC-038 | Booking API | Invalid JSON payload | API reachable | 1. POST malformed JSON | 400 parse error | 400 returned | Pass | Medium |
