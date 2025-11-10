# CirclePay on Stellar — MVP Codebase

This is a minimal, runnable MVP for the "CirclePay on Stellar" hackathon submission.
It demonstrates:
- Stellar Testnet usage (via stellar-sdk)
- A FastAPI backend simulating liquidity circle + escrow actions
- A simple React frontend (Vite + React) that interacts with the backend
- Telegram username registry (stored locally)
- QR payment demo (frontend generates QR; backend verifies)

> This is a hackathon MVP. Fiat rails and compliance are simulated. Use Stellar Testnet for real interactions.

## Structure
- backend/         — FastAPI backend
- frontend/        — Vite + React frontend
- docker-compose.yml
- README.md

## Quick start (local)
### Prereqs
- Python 3.10+
- Node 18+
- npm or yarn
- (optional) Docker & docker-compose

### Backend (local)
```bash
cd backend
python -m venv venv
source venv/bin/activate    # or venv\Scripts\activate on Windows
pip install --upgrade pip
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Backend env variables (recommended):
- STELLAR_NETWORK_PASSPHRASE (default: Testnet)
- HORIZON_URL (default: https://horizon-testnet.stellar.org)
- BACKEND_SECRET_KEY (random secret for signing simulated messages)

### Frontend
```bash
cd frontend
npm install
npm run dev
```
Open browser at http://localhost:5173 (Vite default) or follow console.

## What works in this MVP
- Register a Telegram username -> linked to a Stellar keypair (created locally)
- Create a "liquidity circle" and join it — funds are simulated: the backend manages escrow accounts on Stellar Testnet if you provide funded accounts.
- QR payment demo: frontend creates QR (payment request), another client can "pay" by calling the backend which submits a Stellar payment (Testnet).

## Notes & Next steps
- For real deployments: use persistent database (Postgres), secure key management (HSM), anchors for fiat on/off ramps, KYC flows, and audited smart flows.
- This repo is intentionally minimal for hackathon demo: replace or extend components as needed.
