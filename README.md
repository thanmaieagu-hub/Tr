# FactLens — AI-Powered Multimodal Misinformation Detection and Fact Verification System

A beginner-friendly academic web application (B.Tech 2nd year) that checks whether an image plus
its caption are believable. The system extracts image metadata (EXIF), runs basic visual checks,
analyses the caption for claims and suspicious wording, retrieves evidence (real or demo), and
reports a verdict of **TRUE**, **FALSE**, **MISLEADING** or **UNVERIFIED** with an estimated
confidence score.

## Features

- **Home** — project overview with live statistics and a "Start Verification" button.
- **Verify Image** — upload (JPG/JPEG/PNG, max 5 MB), caption input, preview, EXIF metadata
  display, basic image analysis, caption analysis, evidence retrieval and a full report.
- **Dashboard** — totals for each verdict, distribution chart and recent history.
- **Verification History** — every past run with expandable reports and delete.
- **About Project** — objective, workflow, technologies and verdict meanings.

## Technologies

- React (Vite) + Tailwind CSS
- EXIF extraction with `exifr` (runs in the browser)
- Rule-based caption/claim analysis (plain JavaScript, easy to read and modify)
- Supabase for storing verification history
- A hosted edge function that keeps the optional search API key on the server — the key is never
  exposed in frontend code

## Running the project

```bash
npm install
npm run dev
```

Then open the local URL shown in the terminal (usually http://localhost:5173).

## Demo mode vs real evidence

Without a search API key the app runs in **DEMO MODE**: the evidence section shows clearly
labelled sample records and the verdict is UNVERIFIED — it never pretends a real search happened.
To enable real evidence retrieval, add a secret named `SEARCH_API_KEY` to the project's server
configuration (Supabase Edge Function secrets). The browser never sees this key.

## Honest-analysis guarantees

- Confidence scores are estimated system values, not guaranteed probabilities of truth.
- Image manipulation checks are hints only; the app never claims conclusive detection.
- Missing EXIF metadata is explicitly reported rather than hidden.
- Demo-mode results are labelled as such everywhere they appear.
