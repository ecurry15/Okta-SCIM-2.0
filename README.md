# Okta → SCIM 2.0 Provisioning Project

<img width="900" alt="Okta to SCIM Playground provisioning flow diagram" src="https://github.com/user-attachments/assets/7a3e5ff3-b3b8-4753-a756-feafcbc28769" />

Automated user lifecycle provisioning (joiner-mover-leaver) from Okta to an external SCIM 2.0 application.

## Overview

This project demonstrates a working SCIM 2.0 integration between Okta (identity provider) and SCIM Playground ([scim.dev](https://scim.dev)). Okta automatically creates, updates, and deactivates user accounts in the target system, replacing manual account management.

**Skills demonstrated:**
- SCIM 2.0 provisioning configuration
- IdP-to-application attribute mapping
- Identity lifecycle automation (create/update/deactivate)
- Group-based access assignment
- Troubleshooting provisioning errors with the Okta System Log

## Architecture

```
Okta (IdP)  ──►  SCIM 2.0 (HTTPS + bearer token)  ──►  SCIM Playground (target app)
```

| Component | Details |
|-----------|---------|
| **Identity provider** | Okta Developer Org |
| **Target application** | SCIM Playground (scim.dev) |
| **Connector** | Okta "SCIM 2.0 Test App (Header Auth)" |
| **Authentication** | Bearer token (API key) |
| **Verification** | Okta System Log |

## Implementation

### 1. Create a SCIM Playground account and retrieve the API key

<img width="800" alt="SCIM Playground account and API key" src="https://github.com/user-attachments/assets/e52d5b99-af66-434f-8709-5cb8b8a8d656" />

### 2. Add the SCIM 2.0 Test App (Header Auth) from the Okta App Catalog

<img width="800" alt="Adding the SCIM 2.0 Test App in Okta" src="https://github.com/user-attachments/assets/13603831-4e39-4671-a4ff-5d108eb380da" />

### 3. Connect Okta to SCIM Playground

Entered the base URL and API token, then tested the credentials.

<img width="800" alt="Successful API credential test in Okta" src="https://github.com/user-attachments/assets/e19b4fd6-17e7-4c67-ae0b-d3d0c6d7997f" />

### 4. Configure attribute mappings

Mapped Okta profile fields to SCIM attributes.

| SCIM Attribute | Okta Attribute |
|----------------|----------------|
| `userName` | `user.email` |
| `active` | `user.status` |
| `name.given` | `user.name.givenName` |
| `name.family` | `user.name.familyName` |

<img width="800" alt="Okta to SCIM attribute mappings" src="https://github.com/user-attachments/assets/8d4c515a-9698-4724-8273-54465049eeeb" />

### 5. Enable provisioning features

Enabled **Create Users**, **Update User Attributes**, and **Deactivate Users**.

<img width="800" alt="App provisioning settings" src="https://github.com/user-attachments/assets/6bd9d340-0bd9-4e02-a553-31fdc544787c" />

### 6. Create test users and a test group

Created test users and a group named `IAM-Project-Users` in Okta.

<img width="800" alt="Okta test users" src="https://github.com/user-attachments/assets/cc3cb041-c93a-40f0-ae7d-69c6591636b2" />
<img width="800" alt="Okta test group" src="https://github.com/user-attachments/assets/238527d5-0544-4968-9fdc-aeb7a20f307d" />

### 7. Assign the app to the group

Assigning the group triggered Okta to push the users to SCIM Playground.

<img width="800" alt="Group assignment to the SCIM app" src="https://github.com/user-attachments/assets/fd94d1cc-9b06-4bca-860e-8ce481d7da22" />

### 8. Verify in the Okta System Log

<img width="800" alt="Okta System Log showing successful user provisioning" src="https://github.com/user-attachments/assets/2f3479ef-e15b-4b56-aa99-4d815c2261f0" />

## Lifecycle Test Results

| Lifecycle Event | Test Performed | Result |
|-----------------|----------------|--------|
| **Joiner (Create)** | Assigned the test group to the app | Success: users provisioned to SCIM Playground |
| **Mover (Update)** | Changed profile information for user Klay | Okta sent the update request; target returned an error (expected, see below) |
| **Leaver (Deactivate)** | Deactivated user Draymond | Okta sent the deactivation request; target returned an error (expected, see below) |

**Error screenshots:**

<img width="800" alt="Update error for user Klay in the System Log" src="https://github.com/user-attachments/assets/ce51c14c-b61d-4192-9f62-4e3d8b625eb4" />
<img width="800" alt="Deactivation error for user Draymond in the System Log" src="https://github.com/user-attachments/assets/52003698-4b3e-4cb5-9e8c-d42e4f19c240" />

## Notes and Limitations

SCIM Playground's free tier is a non-persistent sandbox: data resets after each request. Because of this:

- I verified provisioning using the **Okta System Log** rather than by viewing accounts inside SCIM Playground.
- Update and deactivate requests failed on the target side because no matching user record existed there.

The goal of this project was to show that Okta correctly **sends** create, update, and deactivate requests through SCIM, and that part worked as intended. Full end-to-end verification (create, read back, update, deactivate on the same stored record) would require a persistent SCIM target.

## Troubleshooting

**Error: `Error authenticating: Unauthorized` when testing API credentials**

| | |
|---|---|
| **Cause** | I entered the raw API key. SCIM Playground expects the token to include the `Bearer` prefix. |
| **Fix** | Enter the token as `Bearer <API key>` in the Okta API Token field. |

## Key Takeaways

- SCIM standardizes how an identity provider creates, updates, and deactivates accounts in connected apps, replacing manual and error-prone account management.
- The Okta System Log is the primary tool for confirming provisioning events and diagnosing failures.
- Authentication details matter: a missing `Bearer` prefix was enough to block the integration.

## References

- [SCIM 2.0 Specification (RFC 7644)](https://datatracker.ietf.org/doc/html/rfc7644)
- [Okta Developer](https://developer.okta.com)
- [SCIM Playground](https://scim.dev)

