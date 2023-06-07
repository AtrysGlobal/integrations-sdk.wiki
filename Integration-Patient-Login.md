# Authenticate Patient via API Multiclinica

## Description

You can obtain a login token to perform transactions on behalf of the patient.

## API Specs

**POST** `https://<MULTICLINIC_API>/integrations/auth/login`

**Headers**:

- **Setup:** Country configuration (e.g: BR).
- **locale:** Language code (e.g: pt_BR).
- **Atrys-Product:** It is recommended to set this value to "SDK".
- **Authorization:** Bearer token provided by sessioner.

**Body**:

- **username:** Patient email or CPF.
- **clinicId:** Assigned Clinic ID.

## Example

```bash
curl -X POST \
-H "Setup: BR" \
-H "locale: pt_BR" \
-H "Atrys-Product: SDK" \
-H "Authorization: Bearer <ACCESS_TOKEN>" \
-H "Content-Type: application/json" \
--data-raw '{
    "username": "patient@example.com",
    "clinicId": "xxxxxxxxxxxxxxx"
}'
"https://<MULTICLINIC_API>/integrations/auth/login"
```

