# Airtable Tools — README

This folder contains three browser-based HTML tools for managing contact data in Airtable. All tools run entirely in your web browser — no installation required — and communicate directly with the Airtable API using your personal access token.

---

## 1. airtable_data_enrichment.html

**Airtable Data Hygiene Tool**

A four-step bulk-update tool for cleaning and enriching existing Airtable contact records using data from a spreadsheet. It is designed to be safe — every change is previewed and individually selectable before anything is written to Airtable.

### How it works

- **Step 1 — Connect:** Enter your Airtable personal access token, Base ID, and table name. Upload your spreadsheet (.xlsx, .xls, or .csv). The tool fetches all field definitions from the table via the Airtable Metadata API.

- **Step 2 — Map fields:** Auto-detects and maps spreadsheet columns to Airtable fields. You can confirm or correct each mapping. Supports primary email, previous email, secondary email, personal email, first name, last name, and a deceased checkbox.

- **Step 3 — Dry run preview:** Displays a full before/after diff of every proposed change. Records are grouped as Updates, Manual Review, Skipped, or Errors. You can deselect individual records before committing.

- **Step 4 — Apply:** Sends updates to Airtable in batches of 10 (respecting API rate limits). Displays a live progress bar and a final success/failure summary. Results can be downloaded as a CSV log.

### Supported update actions

- **Add email** — Routes to primary, personal (Gmail/Yahoo/etc.), or secondary email field based on domain type.
- **Update email** — Replaces the primary email and automatically archives the old value to the previous email field.
- **Add previous email** — Appends a value to the previous email field without touching the primary.
- **Update name** — Updates first name and/or last name fields from the spreadsheet columns `First Name.1` and `Last Name.1`.
- **Add deceased** — Sets a boolean deceased checkbox field to true.

### Required spreadsheet columns

- `ID` — numeric ID matching the Airtable record
- `Recommendation` — one or more comma-separated action keywords (e.g. "add email, update name")
- `Email Address`, `First Name`, `Last Name`, `First Name.1`, `Last Name.1`, `Secondary Email` (as applicable)

### Required Airtable permissions

`data.records:read`, `data.records:write`, `schema.bases:read`

---

## 2. airtable_new_contacts.html

**Airtable — Add New Contacts**

A four-step tool for importing net-new contacts from a spreadsheet into Airtable. It deduplicates against your existing records — by both email and name — and uses fuzzy matching to link each new contact to the correct organization record before creating anything.

### How it works

- **Step 1 — Connect:** Enter your Airtable personal access token, Base ID, and table name. Upload a spreadsheet of contacts to import. The tool fetches all field names from your table.

- **Step 2 — Map fields:** Map Airtable fields (email, first name, last name, title, phone, secondary email, organization, source/status) to the corresponding columns in your spreadsheet. Set two thresholds using sliders: an organization match confidence threshold (default 70%) and a name deduplication threshold (default 80%).

- **Step 3 — Preview:** Loads all existing contacts (for deduplication) and all organization records (for fuzzy matching). Shows each contact grouped as: To Create, Possible Duplicate, Duplicates, or Skipped. Org match confidence scores are displayed per row. Individual contacts can be deselected.

- **Step 4 — Create:** POSTs new records to Airtable in batches of 10. Shows a live progress bar plus a final summary of created vs. failed records. Results are downloadable as a CSV log.

### Deduplication logic

The tool runs three dedup checks before queuing a contact for creation:

- **Email (Airtable):** Any row whose email already exists in Airtable is marked as a definite duplicate and skipped.
- **Email (within spreadsheet):** If the same email appears more than once in the upload file, only the first occurrence is processed.
- **Name (fuzzy):** Each contact's full name is compared against all existing Airtable contacts using token and last-name matching. Names scoring above the name dedup threshold are treated as definite duplicates and skipped. Names scoring between 40% and the threshold are flagged as **Possible Duplicates** — they still appear in the preview with a warning so you can review and uncheck them before creating.

### Organization fuzzy matching

The tool fetches all records from an "Organizations" table and uses token-based similarity scoring to find the best match for each contact's source organization name. Common noise words (the, of, inc, llc, university, hospital, etc.) are stripped before scoring. Matches above the org confidence threshold are linked; those below it are flagged with a warning but the contact is still created without an org link.

### Required spreadsheet columns

`Email Address`, `First Name`, `Last Name`, `Title/Role`, `Phone`, `Secondary Email`, `Organization`

*(All are optional; email is strongly recommended for reliable deduplication.)*

### Required Airtable permissions

`data.records:read`, `data.records:write`, `schema.bases:read`

---

## 3. airtable_find_duplicates.html

**Find Duplicate Records**

A read-only scanning tool that surfaces potential duplicate records in any Airtable table using fuzzy matching. It never writes to Airtable — it's purely for discovery and review.

### How it works

**Configure:** Enter your personal access token, Base ID, and table name. Choose a mode — **Contacts** or **Organizations** — then click Connect to load the table's field list. Map the relevant fields and set a name similarity threshold (default 75%), then click Scan.

The tool fetches all records and compares every pair, running in the browser. A progress bar tracks the scan across potentially millions of comparisons. Results are grouped into duplicate sets ranked by confidence score.

### Scanning modes

**Contacts mode** maps first name, last name, primary email, and (optionally) secondary email. A pair is flagged as a duplicate if:
- their emails match exactly (case-insensitive), or
- their names score at or above the threshold using token + bigram similarity with last-name boosting, or
- both signals match (highest confidence).

**Organizations mode** maps organization name and (optionally) website URL. A pair is flagged as a duplicate if:
- their website domains match exactly (after stripping http/https/www), or
- their names score at or above the threshold using token + bigram similarity with noise-word stripping, or
- both signals match (highest confidence).

### Results

Duplicate groups are displayed in a table sorted by confidence score, tagged by match reason (name + email, email only, name only, name + website, website only). Summary metrics show total groups, records affected, and a breakdown by match type. Each row links directly to the record in Airtable. Results can be filtered by match reason and downloaded as a CSV.

### Required Airtable permissions

`data.records:read`, `schema.bases:read`

---

## Getting started

1. Open the `.html` file directly in any modern web browser.
2. Generate a Personal Access Token at **airtable.com → Account → Developer hub → Personal access tokens**.
3. Grant the token the scopes needed for the tool you're using (see each tool's permissions above). For read-only scanning, `data.records:read` and `schema.bases:read` are sufficient.
4. Find your Base ID in the Airtable URL: `airtable.com/appXXXXXXXXXXXXXX/...`
5. No installation, no server, and no data is stored outside your browser session.

> ⚠️ **Always back up your Airtable base before running bulk updates.** The data enrichment and new contacts tools include a confirmation prompt reminding you to do so.
