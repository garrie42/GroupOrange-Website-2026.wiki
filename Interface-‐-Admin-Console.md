**Authors:** Stephen Garrison

# Admin Console

## Interface Overview

The Admin Console is the home screen for Administrative Staff. It shows referrals that have gone inactive so staff can follow up before patient care is delayed. A scheduled job checks referrals automatically. A referral with no update for 48 hours is flagged as **Stale**, and one with no update for 72 hours is flagged as **Escalated**. Administrative Staff see referral details and status but not clinical record content.

## Primary Users

- Administrative Staff

## How to Access

1. Sign in on the [Interface - Login Screen](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface-%E2%80%90-Login-Screen) with an Administrative Staff account and complete MFA.
2. PatientPath opens the Admin Console automatically. It can also be reached from the **Admin** link in the navigation bar.

## Screen Layout

- **Summary cards:** Total Flagged Referrals, Stale Referrals (48+ hrs), and Escalated Referrals (72+ hrs).
- **Alert filter:** Shows All Referrals, only Stale, or only Escalated.
- **Flagged Referrals table:** Columns for Referral ID, Patient, Status, Receiving Provider, Inactive Time, and Alert Level.

## Related Processes

- [Process - Referral Tracking and Monitoring](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process-%E2%80%90-Referral-Tracking-and-Monitoring)
- [Process - User Authentication](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process-%E2%80%90-User-Authentication)

## Related Tasks

- Review inactive referral alerts
- Filter flagged referrals by alert level
- Identify referrals that need follow-up
- Check how long a referral has been inactive

## Note on Administrator Roles

PatientPath has two administrator roles. Administrative Staff use this console to monitor referrals. System Administrators manage users, roles, and audit logs from the [Interface - System Administration](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface-%E2%80%90-System-Administration) area, which links to the [Interface - Audit Log Viewing](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface-%E2%80%90-Audit-Log-Viewing), [Interface - User Management](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface-%E2%80%90-User-Management), and [Interface - Role and Permission Management](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface-%E2%80%90-Role-and-Permission-Management) pages.

## Prototype Status

Built in the current prototype. Stale and escalated alerts come from the referral automation job. Step-by-step task instructions and screenshots will be added in Lab 4.