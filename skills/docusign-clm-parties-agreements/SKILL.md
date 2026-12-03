---
name: docusign-clm-parties-agreements
description: Manage parties and agreements in Docusign CLM, including party management, uploads, document generation for parties, agreement hierarchy, CLM 360, obligations, and expiring/renewing contract tracking.
---

# Manage Parties and Agreements in Docusign CLM

Source: "Manage Parties and Agreements in Docusign CLM" (DocuSign, August 2025).

## Overview
Parties are the people or organizations you do business with. Party management maintains a list of parties and a set of agreements for each party, giving insight into business relationships, controlling cost, and managing risk. When a document is uploaded to a party, standard agreement metadata is captured and becomes searchable/reportable.

## Enable/Disable Party Management
Admin → **Account Settings** → **Enable party management**. Enabled by default for new CLM customers; adds a **Parties** nav item and a **Party Management** admin section. Not supported for CLM accounts in IL4 sites. Docusign AI Extension for CLM customers cannot disable it.

## Manage Parties
- **Create**: Admin → **Parties** (Party Management) → Actions → Create Party → complete fields → Create Party. Users can also create parties from document review / Review Data tasks.
- **Edit / Delete**: select a party → Edit → Save. Delete → confirm → Delete (deletes party data and associations). Parties created from Salesforce integrations can't be deleted here.
- **Bulk changes via CSV**: download the parties list (or empty template if none) → edit rows / add rows / mark `ShouldDelete` = TRUE → **Actions > Upload Parties List**. Emails details of changes. Party name required for all parties.

## Upload a Document to a Party
Parties → select party → **Upload** (or Add document > Upload) → drag/select file → details: Name (required), Type (required), Party (required), Total contract value, Effective date, Expiration date, Automatic Renewal (toggle; then specify renewal term + termination notice), Requested by → optional **Parent document** (agreement hierarchy) → Finish.

## Document Generation for Parties
- **Define generation actions**: Admin → **Upload and Generation** (Party Management) → **Generation** tab → Add Action → name + document generation configuration → Save. Invoking the action on a party adds a document auto-associated with the party.
- **Invoke**: Parties → party → **Add document** → choose the generation action → choose template or complete form → Preview and Save → Save.
- **Trigger workflows / capture custom details**: Admin → **Upload and Generation** → **Choose Workflow** and **Choose Form** → Save. Selected workflow + form trigger on upload/generation for a party.

## Agreement Hierarchy
Agreements are collections of related documents + associated tasks. Build parent-child relationships (document generation, workflows, or manual upload with a parent). Available in CLM Essentials, and with Party Management for CLM/CLM+. No limit on direct child agreements; max **7 layers** of hierarchy.
- **Link a child**: Parties → party → agreement → Add document → upload → details → Finish (auto-associates with parent).
- **Apply hierarchy attributes**: View Document → Document Review → **Attributes** → **Parent document** → Select file → choose parent → Apply. (Parent Document field replaced Related Agreements in the **Edit CLM Agreement Attributes** workflow step.)
- **Workflow step**: add **Edit CLM Agreement Attributes** step → **Parent Document** → Use path(s) / Use a Variable / Use specific document(s).

## CLM 360 (Agreement Maintenance)
Requires Party Management. Track expiring contracts, review vendor info, complete agreement tasks.
- **Expiring/renewing contracts**: **Agreements Expiring Soon** (next 12 months) and **Agreements Approaching Renewal** (auto-renewing with termination notice in 12 months) reports (not editable/deletable). Sort by expiration date to prioritize.
- **Party summary**: Parties → party → review vendor commitments, documents; customize/sort columns (Name column can't be removed/reordered).
- **Agreement 360**: select an agreement → review, complete tasks (Tasks tab), open documents.

## Obligation Management
Track contractual commitments (payment due dates, terms, renewals, COI requirements) to reduce risk pre/post signature. Capture obligations on any document.
- **Capture**: Parties → party → document (View document) → **Obligations** tab → Add Obligation (or highlight text → Add Obligation) → name (required), due date (optional), description (≤3000 chars) → Save.
- **View**: Parties → party → **Obligations** tab. Also tracked via **Upcoming Obligations** report (due in next 12 months).

## UTC Expiration Dates
Effective/expiration dates for agreements are saved in UTC; users see the same date regardless of time zone. Expiration date = last millisecond of the chosen date (e.g., 1/1/2023 → 01/01/2023 23:59:59.999 UTC).
