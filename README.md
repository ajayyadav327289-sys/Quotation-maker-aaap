# HYPHEN AI Quotation Maker

Secure AI-enabled quotation maker for **HYPHEN CABLES PRIVATE LIMITED**.

## What this app does

- Paste client inquiry / RFQ email text
- Analyze with Google Gemini API from the backend
- Extract client details, RFQ number, items, quantities, specifications, and missing details
- Ask for item-wise rate per meter
- Calculate basic value, GST, total, grand total, and amount in words
- Insert editable commercial terms and conditions
- Generate a Hyphen-style quotation preview
- Print / Save as PDF from browser
- Save quotation draft in browser local storage

## Important security note

Do not put your real Gemini API key in GitHub.

The app uses a backend Express server so the Gemini key stays server-side.

## Setup

### 1. Install Node.js
Install Node.js LTS from the official Node.js website.

### 2. Install dependencies
Open terminal in this project folder and run:

```bash
npm install
```

### 3. Create `.env`
Copy `.env.example` and rename it to `.env`.

Add your NEW Gemini API key:

```env
GEMINI_API_KEY=your_new_gemini_api_key_here
PORT=8080
CLIENT_ORIGIN=http://localhost:5173
COMPANY_NAME=HYPHEN CABLES PRIVATE LIMITED
QUOTATION_PREFIX=HCL
```

### 4. Start the app

```bash
npm run dev
```

Open:

```text
http://localhost:5173
```

## How to generate PDF

Open the quotation preview and click:

```text
Print / Save PDF
```

Then choose **Save as PDF** in the browser print window.

## Production build

```bash
npm run build
npm start
```

Then open:

```text
http://localhost:8080
```

## Files

- `server/index.js` — secure Gemini API backend
- `src/main.jsx` — complete React app
- `src/styles.css` — app and quotation styling
- `templates/master-quotation-format.docx` — uploaded reference quotation template
- `.env.example` — safe environment template
- `.gitignore` — prevents real `.env` from GitHub upload

## Recommended next upgrades

- Real database: Supabase / Firebase
- Login system: Admin / Sales / Viewer
- DOCX export from exact template
- Cloud storage for quotation PDFs
- Product master and client master in database
- Email / WhatsApp sharing
