---
name: docusign-clm-document-generation
description: Set up document generation in Docusign CLM, including Word merge templates and merge tags, document generation forms, forms library, configurations, filters, and workflow integration.
---

# Document Generation in Docusign CLM

Source: "Document Generation in Docusign CLM" (DocuSign, April 2026).

## Overview
Document Generation is the primary tool for generating new documents (or uploading existing ones) to launch workflows. Merge data from forms/Salesforce into templates to create contracts, NDAs, SOWs, MSAs, and agreements. Once generated, documents flow through downstream processes like workflows.

## Create a Document Generation Template with Word Merge Tags
1. Create the merge document in Microsoft Word (**.DOCX** format required). Must be connected to a Doc Launcher Form / Form Configuration File (XML or Doc Launcher Form) with key data fields.
2. Place merge tags inline between `<# #>` (no Word Developer mode needed). Copy tags from the Doc Launcher Form's **Merge Tags** (select field → Copy Tag) and paste into Word at the cursor/selected text. Tag value in Word must equal the merge tag value in the SXFormConfig file.
3. Save and check in the new version in CLM with notes.
- Requires **Docusign File It** configured on ≥1 Salesforce object; to edit merge tags separate from Field Name, enable **Doc Launcher > Settings > Allow Merge Tag Editing**.

## Build a Document Generation Form
Admin → **Document Generation** (Automation Tools) → **Forms** tab → **Create Form**.
1. Unique **Form Name**; optionally **Use this form in Salesforce** (requires connected Salesforce org, integration user, ≥1 object configured in Docusign CLM Files; choose the Salesforce object).
2. **Next** → build: **Add Field** → choose field → configure **Properties** panel; drag to rearrange; delete via Properties → Delete This Field. **Save**.

Form behaviors: forms opened from Salesforce/CLM auto-save every 60 seconds (per user/config/template combo; not reusable across instances); forms can't be saved/reloaded via API or workflows; one user can't view another's saved changes; separate configurations needed for multiple saved instances.

### Conditions on fields
Conditions (on Checkbox, Currency, Date, Dropdown, Number, Radio Button, Term, Text) selectively merge fields based on Salesforce data or user input. Add via **Add Conditions** in the field properties; fields render only when conditions evaluate true.

### Forms Library
Set up a library (Admin → Document Generation → Forms Library). Add saved fields/sections: Add Field > **Library Field** → choose library + field → Apply → Save.

## Document Generation Configurations
Configurations connect forms → templates → workflows/Salesforce objects. Configuration files can be XML or a document generation form. Build via **Admin → Document Generation → Add Configuration**.

1. Name the configuration; optionally **Configure Filters** (dropdown attributes used to filter templates).
2. **Add Template** → **Create a document** → template display name (no `\ / : * ? " < > |`) → select Form Configuration File (XML/SxFormConfig) → select Document Template File (PDF or Word with merge tags) → add filter tags → Save.
3. Set: **launch a Workflow?** (with option to let user complete the first workflow task immediately after generation; controlled by the "Next Workflow Step Wait Time" account setting, default ~30s, max 90); **Where will you use this configuration?** (CLM folder or Salesforce); **Run in Debug mode** (optional).
4. **Save**.

Alternative: **Add Template → Upload a document** (e.g. a third-party contract) → template name → choose PDF/Word document → Save.

- **Copy Configuration URL**: Configurations page → **Copy URL** next to the configuration (share it or use in custom actions/buttons).
- **Customize messages**: open config → template → **Customize Template Messages** (Step 1/Step 2 instructions ≤350 chars; Success Message ≤200 chars).

