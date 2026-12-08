# WishGen AI

Design a personalized birthday card in the browser: an LLM writes the message, a photo can suggest the look, and you export a finished card.

**Live demo:** [https://wishgen-ai.vercel.app](https://wishgen-ai.vercel.app)

![React](https://img.shields.io/badge/React-18.3-149ECA?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Llama_3.3-F55036)
![License](https://img.shields.io/badge/License-MIT-yellow)

## What it does

WishGen AI is a customizable birthday card editor. You enter a few details about the birthday person, generate a short English wish, place their photo in a frame, adjust the layout on a canvas, and download the card. The React app is the editor. A FastAPI backend calls Groq when `GROQ_API_KEY` is set, and uses a local wish generator and a default color palette when it is not.

## Features

- **AI-generated wishes.** Name, age, relationship, personality, and a hobby are sent to Groq Llama 3.3 (`llama-3.3-70b-versatile`). The API returns a wish, a short title, and a signature line. With no API key, a local generator fills the same fields.
- **Photo-based design suggestions.** Uploading a photo calls `POST /api/analyze-image`. Groq's `llama-3.2-11b-vision-preview` recommends background and text colors, a frame shape, and fonts that fit the image. A fixed palette is used when the model is unavailable.
- **Custom drawn shapes.** Draw a closed outline over the photo and clip the portrait to that path.
- **Interactive canvas.** Pan, zoom, fit, and full screen on a React-Konva stage. Drag the title, name, wish, signature, and photo frame.
- **Dynamic styling.** Aspect ratio, background, border style, width, radius, and inset, frame shapes (circle, square, rounded rectangle, star, heart, and others), Google Fonts, color blobs, and emoji stickers.
- **High-quality export.** Download the card as PNG, JPEG, or PDF (jsPDF).
- **Editor UI.** Glass-style panels and a short splash screen on load.

## Tech stack

Frontend: React 18, Vite 6, React-Konva, and jsPDF. Backend: Python, FastAPI, and Uvicorn. Wishes use Groq `llama-3.3-70b-versatile`. Design suggestions use Groq `llama-3.2-11b-vision-preview`.

## Getting started

You need Python 3, Node.js, and npm. Run the API and the editor in two terminals.

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

On Windows, activate the virtual environment with `.venv\Scripts\activate`.

`backend/.env.example` expects:

```bash
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.3-70b-versatile
```

`GROQ_API_KEY` is optional. Wishes and design suggestions still return fallback content without it.

```bash
uvicorn app.main:app --reload
```

The API listens on http://localhost:8000. `GET /` is the health check. CORS allows `http://localhost:5173` and `http://127.0.0.1:5173`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The editor opens at http://localhost:5173. `frontend/.env.example` sets `VITE_API_BASE_URL=http://localhost:8000`. Copy it to `frontend/.env` only if the API is on a different URL.

To build and preview the production bundle:

```bash
npm run build
npm run preview
```

## Try the editor

1. Start both servers.
2. Enter the birthday person's name, age (1–120), relationship, personality, and a hobby. A sender name is optional.
3. Upload a photo. With an API key, the editor applies the suggested colors, frame, and fonts.
4. Adjust aspect ratio, colors, fonts, stickers, and color blobs in the properties panel.
5. Click **Generate Wish**.
6. Click **Edit Photo Inside Frame**, drag and zoom the photo inside the frame, and confirm.
7. Download PNG, JPEG, or PDF. Download stays available once a wish, a photo, and a confirmed photo placement are all present.

Request and response shapes are in [docs/architecture.md](docs/architecture.md). Product scope is in [docs/project-plan.md](docs/project-plan.md).

## Project structure

```text
backend/app/main.py                  FastAPI app and CORS
backend/app/routes/card_routes.py    POST /api/generate-wish, POST /api/analyze-image
backend/app/services/wish_service.py Groq calls and local fallbacks
frontend/src/App.jsx                 Editor state and layout
frontend/src/components/             Form, canvas, toolbar, export, shape drawing
frontend/src/data/templates.js       Layout presets
frontend/src/services/api.js         Wish and image-analysis client
frontend/src/utils/exportCard.js     PNG, JPEG, and PDF export
docs/                                Architecture and project plan
```

`frontend/src/data/templates.js` defines five layout presets: Modern Dark, Floral Elegance, Cute Pastel, Luxury Gold, and Fun Party. Each preset stores canvas size, colors, fonts, text positions, a circular frame, and a tone the wish prompt can use. The live editor seeds the canvas from Modern Dark.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Arosh Wijesinghe.

## Author

[Arosh Wijesinghe](https://github.com/aroshwijesinghe) — AI undergraduate at the University of Moratuwa, Sri Lanka.
