# ServiceNow Incident Management — Week 1 Lab

**Training track:** Enterprise IT Operations · **Lab date:** November 26, 2026  
**Environment:** ServiceNow Personal Developer Instance (PDI)  
**Assignment:** [GitHub Week 1 — Issue #9](https://github.com/swallen16/swallen16.github.io/issues/9)

## Objective

Practise incident management in ServiceNow by creating sample support tickets, understanding fields and priority, updating incident states, and documenting a resolution. This work took place in a learning environment, not in a production service desk.

## What I completed

- Created five sample incidents for VPN connectivity, MFA, shared-folder access, network trouble, and Slack access.
- Explored the Incident list and fields including incident number, caller, category, impact, urgency, priority, state, assignment group, assignee and work notes.
- Updated the VPN incident to **In Progress** and the shared-folder incident to **Resolved**.
- Documented my observations of the incident form, including when Work notes became mandatory after changing impact or urgency.
- Uploaded four screenshot files alongside this README for supporting evidence.

## Incident summary

These entries are based on the incident list I recorded in my lab. Caller names are intentionally omitted from this public portfolio README.

| Incident | Short description | Category | Priority shown | State shown |
| --- | --- | --- | --- | --- |
| INC0010001 | User unable to connect to VPN | Network | 4 – Low | In Progress |
| INC0010005 | Issue with MFA | Inquiry / Help | 3 – Moderate | New |
| INC0010006 | Issue with shared folder access | Inquiry / Help | 3 – Moderate | Resolved |
| INC0010007 | Issue with networking | Network | 1 – Critical | New |
| INC0010008 | Denied access to Slack | Inquiry / Help | 2 – High | New |

**Note:** These are recorded lab values, not an endorsement of the priorities selected. A critical priority should be justified by business impact and urgency, not by the issue label alone.

## Ticket lifecycle case study: INC0010006 — Shared-folder access

**Reported issue:** A sample caller did not have access to a shared folder.

**Investigation recorded:** I investigated the user's lack of access. The lab notes do not yet specify which checks I performed, so I have not claimed to have verified group membership, NTFS permissions, share permissions or connectivity.

**Priority:** ServiceNow showed **3 – Moderate**. I initially associated this with the caller's Sales department, but department membership by itself does not establish priority. A stronger justification would describe how many people were affected (impact) and how quickly access was needed for business work (urgency).

**State change:** I updated the incident to **Resolved**. This is confirmed in my recorded incident table; the exact resolution action and confirmation with the simulated user are not yet documented.

**What I would document next:** Check the user's error message and affected path; confirm network reachability and permissions if authorized; record findings and action taken; verify the user can access the folder before resolving.

## What I learned about incident fields

| Field | My understanding |
| --- | --- |
| Number | Unique incident identifier used to search for and reference a record. |
| Short description | Required concise statement of the issue; a detailed Description gives more context. |
| Caller | The user reporting or associated with the issue; typically required by the incident form. |
| State | The ticket's stage, such as New, In Progress, On Hold, Resolved, Closed or Canceled depending on configuration. |
| Impact | How extensively the incident affects users, services or the business. |
| Urgency | How quickly the incident needs action to avoid or reduce business harm. |
| Priority | Typically derived from impact and urgency using the instance's configured rules; the matrix may vary. |
| Assignment group / Assigned to | Team and individual responsible for handling the incident. |
| Work notes | Internal investigation, handoff and action history, subject to the instance's field rules. |

### Observation: Work notes

In my instance, Work notes were not mandatory when I initially saved an incident. After I changed the impact or urgency on an existing incident, ServiceNow required Work notes. This is an observation from my PDI; field requirements can vary by configuration.

## Screenshots

The following four screenshots were uploaded to the same GitHub folder. They are included as supporting lab artifacts, but their specific contents have **not** been independently visually reviewed in this documentation update.

**Screenshot 1** — [View original image](<Screenshot%202026-11-26%20153317.png>)

![ServiceNow lab screenshot 1](<Screenshot%202026-11-26%20153317.png>)

**Screenshot 2** — [View original image](<Screenshot%202026-11-26%20153728.png>)

![ServiceNow lab screenshot 2](<Screenshot%202026-11-26%20153728.png>)

**Screenshot 3** — [View original image](<Screenshot%202026-11-26%20153737.png>)

![ServiceNow lab screenshot 3](<Screenshot%202026-11-26%20153737.png>)

**Screenshot 4** — [View original image](<Screenshot%202026-11-26%20153810.png>)

![ServiceNow lab screenshot 4](<Screenshot%202026-11-26%20153810.png>)

## Verification and limitations

**Verified from the recorded lab data:** Five incidents exist in the recorded incident list; one was In Progress and one Resolved. Four screenshot files are present in the repository.

**Not yet independently confirmed:** The exact troubleshooting steps entered in Work notes, assignment/escalation actions and a before/after end-user access test. Those details can be added when supported by the incident history or screenshots.

## Reflection and next steps

This exercise helped me understand the role of incident numbers, statuses, caller details, categorization and priority in an IT service desk. The next step is to document a full incident lifecycle with clear impact, urgency, investigation, escalation, verification and a resolution note.

**Next lab:** [ServiceNow + ITIL ticket lifecycle — Week 2](https://github.com/swallen16/swallen16.github.io/issues/10).

---

*Portfolio note: This was completed in a personal development instance using sample scenarios; it does not represent administration of an employer's live ServiceNow environment.*
