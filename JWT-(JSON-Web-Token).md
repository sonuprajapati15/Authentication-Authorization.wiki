# Token-Based Authentication and Authorization - System Design (JWT)

## High-Level Design (HLD)

### Overview
JWT (JSON Web Token) based authentication and authorization is a mechanism to securely validate users and control access to resources using cryptographically signed tokens instead of traditional session-based authentication.

### Components
1. **Client** - The entity (e.g., web, mobile app) requesting access.
2. **Authentication Server** - Issues JWT tokens after verifying credentials.
3. **Resource Server** - Hosts the protected resources and validates JWT tokens.
4. **Token Storage** - Secure storage of JWT tokens (e.g., HTTP-only cookies, local storage, or in-memory).
5. **Revocation Mechanism** - Ensures compromised tokens can be invalidated (e.g., using blacklists, token expiration, or refresh tokens).

### Workflow
1. **User Login**: The client sends user credentials to the authentication server.
2. **JWT Token Generation**: Upon successful authentication, the server issues an access token (JWT) and optionally a refresh token.
3. **Token Storage**: The client stores the JWT securely (e.g., local storage, HTTP-only cookies, or in-memory).
4. **Authorization Request**: The client sends the JWT in the request header (`Authorization: Bearer <JWT>`) to access protected resources.
5. **JWT Token Verification**: The resource server validates the JWT signature, checks claims, and ensures it is not expired.
6. **Token Expiry/Renewal**: JWT tokens expire after a predefined period and may be refreshed using a refresh token mechanism.

---

## Low-Level Design (LLD)

### Authentication Server
1. **Endpoints**:
   - `/login`: Accepts user credentials and returns JWT access & refresh tokens.
   - `/refresh-token`: Issues a new access token when the refresh token is valid.
   - `/logout`: Invalidates refresh tokens.

2. **JWT Token Generation**:
   - Use JWT with claims such as user ID, roles, and expiration time.
   - Sign JWT tokens using HMAC (HS256) or RSA (RS256) algorithms.

3. **Token Storage**:
   - Access tokens: Stored in HTTP headers (short-lived, stateless).
   - Refresh tokens: Stored in HTTP-only cookies or a secure database (long-lived).

### Resource Server
1. **Middleware for JWT Verification**:
   - Decodes and verifies the JWT signature.
   - Checks expiration time and claims.

2. **Access Control**:
   - Implement role-based or attribute-based access control (RBAC/ABAC).
   - Restrict API endpoints based on user permissions.

---

## JWT Flows
1. **Login Flow**:
   - User sends credentials → Authentication server validates → Issues JWT access & refresh tokens → Client stores and uses the token.

2. **Accessing Protected Resources**:
   - Client sends JWT token → Resource server validates → Grants or denies access.

3. **Token Refresh Flow**:
   - Client sends refresh token → Authentication server validates → Issues new access token.

4. **Logout Flow**:
   - Client sends a logout request → Refresh token is invalidated.

---

## Pros and Cons

### Pros:
- Stateless and scalable (JWT does not require server-side session storage).
- Compact and portable (suitable for web, mobile, and microservices architectures).
- Secure when properly implemented (signed and optionally encrypted tokens).
- Supports Single Sign-On (SSO).

### Cons:
- Token management complexity (expiration, storage, and revocation handling).
- JWT tokens can be stolen if not secured properly.
- Harder to revoke JWTs compared to session-based authentication (workarounds: token blacklisting, short expiry, refresh tokens).

---

## When to Use JWT?
- API-based authentication (e.g., mobile apps, microservices, third-party integrations).
- Single sign-on (SSO) across multiple domains or services.
- Distributed architectures where scalability is a priority.

## When Not to Use JWT?
- Simple applications without API requirements (session-based auth might be simpler).
- When token revocation is a critical requirement (JWTs are harder to revoke compared to session-based authentication).

---

This document provides a structured design approach for implementing JWT-based authentication and authorization in a secure and scalable manner.

