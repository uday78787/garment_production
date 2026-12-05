# Garment Production Management System

A Django 5 web application for garment-factory production planning and
daily tracking: line assignments, ramp-up efficiency forecasting, daily
production entry, and Excel/PDF reporting.

## Stack

- **Backend:** Python 3.12+, Django 5+, Django ORM, PostgreSQL (prod) / SQLite (dev)
- **Auth:** Django's built-in `User` model + `UserProfile` (role), Django Groups
  (`Admin`, `Production User`)
- **Frontend:** Django Templates, Bootstrap 5, Chart.js, DataTables, Font Awesome
- **Reports:** pandas + openpyxl (Excel), WeasyPrint (PDF)
- **Deployment:** Docker, docker-compose, Gunicorn, Nginx, django-environ

## App structure

| App | Responsibility |
|---|---|
| `accounts` | Login/logout/password reset, `UserProfile`, role↔Group sync, access-control mixins |
| `master_data` | `ProductionLine`, `Article` (style + SAM), `Holiday` |
| `planning` | `ProductionOrder`, `LineAssignment`, factory sections, order process steps, and `planning/services/calculations.py` |
| `production` | Daily production entries and factory process batch/QC workflows |
| `dashboard` | Admin dashboard (factory-wide) and User dashboard (assigned lines only) |
| `reports` | Filterable report page + Excel/PDF export |
| `common` | `AuditLog`, shared base model, shared utilities |

All garment-production math lives in **`planning/services/calculations.py`**
as pure, framework-independent functions — this is the single source of
truth for every efficiency/output/forecast number in the app, and is
covered by `planning/tests/test_calculations.py`.

## Local development (SQLite, no Docker)

```bash
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env              # edit as needed; DATABASE_URL can stay unset for SQLite

python manage.py migrate
python manage.py setup_roles      # creates Admin / Production User groups + permissions
python manage.py createsuperuser  # first Admin login

python manage.py runserver
```

To reset the development database and build a complete demo factory, run
`python manage.py setup_demo_factory` with `DEBUG=True`. It deletes all database
data, preserves existing Superuser accounts and their credentials, removes
non-superuser accounts, and creates linked factory, shift, production, and
quality sample data. The demo Article and order include a nine-step section
flow from Fabric Department through Dispatch Department, with sample batches
and quality checks so the Admin Dashboard's Section-wise Output report has
data to filter by factory section, date, and style. It never creates demo user
accounts.
Create a Superuser before running this command; that account is used for
required user-linked demo records.

For an automatic reset on every application startup, set
`RESET_DEMO_DATA_ON_STARTUP=True`. This is accepted only when `DEBUG=True`;
create a Superuser first and leave it `False` outside a disposable development
database. Every startup will erase changes made since the previous demo setup.
For a new Docker database, start once with the setting left `False`, create the
Superuser with `docker compose exec web python manage.py createsuperuser`, then
enable the setting and restart the web service.

### OTP password reset API

Request an OTP:

```http
POST /accounts/api/password-reset/request/
Content-Type: application/json

{"email": "user@example.com"}
```

Responses use a neutral `200` message whether or not an active account exists,
so the endpoint does not reveal account existence. `429` means a recent OTP
request is still in its one-minute cooldown, and `503` means email delivery is
not configured or failed.

Confirm the OTP and set the new password:

```http
POST /accounts/api/password-reset/confirm/
Content-Type: application/json

{"email": "user@example.com", "otp": "123456", "new_password": "A-secure-password-123"}
```

The OTP expires after 10 minutes and is limited to five attempts. During local
development, the default console email backend prints the OTP in the server
terminal. To deliver real email, set these values in `.env` (use a Gmail app
password, not the normal Gmail password):

```dotenv
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-gmail-app-password
EMAIL_USE_TLS=True
DEFAULT_FROM_EMAIL=your-email@gmail.com
```

Then:
1. Log in to `/admin/` as your superuser.
2. Set that user's `UserProfile.role` to `Admin` (or use the admin panel's
   User Profiles section) — new users default to `Production User`.
3. Add available options under **Sizes** in Master Data before selecting them
   for Articles and quality checks. Maintain article/style details, toggle **Enable quality checklist** for
   articles that use the factory's manually configured checklist, assign each
   Article to its factory, and upload
   the article image plus measurement/operation bulletins under **Articles**.
   Factory Admins can only view and manage Articles assigned to their own
   factory. Existing Articles remain unassigned until a superuser assigns them.
   Record PO number, client, merchant, priority, order quantity, and order
   dates under **Production Orders**. Assign the production line (and therefore
   its factory) plus operation dates under **Line Assignments**.
4. Create Production User accounts and assign them to specific
   `ProductionLine`s via their `UserProfile.assigned_lines`.

### Factory process flows

