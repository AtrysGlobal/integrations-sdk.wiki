# Get Session Token via Authentication Server (MIT Sessioner)

## Description

MIT Sessioner will allow you to obtain federated integration tokens through the authentication of your encrypted key, your country configuration and your assined clinic ID.

## API Specs

**POST** `https://<API_MIT>/auth/session`

**Headers**:

- Setup: Country configuration (e.g BR).

**Body**:

- publicKey: **[ENCRYPTED CLIENT KEY]**.
- setup: Country configuration (e.g BR).
- clinicId: Unique ID of your assigned clinic. 


## Example

```bash
curl -X POST \
-H "Content-Type: application/json" \
-H "Setup: BR" \
-d '{"publicKey": "•••••••", "setup": "DEV"}' \
"https://<API_MIT>/auth/session"
```