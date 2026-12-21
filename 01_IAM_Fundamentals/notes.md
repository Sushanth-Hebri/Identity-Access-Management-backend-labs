# 01: IAM Fundamentals

## 1. The 4 Pillars of IAM
- **Authentication (AuthN) — "Who are you?"**
  - Passwords, MFA (TOTP, SMS, Push), Passkeys / WebAuthn, SSO (Single Sign-On)
- **Authorization (AuthZ) — "What can you do?"**
  - RBAC (Role-Based), ABAC (Attribute-Based), ReBAC (Relationship-Based)
- **Identity Lifecycle & Provisioning — "Who has an account right now?"**
  - Joiner-Mover-Leaver (JML) process
  - Automated provisioning (SCIM) vs. Just-In-Time (JIT) provisioning
- **Audit & Compliance — "Who did what, and when?"**
  - Audit logs, Principle of Least Privilege (PoLP), access reviews

## 2. Core Identity Types
- **Workforce IAM:** Employees & contractors accessing internal company apps (Slack, Jira, AWS).
- **Customer IAM (CIAM):** External end-users signing up, logging in, and managing profiles in your product.
- **Machine / Workload Identity:** Microservices, CI/CD pipelines, and bots authenticating without humans (Service Accounts, mTLS, SPIFFE).

## 3. Core Concepts & Vocabulary (Quick Glossary)
- **IdP (Identity Provider):** The system that verifies a user and issues tokens (e.g., Okta, PingOne, Keycloak).
- **SP (Service Provider) / RP (Relying Party):** Your app/backend that trusts the IdP.
- **Directory:** Where user records and groups live (e.g., LDAP, Active Directory, Cloud Directory).
- **Federation:** Letting users log in to App B using their identity from IdP A (without copying passwords).
- **SSO (Single Sign-On):** Log in once, access multiple apps in the same session.
- **Session vs. Token:** Server-side stored state (cookie) vs. self-contained signed proof (JWT).

## 4. Standard Protocols (Why they exist)
- **SAML 2.0:** Older XML-based protocol, still common for enterprise Workforce SSO.
- **OAuth 2.0:** Delegated *authorization* (giving an app limited access via tokens).
- **OpenID Connect (OIDC):** Modern *authentication* layer built on top of OAuth 2.0 (adds the ID Token).
- **SCIM:** Standard REST API for creating, updating, and deprovisioning users across apps.

## 5. IAM Products in the Market (Know the Categories)
- **Enterprise Cloud IdPs (Workforce + CIAM):** Okta / Auth0, Microsoft Entra ID, Ping Identity (PingOne / PingFederate)
- **Developer-First Auth / CIAM:** Clerk, Supabase Auth, AWS Cognito, Firebase Auth
- **Open-Source / Self-Hosted IdPs:** Keycloak, Ory (Kratos/Hydra), Authentik, Zitadel
- **Standalone Authorization Engines (AuthZ only):** Open Policy Agent (OPA), AWS Cedar, OpenFGA / SpiceDB

Doc: https://docs.google.com/document/d/1ClVxEv8lyjnKNmlPE9-Hczc6RzLibRQLYvqrQaDQjv8/edit?tab=t.t9iwd4dreuvz

