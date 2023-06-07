# Register a patient via API Multiclinica


## Description

Using the data provided by MIT Rule Engine you can register a new patient in MIT Multiclinica.

## API Spec 

**POST** `https://<MULTICLINIC_API>/account/register`

**Headers**:

- **Setup:** Country configuration (e.g: BR).
- **locale:** Language code (e.g: pt_BR).
- **Atrys-Product:** It is recommended to set this value to "SDK".
- **Authorization:** Bearer token provided by sessioner.

**Body**:

- **clinicId:** Assigned clinic ID.
- **identificationData:** Object with patient's identification and citizenship data.
- **personalData:** Object with sensitive patient data such as names, surnames, contact, date of birth, gender, among others.
- **addressData:** Object describing the patient location elements.
- **externalId:** Value returned after serialization process from MIT Rule Engine.
- **newUserFromSDK:** It is recommended that this value always be true.

## Example 

```bash
curl -X POST \
-H "Setup: BR" \
-H "locale: pt_BR" \
-H "Atrys-Product: SDK" \
-H "Authorization: Bearer <ACCESS_TOKEN>" \
-H "Content-Type: application/json" \
--data-raw '{
    "clinicId": "xxxxxxxxxxxxxxxx",
    "identificationData": {
        "cpf": "XXXXXX",
        "passport": "XXXXXXX",
        "isForeign": false
    },
    "personalData": {
        "name": "HUMBERTO CAMACHO",
        "lastName": "DAUD",
        "secondLastName": "",
        "motherName": "",
        "phoneNumber": "1161711401",
        "email": "patient-sd2@yopmail.com",
        "breed": "5f430c1248530c1de30ffa68",
        "gender": "male",
        "birthdate": "1987-07-22",
        "nacionality": "5fdd4956d1d8135520fbbeeb"
    },
    "addressData": {
        "cep": "",
        "uf": "5f42ffcae6d4f516ed6dd8bf",
        "city": "5f4300ebac8998f49d91b078",
        "neighborhood": "",
        "street": "Calle prueba 1234",
        "streetNumber": 0
    },
    "externalId": "XXXXXXXXX",
    "newUserFromSDK": true
}'
"https://<MULTICLINIC_API>/account/register"
```



