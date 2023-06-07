# Generate SSO Link via API Multiclinica

## Description

Generate an SSO link to streamline the login and access process to the Multiclinica platform.

IMPORTANT NOTE: The SSO link is for one-time use only and has a short expiration time. You will need to reapply for an SSO link in these cases.

## API Specs

**POST** `https://<MULTICLINIC_API>/integrations/sso`

**Headers**:

- **Setup:** Country configuration (e.g: BR).
- **locale:** Language code (e.g: pt_BR).
- **Atrys-Product:** It is recommended to set this value to "SDK".
- **Authorization:** Bearer token provided by sessioner.

**Body**:

- username: Patient email or CPF.
- reservedAppointmentId: Appointment ID.
- clinicId: Assigned clinic ID.

**NOTE**: ReservedAppointmentId parameter is optional.

## Example 

```bash
curl -X POST \
-H "Setup: BR" \
-H "locale: pt_BR" \
-H "Atrys-Product: SDK" \
-H "Authorization: Bearer <ACCESS_TOKEN>" \
-H "Content-Type: application/json" \
--data '{
    "username": "xxxxxxxxxxxxxxxxx",
    "reservedAppointmentId": "xxxxxxxxxxxxxxxxx",
    "clinicId": "xxxxxxxxxxxxxxxxx",
}'
"https://<MULTICLINIC_API>/integrations/sso"
```

