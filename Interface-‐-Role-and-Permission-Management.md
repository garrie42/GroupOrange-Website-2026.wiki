**Authors:** Stephen Garrison

# Role and Permission Management

## Interface Overview

The Role and Permission Management interface shows System Administrators which permissions each PatientPath role carries. PatientPath uses role-based access control (RBAC), so a user's permissions come from their role, not from settings on each account. This screen gives administrators one place to confirm that every role can only do what its responsibilities require.

## Primary Users

- System Administrators

## How to Access

1. Sign in and open [Interface - System Administration](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface-%E2%80%90-System-Administration).
2. Select **Roles and Permissions**.

## Screen Layout (Planned)

- **Role list:** Provider, Administrative Staff, Patient, and System Administrator, each with a short description.
- **Permission view:** The permissions assigned to the selected role, grouped by area:
  - **Records:** Upload, read, read metadata
  - **Referrals:** Create, read, update status, monitor
  - **Consent and access:** Grant consent, revoke consent, grant access, revoke access
  - **Administration:** Read audit logs, manage users, manage roles
- **Permission updates:** Controls for changing a role's permissions. Changes are recorded in the audit log.

## Related Processes

- [Process - User and Access Management](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process-%E2%80%90-User-and-Access-Management)
- [Process - Audit Log Review](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process-%E2%80%90-Audit-Log-Review)

## Related Tasks

- Review the permissions assigned to each role
- Update role permissions
- Review user access settings

## Prototype Status

The roles and their permissions are currently defined in the backend code. The screen is not built yet. In the first version it will display each role's permissions; editing permissions is planned for later. Step-by-step task instructions and screenshots will be added in Lab 4.