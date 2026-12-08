# Screenshots

### Automated Test Suite Summary (`pytest -q`)

![Automated test suite output: 10 pytest checks passing in 4.13s](01_tests.png)

### FastAPI `POST /v1/book` Execution & Confirmed `AppointmentRecord` Response (`BK-0001`)

![Swagger UI POST /v1/book request for Marcus Cole 60-minute session returning HTTP 200 and booking BK-0001](03_api_call1_post-v1-book.png)

### FastAPI `GET /` Endpoint Serving Telegram Mini App HTML Frontend

![Swagger UI GET / response returning HTTP 200 text/html source of the Telegram Mini App](03_api_call2_get.png)

### FastAPI OpenAPI 3.1 Gateway Documentation (`Appointment Booking & Telegram Mini App Gateway` v2.0.0)

![Swagger UI overview displaying Mini App, Health, Calendar, and Analytics endpoints and Pydantic schemas](03_api_docs.png)

### CLI Help & Available Options (`python -m appointment_booking_bot.cli --help`)

![CLI help output listing --seed, --list, --slots SPECIALIST_ID SERVICE_ID DATE, and --occupancy](04_cli_1.png)
