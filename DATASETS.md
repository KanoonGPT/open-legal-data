# Datasets

The datasets are hosted on Hugging Face. This file summarizes the schema and coverage stated on each dataset card. Total sizes and counts that are not on the cards come from the KanoonGPT Open Legal Data Initiative fact sheet. All four datasets are public and ungated. Indian Case Laws is licensed **CC BY 4.0** for upstream data (with KanoonGPT packaging/schema additions Apache-2.0 where separable); the other three datasets are licensed **Apache-2.0**.

## Indian Case Laws

- Hugging Face: https://huggingface.co/datasets/KanoonGPT/indian-case-laws
- Coverage: 1950–2026 (rolling; new judgments are added continuously); Supreme Court of India + 25 High Courts
- Size: 17.1M case-law records; 10.9 GB Parquet, 80 files
- Format: Parquet
- License: CC BY 4.0 (upstream data); KanoonGPT packaging/schema additions Apache-2.0 where separable
- Content: structured case metadata for Indian court judgments (not full judgment texts), with flattened columns for search, filtering and analytics plus normalized source payloads for auditability. Many records include public source links to the underlying JSON and to the original judgment PDFs in S3, including `source_pdf_s3_url`, where available.
- Card variants: `sample` (available), `structured` (rolling release), `full` (listed as coming soon)
- Card schema fields:
  - Identity: `id`, `case_metadata_id`, `dataset_source`, `parser_record_id`, `ingestion_split`
  - Parties: `case_title`, `party_petitioner`, `party_respondent`, `party_caption`
  - Legal references: `docket_number`, `cnr_number`, `neutral_citation`, `law_report_citation`
  - Court and adjudicators: `court_name`, `court_code`, `bench_name`, `presiding_judge`, `coram_members`, `coram_members_text`
  - Dates and disposition: `decision_date`, `registration_date`, `citation_year`, `decision_year`, `disposition_text`
  - Provenance: `source_relative_path`, `source_path_year`, `source_path_court_code`, `source_path_bench`, `source_filename`, `source_json_s3_url`, `source_pdf_s3_url`, `language_codes`
  - Search, parser and quality: `indexable_text`, `headnote_text`, `normalized_record_json`, `parser_json`, `quality_json`, `created_at`, `updated_at`
  - In exported Parquet files, `normalized_record_json`, `parser_json` and `quality_json` are serialized as JSON strings.
- Acknowledgement on card: built from public Indian court judgment data sourced from the eCourts judgments ecosystem and mirrored through the AWS Open Data releases for Indian High Court and Indian Supreme Court judgments. Those upstream AWS Open Data court datasets are licensed CC BY 4.0. Thanks to Pradeep Vanga and contributors to the open court-data ecosystem, vanga/indian-high-court-judgments, vanga/indian-supreme-court-judgments, and AWS / Registry of Open Data on AWS.

## Indian Legal Documents

- Hugging Face: https://huggingface.co/datasets/KanoonGPT/indian-legal-documents
- Coverage: 35,845 Indian legal documents; parsed issue dates from 1970 to 2026 (some machine-extracted date outliers are also present)
- Size: 471 MB Parquet, 8 files
- Format: Parquet, sharded under `data/train-*.parquet`
- License: Apache-2.0
- Content: Acts, Rules, Notifications, Circulars, Orders, Regulations, Guidelines, Ordinances, Schemes, Manuals, Policies and other legal or quasi-legal government documents. Each row is one legal document with minimal public metadata and cleaned text. Source URLs and internal scraping provenance are intentionally not included in the public release.
- Card schema fields:
  - `doc_id` — stable document identifier
  - `document_title` — extracted document title
  - `document_type` — extracted category (Act, Rules, Notification, Circular, Order, Regulation, Guidelines, etc.)
  - `document_jurisdiction` — extracted jurisdiction (Central, State (Maharashtra), State (Delhi), etc.)
  - `issuing_authority` — extracted issuing authority, ministry, department, regulator, legislature or government body
  - `issue_date` — extracted issue/publication/enactment date when available
  - `short_description` — short machine-generated description
  - `text` — cleaned document text
- Loading (from the card):
  ```python
  from datasets import load_dataset

  ds = load_dataset("KanoonGPT/indian-legal-documents")
  print(ds["train"][0])
  ```
- Caveats on card: metadata is machine-extracted and may contain errors, missing dates or noisy labels; text may contain formatting artifacts.

## IndiaCode OCR Text Blocks

- Hugging Face: https://huggingface.co/datasets/KanoonGPT/indiacode-text-blocks
- Coverage: 1793–2026 (card notes: 202 years; not every year contains Acts); 11,024 Acts with OCR text in the source scrape (848 central + 10,176 State/UT)
- Size: 427,509,192 tokens (card estimate: ≈1.71B characters at 4 characters per token)
- Format: Parquet, one file per year at `data/<year>.parquet`
- License: Apache-2.0
- Language tags on card: `en`, `hi`, `mr`, `pa`
- Content: cleaned OCR text of Indian laws, with one space-separated text block per year; page markers (`[[page:N]]`), control characters, newlines, tabs and repeated whitespace are removed.
- Card schema fields:
  - `year` (int32) — year the Act/notification was published
  - `tokens` (int64) — approximate tokens at 4 characters per token
  - `text` (string) — cleaned OCR text for the whole year as one block

## Supreme Court of India Case Law OCR Text Blocks

- Hugging Face: https://huggingface.co/datasets/KanoonGPT/india-supreme-court-case-law-text-blocks
- Coverage: OCR text extracted from Supreme Court of India judgment PDFs, organized by year
- Format: Parquet
- License: Apache-2.0
- Language tag on card: `en`
- Content: OCR text from Supreme Court of India judgment PDFs, grouped by year.
- Card notes: the dataset card at the time of writing lists no table row counts, total token count or per-column schema beyond the description above.

## General caveats

- These datasets are not legal advice.
- Verify important legal facts against the original court record, judgment PDF or official government source before high-stakes use.
- Data at scale may contain parser noise, missing fields, inconsistent formatting, OCR errors or upstream errors.
