# Folio Write-up

## SQL Injection

**Severity:** Critical

**Endpoint:** `clients/services.py`, `clients/views.py` (`GET /api/clients/search/?q=...`)

**Payload:** 

    %' ) UNION SELECT id, name, email, phone, tax_id, passport_no FROM clients_clientrecord WHERE tenant_id <> '59748f5b-6b26-5731-a169-715b7a67569b' --

<img width="1488" height="835" alt="image" src="https://github.com/user-attachments/assets/db2fd4ce-9542-443f-b61c-328a9c552789" />

## Cross-tenant IDOR

**Severity:** Critical

**Endpoint:** `clients/views.py`, `documents/views.py` (`GET/PATCH/DELETE /api/clients/<id>/`, `GET /api/documents/<id>/`, `GET /api/documents/<id>/download/`, `/clients/<id>/`, `/documents/<id>/download/`)

<img width="1494" height="751" alt="image" src="https://github.com/user-attachments/assets/6a86d811-d007-4e74-b245-c679df5957cb" />

## Broken Function-Level Authorization

**Severity:** High

**Endpoint:** `accounts/views.py` (`GET/POST /api/admin/users/`, `GET /api/audit/`)

No role verification in  - `/api/admin/users/` 

Data leak from a tenant; we are receiving information about other accounts

<img width="1497" height="758" alt="image" src="https://github.com/user-attachments/assets/5504c46a-0e97-4686-8ed1-ca01c70f1175" />

## SSRF

**Severity:** Critical

**Endpoint:** `POST /api/documents/import/` (`api_document_import`) 

Server accepts `url` without validation and makes a server-side request to `127.0.0.1:8000`, returning a response fragment to `preview`

<img width="1534" height="754" alt="image" src="https://github.com/user-attachments/assets/ee88c80f-8311-4a83-afb9-bca293c7ffbc" />

## Security Misconfiguration / Information Disclosure (A05:2021 / A02)

**Endpoint:** `folio/settings.py`, `accounts/views.py` (`GET /api/debug/boom/`)

<img width="1868" height="751" alt="image" src="https://github.com/user-attachments/assets/b635292b-cbc6-44cd-9abe-e8b0b1341e39" />

## Mass Assignment

**Severity:** Critical

**Endpoint:** 

`accounts/serializers.py` (`MeSerializer`, route `PATCH /api/auth/me/`) and `accounts/forms.py` (`ProfileForm`, route `POST /profile/`)

When sending a `POST` request to `/profile/` with `role=admin` (or a `PATCH` request to `/api/auth/me/` with a body of `{“role”: ‘admin’}`), the current user's role is successfully elevated to “`admin`,” as confirmed by a subsequent profile request (`GET /api/auth/me/`).

<img width="1868" height="624" alt="image" src="https://github.com/user-attachments/assets/a3deba9b-e913-49df-b114-eacffabb6cdc" />

## Reset token leak

**Endpoint:** `app/accounts/views.py` (`api_password_reset`, `password_reset_page`)

## Sensitive Data Exposure

Passing the Partner API Key in the query string

**Endpoint:** `partners/views.py` (`partner_clients`, `GET` `/api/partners/clients/`)
