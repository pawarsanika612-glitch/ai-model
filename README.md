# AI-Powered E-Commerce Website

A lightweight local e-commerce demo built with vanilla HTML/CSS/JavaScript, FastAPI, and the official Google Gen AI Python SDK. The Gemini shopping assistant is grounded in a local JSON product catalog and cannot directly access the frontend.

## Stack

- Frontend: HTML5, CSS3, Vanilla JavaScript, Fetch API
- Backend: Python 3.11+, FastAPI, Uvicorn, Pydantic, python-dotenv
- AI: Google Gen AI SDK, Gemini 3.1 Flash-Lite
- Data: local `backend/app/data/products.json`
- Tests: pytest

## Structure

```text
ai-ecommerce/
  frontend/
    index.html, products.html, product-details.html, cart.html
    css/style.css
    js/app.js, products.js, cart.js, ai-chat.js
    assets/
  backend/
    app/main.py
    app/config.py
    app/routes/products.py, ai.py
    app/services/gemini_service.py
    app/data/products.json
    app/schemas/ai_schema.py
    app/utils/rate_limiter.py
    requirements.txt
    .env.example
    tests/
  README.md
  .gitignore
```

## Setup

```bash
cd ai-ecommerce/backend
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Copy the environment example:

```bash
copy .env.example .env
```

On Linux/macOS use `cp .env.example .env`.

Set `GEMINI_API_KEY` in `.env`. The key is loaded by python-dotenv and never sent to frontend code. `GEMINI_MODEL` defaults to `gemini-3.1-flash-lite`. The application refuses startup when the key is missing.

## Run

Start FastAPI:

```bash
cd backend
uvicorn app.main:app --reload
```

Swagger is available at http://127.0.0.1:8000/docs.

Launch the frontend with a local static server from the project root:

```bash
cd frontend
python -m http.server 5500
```

Open http://127.0.0.1:5500/index.html. The frontend expects FastAPI at http://127.0.0.1:8000. If you use another frontend origin, add it to `ALLOWED_ORIGINS` in `.env`.

## API

- `GET /api/products` — all products
- `GET /api/products/{product_id}` — one product
- `GET /api/categories` — category names
- `POST /api/ai/chat` — shopping assistant

Chat request:

```json
{"message":"Recommend headphones under 3000","history":[]}
```

Chat response:

```json
{"success":true,"reply":"...","product_ids":["P003","P004"]}
```

The backend validates every returned product ID against the JSON catalog. Invalid IDs are discarded.

## AI Grounding

FastAPI receives the message, validates it, searches the local catalog, selects relevant products, and prepares a limited trusted context. Gemini receives the customer message, conversation history, and trusted context. The dedicated system instruction requires catalog-only answers, explicit missing-information responses, budget respect, prompt-injection resistance, and JSON output.

The backend is the source of truth for names, IDs, prices, availability, and specifications. Gemini response IDs are validated before the frontend displays product cards. The frontend renders AI text with `textContent`, not unrestricted HTML.

## Limits

- User message: 1,000 characters
- Product context: 3,000 characters
- Conversation history: 6 messages
- AI output: configurable `MAX_OUTPUT_TOKENS`, default 500
- AI requests: 10 per minute per client IP, configurable
- Empty messages are rejected
- Oversized messages are rejected by Pydantic
- HTTP 429 is returned when the rate limit is exceeded

The in-memory rate limiter is suitable for development and one-process deployments. Distributed production environments require shared storage such as Redis.

## Tests

```bash
cd backend
pytest
```

Tests cover product APIs, lookup, empty/oversized messages, invalid IDs, and rate limiting. Gemini calls are mocked where needed, so API credits are not required.

## Known Limitations

- Product data is local JSON, not a database.
- Cart data exists only in browser localStorage.
- Checkout/payment is intentionally not implemented.
- The in-memory rate limiter resets when the process restarts.
- Gemini availability and quota depend on the configured Google account.
- Product images use placeholder URLs.
- The Gemini model name may need updating if Google changes its available model identifiers.
