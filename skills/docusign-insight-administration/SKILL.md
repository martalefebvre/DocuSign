---
name: docusign-insight-administration
description: Administer Docusign Insight, including the web interface, label filters/views, playbook and runtime configuration, analytics, accelerators, clause library, table data extraction, importer/scheduler/security/advanced settings, monitoring, and contract upload.
---

# Docusign Insight Administration

Source: "DocuSign Insight Administration Guide 7.6.0" (DocuSign, April 2022). Insight uses NLP/ML to extract and analyze contract content.

## Web Interface
Access at `http://<MasterNode FQDN>:<port#>` (e.g. `http://Insightmaster.domain.com:8080`) with root or admin credentials. Menu (top-right) → Contracts, Label filters (Views), Playbook, Analytics, Document families, Clause library, Models, Accelerators, Logic apps, Administration, Marketplace, About, preferences, LOG OUT. `root` has full access; others depend on security-group permissions. Search suggestions (type-ahead) toggle in user preferences; disable for complex/free-hand search.

## Label Filters (Views) — Abstract & Export Views
- **Create abstract view**: Label filters (Views) → add view → name → select labels (single / Shift for consecutive / Ctrl for non-consecutive) → Add → reorder/remove → SAVE.
- **Export views**: create directly (name, Incremental Yes/No, Date format) or **Copy to export views** from an abstract view. Export views let users export label data as CSV.
- **Share**: Share icon → All / individual users / groups → SAVE SHARE.
- **Backup/Restore**: Export Views (views.json / export_views.json) and Import Views; import merges if labels exist.

## Playbook Configuration
Playbook pre-configures/populates contract fields via questions + answers (drop-down values; free-text entry enabled by default; disable via `review.playbook.answerInputIsVisible=false` in `{INSTALL_PATH}\config\Seal-gui\application.conf`; Windows on-prem only — Docker/SCS/GCP use Swarm admin). Add labels → QUESTION + ANSWERS → SAVE PLAYBOOK → applies to contracts processed afterward. Export/Import `playbook.json` (import overwrites current config; metadata fields must exist in target).

### Runtime Items
Specify labels added when no label value exists for newly processed contracts or on rebase. Playbook → RUNTIME tab → select labels → SAVE RUNTIME. Enable **Use playbook runtime** in Administration → Importer Options (playbook/analytics) before use.

## Metadata (Label) Configuration
Metadata config lives in `{install_path}\config\Seal\Seal-back\application.conf` (`metadata.predefined{}`, HOCON). Each metadataItem: `name`, `type` (Text/String/Date/Number), `documentLevel`, `flat`, `virtual`, `threshold` (auto-review if exceeded), `facet` (show as facet; never use Text for a top-level facet), `parentFacet`, `indexAsAdditional`. After editing: save, restart DocuSign Insight Web and Jobrunner, check Jobrunner log. Restart also needed after Analytics config changes (`analyticsWsBaseUrl` in Seal-gui application.conf; no mixed SSL/non-SSL).

## Analytics & Accelerators (formerly Extraction Packs)
- **Analytics Dashboard**: initialize, enable/disable, and reprocess Analytics extraction policies.
- **Accelerators**: create (Name + Description), add Policies, Models, and Discovery Rules (discovery rules must be selected explicitly — selecting a model doesn't auto-include its discovery rules). Configure company Id (UUID) + Name (General settings) before export. Export (encrypted with the requestor's public key or unencrypted) / Import (.zip; cannot import same accelerator twice; verify provider public key). 

## Clause Library
Manage clause taxonomy (groups + sub-groups) and clauses. Clauses contain Primary Language (first), Fallback Language (second), additional fallbacks. Add clauses (Clause text required, Description), reorder via drag-and-drop, edit/delete, import/export clause library (.json; merges by UUID, import is master). Report inserted clauses via SQL on `clause`, `clause_usage`, `clause_group`, `Seal_user`.

## Table Data Extraction (TDE)
Off by default. Enable **Use table extractions** in Administration → Importer Options. Extracted tables appear in the `TableData` label; search `TableData:*` to filter contracts with tables.
- Web Services (`/tables` endpoint): `GET v5/contracts/<contract_id>/tables` (Accept: application/json or text/csv; leftmost CSV column = table_id); specific table: `/tables/<table_id>`.
- ODBC (warehouse DB via `Sealreporting` user): `contract_table`, `contract_table_cell` (`ct.id`, `table_name`, `table_row`, `cell_value`, `table_id`, `contract_id`).

## Administration Pages
Menu → Administration. Sections: Importer (Scanning Locations: Reference Name, Location [UNC strongly recommended; Linux relative to Insight-Uploader, case-sensitive], Type [File System], Languages, Enabled, Remove; Scheduler [scheduled runs, Run Now, Force Rescan]; Importer Options [Use Analytics, Use playbook runtime, Use table extractions, Should Shrug PDF, Should Export PDF]), Security (Security Groups, Members, Permissions), Advanced (LDAP Connections & SAML, Tasks [Empty Trash, Remove Reprocessing Job Lock], Mail Server, Alerts, Blobstore Disk Space Monitoring & System Status, Custom Threshold Settings), System Monitoring, Job Monitoring, Contract Upload, Operations, Audit Logs, Consistency Checks, File Configurations (Document Family Import in XLSX/CSV/JSON; Directory Metadata Manager [Allow All Documents into Insight, Preserve All Duplicates]), Dashboard Configuration (Languages / multi-language; customer-provided info files), Web Services (APIs), OCR Quality Enhancement, Global UI Customizations.

## Teaching Insight Extraction
Pre-taught extractions; mark items analytics-ready; edit analytics-ready contracts; confirm reprocessing. Dashboard/analytics server configuration (Company Name ↔ Company ID). TDE customizations (advanced tabular extraction, filtering by ContractClass or table number, Regex Builder, cover page detection/annotation removal, custom section extraction).
