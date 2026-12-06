# Okta → SCIM 2.0 Provisioning Project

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
2. **Added the SCIM 2.0 Test App (Header Auth)** from the Okta App Catalog.
3. **Connected Okta to SCIM Playground** by entering the base URL and API token, then testing the credentials.
4. **Configured attribute mappings** between Okta profile fields and SCIM attributes.
5. **Enabled provisioning features:** Create Users, Update User Attributes, Deactivate Users.
6. **Created test users and a test group** (`IAM-Project-Users`) in Okta.
7. **Assigned the app to the group** and tested the full user lifecycle.
8. **Checked the Okta System Log** to verify provisioning was successful.

## Attribute Mapping

| SCIM Attribute | Okta Attribute |
|----------------|----------------|
| `userName` | `user.email` |
| `active` | `user.status` |
| `name.given` | `user.name.givenName` |
| `name.family` | `user.name.familyName` |

![Attribute mapping](screenshots/attribute-mapping.png)

## Notes and Limitations

SCIM Playground's free tier is a non-persistent sandbox, so each request is evaluated independently and data resets. This project verifies that Okta sends well-formed SCIM requests and that the target accepts them, but does not read back stored records.

## What I Learned

- _Add 2-3 sentences on SCIM's role in automated provisioning versus manual account management._
- _Add anything notable from troubleshooting, such as errors in the system log and how you resolved them._