<html><head></head><body><h3><strong>JWT (JSON Web Token) Components &amp; Hashing Strategy</strong></h3>
<p>A <strong>JWT (JSON Web Token)</strong> is a compact and secure way to transmit information between parties. It is widely used for <strong>authentication and authorization</strong> in APIs and web applications.</p>
<hr>
<h2><strong>1. Components of JWT</strong></h2>
<p>A JWT consists of <strong>three parts</strong> encoded in Base64 and separated by dots (<code inline="">.</code>):</p>
<pre><code>Header.Payload.Signature
</code></pre>
<h3><strong>1.1 Header</strong></h3>
<p>The <strong>Header</strong> contains metadata about the token, such as the algorithm used for signing and the type of token.</p>
<p><strong>Example Header (Base64 Encoded)</strong></p>
<pre><code class="language-json">{
  "alg": "HS256",
  "typ": "JWT"
}
</code></pre>
<ul>
<li><strong><code inline="">alg</code> (Algorithm)</strong> - Specifies the hashing algorithm (e.g., HS256, RS256).</li>
<li><strong><code inline="">typ</code> (Type)</strong> - Defines the type of token (always <code inline="">"JWT"</code>).</li>
</ul>
<h3><strong>1.2 Payload</strong></h3>
<p>The <strong>Payload</strong> contains claims (data about the user or session). These claims are categorized into three types:</p>
<ul>
<li><strong>Registered claims</strong> (predefined, optional): <code inline="">iss</code> (issuer), <code inline="">exp</code> (expiration), <code inline="">sub</code> (subject).</li>
<li><strong>Public claims</strong> (custom claims): <code inline="">user_id</code>, <code inline="">role</code>, <code inline="">email</code>.</li>
<li><strong>Private claims</strong> (specific to an application): Any application-specific data.</li>
</ul>
<p><strong>Example Payload (Base64 Encoded)</strong></p>
<pre><code class="language-json">{
  "user_id": 123,
  "role": "admin",
  "exp": 1691234567
}
</code></pre>
<h3><strong>1.3 Signature</strong></h3>
<p>The <strong>Signature</strong> ensures the token's integrity by verifying it hasn’t been altered. It is created by encoding the <strong>Header and Payload</strong> using a hashing algorithm and a secret key.</p>
<h4><strong>Signature Formula:</strong></h4>
<pre><code>HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
</code></pre>
<p><strong>Example Signature (Encoded)</strong></p>
<pre><code>3r5Ppmp1ZVqDd7_qjQYBp8h7dXBzQyfsLEU_Jl7upWg
</code></pre>
<hr>
<h2><strong>2. Hashing &amp; Signing Strategies</strong></h2>
<p>To ensure security, JWTs use <strong>cryptographic hashing and signing algorithms</strong>.</p>
<h3><strong>2.1 Symmetric Algorithms (HMAC)</strong></h3>
<ul>
<li><strong>Example: HS256 (HMAC + SHA-256)</strong></li>
<li>Uses <strong>one secret key</strong> to sign and verify the token.</li>
<li><strong>Pros:</strong> Fast and easy to implement.</li>
<li><strong>Cons:</strong> Less secure in distributed environments (as the secret key must be shared).</li>
</ul>
<p><strong>Example (HS256 Signature)</strong></p>
<pre><code class="language-python">import jwt

token = jwt.encode({"user_id": 123}, "secret_key", algorithm="HS256")
</code></pre>
<h3><strong>2.2 Asymmetric Algorithms (RSA, ECDSA)</strong></h3>
<ul>
<li><strong>Example: RS256 (RSA + SHA-256)</strong></li>
<li>Uses <strong>a private key</strong> for signing and <strong>a public key</strong> for verification.</li>
<li><strong>Pros:</strong> More secure; allows token verification without exposing the private key.</li>
<li><strong>Cons:</strong> Slower compared to HMAC.</li>
</ul>
<p><strong>Example (RS256 Signature)</strong></p>
<pre><code class="language-python">private_key = "-----BEGIN PRIVATE KEY-----\n..."
token = jwt.encode({"user_id": 123}, private_key, algorithm="RS256")
</code></pre>
<hr>
<h2><strong>3. How JWT Works in Authentication</strong></h2>
<ol>
<li><strong>User logs in</strong> → The server verifies credentials and generates a JWT.</li>
<li><strong>Client stores JWT</strong> (local storage, HTTP-only cookies, etc.).</li>
<li><strong>Client sends JWT</strong> in each request (<code inline="">Authorization: Bearer &lt;token&gt;</code>).</li>
<li><strong>Server verifies JWT</strong> (checks signature and expiration).</li>
<li><strong>User gets access</strong> to protected resources.</li>
</ol>
<hr>
<h2><strong>4. When to Use Which Algorithm?</strong></h2>

Algorithm | Type | Use Case
-- | -- | --
HS256 | Symmetric | Simple applications, internal APIs
RS256 | Asymmetric | Multi-server, third-party authentication
ES256 | Asymmetric (ECDSA) | High-security apps, blockchain


<hr>
<h3><strong>Conclusion</strong></h3>
<p>JWTs provide a <strong>secure, stateless authentication mechanism</strong> when properly implemented. <strong>Choosing the right hashing strategy</strong> depends on the <strong>security level and architecture</strong> of the application.</p>
<p>Would you like a detailed example implementation? 🚀</p></body></html>