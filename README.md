# ⚡ AutoFill AI

> A privacy-first Chrome Extension (Manifest V3) and Express + Gemini/Gemma backend that automatically fills out job and internship application forms using your local resume and profile.

---

## 🌟 Features

- **🧠 Deep AI Field Matching**: Uses Google's `gemma-3-4b-it` model (via `@google/generative-ai`) to understand form labels, types, and options before mapping values.
- **🛡️ Local-First Storage**: Your profile data, custom answers, fill history, and resume are stored locally in Chrome Storage.
- **🚫 Anti-Hallucination Guardrails**: Designed to return unmatched fields rather than guessing missing personal details.
- **📝 Unmatched Field Memory**: Fields the AI cannot confidently answer are surfaced in the extension popup so you can fill them once and save them as custom answers for future applications.
- **📄 PDF Resume Extraction & ATS Scoring**: Extracts resume text with `pdf-parse` (`/api/extract-pdf`) and evaluates resume-to-job-description ATS compatibility (`/api/ats-score`).

---

## 🚀 Quick Start

### 1. Setup the Backend Server

The backend server connects the extension to the Google Generative AI SDK.

```bash
cd server
npm install
```

Create a `.env` file in the `server/` directory:

```env
PORT=3001
GEMINI_API_KEY=your_gemini_api_key_here
NODE_ENV=development
ALLOWED_ORIGINS=chrome-extension://
```

> Get a Gemini API key at https://aistudio.google.com/apikey

Start the server in development mode:

```bash
npm run dev
```

*(Root deployment scripts `npm run build` and `npm start` are also configured in the root `package.json` to build and run `server/dist/index.js`.)*

### 2. Build the Chrome Extension

```bash
cd extension
npm install
npm run build
```

> **Note:** `extension/src/shared/constants.ts` defaults `API_BASE_URL` to `https://autofill-ai-extension.onrender.com/api`. For local backend development, update the API URL in the extension's Options/Settings or in `constants.ts` before building.

### 3. Load in Chrome

1. Open Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select `extension/dist`.
4. Pin the **AutoFill AI** icon to your toolbar.

### 4. Configure Profile & Test

1. Open the extension **Options** page, upload your PDF resume, and save your profile details.
2. Test locally against the included `test-form.html` or open any job application page, click the extension icon, and run **AutoFill**.

---

## 🔌 Backend API Endpoints

- `GET /api/health` — Server health check
- `POST /api/match-fields` — Match scraped DOM fields against user profile & custom answers
- `POST /api/extract-pdf` — Extract text from uploaded PDF resume
- `POST /api/ats-score` — Score `resumeText` against `jobDescription`
- `POST /api/feedback` & `GET /api/feedback/stats` — Submit and inspect feedback

---

## 🛠️ Tech Stack

- **Extension**: React 19, TypeScript, Vite, `@crxjs/vite-plugin`, Chrome Manifest V3
- **Backend**: Node.js, Express 5, TypeScript, Helmet, CORS, `express-rate-limit`, Multer, `pdf-parse`
- **AI**: `@google/generative-ai` (`gemma-3-4b-it`)

---

## 📁 Project Structure

```text
├── Architecture And Documentation/   # Architecture notes and docs
├── extension/                        # Chrome Extension (popup, options, background, content scripts)
├── server/                           # Express + TypeScript AI backend
├── package.json                      # Root build/start scripts for server deployment
└── test-form.html                    # Local test HTML form
```

---

## 📄 License

ISC / MIT
