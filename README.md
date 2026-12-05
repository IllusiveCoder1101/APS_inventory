# APS Inventory Management System

A full-stack inventory management system built for **Army Public School** to replace paper registers. It tracks consolidated, expendable and non-expendable items, automates stock calculations, and keeps the data consistent and validated.

> Built as a freelance engagement (Nov 2025 – Mar 2026). The system is used by the school on its own private network. This repository contains the application code only: no real school data, credentials or configuration.

## Why it exists

The school kept inventory in physical registers. Over time those registers had inconsistent data types (numbers written as text), missing or badly represented empty values, and sometimes went missing. This system replaces them with a validated database, automated calculations and scheduled reports.

## Features

- **Three item categories:** consolidated, expendable and non-expendable items, each with its own tables and calculations.
- **Data consistency:** `NOT NULL` constraints reject missing values and `UNIQUE` constraints prevent duplicate items.
- **Bulk import and export:** a Polars-based pipeline loads and exports Excel files.
- **Scheduled jobs (APScheduler):**
  - a monthly email with two Excel reports attached (expendable items with issue history, and consolidated items with non-expendable details),
  - a monthly rollover for expendable items (the month's final balance becomes the next month's opening balance, counters reset),
  - a yearly rollover for consolidated and non-expendable items (values recalculated, previous year's value carried forward).
- **Role-based access:** two roles, **Auditor** (full access, including create, update and delete) and **Viewer** (read-only). The role is a claim in the access token and is checked by the backend.
- **Analytics dashboard:** Recharts charts, paginated and searchable item tables, and client-side Excel export.

## Authentication

- Login returns a short-lived **access token** (15 minutes) in the response body and a **refresh token** (7 days) in an `HttpOnly`, `Secure`, `SameSite` cookie.
- The frontend keeps the access token in memory (not `localStorage`) and sends it in the `Authorization` header.
- On expiry or page reload, the frontend silently calls the refresh endpoint to get a new access token.
- Logout invalidates the refresh token on the server and clears the cookie.
- Users are created in advance by the administrator; there is no public registration.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite, Recharts |
| Backend | FastAPI, SQLAlchemy, Alembic |
| Database | PostgreSQL |
| Data processing | Polars |
| Scheduling | APScheduler (AsyncIOScheduler) |
| Auth | JWT access and refresh tokens |

## Getting started

> Adjust the commands below to match this repository's actual structure and file names.

**Backend**

```bash
cd [backend-folder]
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # then fill in the values
alembic upgrade head
uvicorn [app.module]:app --reload
```

**Frontend**

```bash
cd [frontend-folder]
npm install
npm run dev
```

**Configuration:** set the database URL, JWT secret, token lifetimes and SMTP settings in `.env`. Never commit real credentials.

## Known limitations and future work

- Bulk import failures are reported as a database insertion error without listing the failing rows. Pre-insert validation that returns each failing row with a reason would be the next improvement.
- Refresh tokens are not rotated on each refresh.
- The monthly rollover removes issue records after they are folded into balances, so month-level history lives in the emailed reports.

## Author

Sankalpa Sarkar · [LinkedIn](https://www.linkedin.com/in/sankalpa-sarkar-08331036b) · [GitHub](https://github.com/IllusiveCoder1101)
