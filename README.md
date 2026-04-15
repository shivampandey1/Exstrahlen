# Exstrahlen

An AI-powered chest X-ray analysis tool that helps radiologists identify abnormalities faster, reducing diagnostic turnaround times and improving patient care.

## Overview

Radiologists can review thousands of scans per day. Exstrahlen uses a machine learning model trained on 117,000+ chest X-ray images to surface key patterns instantly — saving 30 seconds to a minute per scan. At scale, that efficiency gain translates directly into faster treatment for patients.

> **Disclaimer:** Medical diagnostics should not be based solely on the results provided by this tool. Results are intended to assist in identifying abnormalities, not to replace professional medical judgment.

## Features

- **Drag-and-drop upload** — intuitive X-ray image submission
- **AI-powered analysis** — Google Cloud AutoML Vision model for pneumonia/abnormality detection
- **Confidence scoring** — each prediction includes a confidence score to help clinicians assess reliability
- **Responsive UI** — built with Vue.js and Bootstrap, with animated scroll transitions

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Vue.js 2, Vue Router, Bootstrap 4, Bootstrap-Vue |
| Animation | AOS (Animate On Scroll) |
| Backend | Node.js, Express |
| ML Service | Google Cloud AutoML Vision API |
| Build | Vue CLI 4 |

## Getting Started

### Prerequisites

- Node.js (v12+)
- npm
- A Google Cloud project with AutoML Vision enabled and a trained model

### Installation

```bash
npm install
```

### Development

```bash
# Start the Vue dev server (hot-reloads on change)
npm run serve

# Start the Express API server (port 4000)
node src/server.js
```

### Production Build

```bash
npm run build
```

### Lint

```bash
npm run lint
```

## How It Works

1. The user uploads a chest X-ray image via the drag-and-drop interface.
2. The Vue frontend sends the image data to the Express backend (`POST /json`).
3. The backend forwards the image to the Google Cloud AutoML prediction service.
4. Predictions are returned with disease labels and confidence scores (threshold: 0.8).
5. Results are displayed to the clinician to support their diagnosis.

## Team

Built by **Shivam Pandey**, **Aliya Rajwani**, **Hrithvik Alex**, and **Rikin Patel**.
