# Okta → SCIM 2.0 Provisioning Project

<img width="900" alt="Okta SCIM Provisioning Flow" src="https://github.com/user-attachments/assets/7a3e5ff3-b3b8-4753-a756-feafcbc28769" />


Automated user lifecycle provisioning (joiner-mover-leaver) from Okta to an external SCIM 2.0 application.

## Overview

This project demonstrates a working SCIM 2.0 integration between Okta (identity provider) and *SCIM Playground* (SCIM.dev). Okta automatically creates, updates, and deactivates user accounts in the target system, replacing manual management.

**Skills demonstrated:**
- SCIM 2.0 provisioning configuration
- IdP-to-application attribute mapping
- Identity lifecycle automation (create/update/deactivate)
- Group-based access assignment

## Architecture

```
Okta (IdP)  ──►  SCIM 2.0 (HTTPS + bearer token)  ──►  SCIM Playground (target app)
```

- **Identity provider:** Okta Developer Org
- **Target application:** SCIM Playground (scim.dev)
- **Connector:** Okta "SCIM 2.0 Test App (Header Auth)"
- **Authentication:** Bearer token (API key)

## Tools Used

| Tool | Purpose |
|------|---------|
| Okta Developer | Identity provider/admin console |
| SCIM Playground (scim.dev) | SCIM 2.0 test server |
| Okta System Log | Verifying provisioning events |

## Implementation Steps

1. **Created a SCIM Playground account** and retrieved the API key.
<img width="800" alt="Screenshot 2026-12-01 203820" src="https://github.com/user-attachments/assets/e52d5b99-af66-434f-8709-5cb8b8a8d656" />

---
2. **Added the SCIM 2.0 Test App (Header Auth)** from the Okta App Catalog.
<img width="800" alt="Okta Scim Creation" src="https://github.com/user-attachments/assets/13603831-4e39-4671-a4ff-5d108eb380da" />

---
3. **Connected Okta to SCIM Playground** by entering the base URL and API token, then testing the credentials.
<img width="800" alt="Successful scim app connection" src="https://github.com/user-attachments/assets/e19b4fd6-17e7-4c67-ae0b-d3d0c6d7997f" />

---
4. **Configured attribute mappings** between Okta profile fields and SCIM attributes.
  <img width="800" alt="Screenshot 2026-12-01 204446" src="https://github.com/user-attachments/assets/8d4c515a-9698-4724-8273-54465049eeeb" />

---
5. **Enabled provisioning features:** Create Users, Update User Attributes, Deactivate Users.
   <img width="800" alt="app provisioning settings" src="https://github.com/user-attachments/assets/6bd9d340-0bd9-4e02-a553-31fdc544787c" />

---   
6. **Created test users and a test group** (`IAM-Project-Users`) in Okta.

<img width="800" alt="Okta Test Users created" src="https://github.com/user-attachments/assets/cc3cb041-c93a-40f0-ae7d-69c6591636b2" />
<img width="800" alt="Okta Test group" src="https://github.com/user-attachments/assets/238527d5-0544-4968-9fdc-aeb7a20f307d" />

---
7. **Assigned the app to the group**, which triggered the user provisioning sync to the SCIM Playground.
<img width="800" alt="group assignment " src="https://github.com/user-attachments/assets/fd94d1cc-9b06-4bca-860e-8ce481d7da22" />

---
8. **Checked the Okta System Log** to verify provisioning was successful.
<img width="800" alt="successful scim user sync" src="https://github.com/user-attachments/assets/2f3479ef-e15b-4b56-aa99-4d815c2261f0" />

---
## Notes and Limitations

SCIM Playground's free tier is a non-persistent sandbox, so each request is evaluated independently and data resets. Therefore, I was limited to using the OKTA provisioning logs as verification rather than providing evidence of provisioned accounts inside the SCIM playground. 

## What I Learned

- _Add 2-3 sentences on SCIM's role in automated provisioning versus manual account management._
- _Add anything notable from troubleshooting, such as errors in the system log and how you resolved them._

