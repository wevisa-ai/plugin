---
name: forms-and-package-export
description: Inspect USCIS form schemas (I-129, I-907, G-1450), auto-fill form questionnaire answers from supporting documents, generate filled USCIS PDF forms, and export drafted petition letters and reference letters to Word (.docx) and PDF.
---

# USCIS Forms & Filing Package Export Skill

Use this skill to inspect and auto-fill USCIS forms (`Form I-129`, `Form I-907`, `Form G-1450`) from client documents and to export finalized attorney petition letters, criterion sections, and reference letters to Microsoft Word (`.docx`) and styled PDF files.

## 1. USCIS Form Inspection, Auto-Filling & PDF Generation

### Supported Forms
- **`i-129`**: Form I-129, Petition for a Nonimmigrant Worker (Edition `09/09/26`, including the O and P Classifications Supplement) for O-1A and O-1B petitions.
- **`i-907`**: Form I-907, Request for Premium Processing Service.
- **`g-1450`**: Form G-1450, Authorization for Credit Card Transactions.

### Step-by-Step Form Workflow
1. **List Supported Forms**:
   - **MCP**: `tool_list_uscis_forms()`
   - **REST API**: `GET /api/v1/skills/forms`
2. **Inspect Questionnaire Fields or Raw PDF AcroForm Schema**:
   - **Questionnaire Questions** (`Preliminaries`, `Petitioner`, `Beneficiary`, `Petition`, `Position`):
     - **MCP**: `tool_get_uscis_form_questions(form_name="i-129", section="Beneficiary")`
     - **REST API**: `GET /api/v1/skills/forms/i-129/questions?section=Beneficiary`
   - **PDF Field Schema**:
     - **MCP**: `tool_get_uscis_form_schema(form_name="i-129")`
     - **REST API**: `GET /api/v1/skills/forms/i-129/schema`
3. **Auto-Fill Form Data from Supporting Documents**:
   - **MCP**: `tool_autofill_uscis_form(documents=[...], existing_data={...}, sections=["Preliminaries", "Petitioner", "Beneficiary", "Petition", "Position"])`
   - **REST API**: `POST /api/v1/skills/forms/autofill`
   - Extracts answers directly from the client's passport, I-94, visa stamps, CV, employer letter, and corporate documents without fabricating missing values.
4. **Generate Filled Form PDF (`I-129` + optional `I-907`)**:
   - **MCP**: `tool_fill_uscis_form_pdf(form_data={...}, include_i907=True, output_path="...", return_base64=True)`
   - **REST API**: `POST /api/v1/skills/forms/fill-pdf`
   - Populates the official AcroForm fields, extracts the relevant I-129 base and O/P Supplement pages, optionally appends filled Form I-907 when Premium Processing (`include_i907=True` or `preliminaries_q2="yes"`) is requested, and returns `file_base64` inline by default on MCP (plus `filename`, `media_type`, `sha256`, `download_url`, and `curl_download_command`) so sandboxed agents can decode and save the PDF locally without outbound HTTP access.

---

## 2. Exporting Drafts to Word (`.docx`) and Styled PDF

- **Export Markdown to Microsoft Word (`.docx`)**:
  - **MCP**: `tool_export_draft_to_docx(markdown_text="...", output_path="...", title="EB-1A Petition Letter", return_base64=True)`
  - **REST API**: `POST /api/v1/skills/export/docx`
  - Returns `file_base64` inline by default on MCP (plus `filename`, `media_type`, `sha256`, `download_url`, and `curl_download_command`) to save the `.docx` locally.
- **Export Markdown to Styled PDF**:
  - **MCP**: `tool_export_draft_to_pdf(markdown_text="...", output_path="...", return_base64=True)`
  - **REST API**: `POST /api/v1/skills/export/pdf`
  - Returns `file_base64` inline by default on MCP (plus `filename`, `media_type`, `sha256`, `download_url`, and `curl_download_command`) to save the `.pdf` locally.
- **Fetch Any Generated File Over MCP (Optional Chunking)**:
  - **MCP**: `tool_download_generated_file(filename="...", offset=0, max_bytes=None)`
  - **REST API**: `GET /api/v1/skills/files/base64/{filename}?offset=0&max_bytes=...`
  - Retrieves base64 bytes for any previously generated PDF/DOCX (accepting a bare `filename`, `download_path`, or full `download_url`). Use `offset` and `max_bytes` (e.g., `262144`) to download large files in chunks and verify against `sha256`.
