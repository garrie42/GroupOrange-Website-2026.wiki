**Authors:** Stephen Garrison

# Consent Management

## Interface Overview

The Consent Management interface is the Manage Access tab inside the Patient Portal. Patients use it to decide which providers may view their records. Each access grant is tied to a specific referral, so a patient can allow a receiving provider to see the records for that referral and take that access away later. Every grant and revocation is written to the audit log.

## Primary Users

- Patients
- Primary Care Providers (PCPs) and Specialists (affected by the patient's choices; they can only open records the patient has allowed)

## How to Access

1. Sign in and open the [Interface - Patient Portal](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface-%E2%80%90-Patient-Portal).
2. Select the **Manage Access** tab.

## Screen Layout

- **Manage Record Access header:** Shows how many providers currently have active access.
- **Grant Access button:** Opens the **Grant Record Access** dialog, where the patient picks the referral to grant access for and confirms.
- **Access list:** One entry per provider with their access status. Active entries have a **Revoke** button; revoked entries have a **Re-grant** button.
- **Revoke Record Access? dialog:** Asks the patient to confirm before access is removed.
- **Status messages:** Confirm that a change was saved or explain why it failed.

## Related Processes

- [Process - Patient Consent Management](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process-%E2%80%90-Patient-Consent-Management)
- [Process - Medical Record Management](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process-%E2%80%90-Medical-Record-Management)
- [Process - Audit Log Review](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process-%E2%80%90-Audit-Log-Review)

## Related Tasks

- View current consent permissions
- Grant consent for medical record sharing
- Withdraw previously granted consent
- Re-grant access that was revoked
- Review consent status

## Prototype Status

Built in the current prototype. Grant, revoke, and re-grant actions are working and are recorded in the audit log. Step-by-step task instructions and screenshots will be added in Lab 4.