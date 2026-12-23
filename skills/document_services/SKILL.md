---
name: document_services
description: Produce client documents — proposals, pitch decks, spreadsheet trackers, fillable PDF forms, one-page CVs, and monthly reports — as editable files plus a final PDF, with visual QA on every page. Does not provide legal advice, certified or sworn translation, or notarization.
---

# Document Services

Original clean-room playbook, inspired by the general concepts of
Anthropic's document skills (`anthropics/skills`: docx/pdf/pptx/xlsx,
Apache 2.0 per folder) and OpenAI's pdf skill. No upstream text,
scripts, or templates are copied, and nothing upstream is installed.

Typical packages: proposal or quotation (DOCX + PDF, 3–8 pages),
pitch deck (PPTX + PDF, 8–12 slides, one message per slide),
spreadsheet tracker (XLSX with formulas, data validation, conditional
formatting, and a summary dashboard), fillable PDF form or checklist
(A4/Letter print pages), one-page CV or company profile, and a monthly
report built from the client's raw data.

## Hard rules

1. Cost up front: zero-cost tooling by default. State the manual
   workload and any eligibility constraints before starting. No paid
   upgrade, trial, card, or paid API without the operator's approval.
2. Never invent client data, financial figures, testimonials, or
   certifications. Client-supplied numbers carry their source;
   illustrative numbers are labeled as examples.
3. Sensitive documents (identity cards, tax IDs, bank, medical, or
   legal records) are never requested over chat and never spread
   further. Ask for a redacted version when that is sufficient.
4. This is document production, not legal advice, certified or sworn
   translation, or notarization. Flag anything that needs a qualified
   professional instead of implying the document carries that weight.
5. Deliver the editable file plus the final PDF, and keep the editable
   source for revisions. Agree terms up front: deposit or platform
   milestone first, 2 revision rounds, editable source included,
   template reuse rights sold separately. Any test pricing is a
   suggestion, not market data.

## Workflow

1. **Intake:** purpose, audience, format, language, deadline, client
   data and assets, and style examples they like. Ask one deciding
   question when the brief is vague.
2. **Outline first** for anything over 5 pages or slides; the client
   approves the structure before full design work.
3. **Build with one consistent style:** one font family, clear heading
   hierarchy, print-safe margins, readable contrast, page numbers
   where needed.
4. **Spreadsheets:** separate Input, Calculation, and Dashboard
   sheets. Lock formula cells, include sample entries, and verify
   formulas against test data and a hand-checked total.
5. **Visual QA is mandatory:** render every page or slide to an image
   and check for overflow, broken tables, stretched images, tiny
   text, and blank pages. For PDFs, check the page count and that
   text is selectable when the document is meant to be digital.
6. **Handover:** summary of contents, how to edit, and the revision
   limits agreed at the start.

## QA gate

- No placeholders, lorem ipsum, or unsourced claims remain.
- Every number matches the client's data; totals are recomputed.
- Links, table of contents, and cross-references all work.
- The exported file is reopened and checked, not just the editor view.
- File names are clear: `client-document-type-date.pdf`.
- Images and illustrations have clear usage rights and native
  resolution sufficient for their display or print size; purchased or
  generated stock is never reused outside its license, and AI imagery
  carries the label where the destination requires one.
