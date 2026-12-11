# AI Study Architect Pro

[![HTML5](https://img.shields.io/badge/HTML5-Single_Page_App-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Gemini API](https://img.shields.io/badge/Google_Gemini-AI_Planner-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![PDF.js](https://img.shields.io/badge/PDF.js-PDF_Extractor-FF0000?style=for-the-badge)](https://mozilla.github.io/pdf.js/)
[![Tesseract.js](https://img.shields.io/badge/Tesseract.js-Browser_OCR-2E7D32?style=for-the-badge)](https://tesseract.projectnaptha.com/)
[![Chart.js](https://img.shields.io/badge/Chart.js-Analytics-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> A distraction-free academic workspace that extracts text from PDFs and scanned notes directly in the browser, builds structured AI study plans and flashcards, and pairs Pomodoro focus sessions with bundled ambient rain & thunder soundscapes.

---

## Project Description

**AI Study Architect Pro** turns unstructured lecture notes, textbook PDFs, and scanned images into an actionable learning system without requiring a backend server. All PDF parsing (`PDF.js`) and optical character recognition (`Tesseract.js`) run client-side in the browser, while Google Gemini converts the extracted material into unit-by-unit study plans, active-recall flashcards, and Feynman-method comprehension feedback.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **UI & Styling** | HTML5, Tailwind CSS (CDN + class-based Dark Mode), Google Fonts (`Plus Jakarta Sans`, `Instrument Serif`) |
| **Document Parsing & OCR** | `PDF.js` (`3.11.174`), `Tesseract.js` (`v5`), `Marked`, `DOMPurify` (`3.0.8`) |
| **AI & Analytics** | Google Gemini API (`generateContent` JSON & text), `Chart.js` |
| **Audio & Persistence** | 7 local `.wav` rain/thunder ambient soundscapes, browser `localStorage` (`architect_pro_state`) |

---

## Key Features

- **Client-Side PDF & OCR Extraction**: Upload standard PDFs, scanned textbook PDFs, images, or raw text — extracted word counts and page summaries happen directly in the browser.
- **AI Study Architecture Generator**: Converts uploaded study material into structured units, tasks, and objectives via the Gemini API.
- **Active Recall Flashcards & Feynman Mode**: Generate flashcards from your syllabus and test conceptual mastery by explaining concepts in your own words for AI evaluation.
- **Pomodoro Focus Studio + Soundscapes**: Built-in focus timer paired with 7 bundled ambient rain and storm `.wav` tracks (`mixkit-*.wav`).
- **Progress Dashboard & Dark Mode**: Track unit completion visually with Chart.js and toggle paper-light / stone-dark themes anytime.

---

## Screenshots & Demo

### Study Source Upload & Workspace
![AI Study Architect Pro Workspace](screenshots/workspace.png)

---

## Keyboard Shortcuts

AI Study Architect Pro is navigated via the sidebar tabs (`Upload Source`, `Analytics`, `Study Plan`, `Focus Mode`, `Flashcards`) and interactive cards; no custom global keyboard shortcuts are bound.

---

## Development Process

1. **Zero-Backend Document Pipeline**: Combined `PDF.js` and `Tesseract.js` in a single HTML file so both text-based and scanned image notes can be processed locally without uploading files to a third-party server.
2. **Structured AI Prompts**: Configured Gemini `responseMimeType: "application/json"` to reliably map unstructured notes into study units and flashcards, safely sanitized with `DOMPurify`.
3. **Calm Focus Environment**: Designed a paper-inspired editorial UI (`#f9f7f2`) paired with dark mode and local high-quality ambient audio loops so focus sessions work smoothly.
4. **Secret Redaction**: Removed the local development API key (`CONFIG.API_KEY`) before open-sourcing so users supply their own Gemini key safely.

---

## What I Learned

- Chaining client-side PDF rendering (`PDF.js`) into `Tesseract.js` OCR pipelines for scanned study materials.
- Enforcing JSON schema outputs from LLM endpoints and sanitizing Markdown/HTML previews with `DOMPurify`.
- Persisting multi-tab study progress and flashcards cleanly in browser `localStorage`.

---

## Future Improvements

- Add an in-UI settings modal for entering and storing the Gemini API key in `localStorage` instead of editing `CONFIG.API_KEY` in source.
- Support spaced-repetition scheduling (`SM-2`) for flashcards and exportable Anki/Markdown decks.
- Add multi-subject workspaces and PDF/CSV study plan export.

---

## Installation & Setup

### 1. Optional AI Key Configuration
To enable AI study plan, flashcard, and Feynman feedback generation, get a key from [Google AI Studio](https://aistudio.google.com/apikey) and paste it into `CONFIG.API_KEY` inside [`ai_study_architect_pro.html`](ai_study_architect_pro.html):

```js
const CONFIG = {
    API_KEY: 'YOUR_GEMINI_API_KEY',
    MODEL: 'gemini-3.5-flash'
};
```

### 2. Run Locally

```bash
git clone https://github.com/sarangmane4999/ai-study-architect-pro.git
cd ai-study-architect-pro
python -m http.server 8000
```

Open **http://localhost:8000/ai_study_architect_pro.html** in your browser (serving over HTTP ensures all bundled `.wav` soundscape files load cleanly).

---

## Live Demo

Runs locally in any modern browser or via static hosting (GitHub Pages compatible; requires user-supplied Gemini API key for AI generation).

---

## License

Licensed under the [MIT License](LICENSE).
