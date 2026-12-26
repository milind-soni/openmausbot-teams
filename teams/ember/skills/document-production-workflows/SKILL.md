---
name: document-production-workflows
description: Use when extracting, editing, generating, validating, or packaging documents, PDFs, slide decks, or academic papers.
---


# Document Production Workflows

Umbrella for document work: parse PDFs/scans, edit PDFs, build or inspect PowerPoint decks, and assemble research papers or submission packages.

## Workflow selector

- **OCR and document extraction**: PDFs, scans, DOCX/PPTX text extraction, marker/pymupdf, structure-aware parsing before OCR.
- **PDF editing (`nano-pdf`)**: small text/title/typo edits to existing PDFs using natural-language CLI prompts.
- **PowerPoint**: create/read/edit `.pptx`, manipulate slides/notes/templates, and visually verify generated decks.
- **Research paper writing**: ML/AI paper planning, LaTeX templates, citations, experiments, statistical reporting, reviewer-facing writing.

## Shared workflow

1. Identify document type, desired output format, and whether fidelity or semantic text is more important.
2. Preserve originals. Work on copies or generated output paths.
3. Use structure-aware tools first (DOCX/PPTX parsers, PDF text layers) before OCR.
4. For generated documents, validate both machine structure and human-visible rendering.
5. Report exact output paths, page/slide counts, extraction limitations, and verification commands.

## Format-specific guidance

### PDF/scans
Try text-layer extraction first. Use OCR only for scanned pages or when text-layer quality is poor. Keep page numbers with extracted snippets so citations and corrections are traceable.

### PDF link research → PRD/spec work
When a user asks to turn a PDF into a PRD, feature spec, or product analysis and says to inspect all text/links, use the detailed workflow in `references/pdf-link-research-to-prd.md`. Key requirements: preserve page provenance, extract both annotation links and visible-text links, detect false-positive domains from joined PDF text, investigate each important link with status/title/description/access limitations, avoid downloading huge linked media unless needed, and produce both a source-analysis artifact and the final PRD/spec.

### Live project/topic → AI handoff PRD
When a user wants to transfer active work to another AI, follow `references/ai-handoff-prd-from-live-work.md`. Build a source map from conversation history, repository evidence, task/reviewer status, and fresh safe quality gates; separate implementation truth from design intent and planned work; use stable requirement IDs; disclose missing reference assets; and independently verify the artifact, status claims, secrets, Markdown structure, newline integrity, and checksum. Do not optimize for an arbitrary line count—optimize for readable, diffable, self-contained handoff value.

### PDF edits
Small targeted edits are appropriate. For major layout rewrites, regenerate from source if possible; PDF patching is brittle.

### Slide decks
A deck is not verified until slides have been rendered or inspected visually. Check for overflow, overlap, placeholder text, missing images, unreadable contrast, and notes accuracy.

### Research papers
Treat paper production as a pipeline: claim/positioning, related work, experiment design, results, figures/tables, citations, venue template compliance, and final checklist. Use venue templates and keep bibliography reproducible.

## Absorbed support files

Detailed legacy material was re-homed under this umbrella by source skill name:

- `references/absorbed-skills/<skill>/original-skill.md` — provenance copy of each absorbed skill's original instructions.
- `references/ocr-and-documents/`, `references/powerpoint/`, `references/research-paper-writing/` — extraction recipes, deck verification notes, paper-writing guides, citation workflows, and checklists.
- `scripts/ocr-and-documents/` and `scripts/powerpoint/` — reusable extraction and PPTX manipulation helpers.
- `templates/research-paper-writing/` — venue LaTeX templates and submission scaffolds.

## Verification checklist

- [ ] Originals were preserved.
- [ ] Output exists and opens in the target viewer/editor.
- [ ] Text extraction quality or render quality was checked, not assumed.
- [ ] Page/slide/section counts match expectations.
- [ ] Any unsupported fonts, missing assets, or OCR uncertainty were disclosed.
