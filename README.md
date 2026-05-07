# Hotel Reservation System API

A comprehensive REST API for a hotel reservation system, built with Django REST Framework.

---

## 1. Prerequisites (Install uv)

The project uses **uv** for fast dependency management.

**macOS / Linux / Windows (WSL):**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**
```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

---

## 2. Setup & Run (Automated)

We provide a script that handles dependency installation, database migrations, and data seeding (20 Hotels, 250 Reservations, ~340 Guests).

```bash
chmod +x setup.sh
./setup.sh
```

---

## 3. Manual Steps

If you prefer to run the commands individually:

### Install Dependencies
```bash
uv sync
```

### Apply Migrations & Seed Data
```bash
uv run python reservation_system/manage.py migrate
uv run python reservation_system/manage.py seed_data --hotels 20 --reservations 250
```

### Start the Server
```bash
uv run uvicorn --app-dir reservation_system reservation_system.asgi:application --reload
```

---

## 4. API Documentation
Once the server is running, access the interactive Swagger documentation at:
👉 **[http://localhost:8000/api/docs/](http://localhost:8000/api/docs/)**

---

## 5. Production Deployment

This project is configured for cloud deployment using Docker and MySQL.

**Architecture:**
- **Hosting:** [Back4App Containers](https://www.back4app.com/containers) (Free tier)
- **Database:** [Aiven MySQL](https://aiven.io/) (Cloud-hosted MySQL)

**Environment Variables for Production:**
To deploy the application to production, you must provide the following environment variables (e.g., in the Back4App dashboard):
- `ALLOWED_HOSTS`: Your deployment URL (e.g., `your-app.b4a.run`).
- `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`: Credentials for your Aiven MySQL database.
- `REQUIRE_SSL`: Set to `True` for Aiven MySQL to enforce secure connections.

---

## 6. Known Limitations & Troubleshooting

- **Temporary URLs (Back4App):** By default, Back4App provisions a temporary URL that expires in 60 minutes for unverified accounts. To get a permanent URL, you must verify your identity in the Back4App settings.
- **Ad Blockers & VPNs:** Because Back4App uses `.b4a.run` or `.run` domains, strict ad blockers (like Pi-hole) and VPN services (like Surfshark's "CleanWeb") may falsely flag the domain as spam and block access (resulting in a "Connection Refused" error). If you cannot access the API from your browser, try temporarily disabling your VPN or adding the URL to the VPN's whitelist/bypasser.

---

## Validation Rules
- **Reservation**: `hotel_name`, `guests_list`, and `price` (non-negative) are required.
- **Dates**: `checkin` must be in the future (max 1 year) and `checkout` must be after `checkin`.
- **Guest**: `name` (min 2 chars) and `phone_number` (min 7 digits) are required.

---

## License
MIT
