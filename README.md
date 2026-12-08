# 📅 Appointment Booking Bot & Telegram Mini App (`appointment-booking-bot`)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Telegram](https://img.shields.io/badge/Telegram-aiogram%203%20%7C%20Mini%20App-2CA5E0.svg)](https://docs.aiogram.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and API/CLI previews of the commercial `appointment-booking-bot` package. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

A slot-based **appointment scheduling engine, `aiogram 3` Telegram bot, Telegram Mini App (`WebApp`), and FastAPI REST gateway** written in Python. It combines half-open interval conflict detection (`calendar_engine.py`), SQLite appointment persistence (`AppointmentStorage`), a dual-mode conversational + Mini App Telegram booking router (`bot.py`), a self-hosted Tailwind CSS Mini App frontend (`webapp/index.html`) served via FastAPI (`server.py`), and a daily specialist occupancy & promotional recommendation analyzer (`cli.py` / `GET /v1/occupancy`).

---

## 🎯 Who It Is For

Designed for **medical and dental clinics, beauty & wellness studios, diagnostic centers, private consultants, and studio/room rental businesses** that want an in-Telegram and web-accessible booking workflow without recurring per-seat SaaS scheduling fees:
- Offer clients **two native Telegram booking flows**: a visual **Telegram Mini App** calendar picker and an inline step-by-step **FSM Chat Wizard**.
- Prevent **overlapping double-bookings** and enforce daily working hours and lunch/break windows automatically.
- Expose a clean **FastAPI OpenAPI 3.1 gateway** (`/v1/slots`, `/v1/book`, `/v1/appointments`, `/v1/occupancy`) for web frontends and external integrations.
- Audit **daily specialist and room utilization (`occupancy_pct`)** and flag low-demand days (`< 40%` booked) for targeted promotional campaigns.

---

## ✨ Key Features

- **Conflict-Free Calendar & Occupancy Engine (`calendar_engine.py`)**:
  - Evaluates half-open time intervals `[start, end)` (`intervals_overlap`) against configurable working hours (`WORK_START_TIME`–`WORK_END_TIME`), scheduled break windows (`BREAK_START_TIME`–`BREAK_END_TIME`), and non-cancelled reservations at `SLOT_STEP_MINUTES` granularity (`compute_available_slots`).
  - Computes daily capacity utilization (`analyze_daily_occupancy` -> `OccupancyReportRow`) across available vs. booked minutes and classifies each specialist/resource into actionable tiers:
    - `< 40.0%` (`is_low_demand = True`): recommends a 15% flash promotion or targeted ad boost.
    - `40.0% – 74.9%`: confirms standard pricing is optimal.
    - `75.0%+`: recommends prioritizing waitlists and premium packages.
- **Dual-Mode `aiogram 3` Telegram Bot (`bot.py`)**:
  - `/start` presents both an inline `WebAppInfo` launch button (`Open Interactive Calendar (Mini App)`), a persistent reply-keyboard Mini App button, and an inline `Quick Text Step-by-Step` trigger (`flow:wizard`).
  - **5-State FSM Chat Wizard (`BookingWizard`)**: guides users through `choosing_service` -> `choosing_specialist` -> `choosing_date` -> `choosing_slot` -> `entering_contact` (`Name, Phone`).
  - **Mini App Payload Handler (`F.web_app_data`)**: processes `confirm_booking` JSON payloads emitted by `Telegram.WebApp.sendData(...)`, maps selected duration (`30` / `60` / `90` min) to the service catalog, creates a validated booking, and replies with reservation code `BK-XXXX`.
  - `/my_bookings` lists the caller's own reservations matched by Telegram `@username` or full name.
- **Interactive Telegram Mini App Frontend (`webapp/index.html`)**:
  - Mobile-first Tailwind CSS interface integrated with `telegram-web-app.js` theme variables and `MainButton`.
  - Features specialist cards, a dynamic 7-day horizontal date strip, consultation duration pills (`30 min`, `60 min`, `90 min`), live `/v1/slots` fetching (with offline fallback slots), and dual submission (`Telegram.WebApp.sendData` inside Telegram or `POST /v1/book` in standard browsers with an in-page confirmation banner).
- **FastAPI Mini App Host & REST Gateway (`server.py`)**:
  - `GET /` and `GET /webapp` — serve the interactive `webapp/index.html` Mini App.
  - `GET /health` — service health and version probe (`v2.0.0`).
  - `GET /v1/slots` — query conflict-free `(start_time, end_time)` pairs by `specialist_id`, `duration_minutes`, and `booking_date`.
  - `POST /v1/book` — validate `WebAppBookingPayload` (`YYYY-MM-DD` date, `HH:MM` pattern, known `specialist_id`) and persist a conflict-free `AppointmentRecord` (returns HTTP `409 Conflict` if the slot is already taken or outside working/break bounds, and HTTP `422` on malformed input).
  - `GET /v1/appointments` — list persisted appointments with optional `booking_date` filter.
  - `GET /v1/occupancy` — generate `OccupancyReportRow` analytics for a target date.