Superusers and Factory Admins configure factory-specific departments in
**Admin → Section Management**, including quality criteria; sections have no
global sequence. A Factory Admin can only manage sections for their assigned
factory. Superusers alone configure the **EAV Field Settings** for each
section; those custom fields are captured on each process batch.

Configure ordered operations for each Article and factory in **Admin → Article
Process Flows** or through **Article → Bulletin Settings** manually or by CSV.
Each operation is assigned to a factory section and can have its own SAM in
minutes; **Next Operation** is derived from Sequence and included in CSV
exports. Assigning a Production Order from
**Order Process Flow → Assign Flow to Order** copies that Article/factory flow
to the order. Factory workers with Supervisor or QA roles can record section
batches and quality checks for their factory. Each operation can process only
quantity passed by the previous operation; QC releases only inspected pieces,
and failed pieces are scrapped. Partial batches and repeated quality checks
are supported. Section batches record actual manpower and minutes; the Admin
Dashboard's operation filter calculates efficiency as output × operation SAM
divided by available labor minutes, and uses rejected pieces for operation DHU.

## Running tests

```bash
python manage.py test
```

This runs, among others, `planning/tests/test_calculations.py`, which
verifies every calculation function against the sample scenario:

```
Order Qty = 100,000   SAM = 35            Manpower = 40
Minutes/operator/day = 480
Start Efficiency = 25%   Daily Growth = 5%   Max Efficiency = 60%
```

## Docker deployment

For a complete step-by-step guide to hosting this project on a cloud VM with
automatic HTTPS, see [Production deployment](docs/DEPLOYMENT.md).

The Compose stack is prepared to run behind an **external HTTPS load balancer or
reverse proxy**. The edge proxy must overwrite (not append or pass through
untrusted client values for) `X-Forwarded-Proto`, forward HTTPS requests to the
Nginx container, and only allow trusted traffic to the configured
`NGINX_BIND_ADDRESS`. The default binds Nginx to localhost on port 80; if the
proxy is remote, set this to a private interface address and restrict access
with the host firewall. Django trusts that forwarded protocol header to
recognize HTTPS.

Generate unique secrets before starting Compose. `POSTGRES_PASSWORD` must be
URL-safe because Compose uses it in the database URL. Keep the completed `.env`
file private and outside source control.

```bash
cp .env.example .env
# Replace all secret and domain placeholders. Generate values with:
python -c "import secrets; print(secrets.token_urlsafe(64))"
docker compose build
docker compose up -d
docker compose exec web python manage.py createsuperuser
```

This brings up three containers:
- `db` — PostgreSQL 16
- `web` — Django app served by Gunicorn (migrations, role setup, and
  `collectstatic` run automatically on start via `docker/entrypoint.sh`); its
  readiness check verifies database connectivity. `RESET_DEMO_DATA_ON_STARTUP`
  defaults to `False`; when explicitly enabled, each startup resets all data
  and rebuilds the demo ecosystem, and therefore requires `DEBUG=True`.
- `nginx` — reverse proxy on port 80, serving `/static/` directly and
  proxying application and authenticated media requests to `web`. Defect
  images are released by Nginx only after Django checks login and line access.

Before exposing a deployment, run `python manage.py check --deploy` with the
deployment environment variables and verify that the external proxy enforces
HTTPS. The Compose stack is not started by these instructions or by repository
validation.

Never enable `RESET_DEMO_DATA_ON_STARTUP` for a database containing real
factory, user, production, or quality data.

### Database backups

```bash
./docker/backup_db.sh
```

Dumps the Postgres database to `docker/backups/<db>_<timestamp>.sql`.
Schedule it with cron for regular backups; restore with:

```bash
docker compose exec -T db psql -U <user> <db> < docker/backups/<file>.sql
```

## Roles & access control

- **Admin**: full access to every `ProductionLine`, `ProductionOrder`, and
  report. Manages master data via `/admin/`.
- **Production User**: can only view/enter `DailyProductionEntry` rows for
  the `ProductionLine`s listed in their `UserProfile.assigned_lines`. This
  is enforced in views/forms (queryset scoping), not just at the template
  level.

Access control is layered:
- `@login_required` / `LoginRequiredMixin` — must be authenticated.
- `AdminRequiredMixin` / `admin_required` — Admin-only views (e.g. would
  gate a future "manage all lines" screen).
- `LineAccessRequiredMixin` — per-object line scoping.
- Django Groups + `permission_required` — model-level permissions, kept in
  sync with `UserProfile.role` automatically via signals, and bootstrapped
  by `python manage.py setup_roles`.

## Notes on WeasyPrint (PDF export)

WeasyPrint needs native libraries (Pango, Cairo, GDK-Pixbuf) which are
installed in the provided `Dockerfile`. If you run outside Docker and PDF
export returns a 501, install those system packages for your OS (see
WeasyPrint's install docs) or drop in a ReportLab-based exporter instead —
`reports/views.py:export_pdf` is isolated so swapping the PDF engine only
touches that one function.
