# Reserve an Immediate Appointment via API Multiclinica

## Description

Book an immediate medical appointment for a patient.

**IMPORTANT NOTE**: The medical appointment process consists of two stages: 

1) Appointment booking: Specify your booking data (for scheduled or immediate appointments, this is the step you are in now).
2) Consolidation of the appointment: Confirm your reservation.

Without proper consolidation, the medical appointment will not take place.

## API Specs

**POST** `https://<MULTICLINIC_API>/appointments/action/create/reserve`

**Headers**:

- **Setup:** Country configuration (e.g: BR).
- **locale:** Language code (e.g: pt_BR).
- **Atrys-Product:** It is recommended to set this value to "SDK".
- **Authorization:** Bearer token provided by sessioner.

**Body**:

- **patientDetails:** Patient specific data
- **integrationClientIdentificator:** Identifier that has been assigned to you for integration.
- **integrationExternalId:** Value returned after serialization process from MIT Rule Engine.
- **appointmentType:** `"IMMEDIATE"` or `"SCHEDULED"`.

## Example

```bash
curl -X POST \
-H "Setup: BR" \
-H "locale: pt_BR" \
-H "Atrys-Product: SDK" \
-H "Authorization: Bearer <ACCESS_TOKEN>" \
-H "Content-Type: application/json" \
--data '{
    "patientDetails": {
        "userId": "xxxxxxxxxxxxxxxxxxxxxx"
    },
    "integrationClientIdentificator": "xxxxxxxxx",
    "integrationExternalId": "xxxxxx",
    "appointmentType": "IMMEDIATE"
}'
"https://<MULTICLINIC_API>/appointments/action/create/reserve"
```