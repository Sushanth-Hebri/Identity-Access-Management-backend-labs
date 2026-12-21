
* **Why OIDC Exists (OAuth 2.0 vs. OIDC)**
* Why plain OAuth 2.0 isn't an authentication protocol
* The exact problems OIDC solves (ID Tokens, standard claims, discovery)


* **Core Building Blocks & Actors**
* OpenID Provider (OP / IdP), Relying Party (RP), and Resource Server
* Discovery document (`.well-known/openid-configuration`) and `jwks_uri`
* Scopes (`openid`, `profile`, `email`) and standard claims


* **The Tokens (Who Gets What)**
* **ID Token:** Claims (`iss`, `sub`, `aud`, `exp`, `iat`, `nonce`, `auth_time`) and why APIs shouldn't accept it
* **Access Token:** Scoped delegation for APIs
* **Refresh Token:** Rotation, expiry, and revocation trade-offs


* **The Core Flow: Authorization Code + PKCE**
* Step-by-step mental walkthrough from redirect to session creation
* Why `state` (CSRF), `nonce` (replay), and `code_challenge`/`code_verifier` (PKCE) each exist
* Why older flows (like Implicit) were deprecated


* **Token Validation & Key Management**
* Verifying JWT signatures via JWKS and handling key rotation
* Mandatory claim checks (`iss`, `aud`, `exp`, `nonce`)


* **Session Management & Logout**
* Front-channel vs. back-channel logout
* The difference between logging out of your app vs. logging out of the IdP


* **Real-World Attack-and-Design Drills**
* Token confusion (ID Token used as Access Token, or vice versa)
* Audience (`aud`) mismatch and missing `nonce`/`state` checks
* Redirect URI hijacking and stale claims after role changes