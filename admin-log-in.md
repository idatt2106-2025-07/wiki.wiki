# Admin Log In

**Role:** Admin

**Priority:** Low

## User Story
As an admin, I want a secure password and two‑factor authentication so I can administer the website safely.

## Acceptance Criteria
- Admin receives a link from a super‑admin to create their account.
- Admin chooses a password but has a pre‑assigned username.
- Password must meet security requirements (min 8 chars, uppercase, lowercase, number, special).
- Feedback is given if the password does not meet requirements.
- Every admin login and password change uses two‑factor authentication.
- Password‑reset e‑mail comes from super‑admin and is valid for 1 hour.
- Passwords are stored encrypted.
- Brute‑force protection is in place (e.g. login attempt limits).
