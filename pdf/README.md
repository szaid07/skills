# pdf

**Skill:** `pdf`  
**Category:** Productivity & Documents

Create PDFs from structured specs, build and fill AcroForm forms, extract text/tables/metadata, merge/split/rotate/watermark/stamp pages, export page images, manage metadata and attachments, and encrypt/decrypt — using pypdf, reportlab, and pdfplumber.

## Capabilities

| Task | Script |
|------|--------|
| Create doc (headings, tables, images) | `pdf_create.py spec.json` |
| Build fillable AcroForm | `pdf_make_form.py formspec.json` |
| Lint form layout / overlay image | `pdf_form_layout.py` |
| Extract text per-page | `pdf_read.py --text` |
| Extract tables → JSON/CSV | `pdf_read.py --tables` |
| Merge PDFs (+ bookmarks) | `pdf_merge.py` |
| Split / extract pages / rotate | `pdf_split.py` |
| Fill & flatten AcroForms | `pdf_fill_form.py` |
| Encrypt / decrypt (AES-256) | `pdf_secure.py` |
| Watermark / stamp text or image | `pdf_watermark.py`, `pdf_stamp.py` |
| Pages → PNG for review | `pdf_page_image.py` |
| Set metadata / attachments | `pdf_meta.py` |

## Prerequisites

```bash
python3 -m pip install pypdf reportlab pdfplumber
```

## Trigger

Use when creating, reading, editing, merging, securing, or extracting from PDF files. NOT for scanned/image-only PDFs (use `ocr-and-documents`).

## Full Skill

See [`pdf.md`](./pdf.md)
