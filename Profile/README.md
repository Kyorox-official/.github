# KyoRox — Stateless Enterprise SAML 2.0 to HS256 JWT & RFC 7644 SCIM 2.0 Middleware Proxy

[![Website](https://img.shields.io/badge/Website-kyorox.com-0d9488?style=for-the-badge)](https://kyorox.com)
[![SSO & SCIM Gateway](https://img.shields.io/badge/Gateway-sso.kyorox.com-10b981?style=for-the-badge)](https://sso.kyorox.com)
[![Flat Pricing](https://img.shields.io/badge/SAML_%2B_Free_SCIM-$39%2Fmo_(%240_MAU_Tax)-065f46?style=for-the-badge)](https://kyorox.com/pricing)
[![Developer Docs](https://img.shields.io/badge/Docs-SAML_%26_SCIM_2.0_Guides-0f172a?style=for-the-badge)](https://kyorox.com/docs)

**KyoRox** ([https://kyorox.com](https://kyorox.com)) is an enterprise B2B **100% Stateless Volatile-RAM OASIS SAML 2.0 to HS256 JWT & RFC 7644 SCIM 2.0 Instant Offboarding Middleware Proxy**. Connect **Okta Workforce**, **Microsoft Entra ID (Azure AD)**, **Google Workspace**, **JumpCloud**, **PingIdentity**, and **OneLogin** to your Node.js, TypeScript, Python, FastAPI, Django, Go, or Next.js application in **5 minutes** with **0 bytes of employee PII stored on disk**.

---

## Dual-Engine Zero-PII Architecture (`< 12ms` Volatile RAM)

1. **Engine 01 — Stateless SAML 2.0 to HS256 JWT Login (`/auth/sso/:tenant_id/acs`)**:
   - Verifies X.509 `RSA-SHA256` signatures (supporting up to 3 simultaneous rollover certificates and 256KB / 650+ Active Directory group payloads), blocks XXE/XSW attacks, locks `AssertionID` in Redis for 300s, and hands off a signed 300s `HS256` JWT (`?access_token=<JWT>`).
2. **Engine 02 — Free Stateless RFC 7644 SCIM 2.0 Provisioning & Instant Offboarding Bridge (`/scim/v2/:tenant_id`)**:
   - Included **100% FREE** with every active SAML connection slot (saving $125/month per directory vs. legacy brokers).
   - Translates Okta, Microsoft Entra ID, JumpCloud, and OneLogin SCIM 2.0 `Users` and `Groups` events in volatile RAM (`< 5ms`) into `HMAC-SHA256` signed webhooks (`scim.user.deprovisioned`, `scim.user.provisioned`, `scim.group.synced`) so your app revokes terminated employees' active sessions immediately—with **0 bytes of directory PII stored on disk**.
3. **Flat-Rate Tiers ($0 MAU Tax & $0 SCIM Add-On Tax Forever)**:
   - **Starter ($39/mo)**: 1 Active SAML 2.0 IdP + 1 Stateless SCIM 2.0 Bridge, Unlimited Users & Logins
   - **Growth ($139/mo)**: Up to 5 SAML 2.0 IdPs + 5 Stateless SCIM 2.0 Bridges (89% savings vs. $250/customer brokers)
   - **Enterprise ($349/mo)**: Up to 999 SAML 2.0 IdPs + 999 Stateless SCIM 2.0 Bridges, 99.9% SLA

---

## Official Zero-Dependency Verification Repositories & Platform Links

- **Node.js / TypeScript Verifier**: [Kyorox-official/kyorox-node-jwt-example](https://github.com/Kyorox-official/kyorox-node-jwt-example)
- **Python 3 Stdlib Verifier**: [Kyorox-official/kyorox-python-jwt-example](https://github.com/Kyorox-official/kyorox-python-jwt-example)
- **Homepage & Live Dual-Engine Stream**: [https://kyorox.com](https://kyorox.com)
- **Pricing & Cost-Savings Calculator**: [https://kyorox.com/pricing](https://kyorox.com/pricing)
- **SAML 2.0 & SCIM 2.0 Developer Documentation**: [https://kyorox.com/docs](https://kyorox.com/docs)
- **Supported Enterprise IdP Directory**: [https://kyorox.com/integrations](https://kyorox.com/integrations)
- **Trust & Zero-PII Compliance Center**: [https://kyorox.com/trust](https://kyorox.com/trust)
