# Enterprise IAM Lab: Microsoft Entra ID and Okta

A hands-on identity and access management lab built around a fictional company, **Wayne Enterprises**. The goal was to secure a cloud tenant the way a real IAM team would: automated access, strong authentication, no standing admin rights, regular access reviews, and federation with a second identity platform.

## Architecture

```mermaid
flowchart LR
    U[User] --> O[Okta sign-in page]
    O -- Routing rule sends Wayne users to Entra --> E[Microsoft Entra ID]
    E -- Password + MFA via Conditional Access --> E
    E -- Signed SAML assertion --> O
    O -- JIT creates the Okta user --> D[Okta dashboard]
```

**Entra ID** is the source of identity. It holds the users, enforces MFA and Conditional Access, and manages admin roles.
**Okta** trusts Entra over SAML, so users sign in once with their Entra credentials.

## Tools

- Microsoft Entra ID P2 (trial)
- Microsoft 365 admin center
- Okta Platform (trial)
- SAML-tracer

---

## 1. Tenant setup

- Created 15 users across IT, HR, Finance and Sales, using a bulk CSV upload
- Filled in Department, Job title and Company name for every user
- Built a **dynamic security group** per department (for example `user.department -eq "Sales"`)
- Created an **All Users** dynamic group and used it for **group-based licensing**, so every new user gets an Entra ID P2 license automatically
- Created a role-assignable **Admins** group for privileged access

![P2 licenses assigned through the All Users group](images/01-p2-group-based-licensing.png)
![Dynamic membership rule](images/01-dynamic-rule-sales.png)
![All groups](images/01-all-groups.png)

### Break-glass account

`breakglass01` is an emergency-access account with permanent Global Administrator rights. It exists so the tenant can still be reached if normal admin sign-in fails, for example because of a bad Conditional Access policy, an MFA outage or a compromised admin account. It is cloud-only on the onmicrosoft.com domain, excluded from every Conditional Access policy through a dedicated exclusion group, protected by a long random password and a passkey, and not used for daily work.

![Break-glass account roles](images/01-breakglass-global-admin.png)

## 2. MFA and self-service password reset

- Enabled **Microsoft Authenticator** and **passkeys (FIDO2)** for all users
- Allowed **SMS** only as a fallback for standard users, and excluded the Admins group because SMS is vulnerable to SIM swapping
- Set Authenticator to show the app name and sign-in location, which helps users spot MFA fatigue attacks
- Enabled **SSPR** for a pilot group (HR) and tested a full self-service reset

![Authentication methods policies](images/02-auth-methods-policies.png)

## 3. Privileged Identity Management

- Removed Bruce Wayne's (everyday admin) permanent Global Administrator role and made it **eligible** instead
- Activation requires MFA, a justification and **approval**, and lasts a maximum of 2 hours
- Gave Barry Allen (IT) an eligible **User Administrator** role instead of Global Admin, as an example of least privilege
- Tested the full request, approval and activation flow

![Barry Allen eligible for User Administrator](images/03-pim-barry-eligible-user-admin.png)

## 4. Conditional Access

Turned off Security Defaults, created a United States named location, and built five policies in **report-only** mode first, then validated each one with the What If tool. Every policy excludes the break-glass group.

| Policy | What it does | Why |
|---|---|---|
| CA001 | Require MFA for all users | Baseline protection against stolen passwords |
| CA002 | Block legacy authentication | Legacy protocols can't do MFA and are the main target of password spray attacks |
| CA003 | Require phishing-resistant MFA for admins | Admin accounts are the highest-value targets |
| CA004 | Block sign-ins from outside the US | Reduces exposure from regions the company doesn't operate in |
| CA005 | Require MFA on medium or high sign-in risk | Steps up verification when Identity Protection sees something unusual |

![Security defaults before](images/04-security-defaults-before.png)
![United States named location](images/04-named-location-us.png)
![Policies in report-only](images/04-ca-policies-report-only.png)

**Note:** IP-based location blocking can be bypassed with a VPN, so CA004 is one layer alongside MFA and risk-based policies, not a control on its own.

## 5. Identity lifecycle and governance

**Joiner:** Created Wally West with Department set to IT. He was added to All Users and SG-IT automatically and inherited a P2 license, with no manual group or license work.

![Wally West properties](images/06-joiner-wally-properties.png)
![Wally West inherited license](images/06-joiner-wally-license-inherited.png)

**Mover:** Changed Selina Kyle's department from Finance to Sales. She moved from SG-Finance to SG-Sales on her own, which prevents leftover access (privilege creep).

![Selina before](images/06-mover-selina-before.png)
![Selina after](images/06-mover-selina-after.png)

**Leaver:** Offboarded Billy Batson by revoking sessions, resetting his password and disabling the account. Department group rules were updated to `(user.department -eq "Sales") and (user.accountEnabled -eq true)` so disabled users drop out of every group and lose their license.

![Billy groups before](images/06-leaver-billy-groups-before.png)
![Billy groups after](images/06-leaver-billy-groups-after.png)
![Billy blocked](images/06-leaver-billy-blocked.png)

**Access review:** Set up a quarterly review of the Admins group with justification required and auto-apply enabled, then completed one round.

![Access review settings](images/06-access-review-settings.png)
![Access review results](images/06-access-review-results.png)

## 6. Okta federation with Entra ID

- Required MFA for the Okta admin console
- Created a non-gallery SAML app for Okta in Entra, with `firstName`, `lastName` and `email` claims for just-in-time provisioning
- Assigned only the HR group to the app, with **Assignment required** turned on
- Added Entra as a SAML identity provider in Okta, with JIT provisioning and a routing rule that sends Wayne users to Entra
- Tested sign-in: an HR user went to Okta, signed in at Microsoft with Entra MFA, and landed in Okta without Okta ever seeing her password

![Okta admin MFA rule](images/07-okta-admin-mfa-rule.png)
![SAML claims](images/08-entra-saml-claims.png)
![App assigned to HR only](images/08-entra-okta-app-assignment.png)

---

## Break and fix

**1. SAML signing certificate error (AADSTS500031)**
Microsoft rejected sign-ins with "Cannot find signing certificate configured," even though the certificate showed as active. The first save of the SAML configuration had failed because my PIM role had expired, which left the certificate in a bad state. Generating a new certificate, making it active and uploading it to Okta fixed it. Lesson: both sides need the same certificate, so any rotation means updating Okta too.

**2. Wrong account signing in, which exposed a security gap**
Okta JIT failed, and the Okta System Log showed my personal admin account signing in instead of the test user. Incognito windows share one session, and that account was still signed in. Closing every incognito window fixed the test. It also showed that my personal account should never have reached Okta, since only HR was assigned. "Assignment required" was off on the Entra app, so I turned it on.

**3. Users not being sent to Entra**
Typing a Wayne user's email in Okta asked for an Okta password instead of redirecting to Microsoft. The routing rules page showed "No identity providers configured," because the Entra IdP had never been saved. Rebuilding the setup in order (IdP, then Entra values, then routing rule) fixed it. Lesson: federation has a dependency order, and each side needs values from the other.

## Lessons learned

- Set up new access before removing old access, especially admin roles
- Start Conditional Access in report-only and test before enforcing
- Offboarding order matters: revoke sessions, reset the password, then disable
- Check the logs on both sides before changing settings

## Next steps

- SSO from Okta to an OIDC application, restricted by group
- Lifecycle workflows to automate joiner, mover and leaver tasks (needs an Entra ID Governance license)
- Authentication context in PIM to force fresh MFA at role activation
