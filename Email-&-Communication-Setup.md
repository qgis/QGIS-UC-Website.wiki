# Email & Communication Setup

This page documents the **email and communication setup** for organising a QGIS User Conference under **QGIS.org**.

The goal of this setup is to be:

* reproducible every year
* independent of individual organisers
* compatible with external organisers
* simple to understand and maintain
* easy to archive and hand over

This structure is intentionally **minimal and explicit**.

---

## Core principles

1. **Each conference edition is isolated by year**
   * No inboxes are reused across years
   * No generic aliases are used
   * Old inboxes are archived, never deleted

2. **Real inboxes handle responsibility**
   * External communication
   * Transactions
   * Decisions
   * Auditability

3. **Google Groups handle people**
   * Discussion
   * Coordination
   * Broadcast communication

4. **Pretalx is the system of record for the programme**
   * Email supports Pretalx
   * Email does not replace Pretalx

---

## Naming convention

All email addresses follow this pattern:

ucYYYY-<function>@qgis.org

Example for 2026:

uc2026@qgis.org
uc2026-programme@qgis.org
uc2026-finances@qgis.org


Using the year in the address:

* avoids cross-year confusion
* allows parallel organisation of multiple editions
* enables clean archiving
* simplifies handover to future organisers

---

## Inboxes (real mailboxes)

These are **real Google Workspace inboxes**.
They represent **institutional responsibility**, not individuals.

---

### Main conference inbox

**Name:** QGIS User Conference 2026  
**Address:** `uc2026@qgis.org`

**Purpose**
* Public contact address
* Website contact email
* Press enquiries
* General questions
* Escalation point

**Handled topics**
* Logistics
* Registration and ticketing
* Visa letters
* Accessibility requests
* Code of Conduct issues
* Press enquiries
* Anything not clearly programme or finance related

**Access**
* Conference Chair
* Selected core organisers

---

### Programme inbox

**Name:** QGIS User Conference 2026 Programme  
**Address:** `uc2026-programme@qgis.org`

**Purpose**
* Speaker communication
* CFP questions
* Schedule changes
* Withdrawals
* All programme-related email

**Pretalx configuration**
* From / Reply-To: `uc2026-programme@qgis.org`
* Public contact email: `uc2026-programme@qgis.org`

All Pretalx-generated and speaker replies must flow through this inbox.

**Access**
* Programme Chair
* Programme Co-chairs
* One backup organiser

---

### Finances inbox

**Name:** QGIS User Conference 2026 Finances  
**Address:** `uc2026-finances@qgis.org`

**Purpose**
* Sponsorship enquiries
* Contracts
* Invoices
* Payments
* Budget-related communication

**Access**
* Finance Lead
* Conference Chair

---

## Google Groups (discussion & broadcast)

Google Groups are **not inboxes**.
They are used for **communication between people**, not for transactional or sensitive email.

---

### Programme Committee group

**Name:** QGIS User Conference 2026 Programme Committee  
**Address:** `uc2026-programme-comitee@qgis.org`

**Purpose**
* Programme committee discussion
* CFP coordination
* Review timelines
* Meta-level programme decisions

**Rules**
* No speaker-specific sensitive issues
* No contracts or financial topics
* Pretalx remains the source of truth

---

### Volunteers group

**Name:** QGIS User Conference 2026 Volunteers  
**Address:** `uc2026-volunteers@qgis.org`

**Purpose**
* Volunteer announcements
* Scheduling
* On-site coordination
* One-to-many communication

**Rules**
* Not a support inbox
* Not used for individual requests

---

## Topics without dedicated inboxes

The following topics **do not have their own inboxes** by default and are handled via the main conference inbox:

* Logistics
* Registration
* Visa letters
* Accessibility
* Code of Conduct
* Press

Dedicated inboxes may be added **only if email volume justifies it**, not upfront.

---

## Access and delegation

* Inboxes are accessed via password sharing
* Access is granted based on **role**, not person
* Access is removed after the conference

External organisers may be delegates if required.

---

## End-of-year procedure

After the conference:

1. Remove all delegated access
2. Set inboxes to read-only
3. Add an auto-reply:
This mailbox is archived.
Please refer to the conference website for current contact details.

4. Keep inboxes for historical, legal, and governance reasons
Do **not** delete inboxes.

---

## Reproducing this setup for a new year

For a new conference edition (e.g. 2027):

1. Create inboxes:
uc2027@qgis.org
uc2027-programme@qgis.org
uc2027-finances@qgis.org

2. Create Google Groups:
uc2027-programme-comitee@qgis.org
uc2027-volunteers@qgis.org

3. Configure Pretalx:
* From / Reply-To → `uc2027-programme@qgis.org`
* Public contact email → `uc2027-programme@qgis.org`

4. Archive the previous year’s inboxes

---

## Summary

* Email addresses are **year-specific**
* Real inboxes represent responsibility
* Google Groups represent people
* Pretalx always uses the programme inbox
* No generic aliases are used by design
* Old inboxes are archived, never reused

This structure is intentionally simple, explicit, and reproducible.










