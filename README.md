<div align="center">

<img src="docs/assets/readme/hermes-office.svg" width="100%" alt="HermesOffice — Your files. Your AI. One office suite.">

</div>

**HermesOffice is an open-source AI office suite.** Edit Word documents, spreadsheets, slides, PDFs and Markdown locally. Ask AI to rewrite a paragraph, review the diff in Docs and save back to the original format.

Use your own API key, sign in with Genspark or point the AI provider at a local OpenAI-compatible server.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [HermesOffice-x64.7z](../../releases) | Run installer → launch HermesOffice |
| **Linux x64** | [HermesOffice-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [HermesOffice-arm64.dmg](../../releases) | Open DMG → drag to Applications |

Requires macOS 11 or later. These builds are **ad-hoc signed and not notarized**. On first launch, macOS may require confirmation under **System Settings → Privacy & Security**.

## Screenshots

| Docs — AI editing                           | Sheets — AI assistant                           | Slides — AI generation                          |
| ------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- |
| ![Docs AI](docs/assets/readme/docs-ai.webp) | ![Sheets AI](docs/assets/readme/sheets-ai.webp) | ![Slides AI](docs/assets/readme/slides-ai.webp) |

| PDF — real text editing                       | HTML — AI restyle                           | Markdown — AI panel                                 |
| --------------------------------------------- | ------------------------------------------- | --------------------------------------------------- |
| ![PDF edit](docs/assets/readme/pdf-edit.webp) | ![HTML AI](docs/assets/readme/html-ai.webp) | ![Markdown AI](docs/assets/readme/markdown-ai.webp) |

## Features

- **Review AI edits.** Inspect snapshots and diffs in Docs. Work with an agent that can read the current workbook, slide deck or PDF.
- **Edit PDFs in place.** Change text and images in the page content stream, or convert a PDF to Word, Excel or PowerPoint locally. Scanned pages use system OCR on macOS and Windows.
- **Work in native formats.** Edit DOCX, XLSX and PPTX files, or export Markdown to Word locally without Pandoc.
- **Choose your model.** Use Claude, OpenAI, Gemini, DeepSeek, Qwen and other providers. Genspark also offers search, media analysis and image generation.

## Apps

<details>
<summary><strong>Explore the editors, desktop shell and AI integrations</strong></summary>

| App             | Product                   | What it is |
| --------------- | ------------------------- | ---------- |
| `apps/docs`     | **HermesOffice Docs**     | `.docx` word processor. Byte-preserving round trip: only dirty paragraphs are regenerated (paragraph patch), everything else in the original file is kept byte-for-byte, so opening and saving never breaks layout in Word. Paginated view whose line metrics reproduce the original document's layout, tracked changes, comments, styles, equations, ink. |
| `apps/sheets`   | **HermesOffice Sheets**   | `.xlsx` spreadsheet. UI built on the open-source Univer core (Apache-2.0) with a large layer of in-house extensions; `.xlsx` import/export runs through an in-house Rust sidecar (calamine + IronCalc), charts are rendered in-house (Konva), plus pivot tables, slicers, conditional formatting, and formula tracing. |
| `apps/slides`   | **HermesOffice Slides**   | `.pptx` presentations. In-house `.pptx` parse/render/edit engine with masters, charts, cropping, ink, and text shaping (HarfBuzz metrics). |
| `apps/pdf`      | **HermesOffice PDF**      | `.pdf` viewer/editor on pdf.js (Apache-2.0) + pdf-lib (MIT): annotations, forms, outlines, stamps, signatures, page operations, and printing support. True text editing — paragraph selection with in-block reflow, alignment restoration, original-font preservation — and content-stream image insert/edit, all rewriting page content streams through PDFium wasm (BSD-3-Clause) with subset-embedded fonts — no cover-up annotations. Converts PDFs into editable Word, PowerPoint, and Excel files fully locally (`packages/pdf2docx`), with OCR support for scanned pages (system OCR on macOS and Windows). |
| `apps/markdown` | **HermesOffice Markdown** | `.md` / `.markdown` editor: Tiptap block editor over plain Markdown files — headings, lists, tables, images, code blocks — saved back as plain Markdown, hosted in shell tabs. |
| `apps/shell`    | **HermesOffice**          | The suite shell: home screen, tabbed hosting of the five editors, light/dark/system theme, auto-update. |

Every app embeds the same AI panel: block-granular AI editing with version
snapshots and diffs in docs, a tool-calling agent over workbook/slide/PDF
state in the others.

The whole suite ships light / dark / system UI themes built on shared design
tokens (`packages/ui`), with a CI guard that keeps chrome colors on the token
system. Document surfaces stay light in dark mode — Word-style dark chrome
around white paper — so files render and export identically in both themes.

**AI backends — Genspark sign-in or bring your own key.** By default the
apps sign in to a Genspark account through a device-code flow — no model API
key to enter — and model calls route through the Genspark proxy (Claude,
GPT, and Gemini families). Or bring your own key (BYOK) in the AI settings:
Claude, OpenAI, Gemini, DeepSeek, Kimi, GLM, Qwen, Doubao, MiniMax, Grok,
Mistral, and OpenRouter are built in, plus a custom provider slot for any
OpenAI-compatible endpoint (base URL + key), local servers included. A
Genspark account also unlocks the Genspark ("gsk") tool endpoints the agents
build on — web and image search, image generation and editing,
image/audio/video analysis, and audio transcription — all reachable through
`packages/ai-search` for anyone extending the agent layer.

</details>

## FAQ

**Is HermesOffice free?**
Yes. HermesOffice is free and open-source under the Apache-2.0 license — no
trial, no paid tier for the apps themselves.

**Can HermesOffice open Microsoft Word, Excel, and PowerPoint files?**
Yes. HermesOffice opens and saves native `.docx`, `.xlsx`, and `.pptx` files.

**Does HermesOffice work offline?**
Opening, editing and saving files works locally. Cloud AI features send requests to the configured service. You can also configure a local OpenAI-compatible endpoint.

**Can HermesOffice edit PDF files?**
Yes — real PDF text and image editing that rewrites the page content stream
with the original fonts preserved, not cover-up annotations.

**Can HermesOffice convert PDF to Word, Excel, or PowerPoint?**
Yes — HermesOffice converts PDFs into editable `.docx`, `.xlsx`, and `.pptx`
files entirely on-device: PDFium character-level extraction plus
geometry-based layout analysis, no cloud service, no upload. Scanned pages are
covered too — on macOS and Windows the system OCR reads them, so they convert
to editable text rather than a page image.

**Can I use my own AI model or API key?**
Yes. Besides the keyless Genspark sign-in, HermesOffice supports bring your own
key (BYOK) for Claude, OpenAI, Gemini, DeepSeek, Kimi, GLM, Qwen, Doubao,
MiniMax, Grok, Mistral, and OpenRouter, plus any OpenAI-compatible endpoint
— including local model servers.

**Does HermesOffice collect any data?**
Official packaged builds with analytics metadata send limited usage analytics by default, and you can
disable reporting at any time under Settings → General. Analytics never sends
document content, file names, file paths, account identity, or email addresses.

## License

HermesOffice is licensed under the Apache License 2.0, with one
exception: the `ee/` directory is reserved for future enterprise modules and
is covered by the HermesOffice Enterprise License.

The HermesOffice and Genspark names and logos are trademarks of Mainfunc, Inc.
The Apache-2.0 license does not grant permission to use them (see section 6);
forks should use their own branding.
