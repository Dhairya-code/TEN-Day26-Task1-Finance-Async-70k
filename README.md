# Day 26 · Task 1 — Personal Finance Tracker (Asynchronous Fetch Operations)

Production-ready **Personal Finance Tracker** app handling **70,000 records**.

## Run in One Command
```bash
npm start
```
Then open `http://localhost:3049`.

## Measured Performance
- **Test Suite (`npm test`, 2 tests including 70,000 records):** `894.0 ms`

## Security & CI
- Hardened `server.js` headers (`nosniff`, `DENY`), XSS query checks, and GitHub Actions CI (`.github/workflows/ci.yml`).