- **Domain Catalog & SQLite Persistence (`models.py`, `storage.py`, `service.py`)**:
  - Preconfigured with 3 `BookableService` tiers (`svc_consult_30` at `$40`, `svc_standard_60` at `$75`, `svc_premium_90` at `$110` USD) and 3 `SpecialistResource` entries (`spec_elena` — Dr. Elena Vance, `spec_marcus` — Marcus Cole, `spec_suite_a` — Executive Suite A).
  - `AppointmentStorage` manages the `appointments` SQLite table with sequential `BK-0001` booking IDs, case-insensitive lookup (`get_appointment`), and status transitions (`confirmed`, `completed`, `cancelled` — cancelling immediately frees the time window).

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Clients["Client Channels"]
        TG["Telegram Chat User (/start, FSM Wizard, /my_bookings)"]
        TMA["Telegram Mini App (webapp/index.html)"]
        API["REST / Swagger Clients (OpenAPI 3.1)"]
    end

    subgraph Gateways["Bot & Web Gateways (src/appointment_booking_bot)"]
        BOT["bot.py (aiogram 3 Router & BookingWizard)"]
        SRV["server.py (FastAPI v2.0.0 Gateway)"]
        CLI["cli.py (Seed, Slots & Occupancy CLI)"]
    end

    subgraph Core["Scheduling & Analytics Core"]
        SVC["service.py (BookingService)"]
        CAL["calendar_engine.py (compute_available_slots & analyze_daily_occupancy)"]
        CFG["config.py & models.py (BookingConfig, Pydantic Models)"]
    end

    subgraph Persistence["Storage"]
        DB[("storage.py — SQLite (appointments table)")]
    end

    TG --> BOT
    TMA -->|"Telegram.WebApp.sendData"| BOT
    TMA -->|"GET /v1/slots & POST /v1/book"| SRV
    API --> SRV
    BOT --> SVC
    SRV --> SVC
    CLI --> SVC
    SVC --> CAL
    CFG --> SVC
    SVC --> DB
```

---

## 🔄 Conflict-Free Slot & Booking Data Flow

```mermaid
sequenceDiagram
    participant U as Client (Mini App / Bot / API)
    participant G as Gateway (server.py or bot.py)
    participant S as BookingService (service.py)
    participant C as calendar_engine.py
    participant DB as AppointmentStorage (SQLite)

    U->>G: Request available slots (specialist_id, duration, booking_date)
    G->>S: get_available_slots(specialist_id, service_id, booking_date)
    S->>DB: list_appointments(booking_date, specialist_id)
    DB-->>S: Existing AppointmentRecord list
    S->>C: compute_available_slots(duration_minutes, existing, config)
    C-->>U: Conflict-free [(start_time, end_time), ...]

    U->>G: Confirm booking (POST /v1/book or F.web_app_data)
    G->>S: create_booking(customer, specialist_id, service_id, date, start_time)
    S->>C: Validate working hours, break window & intervals_overlap()
    S->>DB: insert_appointment(...)
    DB-->>U: AppointmentRecord (BK-0001, status="confirmed")
```

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # installs `src/appointment_booking_bot` in editable mode
cp .env.example .env
```

### 2. Seed Demo Data, Query Conflict-Free Slots & Run Occupancy Analytics in CLI

```bash
# Seed 6 demo reservations, check open 60-min slots, and print occupancy recommendations:
python -m appointment_booking_bot.cli --seed --slots spec_elena svc_standard_60 2026-11-05 --occupancy

# List all persisted appointments in SQLite:
python -m appointment_booking_bot.cli --list
```

### 3. Launch the FastAPI Gateway & Telegram Mini App Host

```bash
# Starts Uvicorn on http://0.0.0.0:8003
# Mini App UI: http://127.0.0.1:8003/webapp  |  Swagger UI: http://127.0.0.1:8003/docs
python -m appointment_booking_bot.server
```

### 4. Run the `aiogram 3` Telegram Bot (Local Polling or Docker)

Set `BOT_TOKEN` (and optional public HTTPS `WEBAPP_URL`) in `.env`, then start polling:

```bash
python -m appointment_booking_bot.bot
```

Or deploy containerized with persistent SQLite storage (`/app/data` volume):

```bash
docker compose up -d --build
```

---

