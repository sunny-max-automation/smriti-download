<p align="center">
  <img src="docs/assets/logo.svg" width="96" alt="Smriti logo">
</p>

<h1 align="center">Smriti</h1>

<p align="center">
  <b>Private AI search for the files on your computer.</b><br>
  Ask a question in plain words, get an answer with the exact documents it came from.<br>
  <i>न किञ्चिद् विस्मृतम् · Nothing is forgotten.</i>
</p>

<p align="center">
  <a href="https://sunny-max-automation.github.io/smriti-download/"><b>Website</b></a> ·
  <a href="https://github.com/sunny-max-automation/smriti-download/releases/latest"><b>Download</b></a> ·
  <a href="docs/Smriti-Product-Overview.pdf"><b>Product overview (PDF)</b></a> ·
  <a href="https://sunny-max-automation.github.io/smriti-download/#walkthrough"><b>Full walkthrough video (2:42)</b></a>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/github/v/release/sunny-max-automation/smriti-download?label=version&color=0F766E">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0F2A4A">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-Apple%20Silicon-0F2A4A">
  <img alt="AI" src="https://img.shields.io/badge/AI-RAG%20%2B%20Gemini-14B8A6">
</p>

<p align="center">
  <img src="docs/assets/smriti-demo.gif" width="900" alt="Smriti answering a question about a contract, with cited sources">
</p>

---

## Why Smriti

Windows and Finder search match exact words. Real questions use different words than the documents do, and scans and photos have no searchable text at all.

| You search for | Keyword search | Smriti |
|---|---|---|
| *how do we cancel the hotel contract* | Nothing: the contract says "termination", never "cancel" | **30 days' written notice, plus a 10% cancellation fee** [1] *Bluewater Hotels - Services Agreement.docx* |
| *which invoices are overdue and how much is outstanding?* | A list of every file with "invoice" in its name | **INV-2026-047 and INV-2026-053, $16,500 in total**, read from *Invoices 2026.xlsx* |
| *receipt for printer ink* | Nothing: the receipt is a photo | **Receipt - Office Supplies.png**, found by reading the photo with OCR |

## Full walkthrough

<p align="center">
  <a href="https://sunny-max-automation.github.io/smriti-download/#walkthrough"><img src="docs/assets/walkthrough-thumb.jpg" width="760" alt="Play the full walkthrough video"></a>
</p>

From first launch to answers in 2:42: guided setup, choosing folders, adding a Gemini key, indexing, asking questions, answers from Excel, finding photos and scanned documents, live updates when a new file is saved, conversation history, settings, dark mode. ([Download the MP4](https://sunny-max-automation.github.io/smriti-download/assets/smriti-walkthrough.mp4))

## Features

- **Ask AI:** plain-language questions answered from your own documents, streamed live with numbered citations that open the source file.
- **Find files:** describe the file you need and get ranked matches with highlighted passages. Works fully offline.
- **Hybrid search:** meaning-based vector search blended with exact keyword matching for names, codes and invoice numbers.
- **AI re-ranking:** a second on-device model re-reads the top candidates and keeps the passages that actually answer the question.
- **Understands tables:** Excel and CSV rows are indexed with their column names.
- **Built-in OCR:** scanned PDFs and photos are read with the operating system's own OCR engine, on the device.
- **Always up to date:** watches your folders and re-indexes only what changed.
- **Private by design:** indexing and search stay on the computer; the API key lives in the system's secure credential store.

**Supported files:** `.pdf` (including scans) · `.docx` `.doc` · `.xlsx` `.xls` `.csv` · `.png` `.jpg` `.tif` `.bmp` `.gif` `.webp` · `.txt` `.md` `.html` `.json` `.xml` `.yaml` `.sql` `.log` and common source code.

## How it works

Smriti uses retrieval-augmented generation (RAG), the architecture behind enterprise AI assistants, packaged as a desktop app that needs no server.

<p align="center"><img src="docs/assets/how-it-works.svg" width="900" alt="How Smriti works: indexing and answering pipelines"></p>

1. **Indexing:** text is extracted from every file (OCR for scans and images), split into passages, turned into meaning vectors by an on-device model (all-MiniLM-L6-v2), and stored with a full-text index in one local SQLite file.
2. **Answering:** a question is matched by meaning and keywords, the top 20 passages are re-ranked by a cross-encoder, and only the best few are sent to Google Gemini, which writes an answer that cites them.

## Screenshots

<table>
  <tr>
    <td><img src="docs/assets/screenshots/ask-spreadsheet-light.png" alt="Answer from a spreadsheet"><br><sub><b>Answers from Excel:</b> overdue invoices and the total</sub></td>
    <td><img src="docs/assets/screenshots/search-image-light.png" alt="Search inside a photo"><br><sub><b>Search inside photos:</b> a receipt found by OCR</sub></td>
  </tr>
  <tr>
    <td><img src="docs/assets/screenshots/search-scanned-dark.png" alt="Scanned document found"><br><sub><b>Scanned documents:</b> a signed NDA found by description</sub></td>
    <td><img src="docs/assets/screenshots/library-dark.png" alt="Library view"><br><sub><b>Library:</b> folders, live updates and indexing status</sub></td>
  </tr>
</table>

<sub>Screens show fictional sample data.</sub>

## Privacy

| Stays on your computer | Sent to Google Gemini, only for "Ask AI" |
|---|---|
| Reading files, OCR, the index, search, re-ranking, "Find files" | Your question and the few best-matching passages, using your own API key |

Smriti is read-only: it never edits, moves or deletes files. The local interface server is bound to `127.0.0.1` and protected by a per-session token.

## Download

| System | Installer |
|---|---|
| Windows 10 (1809+) / 11, 64-bit | [**Smriti-Setup-1.0.0.exe**](https://github.com/sunny-max-automation/smriti-download/releases/download/v1.0.0/Smriti-Setup-1.0.0.exe) (341 MB) |
| macOS 12+, Apple Silicon (M1 or newer) | [**Smriti-1.0.0-arm64.dmg**](https://github.com/sunny-max-automation/smriti-download/releases/download/v1.0.0/Smriti-1.0.0-arm64.dmg) (481 MB) |

**Windows:** run the installer (no administrator rights needed). If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**; the installer isn't code-signed yet.

**macOS:** open the `.dmg` and drag Smriti into Applications. The first time you open it, macOS may say it *could not verify* the app: click **Done**, then go to **System Settings → Privacy & Security** and click **Open Anyway** next to Smriti. This is needed only once, until the app is notarized by Apple.

AI answers need a free [Google Gemini API key](https://aistudio.google.com/apikey); "Find files" works without one.

## Built with

Python · FastAPI · SQLite + sqlite-vec + FTS5 · sentence-transformers · Google Gemini · pywebview · Windows OCR / Apple Vision · PyInstaller · Inno Setup · GitHub Actions

## About

Smriti was designed, engineered and shipped end to end by [sunny-max-automation](https://github.com/sunny-max-automation): document processing and OCR, semantic and hybrid search, LLM integration with citations, a custom desktop interface, and installers for two platforms.

Interested in something similar, such as private AI search over company documents, a support assistant that answers from your knowledge base, or automated data extraction from invoices and contracts? [Get in touch](https://github.com/sunny-max-automation).

<sub>This repository hosts the installers and product materials. The source code is private.</sub>
