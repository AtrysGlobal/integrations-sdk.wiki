# Authenticate Patient via API Multiclinica

## Description

## API Specs

**POST** `https://<MULTICLINIC_API>/integrations/auth/login`

**Headers**:

- Setup: **_[COUNTRY_CODE]_**
- locale: **_[LOCALE_CODE]_**
- Atrys-Product: **_[ATRYS_PRODUCT]_**
- Authorization: **_[MIT_ACCESS_TOKEN]_**

**Body**:

- username: **_[PATIENT_USERNAME_REFERENCE]_**
- clinicId: **_[AUTHENTICATED_CLINIC_ID]_**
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

