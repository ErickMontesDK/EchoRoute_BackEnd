# EchoRoute Backend

REST API for **EchoRoute**, a web application that lets field delivery staff register client visits by scanning a QR or barcode, validates each visit against the client's GPS position, and gives administrators and operators the tools to review, map and export that data.

The web client lives in the [EchoRoute_FrontEnd](https://github.com/ErickMontesDK/EchoRoute_FrontEnd) repository. EchoRoute is used in production by a distribution company.

**Live demo:** [echoroute-wine.vercel.app](https://echoroute-wine.vercel.app/) (read only, log in as `admin` / `echo1234`). The demo runs with `DEMO_MODE=True`, so every write request is rejected.

## About the project

Small distribution businesses often track visits and deliveries with traditional methods. That makes the data hard to verify, slows down reports and forces supervisors to call drivers just to get basic information. The tools that solve this are usually only affordable for large companies. EchoRoute is a centralized, scalable and easy to use alternative: visits are recorded in seconds with a scannable client code, the time and GPS position are captured automatically, and this API checks that every record is consistent.

User stories:

* **Delivery staff:** I want to register a completed visit quickly so I can continue my route without delays.
* **Operator:** I want to view, analyze and verify visit records with maps and tables so I can find clients that need attention.
* **Administrator:** I want to manage staff and basic operational settings so everyone has the access they need.
* **Company:** I want visit records to be reliable and verifiable so the information can be trusted without manual follow ups.

### Architecture

EchoRoute uses a layered architecture:

1. **Presentation layer:** a React application ([EchoRoute_FrontEnd](https://github.com/ErickMontesDK/EchoRoute_FrontEnd)) whose screens change with the user's role.
2. **Application layer (this repository):** Django REST Framework, organized in three Django apps: `users` (JWT, roles, user CRUD), `visits` (core business logic: validation, flags, clients, filters, exports) and `core` (business identity, branding and operational settings). All validation runs here so users can not manipulate data from the client.
3. **Data layer:** PostgreSQL, using soft deletes to preserve history and filters for report generation.
4. **External services:** OpenStreetMap tiles, used by the frontend only to draw maps. The business logic does not depend on them.

## Table of contents

1. [About the project](#about-the-project)
2. [Features](#features)
2. [Tech stack](#tech-stack)
3. [Project structure](#project-structure)
4. [Getting started](#getting-started)
5. [Environment variables](#environment-variables)
6. [Authentication](#authentication)
7. [Roles and permissions](#roles-and-permissions)
8. [Business rules](#business-rules)
9. [Data model](#data-model)
10. [API reference](#api-reference)
11. [Errors](#errors)
12. [Demo mode](#demo-mode)
13. [Deployment](#deployment)

## Features

* Cookie based JWT authentication with rotating refresh tokens and a token blacklist.
* Role based access control: `ADMIN`, `OPERATOR` and `DELIVERY`.
* Visit registration with automatic validation of distance and time.
* Client management with a computed commercial status (`prospect`, `active`, `paused`, `inactive`).
* Soft deletes with restore endpoints for users, clients and visits.
* Filtering, sorting and pagination on every list endpoint.
* Excel (`.xlsx`) export of visits and clients.
* Dashboards for administrators/operators and for delivery users.
* A single editable business configuration (time zone, distance rules, branding).
* Optional read only demo mode.

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Python 3.11.7 |
| Framework | Django 5.0, Django REST Framework 3.14 |
| Auth | djangorestframework-simplejwt 5.5.1 (cookies, rotation, blacklist) |
| Database | PostgreSQL in production, SQLite when `DATABASE_URL` is empty |
| Static files | WhiteNoise |
| Server | Gunicorn |
| Excel | openpyxl |
| Config | python-decouple, dj-database-url |
| CORS | django-cors-headers |
| Container | Docker (deployed on Railway or Render) |

## Project structure

```
EchoRoute_backend/     Project settings, root urls, DEMO_MODE middleware, wsgi
core/                  Business_Config singleton (model, serializer, views)
users/                 Custom User model, cookie JWT auth, user management, dashboards
visits/                Clients, client types, visits, routes, filters (selectors.py)
utils/
  excel_generator.py   Reusable .xlsx builder
  exceptions.py        Custom DRF exception handler
  permissions.py       IsAdminUser, IsOperatorUser, IsDeliveryUser
Dockerfile             Production image (migrate + gunicorn)
railway.json           Railway deploy settings
requirements.txt
runtime.txt            Python version
```

## Getting started

Requirements: Python 3.11 and pip. PostgreSQL is optional for local work.

```bash
git clone https://github.com/ErickMontesDK/EchoRoute_BackEnd.git
cd EchoRoute_BackEnd

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Optional: create a .env file (see the next section)
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

The API is served at `http://localhost:8000/api/`.

Things to know for a first run:

* **Create the business configuration.** `Business_Config` is a singleton and the visit, dashboard and export endpoints fail if it does not exist. Create it once from the Django shell or the admin site:

  ```python
  python manage.py shell
  >>> from core.models import Business_Config
  >>> Business_Config.objects.create(business_name="My Company")
  ```

* **Set the role of your first user.** New users default to `DELIVERY`. Set `role = "ADMIN"` on the superuser (shell or admin) so you can use the user management endpoints.
* **Cookies are `Secure` and `SameSite=None`.** Browsers accept them on `http://localhost`, but not on other plain HTTP hosts. Use HTTPS when testing from another device.
* Set `DEBUG=True` locally, otherwise Django runs with production settings.

## Environment variables

Values are read with `python-decouple` from the environment or from a `.env` file.

| Variable | Default | Description |
| --- | --- | --- |
| `SECRET_KEY` | insecure build key | Django secret key. Always set it in production. |
| `DEBUG` | `False` | Enables Django debug mode. |
| `DEMO_MODE` | `False` | When `True`, blocks every write request (see [Demo mode](#demo-mode)). |
| `DATABASE_URL` | empty | PostgreSQL connection URL. Falls back to SQLite when empty. |
| `BACKEND_URL` | empty | Public host of this API, appended to `ALLOWED_HOSTS`. |
| `FRONTEND_URL` | empty | Origin of the web client, appended to the CORS allowed origins. |

`localhost:3000` and the known deployment hosts are already included in `ALLOWED_HOSTS` and `CORS_ALLOWED_ORIGINS` in `settings.py`. Add your own domains there or through the variables above.

## Authentication

Authentication uses JWT stored in **HttpOnly cookies**, so the client never handles tokens directly.

| Token | Cookie | Lifetime |
| --- | --- | --- |
| Access | `access` | 15 minutes |
| Refresh | `refresh` | 7 days (rotated on every refresh, old one blacklisted) |

Cookies are set with `HttpOnly`, `Secure` and `SameSite=None`. The custom `CookieJWTAuthentication` class reads the `access` cookie and also accepts a standard `Authorization: Bearer <token>` header, which is handy for tools such as Postman.

Flow:

1. `POST /api/auth/login/` with `username` and `password`. The response body is `{"message": "login ok"}` and both cookies are set.
2. Call any endpoint. Requests must send credentials (`withCredentials: true` in axios, `credentials: "include"` in fetch).
3. When the access token expires, the API answers `401`. The client calls `POST /api/auth/refresh/`, which reads the `refresh` cookie and sets a new pair of cookies, then retries the request.
4. `POST /api/auth/logout/` blacklists the refresh token and clears both cookies.

The access token carries the claims `name`, `role` and `username`. User details are fetched with `GET /api/users/me/`.

## Roles and permissions

| Role | Purpose |
| --- | --- |
| `ADMIN` | Full control: users, business configuration, soft deleted records and restores. |
| `OPERATOR` | Reviews visits and clients, edits and deletes them, exports reports. Read only access to users. |
| `DELIVERY` | Field staff. Registers visits and new clients. |

Authorization is enforced inside each view with the classes in `utils/permissions.py`. The table below lists every endpoint with the roles that may use it. Any authenticated user may call an endpoint marked "Any".

## Business rules

### Visit validation

Every visit is validated on the server when it is created or updated (`VisitSerializer.validate`). The client can not mark a visit as valid by itself.

1. **Distance.** The Haversine distance between the client's stored coordinates and the coordinates recorded by the device is calculated (earth radius 6,371,008.8 m) and saved in `distance_from_client`. The visit is valid only when the distance is **below** `max_valid_distance` from the business configuration (default 100 m). If `distance_unit` is `ft`, the limit is converted from feet to meters first.
2. **Time.** If the same deliverer already has another valid, non deleted visit within `min_time_between_visits` minutes before or after `visited_at` (default 10 minutes), the visit is marked as not valid.

Invalid visits are still stored. They are flagged so administrators and operators can review them.

### Client status

The status is computed dynamically from the visit history and is not stored:

| Status | Condition |
| --- | --- |
| `prospect` | The client is not active (`is_active = false`). |
| `active` | The last productive visit was in the last 30 days. |
| `paused` | The last productive visit was 31 to 90 days ago. |
| `inactive` | Active client with no productive visit in the last 90 days, or never. |

`last_sale_date` is the date of the latest productive, non deleted visit.

Note: the list endpoint labels the first state `prospecto` while the detail endpoint returns `prospect`.

### Soft deletes

Users, clients and visits are never removed by `DELETE`. They are flagged with `is_deleted = true` and hidden from regular lists. Administrators can list them with `?is_deleted=true` and bring them back with the `restore` endpoints. Client types are the exception and are deleted permanently. A user can not delete themselves.

### Business configuration

`Business_Config` is a singleton. A second one can not be created and deleting it does nothing. It controls the time zone (used for date filters, dashboards and exports), the locale, the distance unit, the maximum valid distance, the minimum time between visits and the branding (`business_name`, `logo_url`).

## Data model

```
User ──< Visit >── Client >── ClientType
 │                   │
 └── created_by ─────┘        Route >── User (deliverer)

Business_Config (single row)
```

| Model | Main fields |
| --- | --- |
| `User` | `username`, `first_name`, `last_name`, `email`, `password`, `role`, `is_deleted`. Extends Django's `AbstractUser`. |
| `ClientType` | `name` (unique), `abbreviation` (unique, up to 5 characters). |
| `Client` | `code` (unique), `name`, `client_type`, `address`, `neighborhood`, `municipality`, `state`, `sector`, `market`, `latitude`, `longitude`, `route`, `is_active`, `is_deleted`, `created_by`, `created_at`. |
| `Visit` | `client`, `deliverer`, `visited_at`, `latitude_recorded`, `longitude_recorded`, `distance_from_client`, `is_productive`, `is_valid`, `is_deleted`, `notes`. |
| `Route` | `name`, `deliverer`, `day_of_week`. Present in the model and serializers, not exposed through any endpoint yet. |
| `Business_Config` | `business_name`, `time_zone`, `locale`, `distance_unit`, `max_valid_distance`, `min_time_between_visits`, `logo_url`, `updated_at`. |

## API reference

Base path: `/api`. All bodies are JSON. All endpoints require authentication unless marked "Public".

### Auth

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/auth/login/` | Public | Validates credentials and sets the `access` and `refresh` cookies. |
| POST | `/auth/refresh/` | Public (needs refresh cookie) | Rotates both tokens. |
| POST | `/auth/logout/` | Any | Blacklists the refresh token and clears the cookies. |

### Users

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/users/` | Admin, Operator | Paginated list. Filters: `search_term`, `role`, `sorting`, `is_deleted` (admin only). |
| POST | `/users/` | Admin | Create a user. |
| GET | `/users/<id>/` | Admin, Operator | User detail. |
| PATCH | `/users/<id>/` | Admin | Update a user. Admins can not change their own role. |
| DELETE | `/users/<id>/` | Admin | Soft delete. A user can not delete themselves. |
| PATCH | `/users/<id>/restore/` | Admin | Restore a soft deleted user. |
| GET | `/users/me/` | Any | Current user. |
| POST | `/users/me/change-password/` | Any | Body: `old_password`, `new_password`. |
| POST | `/users/<id>/change-password/` | Admin | Set another user's password. Body: `new_password`. |
| GET | `/users/me/dashboard/` | Any | Today's counters and recent activity for the current user. |
| GET | `/users/dashboard/stats/` | Admin, Operator | Global statistics for today (see below). |

`/users/dashboard/stats/` returns `visits_today`, `productive_percentage`, `valid_visits_percentage`, `active_deliverers`, `registered_clients_today`, `unvalidated_visits_today` and `recent_activity`.
`/users/me/dashboard/` returns `visited_clients_today`, `productive_visits_today`, `registered_clients_today` and `recent_activity`.

### Client types

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/client-types/` | Any | List all types (not paginated). |
| POST | `/client-types/` | Admin | Create. |
| PATCH | `/client-types/<id>/` | Admin | Update. |
| DELETE | `/client-types/<id>/` | Admin | Permanent delete. Clients keep existing with a null type. |

### Clients

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/clients/` | Admin, Operator | Paginated list. Filters: `code`, `name`, `client_type`, `sector`, `market`, `municipality`, `state`, `address`, `is_active`, `sorting`, `is_deleted` (admin only). |
| POST | `/clients/` | Delivery | Register a client. `created_by` is set from the session. |
| GET | `/clients/<id>/` | Any | Detail with `status` and `last_sale_date`. |
| PATCH | `/clients/<id>/` | Admin, Operator | Update. |
| DELETE | `/clients/<id>/` | Admin, Operator | Soft delete. |
| PATCH | `/clients/<id>/restore/` | Admin | Restore. |
| GET | `/clients/code/<code>/` | Any | Look up a client by the scanned code. |
| GET | `/clients/check-code/?code=<code>` | Any | Returns `{"available": true/false}`. |
| GET | `/clients/map/` | Admin, Operator | Lightweight list (`id`, `name`, `latitude`, `longitude`, `client_type`), not paginated, same filters as the list. |
| GET | `/clients/export/` | Admin, Operator | `.xlsx` file with the filtered clients. |

### Visits

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/visits/` | Admin, Operator | Paginated list. Filters: `search_term`, `client_type`, `municipality`, `state`, `sector`, `date_from`, `date_to` (`YYYY-MM-DD`, interpreted in the business time zone), `is_productive`, `is_valid` (`true` or `false`), `sorting`, `is_deleted` (admin only). |
| POST | `/visits/` | Delivery | Register a visit. `deliverer` is forced to the current user. Body: `client`, `visited_at`, `latitude_recorded`, `longitude_recorded`, `is_productive`, `notes`. `is_valid` and `distance_from_client` are computed by the server. |
| GET | `/visits/<id>/` | Admin, Operator | Detail. |
| PATCH | `/visits/<id>/` | Admin, Operator | Update. Validation is run again. |
| DELETE | `/visits/<id>/` | Admin, Operator | Soft delete. |
| PATCH | `/visits/<id>/restore/` | Admin | Restore. |
| GET | `/visits/export/` | Admin, Operator | `.xlsx` file with the filtered visits. |

Example visit registration:

```http
POST /api/visits/
Content-Type: application/json

{
  "client": 12,
  "visited_at": "2025-03-14T15:32:10Z",
  "latitude_recorded": "19.432608000",
  "longitude_recorded": "-99.133209000",
  "is_productive": true,
  "notes": "Order placed"
}
```

### Business configuration

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| GET | `/public-business-config/` | Public | Branding and basic settings. The frontend also uses it as a health check. |
| GET | `/business-config/` | Any | Full configuration. |
| PATCH | `/business-config/` | Admin | Update the configuration. |

### Pagination

List endpoints return:

```json
{
  "count": 42,
  "next": "…?page=2",
  "previous": null,
  "results": [],
  "total_pages": 5,
  "total_count": 42,
  "current_page": 1,
  "page_size": 10,
  "has_next": true,
  "has_previous": false
}
```

Use `page` and `page_size` (default 10, maximum 100).

### Excel exports

The visits export contains: ID, Client, Client Code, Client Type, Sector, Deliverer, Date, Time, Address, Municipality, State, Is productive, Is valid, Notes. The clients export contains: ID, Client, Client code, Client type, Sector, Market, Address, Municipality, State, Active. Dates and times use the business time zone. Both honor the same query filters as their list endpoints and are named `visits_report_<date>.xlsx` and `clients_report_<date>.xlsx`.

## Errors

A custom exception handler (`utils/exceptions.py`) returns a consistent shape:

```json
{
  "error": "<code> - <status>",
  "message": "Human readable message or field errors"
}
```

Common statuses: `400` validation, `401` missing or expired token, `403` not allowed (also used by demo mode), `404` not found.

## Demo mode

With `DEMO_MODE=True` a middleware rejects every `POST`, `PUT`, `PATCH` and `DELETE` request with a `403`, except the authentication endpoints. This is meant for public demos where visitors can browse the data but not change it. The frontend has a matching `REACT_APP_DEMO_MODE` flag.

## Deployment

The production API runs on Render (the demo frontend on Vercel proxies `/backend/*` to it). The repository also includes a `Dockerfile` and a `railway.json`, so any Docker host works.

The image installs dependencies, runs `collectstatic` and starts with:

```
python manage.py migrate && gunicorn EchoRoute_backend.wsgi --bind 0.0.0.0:$PORT
```

Checklist for a new environment:

1. Provision a PostgreSQL database and set `DATABASE_URL`.
2. Set `SECRET_KEY`, `DEBUG=False`, `BACKEND_URL` and `FRONTEND_URL`.
3. Deploy the container (Railway uses `railway.json`, any Docker host works).
4. Open a shell once to create the `Business_Config` row and an `ADMIN` user.
5. Point the frontend to this API (see the frontend README).

Because cookies are `Secure` and `SameSite=None`, the API and the frontend must both be served over HTTPS in production. The frontend can proxy `/backend/*` to the API so that the browser sees a single origin.
