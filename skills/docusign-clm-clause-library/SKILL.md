---
name: docusign-clm-clause-library
description: Set up custom clause libraries in Docusign CLM, create SXTerm clause files, use clauses in document generation forms, and install/use the Microsoft Word/Office clause library add-in on Windows and Mac.
---

# Docusign CLM Clause Library

Sources: "CLM Clause Library: Microsoft Word Add-in" (DocuSign Knowledge, June 2026) and "Setting Up a Custom Clause Library" (Docusign University BP Guide).

## Overview
A clause library is a repository of standardized, pre-approved clause language with variations ("options") plus usage guidance. Content is stored as **.sxterm** files, managed like any other CLM content (folder security, attributes). Accessible during **Document Generation/Upload** and via a **Microsoft Word add-in** (Windows/Mac). Only Docusign CLM Administrators can create clause libraries.

## Create & Configure a Custom Clause (SXTerm)
1. Log in as administrator → **Documents** → select the folder where the clause library will be stored.
2. **File → Create → New Term** → name → OK.
3. Fill details in tabs:
   - **OPTIONS**: **Option Name** (shown to user), **Option Text** (clause content inserted into the doc), **Option Notes** (usage guidance). Add multiple options (e.g. "Standard", "Fallback – Low Exposure", "Fallback – Medium Exposure").
   - **INFO**: attributes (Document Details always present by default; assign attribute groups).
4. **Save**.

## Folder Structure & Access (best practice)
Clause libraries are typically structured to control visibility and management:
- Keep clauses away from agreements; base **Clause Library** folder; **Common Clauses** at a common directory for all teams; optional **[Team]** level folders; **[Team] Common Clauses**; **Agreement Type** subfolders; an additional **[Team]** layer.
- Name clauses `[Agreement Type] – [Clause name or Number]` (e.g. "M&A Agreement | Indemnification", "Common Clauses | Governing Law"). Both VIEW and EDIT access are folder-level: users need at least VIEW access to the folder to see clauses in the Word add-in.

## Use a Clause in a Document Generation Form
1. Open/create a Document Generation form → **Add Field → Term**.
2. Properties: Field Name; Help Text (tooltip); **Which Term?** → navigate to the folder with the SXTerm file → select → Apply.
3. Optional conditions: **Show Option Text** (show the option text), **Show Option Notes** (show guidance), **Option Text is Editable** (allow users to edit in the form).
4. **Save**. Requires delegated permission (Workflow & Automation) to insert a custom clause into a form.

## Use the Clause Library in Microsoft Word
Prerequisite: add-in manifest must be in a shared folder or SharePoint catalog and included in Word's Trust Center; the location must be accessible when Word launches.

### Windows
1. Download the Docusign CLM Office Add-in Manifest File (Production and UAT) to a local folder.
2. Right-click the folder → **Give access to → Specific people** → share → Copy link.
3. Word → **File → Options → Trust Center → Trust Center Settings → Trusted Add-in Catalogs** → paste the catalog URL (remove parentheses/preceding text) → Add catalog → check **Show in Menu** → OK.
4. **Insert → My Add-Ins → Shared Folder** → select **Docusign for Office** → Add → **Clause Library** → **Log In** → log on to Docusign CLM → **Reload Add-In**.

### Mac
1. Download the manifest files (Production and UAT) to a local folder.
2. Finder → **Go → Go to Folder…** → `~/Library/Containers/com.microsoft.Word/Data/Documents/` → create a folder named **wef** → move both manifest files into it.
3. Word → **Insert** tab → **My Add-ins** dropdown → **Docusign for Office** → **Clause Library** → **Log In** → log on → **Reload Add-In**.

## Related (see connectors/integrations docs)
- AI-assisted review add-in error "An error has occurred" blocking Word login; Microsoft Office Add-in requirements; Quick Parts/Excel formulas not rendering; Sharepoint add-in retirement; CLM Gen migration to Microsoft Azure.
