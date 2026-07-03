# Fast Private PDF

> Free PDF and image tools that run entirely in your browser.  
> Your files never leave your device — no upload, no server, no signup.

**Live site:** [fastprivatepdf.com](https://fastprivatepdf.com)

---

## Why

Most online PDF tools upload your documents to their servers.  
For Indian users sharing salary slips, Aadhaar copies, bank statements,  
and contracts daily — that is a real privacy concern.

Fast Private PDF processes everything locally using `pdf.js` and `pdf-lib`.  
Zero server contact. Verify in your browser's Network tab.

---

## Tools

### PDF Tools
| Tool | Description |
|---|---|
| [Merge PDF](https://fastprivatepdf.com/merge-pdf-online.html) | Combine multiple PDFs |
| [Split PDF](https://fastprivatepdf.com/split-pdf-online.html) | Extract pages or split into parts |
| [Compress PDF](https://fastprivatepdf.com/compress-pdf-online.html) | Reduce file size |
| [PDF to JPG](https://fastprivatepdf.com/pdf-to-jpg-online.html) | Convert pages to images |
| [PDF to PNG](https://fastprivatepdf.com/pdf-to-png.html) | High-res PNG output |
| [Protect PDF](https://fastprivatepdf.com/protect-pdf-online.html) | Password protect |
| [Unlock PDF](https://fastprivatepdf.com/unlock-pdf.html) | Remove password |
| [Invert PDF](https://fastprivatepdf.com/invert-pdf.html) | Dark mode / toner saving |
| [Add Page Numbers](https://fastprivatepdf.com/add-page-numbers-pdf.html) | Stamp page numbers |
| [Delete Pages](https://fastprivatepdf.com/delete-pdf-pages.html) | Remove pages visually |
| [PDF Metadata Editor](https://fastprivatepdf.com/pdf-metadata.html) | View and clean hidden data |
| [PDF to CSV](https://fastprivatepdf.com/pdf-to-csv.html) | Extract tables to spreadsheet |
| [PDF to AI Text](https://fastprivatepdf.com/pdf-to-text.html) | Extract text for ChatGPT/Claude |
| [PDF Summariser](https://fastprivatepdf.com/pdf-summariser.html) | AI summary and Q&A |

### Image Tools
| Tool | Description |
|---|---|
| [Compress Image](https://fastprivatepdf.com/compress-image.html) | Shrink photos for WhatsApp and email |
| [Image to PDF](https://fastprivatepdf.com/image-to-pdf-free.html) | Convert photos to PDF |

---

## How it works

```
User opens tool in browser
        ↓
PDF/image loaded into browser memory (FileReader API)
        ↓
Processing runs locally (pdf.js + pdf-lib + Canvas API)
        ↓
Output generated in browser
        ↓
File downloaded directly — zero server contact
```

**Libraries used:**
- [pdf.js](https://github.com/mozilla/pdf.js) — PDF rendering and text extraction
- [pdf-lib](https://github.com/Hopding/pdf-lib) — PDF creation and manipulation
- [JSZip](https://github.com/Stuk/jszip) — ZIP file generation
- [FileSaver.js](https://github.com/eligrey/FileSaver.js) — File download

---

## Tech stack

- Pure HTML / CSS / Vanilla JavaScript — no framework, no build step
- Hosted on Hostinger shared hosting
- PHP proxy for Groq AI (PDF Summariser only)
- GA4 analytics

---

## Indian use cases

Built specifically for Indian professionals:

- **Aadhaar PDF** — unlock and compress before sharing for KYC
- **Bank statements** — extract transaction data to Excel via PDF to CSV
- **Government portals** — compress PDFs to under 200KB for IRCTC, UPSC, DigiLocker
- **WhatsApp sharing** — compress images and PDFs for low-data mobile users
- **Salary slips** — merge multiple months for loan applications

---

## Blog

Practical guides for Indian users:

- [Aadhaar PDF Password — Exact Format and How to Remove It](https://fastprivatepdf.com/blog/aadhaar-pdf-password.html)
- [PAN Card PDF Password](https://fastprivatepdf.com/blog/pan-card-pdf-password.html)
- [Bank Statement PDF to Excel](https://fastprivatepdf.com/blog/bank-statement-pdf-to-excel.html)
- [Compress PDF for Government Portals India](https://fastprivatepdf.com/blog/compress-pdf-government-india.html)
- [How to Merge PDF on Mobile](https://fastprivatepdf.com/blog/merge-pdf-mobile.html)
- [Compress Image for WhatsApp](https://fastprivatepdf.com/blog/compress-image-whatsapp.html)
- [How to Extract Text from PDF](https://fastprivatepdf.com/blog/how-to-extract-text-from-pdf.html)
- [WhatsApp PDF Size Limit 2026](https://fastprivatepdf.com/blog/whatsapp-pdf-size-limit.html)

---

## Privacy

- No file uploads to any server
- No user accounts or login required  
- No cookies except GA4 analytics
- Files processed in browser memory only
- Groq AI (PDF Summariser): only extracted text sent, never the PDF file

---

## License

Free to use. Not open source — proprietary codebase.

---

*Built by [@rajivbanik13](https://github.com/rajivbanik13) · [fastprivatepdf.com](https://fastprivatepdf.com)*
