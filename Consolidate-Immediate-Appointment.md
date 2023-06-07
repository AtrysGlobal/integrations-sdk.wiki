# Consolidate Immediate Appointment via API Multiclinica

## Description

Confirm the booking of a medical appointment for a patient.

**IMPORTANT NOTE**: The medical appointment process consists of two stages: 

1) Appointment booking: Specify your booking data (for scheduled or immediate appointments).
2) Consolidation of the appointment: Confirm your reservation (this is the step you are in now).

Without proper consolidation, the medical appointment will not take place.

## API Specs

**POST** `https://<MULTICLINIC_API>/appointments/action/create/consolidate`

**Headers**:

- **Setup:** Country configuration (e.g: BR).
- **locale:** Language code (e.g: pt_BR).
- **Atrys-Product:** It is recommended to set this value to "SDK".
- **Authorization:** Bearer token provided by sessioner.

**Body**:

- **id:** ID of the medical consultation previously booked.
- **patientDetails:** Data complementary to consolidation (e.g. symptoms, description).

**Example**:

```bash
curl -X POST \
-H "Setup: BR" \
-H "locale: pt_BR" \
-H "Atrys-Product: SDK" \
-H "Authorization: Bearer <ACCESS_TOKEN>" \
-H "Content-Type: application/json" \
--data '{
    "patientDetails": {
        "symptoms": ["symptom_id_1","symptom_id_2"],
        "description": "Some description"
    },
    "id": "xxxxxxxxxxxxxxxxx"
}'
"https://<MULTICLINIC_API>/appointments/action/create/consolidate"
```
