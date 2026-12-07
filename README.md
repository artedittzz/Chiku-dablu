# Chiku Dablu

A fresh installable PWA starter for GSEB Class 12 Commerce.

## Publish with GitHub Pages
1. Upload all files in this folder to the repository root.
2. Commit directly to `main`.
3. Open Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.
4. Wait for deployment, then open the GitHub Pages URL in Chrome and choose Install app / Add to Home screen.

## Current features
- Seven subject sections, chapter checklist and progress
- Personal search for added chapters, notes and PDF filenames
- Local PDF storage in the browser on this device
- Notes, daily target, basic topic review, backup export/import
- Installable PWA shell

## Important AI and PDF limitations
The AI teacher interface is included, but real AI answers require a secure backend. Configure the backend URL in Settings. The backend must accept POST JSON `{ "subject": "...", "question": "...", "language": "Hinglish", "style": "Detailed step-by-step" }` and return `{ "answer": "..." }`. Keep provider API keys on the backend only; never put secret keys in this public repository.

The search currently searches chapter names, saved notes, and PDF filenames. It does not yet index the full text of PDFs. Scanned PDFs need OCR for text extraction. PDF files remain in the browser's local storage and are not included in JSON backups; they do not automatically sync across devices.

This is a first build to publish and test. It does not claim to be a fully connected ChatGPT replacement until the secure AI backend and PDF text indexing are added.
