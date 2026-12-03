---
name: docusign-clm-smart-rules
description: Create, chain, schedule, enable/disable, and troubleshoot smart rules in Docusign CLM, including document rules, folder rules, filters, actions, and events.
---

# Smart Rules in Docusign CLM

Source: "Smart Rules in Docusign CLM" (DocuSign, May 2026).

## Overview
Smart rules automate actions based on events within folders or documents — repetitive tasks without user intervention and without needing larger workflows. Use them to move documents, apply attribute groups, manage contacts, send emails, and kick off workflows.

Notes:
- Created only by **administrators** (CLM) or **super administrators** (CLM.CM).
- Triggered actions might be delayed (rule queue); starting a workflow may be deferred if workflow limits are reached.

## Create a Document Smart Rule
1. Admin → **Smart Rules** (Automation Tools) → **Rule > New Document Rule**.
2. Name the rule.
3. Select the **Event** (document event that triggers the rule).
4. Choose execution role:
   - **Initiator** — records the logged-in user as the actor (must be enabled with access). Not applicable for "Document Obligation Extracted".
   - **Your account** (your-name-and-email) — use when action needs elevated access.
   - **Specific User** — select an account (must have admin rights in CLM / super admin in CLM.CM); does not record the actual actor.
5. Add **filters** to limit scope (folders, documents, attribute groups).
6. Add **actions** to execute when event matches filters.
7. (Optional) **Analyze** to check the rule definition.
8. **Save**.

## Create a Scheduled Smart Rule
1. Admin → Smart Rules → **Rule > New Scheduled Rule**.
2. Name, choose execution role (Initiator / your account / Specific User).
3. Select a predefined **Schedule** (an administrator must create it first if none exists).
4. Add actions → (Optional) Analyze → Save.

### Test a Scheduled Smart Rule
- Edit the assigned schedule (Admin → **Schedules**): ensure Effective Between allows today, set Start Time ~10 min away, set a Recurrence that allows testing today → Save.
- Open the rule → **Save** (applies latest schedule changes) → **Rule > Enable**.
- Verify via the rule's log; then restore the schedule's original settings, save, and re-enable.
- Caution: changing a schedule affects all enabled rules on it.

## Chained Document Smart Rules
Chain rules to let one event trigger multiple smart rules with different filters/actions.
- Create chained rules: **New Document Rule → Event = Chained**. Filters optional (for subsets). Actions run when the chained rule initiates.
- Create a rule that starts a chain: **New Document Rule → event** → filters → action **Run Rule** → select chained rules to execute.
- Restrictions:
  - Only Document Smart Rules can be chained.
  - **Bulk Attribute Import** cannot be used in a chained rule.
  - A rule may not call itself in Run Rule.
  - A chained rule may be called by more than one rule.
  - Actions in a chained rule do not execute events.

## Create a Folder Smart Rule
1. Admin → Smart Rules → **Rule > New Folder Rule**.
2. Name, choose **Event** (Folder Created / Folder Entered), execution role.
3. Add filters and actions → Analyze → Save.

## Enable / Disable
- Default: smart rules are **disabled** after creation.
- Admin → Smart Rules → select rules → **Rule > Enable** or **Rule > Disable**.
- If a rule fails to execute, the product disables it and emails active administrators.

## Smart Rule Filters
Filters of the same type → OR; different types → AND. **Exclusive** option evaluates for absence of the parameter. Scheduled rules do not use filters. Document rules (except Chained) require ≥1 filter.

Filter types: **Assigned Attribute Group**, **Changed Attribute Field** (event: Document Indexed), **Fax Delivery Status** (Success/Failed; event: Outbound Fax Delivery), **Has Attribute Group**, **Has Attribute Value**, **Has Name Like**, **In Folder**, **In Subfolder**, **Upload Source**.

## Smart Rule Actions
Use XPath values/paths from document metadata rather than static values where supported. Available actions:
- **Assign Attribute Group** (document events)
- **Assign Attribute Value** (attribute group + attribute + value)
- **Bulk Import Users** (CLM.CM only; requires one "Has Name Like" filter; Execute as Initiator)
- **Bulk User Update** (CLM only; one "Has Name Like" filter; Execute as Initiator)
- **Bulk Attribute Import** (needs CSV mapping definition; one "Has Name Like" filter; Initiator)
- **Copy Document**, **Create Folder**, **Move Document**, **Rename Document** (static or XPath paths)
- **Deliver Report to Folder** (scheduled events), **Send Report** (scheduled), **Send Email** (doc + scheduled)
- **Move to Trash** (scheduled; days-old without update)
- **Notify Web Service**, **Send Chatter Post** (Salesforce-connected instances)
- **Run Rule** (chained), **Start Approval Template** (CLM.CM), **Start Workflow** (doc + scheduled)
- **Schedule Document Reminder** (reminder template), **Set Security** (folder events), **Update Description** (XPath)

## Smart Rule Events
### Document events
- **Attribute Group Assigned** — attribute group applied to a document (add Assigned Attribute Group filter).
- **Document Added** — document initially added/uploaded.
- **Document Checked In** — new version uploaded (checkin).
- **Document Deleted** — document deleted.
- **Document Entered Folder** — copied, moved, or uploaded to a folder.
- **Document Indexed** — queued index completed (triggered by changes to properties, attributes, or version).
- **Document Obligation Extracted** — obligation-data extraction completed (NA11/NA21 site + IAM plan; not CLM.CM). First rule for this event creates a Docusign Connect configuration — do NOT edit/delete/deactivate it.
- **Document Reminder Processed** — a document reminder was sent.
### Folder events
- **Folder Created**, **Folder Entered**.
### Scheduled
- **On Schedule** — assumed for scheduled rules (shown in the list as the event).

## Common Use Cases
- **Employee Onboarding**: inbound docs → assign attribute group + values → move to employee folder.
- **Customer Inquiry Tracking**: eForm submissions → assign Stage/DateInitiated attributes; dashboard monitors open inquiries.
- **Start a Workflow**: e.g. event Document Added in `/Account/SFDC/Accounts/` with name like NDA/Non Disclosure/Non-Disclosure → Start Workflow.
- **Chained**: one event assigns attribute group + runs multiple chained rules that classify by document name.

## View a Smart Rule's Log
Admin → Smart Rules → **View** under the Log column. Clear "Only errors and warnings" to see informational entries; filter by "Show Entries for the Last"; **Cleanup Log** removes all entries.
