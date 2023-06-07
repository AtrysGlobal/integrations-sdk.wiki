# Serialize user data via MIT Rule Engine

## Description

MIT Rule Engine will allow you to serialize your integration data in a fast way.

## API Specs

**POST** `https://<MIT_API>/rules`

**Headers**:

- Authorization: Bearer token with access token provided by sessioner.

**Body**:

- from: Your assigned Integration ID.
- payload: Your data.
- setup: Rule engine specific integration identifier (e.g: INT-BR)

## Example

```bash
curl -X POST \
-H "Authorization: Bearer <ACCESS_TOKEN>" \
-H "Content-Type: application/json" \
--data-raw '{
    "from": "{{CLIENT_PUBLIC_ID}}",
    "payload": {
        "identificationData": {
            "cpf": "616.829.326-48",
            "isForeign": false
        },
        "personalData": {
            "name": "Andreau",
            "lastName": "Loureiro",
            "secondLastName": "Perez",
            "motherName": "Da Silva",
            "phoneNumber": "4859485495894",
            "email": "patient-dexample@yopmail.com",
            "breed": "",
            "gender": "",
            "birthdate": "22/12/1981",
            "nacionality": ""
        },
        "addressData": {
            "cep": "99438939",
            "uf": "893475938457",
            "city": "98347984573",
            "neighborhood": "",
            "street": "Samba St",
            "streetNumber": "8893"
        }
    },
    "setup": "INT-BR"
}'
"https://<MIT_API>/rules"
```
