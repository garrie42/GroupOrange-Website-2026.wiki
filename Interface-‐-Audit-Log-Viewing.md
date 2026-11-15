**Authors:** Stephen Garrison

# Audit Log Viewing

## Interface Overview

The Audit Log Viewing interface lets System Administrators review a record of important activity in PatientPath. It supports HIPAA accountability by showing who did what and when, including sign-ins, record access, referral changes, and consent decisions. Administrators can narrow the log to investigate a specific user, event type, or time period.

## Primary Users

- System Administrators

## How to Access

1. Sign in and open [Interface - System Administration](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface-%E2%80%90-System-Administration).
2. Select **Audit Logs**.

## Screen Layout (Planned)

- **Filters:** Action type, user, start date, and end date.
- **Audit log table:** Columns for timestamp, user, action type, IP address, and the affected resource.
- **Pagination:** 20 entries per page by default.

## Recorded Event Types

- **Sign-in:** Login, failed login, logout, account lockout
- **Records:** Record upload, record access
- **Referrals:** Referral created, referral status change
- **Consent and access:** Consent granted, consent revoked, access granted, access revoked, access credentials read
- **Administration:** Role change

## Related Processes

- [Process - Audit Log Review](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process-%E2%80%90-Audit-Log-Review)
- [Process - User Authentication](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process-%E2%80%90-User-Authentication)
- [Process - Patient Consent Management](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process-%E2%80%90-Patient-Consent-Management)

## Related Tasks

- View recorded system activities
- Review user access events
- Review medical record and referral activities
- Filter audit logs by available criteria
- Investigate unusual or unauthorized activity

## Prototype Status

The backend already records these events and supports filtering and pagination. The screen itself is not built yet. Step-by-step task instructions and screenshots will be added in Lab 4 as the screen is developed.