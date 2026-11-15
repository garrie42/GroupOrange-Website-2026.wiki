
**Authors:** Jacqueline Simmons

# Referral Tracking

## Interface Overview

The Referral Tracking interface allows Primary Care Providers (PCPs) and Specialists to monitor the progress of patient referrals throughout the referral process. The prototype uses four referral statuses: **Pending**, **In Review**, **Accepted**, and **Complete**. The interface is designed to display referral status information and a history of status changes.

## Primary Users

- Primary Care Providers (PCPs)
- Specialists

## How to Access

1. Sign in and open the [Interface - Provider Dashboard](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface---Provider-Dashboard).
2. Locate the **Referral Status History** section on the dashboard.

## Screen Layout

The Referral Tracking interface includes the following components:

- **Referral List:** Displays referrals associated with the provider.
- **Referral ID:** Identifies each referral.
- **Status Badge:** Displays the referral's current status.
- **Status History:** Shows the progression of a referral through its stages.
- **Status Updates:** Supports tracking changes as referrals progress through the workflow.

## Related Interfaces

- [Interface - Provider Dashboard](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface---Provider-Dashboard)
- [Interface - Referral Creation Form](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface---Referral-Creation-Form)
- [Interface - Admin Console](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Interface---Admin-Console)

## Related Processes

- [Process - Referral Tracking and Monitoring](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process---Referral-Tracking-and-Monitoring)
- [Process - Referral Creation](https://github.com/garrie42/GroupOrange-Website-2026/wiki/Process---Referral-Creation)

## Related Tasks

- View active referrals
- Check the current referral status
- Review referral status history
- Update referral status when authorized
- Monitor referral progress

## Administrative Monitoring

Administrative Staff can monitor referrals through the Admin Console. The prototype includes referral monitoring logic that identifies referrals without updates for extended periods.

- **Stale:** Referrals without updates for 48 hours
- **Escalated:** Referrals without updates for 72 hours

## Prototype Status

The Referral Tracking interface is part of the PatientPath prototype. Referral status tracking and administrative monitoring are included in the project's design. Additional functionality, screenshots, and detailed instructions will be documented in Lab 4.
