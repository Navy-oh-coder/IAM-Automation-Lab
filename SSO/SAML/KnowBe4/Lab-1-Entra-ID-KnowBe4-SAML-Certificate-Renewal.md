# Lab: SAML Certificate Renewal — KnowBe4

**Identity provider:** Microsoft Entra ID  
**Service provider:** KnowBe4 Security Awareness Training  
**Outcome:** Successful SSO test (engineer-confirmed)

## 1. Objective

Renew the expired SAML token-signing certificate used by Microsoft Entra ID to authenticate users to KnowBe4, update the trusted identity-provider certificate fingerprint in KnowBe4, and verify that single sign-on works.

The replacement procedure was confirmed successful. The exact execution date, replacement thumbprint and test account were not captured in the source lab record.

## 2. Initial configuration

| Setting | Recorded value |
|---|---|
| Enterprise application | KnowBe4 Security Awareness Training |
| Identity provider | Microsoft Entra ID |
| Original certificate | Expired 8 November 2025 |
| KnowBe4 SAML SSO | Enabled |
| IdP certificate fingerprint format | SHA-1 |
| KnowBe4 Entity ID | KnowBe4 |
| Entra role used/recommended | Application Administrator |

> **Access note:** Activate the Application Administrator role through Entra PIM if required. Keep an existing KnowBe4 administrator session open during the change.

## 3. Certificate renewal procedure

1. **Prepare access.** Activate the Application Administrator role in Microsoft Entra PIM if needed. Keep an existing KnowBe4 admin session open.
2. **Create the replacement certificate.** In the Entra admin center, go to **Enterprise applications → KnowBe4 Security Awareness Training → Single sign-on → SAML Certificates → Edit**. Create and save a new token-signing certificate without activating it yet.
3. **Capture the new thumbprint.** Copy the new certificate thumbprint from Entra. This is the SHA-1 certificate fingerprint required by the KnowBe4 field, not the certificate file itself.
4. **Update KnowBe4.** Go to **Account Settings → SAML Settings → IdP Cert Fingerprint**. Keep SHA-1 selected, replace the old fingerprint with the new Entra thumbprint, and save the changes.
5. **Activate the new signing certificate.** Return to Entra and activate the new certificate. Coordinate the KnowBe4 save and Entra activation closely because SSO may briefly fail while the values differ.
6. **Validate SSO.** Sign in to KnowBe4 through SAML with a test account. Confirm successful authentication and inspect Entra sign-in logs if troubleshooting is required.

## 4. Configuration not changed

The following settings did not need to change for this certificate-only renewal:

- IdP SSO Target URL
- Entity ID
- KnowBe4 SSO Sign-in URL
- Other existing SAML settings

## 5. Validation and operational considerations

- **Observed result:** SSO worked after the certificate and fingerprint update (engineer-confirmed).
- Keep the old certificate until the replacement has been verified and rollback is no longer required. Remove it under normal change control.
- Record the new certificate expiration date and set renewal reminders well ahead of expiry.
- If sign-in fails, compare the active Entra certificate thumbprint with the KnowBe4 IdP Cert Fingerprint and inspect Entra sign-in logs.
- The initial configuration had **Block Sign-ins with Expired IdP Certificate** unchecked. Review this security setting separately after renewal.

## 6. Change record — complete during a live change

| Field | Value |
|---|---|
| Change / ticket reference | To be recorded |
| Date and time of change | To be recorded |
| New certificate thumbprint | To be recorded |
| New certificate expiration | To be recorded |
| Test account and evidence / sign-in log reference | To be recorded |

## 7. IAM learning points

This is a focused operational SAML lab rather than a full federation implementation. It provides practical experience with:

- SAML token-signing certificate lifecycle management.
- Coordinating certificate trust updates across an identity provider and service provider.
- Entra PIM and least-privilege administrative access.
- Change sequencing, rollback considerations and SSO validation.
- Certificate expiry monitoring and operational ownership.

**Source:** Lab walkthrough and Entra/KnowBe4 configuration screenshots supplied for this exercise. Client organisation, engineer identity and the original certificate thumbprint have been omitted from this public-repository version.
