---
name: docusign-clm-document-attributes
description: Create and manage document attribute groups, attribute sets, auto numbers, cascading and dynamic dropdowns, related attributes, name templates, validation, and attribute import mappings in Docusign CLM.
---

# Document Attributes in Docusign CLM

Source: "Document Attributes in Docusign CLM" (DocuSign, March 2026).

## Overview
Attributes are metadata applied to documents that enhance search, reporting, smart rules, and workflows — without modifying document contents. Attribute groups bundle related attributes. Only administrators can create/modify attribute groups. Well-defined groups standardize data entry and help compliance.

## Attribute Groups
Create: Admin → **Attributes** (Documents & Folders) → **Create Group** → Name → add fields (**New Field** → choose type) → customize (Required, Read Only, Repeatable, Customize, Relate) → **Save**.
Modify: select group → rename, remove fields, change data types, add fields/sets/cascading sets, reorder (order sets placement in Document Review). After a group is saved, assigned, and has data, a field's data type can't be changed (delete and re-add; previous data lost).
- **Hide attributes from search** (modernized search): users won't see hidden groups in search filters/results.

### Attribute Group Types
String, Date, Dropdown, Number, Currency, Auto Number, Users and Groups, Dynamic Dropdown. (Others per the docs; string attributes limited to 400 chars.)

### Attribute Field Control Options
- **Required** — must be populated when the group is applied and saved.
- **Read Only** — cannot be added/modified by users (populated by workflows or folder defaults).
- **Repeatable** — multiple values allowed (Add Field / Add Set after last entry).
- **Customize** — value formatted by an expression (e.g. SSN/phone).
- **Relate** — links the field to other groups sharing the same field name.

### Repeatable Attributes & Sets
- **Repeatable attribute**: can be added to a document more than once.
- **Attribute set**: groups similar fields; often marked Repeatable. Add via **Add Set**.
- **Name Template**: on the group, use static text + attribute names in double square brackets (e.g. `[AccountName] [AgreementType]`) to auto-name documents. Enabling it updates names of existing documents in the group — prefer a new group where possible.
- **Custom validation string**: field → **Customize** → Validation Regular Expression (ASP.NET regex) + optional Custom Error Message. Only affects newly entered values.

### Delete / Nullify
- Delete group: select → **Group > Delete** → confirm → if in use, check "Permanently delete the above groups, their data and relationships" → Delete. Irreversible.
- Nullify non-repeatable attribute values: workflow **Update Document Metadata Value** step with the New Variable Value left blank.
- Nullify repeatable values: same step, but specify the **set number** (view a document's XML to find set numbers; don't use array index).

## Standard Attributes (Party Management enabled)
Standard attributes include: Assignable, Auto Renewal / Automatic Renewal, Description, Document Type/Type, Effective Date, Expiration Date, Indemnity, Limitation of Liability, Name, Party, Payment Duration, Payment Late Fees, Payment Terms, Renewal Notice Period, Renewal Term, Requested By, Signed by all parties, Termination Cause, Termination Convenience, Termination Notice, Value. Many are AI-extractable (Docusign AI Extension for CLM — English-only, first 500 pages, DOCX/non-image PDF).

## Add Attributes to Documents
- Add a group: open document → Document Review → **Attributes** → choose group → Save.
- Add values: Document Review → Attributes → edit → fill (dropdown/freeform/date MM/DD/YYYY) → Save. String fields ≤400 chars.
- Add via attribute sets: edit groups, add group, complete required fields, Save.
- **Default document attributes**: set on a folder (Manage → Attributes → +Group → +Field → default value) — applies to all documents and subfolders. Repeatable attributes can't be set as defaults; leaving a shown field blank clears values from all folder documents.

## Related Attributes
Documents with the same value for a **related** attribute become related (same group or same-named attribute in different groups — names must be identical). Set up via **Relate** in each group (select all applicable groups; must edit each group). Related docs appear in Document Review and via the CLM API. Removing a doc from the list doesn't sever the relationship (must remove relations or change values). Remove relations: select Relate → clear checkboxes in every group.

## Auto Number Attributes
Auto-assign unique document identifiers (prefix/suffix, number width with leading zeros, start value). Auto Number fields can't be removed from a document. Admin → **Auto Numbers** (Documents & Folders) to define; edit (Restart to change start value — may cause duplicates/gaps). Add to a group: Add Field → **Auto Number** → select the definition. Trigger automatically via a smart rule (Assign Attribute Group action) or default attributes.

## Cascading Attributes
Dropdown fields that filter child values based on a parent value using a **Source File** (CSV or plain text; ≤20,000 rows; parent fields in leftmost column, children to the right; plain text: values comma-separated per field, fields separated by return). Create: Add **Cascading Set** → name → **Source File Path** → **Show Source File Fields** → add fields named to match the source (type **Cascade**), same order → optional Repeatable → Save. Update source files in CLM and update the group when values change.

## Dynamic Attribute Dropdowns
Dropdowns sourced from a live object. Syntax is pipe-delimited (no spaces around pipes):
- Document names in a folder: `document|/rootfolder/parentfolder/folder`
- Folder names (subfolders): `folder|/rootfolder/parentfolder`
- Saved search results: `search|Saved Search Name`
- Users in a security group: `securitygroup|Name Of Group`
- Users in a distribution group: `distributiongroup|Name of Group`
- Text/CSV file values: `file|/rootfolder/parentfolder/folder/filename`

## Attribute Import Mappings
Used for bulk document migration (manifest files from scanners/service bureaus). Map manifest columns/XPaths to attribute fields; a **Filename (required)** mapping element identifies the target document. US English + MM/DD/YYYY only; doesn't support parties/standard fields.
- CSV: Admin → **Attribute Import Mappings** → New Mapping → Type **CSV** → **Data Starts At Row** (header row → 2; none → 1) → Create Mapping Element per column (column number → Attribute Field; Filename required).
- XML: Type **XML** → Create Mapping Element per XPath (Expression → Metadata Field; Filename required).
- Modify: Existing Mapping → create/delete elements; delete mapping via Preferences → Delete Mapping.