## ⚙️ Configuration (`.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `BOT_TOKEN` | `""` | Telegram Bot API token from `@BotFather` (required for `appointment_booking_bot.bot` live polling; optional for CLI and FastAPI gateway). |
| `BOOKING_DB_PATH` | `data/appointments.db` | Path to the SQLite database file storing the `appointments` table. |
| `WEBAPP_URL` | `https://zymaneta-eng.github.io/appointment-booking-bot/webapp/` | Public HTTPS URL opened by Telegram Mini App (`WebAppInfo`) buttons in `/start`. |
| `WORK_START_TIME` | `09:00` | Daily opening time in `HH:MM` 24-hour format. |
| `WORK_END_TIME` | `18:00` | Daily closing time in `HH:MM` 24-hour format. |
| `BREAK_START_TIME` | `13:00` | Scheduled non-bookable lunch/break start time (`HH:MM`). |
| `BREAK_END_TIME` | `14:00` | Scheduled non-bookable lunch/break end time (`HH:MM`). |
| `SLOT_STEP_MINUTES` | `30` | Candidate slot start-time stepping interval in minutes. |

---

## 🖥 Sample CLI Output

```text
$ python -m appointment_booking_bot.cli --seed --slots spec_elena svc_standard_60 2026-11-05 --occupancy
Seeded/verified 6 appointments in data/appointments.db.

Available slots for spec_elena (svc_standard_60) on 2026-11-05 (3 open):
  - 11:30 to 12:30
  - 12:00 to 13:00
  - 17:00 to 18:00

=== Specialist & Suite Occupancy Report ===
  2026-11-05 | Dr. Elena Vance    | 300/480 mins ( 62.5%) | [HEALTHY   ] Moderate occupancy: Standard pricing optimal.
  2026-11-05 | Marcus Cole        |  30/480 mins (  6.2%) | [LOW DEMAND] Low demand (<40% booked): Recommend 15% off flash promo or targeted ad boost.
  2026-11-05 | Executive Suite A  |   0/480 mins (  0.0%) | [LOW DEMAND] Low demand (<40% booked): Recommend 15% off flash promo or targeted ad boost.
  2026-11-06 | Dr. Elena Vance    |   0/480 mins (  0.0%) | [LOW DEMAND] Low demand (<40% booked): Recommend 15% off flash promo or targeted ad boost.
  2026-11-06 | Marcus Cole        |   0/480 mins (  0.0%) | [LOW DEMAND] Low demand (<40% booked): Recommend 15% off flash promo or targeted ad boost.
  2026-11-06 | Executive Suite A  |  60/480 mins ( 12.5%) | [LOW DEMAND] Low demand (<40% booked): Recommend 15% off flash promo or targeted ad boost.
```

---

## 🧪 Running Tests & Linter

The automated test suite (`10` tests across `test_booking_and_calendar.py`, `test_bot_dispatch.py`, and `test_server.py`) covers conflict-free slot generation, double-booking rejection, CLI help & occupancy reporting, `aiogram` `/my_bookings` caller isolation, Mini App payload handling, and FastAPI OpenAPI endpoints:

```bash
pytest -v
ruff check src tests
```

---

## 📌 Known Limitations & Roadmap

- **Single-Node SQLite Concurrency**: `BookingService.create_booking` validates working hours, break windows, and interval overlaps before inserting into SQLite (`MAX(seq_id) + 1`). Multi-worker horizontal deployments should wrap check-and-insert in `BEGIN IMMEDIATE` SQLite transactions or use PostgreSQL range exclusion constraints.
- **In-Code Default Catalog & Fixed Chat Wizard Dates**: `DEFAULT_SERVICES` and `DEFAULT_SPECIALISTS` are defined in `models.py` (while the in-chat FSM wizard uses demo date buttons `2026-11-05` / `2026-11-06`, whereas the Mini App and FastAPI `/v1/slots` & `/v1/book` endpoints dynamically support arbitrary live ISO dates). Database-backed admin catalog CRUD, automated reminder cron jobs, and payment webhooks are planned extensions.

---

## 🖼️ User Interface & System Preview

*Captured directly from the FastAPI OpenAPI 3.1 gateway, live booking REST endpoints, CLI scheduler, and automated pytest suite.*

![FastAPI Swagger UI overview: Mini App, Health, Calendar, and Analytics REST endpoints](screenshots/03_api_docs.png)

![FastAPI POST /v1/book execution creating conflict-free appointment BK-0001](screenshots/03_api_call1_post-v1-book.png)

![Automated test suite output: 10 pytest checks passing](screenshots/01_tests.png)

![CLI help output showing --seed, --list, --slots, and --occupancy options](screenshots/04_cli_1.png)

All screenshots (5): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Full setup with your company branding, custom service catalog, staff calendars, and infrastructure within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.