### Template filters
Create dropdown attribute groups (Admin → Attributes → Create Group → field type **Drop Down**) → associate filters with a configuration (**Configure Filters**) → add filter tags to each template (**##** button → select values → Apply). Tags display inline and in the filter panel.

## Merge Tags (Word templates)
Merge tags go between `<# #>`. XPath: absolute (`/Info/Submitter/Id`), relative (`./Info/Submitter/Id` or `//Id`). Use `//` generally; use `./` for table rows, show/hide sets, and repeating data. Invalid tags → inline errors. If a field name changes, update the merge template content control.

Common attributes across tags: **Select** (XPath), **Optional** ("true" removes tag if no data; "false" inserts an error; default false), **Tag**/**TagRef** (match tags across Repeat/TableRow/TableColumn so Select runs relative to the matching tagged element), **TrackName** (term-tracking content control; letters/numbers/spaces/periods, starts with a letter, not "XML"; plus Deletable/Hidden/Editable booleans).

Tags:
- **Content** — simple insertion: `<# <Content Select="//Customer_Name" Optional="true"/> #>`.
- **TableRow** — at start of first cell of the template row; copies the row per Select result (nested tables allowed). A table can't contain both TableRow and TableColumn.
- **TableColumn** — in first template row; inserts columns per Select result. Max 63 columns (Word limit).
- **Repeat/EndRepeat** — repeat a content block per Select result (both tags in their own paragraphs, or both in the same paragraph). Example: `<# <Repeat Select="Person" Tag="Person"/> #> ... <# <EndRepeat/> #>`.
- **Group/EndGroup** — group data by XPath (Select + **By**); use `./GroupName` and `./GroupItems` reserved nodes; Optional defaults true.
- **Conditional/EndConditional** — show/hide content via **Select + Match/NotMatch** or **Test** (Boolean XPath). Many examples: match/not-match values, `text()`, `concat(...)`, `contains(...)`, `count(...)=0`, `number(//Field1) > 1`, checkbox conditions, nested conditions.
- **SuppressListItem / SuppressParagraph / SuppressTableRow / SuppressTableColumn** — conditionally remove a list item, paragraph, table row, or table column (Match/NotMatch/Test). SuppressTableRow can conflict with Add Total / Count the Number of Rows in Doc Launcher Forms (totals computed before merge); use Content tag with row-counting XPath or form filters instead.
- **HTML** — insert HTML into a Word doc (Alt Chunk → WML); paragraph level only. Prefer **RichText** for complex cases.
- **RichText** — tag-by-tag HTML subset. Supported tags: a, b, br, div, del, em, i, img, li, ol, p, span, strike, strong, sup, u, ul. Inline CSS: background-color, color, font-family, font-size, margin-left, text-align. Placement (single/multiple paragraph/list × placement) affects how lists/paragraphs are merged.
- **Barcode** — PDF417 barcode image from XML data (Select, Optional, Width).
- **Image** — insert image from Base64 string or public URL (BMP, GIF, EXIF, JPG, PNG, TIFF). Use `string('url')` for literal URLs; set Width/Height in inches (mind resolution).
- **Signature** — place automatic anchor tags: `<# <Signature Placeholder="\s1\" Hidden="true"/> #>`.
- **TrackedContent/EndTrackedContent** — wrap content in a Word Content Control for term tracking: `<# <TrackedContent TrackName="CompanyName" Title="Company Name" ... /> #> ... <# <EndTrackedContent/> #>`.

## Standard Form Fields
Available: **Attachment** (any file type; from any source / computer only / CLM only; optional Require user input), **Checkbox** (Selected default; can Hide from user; Allow user to edit), **Currency** (Field Value from Salesforce or Default Value; Show Dollar Sign, decimal places), **Date** (Leave Blank / Link to Salesforce Field / Use form submission date / Use a specific date; Date Format in Word; Field Validation against another Date), **Dropdown** (Link to Salesforce Picklist, Link to Salesforce Object (one-to-many), Link to Docusign CLM Attribute Field (real-time values; no defaults), Link to CSV Document (≤25 MB; picklist→type-ahead after 10 KB), Use Custom Options (≤50 unique)), **Heading**, **Library**, **Number**, **Radio Buttons**, **Section**, **Table**, **Term**, **Text Box**, **Text**, **Users and Groups**.
Field Name rules: 3–40 characters, cannot start with a number, only letters/numbers/comma/question mark.

## Troubleshooting
- "error retrieving data from Salesforce" in Doc Launcher; "Invalid path to the terms file"; Date field returns no value; Doc Launcher form not working in Salesforce — see the corresponding troubleshooting topics in the guide.
