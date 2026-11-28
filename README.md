---
pretty_name: "Jimmy Hoffa FBI File — Full OCR Text & Index (HOFFEX, Parts 1–18)"
license: cc-by-4.0
language:
  - en
tags:
  - foia
  - fbi-vault
  - declassified-documents
  - ocr
  - jimmy-hoffa
  - history
  - osint
configs:
  - config_name: records
    default: true
    data_files:
      - split: train
        path: records.csv
  - config_name: source_pages
    data_files:
      - split: train
        path: source-pages.csv
---

# Jimmy Hoffa FBI File — Full OCR Text & Index (HOFFEX, Parts 1–18)

**Published by Decoder Ring Labs, LLC · [The Octopus Files](https://theoctopusfiles.com/)**

- **Cabinet history & cited guide:** [https://theoctopusfiles.com/cabinets/hoffa/](https://theoctopusfiles.com/cabinets/hoffa/)
- **How to search declassified documents with AI:** [https://theoctopusfiles.com/guides/research-declassified-documents-with-ai/](https://theoctopusfiles.com/guides/research-declassified-documents-with-ai/)
- **Scale:** 756 full-text documents · 1,878 pages · 567 dated (1948–2002) · Counts as of Nov 23, 2026 (2,172,182 characters of cleaned OCR text across 756 records)

Full LightOnOCR-cleaned text and document-level archival index of all 756 segmented records (1,878 pages) from Parts 1–18 of the FBI Vault Jimmy Hoffa (HOFFEX) release, with descriptive titles, dates, exact source PDF page ranges, and direct FBI Vault URLs.

The same files are published on GitHub (`https://github.com/Decoder-Ring-Labs/jimmy-hoffa-fbi-index`) and Hugging Face (`https://huggingface.co/datasets/jdbillio/jimmy-hoffa-fbi-index`).

## What is inside

This is a **full-text dataset**, not just an index. Each row in `records.csv` and `records.jsonl` contains the full cleaned OCR text (`text`), document ID (`octopus_docid`), descriptive title, document date, page count, source agency, exact PDF filename and page range, and direct link to the official government release. `source-pages.csv` maps every document page back to its exact page number in the official agency PDF.

Want to run **semantic search**, **boolean keyword search (`AND`, `OR`, `NOT`)**, or **Ask Octopus** AI questions with page-level citations across 22 declassified archives (1,253,482 documents including CIA CREST, JFK, RFK, MLK, Pentagon PURSUE UAP, Project Blue Book, Zodiac, and D.B. Cooper)? Visit **[The Octopus Files](https://theoctopusfiles.com/)** — alpha access is free by request.

## Files

| File | Description |
| --- | --- |
| `records.csv` | Full UTF-8 CSV dataset with metadata and full cleaned OCR `text` column. |
| `records.jsonl` | Identical records in newline-delimited JSON. |
| `source-pages.csv` | Page-level provenance mapping each record page to the exact official PDF page. |
| `CITATION.cff` | Citation metadata. |
| `LICENSE` | CC BY 4.0 for the curated segmentation, titles, and cleaned OCR dataset. Underlying U.S. federal government works are public domain (17 U.S.C. § 105). |
| `SHA256SUMS.txt` | SHA-256 checksums for all release files. |

## Provenance & OCR notes

- **Source:** Source PDFs downloaded unchanged from the FBI Vault Jimmy Hoffa release (Parts 1–18) on October 18, 2026, segmented into 756 records and re-OCR'd with The Octopus Files LightOnOCR pipeline (Nov 20, 2026 overlay). Part 19 (posted Dec 23, 2025) is not included yet.
- **Text notes:** Every record includes cleaned OCR text extracted from the FBI Vault PDFs. Historical press clippings archived inside the FBI release are flagged with `record_category = press_clipping_reference`.

## Quickstart (Python / Hugging Face `datasets`)

```python
from datasets import load_dataset

ds = load_dataset("jdbillio/jimmy-hoffa-fbi-index", split="train")
print(ds[0]["title"])
print(ds[0]["text"][:500])
```

## Publisher

Prepared by **Decoder Ring Labs, LLC** for **[The Octopus Files](https://theoctopusfiles.com/)**. Public records only. Contact: `admin@theoctopusfiles.com`.
