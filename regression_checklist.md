# Regression Checklist

Run this checklist on every release candidate build.

- [ ] Login with valid credentials succeeds.
- [ ] Login with invalid credentials is rejected with clear messaging.
- [ ] Empty login fields show required validation.
- [ ] Logout invalidates session.
- [ ] Browser back after logout does not expose protected views.
- [ ] User search by username returns correct result.
- [ ] Add user with valid inputs succeeds.
- [ ] Duplicate username is rejected.
- [ ] User status disable/enable persists.
- [ ] Disabled user login is blocked.
- [ ] API auth token generation works for valid credentials.
- [ ] API create booking works with valid payload.
- [ ] API update booking requires valid auth token.
- [ ] API delete booking requires valid auth token.
- [ ] API rejects malformed JSON with clear client error.
