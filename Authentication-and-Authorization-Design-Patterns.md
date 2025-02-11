# Authentication and Authorization Design Patterns

## 1. Introduction
This document provides a solution for handling authentication and authorization, including token expiration and refresh strategies. It describes various authentication and authorization design patterns, including:

1. **Token-Based Authentication**
2. **Session-Based Authentication**
3. **OAuth 2.0 Authentication**
4. **SAML Authentication**
5. **Multi-Factor Authentication (MFA)**
6. **Role-Based Access Control (RBAC)**
7. **Attribute-Based Access Control (ABAC)**
8. **Zero Trust Security Model**

---
## 2. Authentication Design Patterns
### 2.1 Token-Based Authentication
- Uses JWT (JSON Web Tokens) for stateless authentication.
- Tokens are stored in localStorage, sessionStorage, or HttpOnly cookies.
- Suitable for single-page applications (SPAs) and mobile apps.

### 2.2 Session-Based Authentication
- Traditional approach using server-side sessions.
- Sessions are stored in databases or in-memory caches (e.g., Redis).
- Best suited for monolithic applications.

### 2.3 OAuth 2.0 Authentication
- Industry-standard protocol for authorization.
- Uses access tokens and refresh tokens.
- Supports third-party authentication via providers like Google, Facebook.

### 2.4 SAML Authentication
- Security Assertion Markup Language (SAML) is used for Single Sign-On (SSO).
- Common in enterprise applications for federated authentication.

### 2.5 Multi-Factor Authentication (MFA)
- Enhances security by requiring multiple verification factors.
- Examples: SMS OTP, email codes, biometric authentication.

---
## 3. Authorization Design Patterns
### 3.1 Role-Based Access Control (RBAC)
- Users are assigned predefined roles (e.g., Admin, Editor, Viewer).
- Access permissions are granted based on roles.
- Simple and widely used in enterprise applications.

### 3.2 Attribute-Based Access Control (ABAC)
- Access is granted based on user attributes (e.g., department, location).
- Provides dynamic and fine-grained access control.

### 3.3 Zero Trust Security Model
- "Never trust, always verify" approach.
- Requires authentication and authorization at every access request.
- Used in highly secure environments.

---
## 4. High-Level Design (HLD)
### Problem Statement
- Secure authentication and authorization for modern applications.
- Ensure minimal user friction while maintaining security.

### Solution Overview
- Choose the appropriate authentication mechanism based on application needs.
- Implement secure authorization patterns to restrict access.

### Architecture Diagram
```mermaid
graph TD;
    User -->|Login| AuthServer;
    AuthServer -->|Generate Access & Refresh Token| User;
    User -->|Send Access Token| API;
    API -->|Validate Token| AuthServer;
    AuthServer -->|Token Expired?| CheckExpiration;
    CheckExpiration -->|Yes| RefreshToken;
    RefreshToken -->|Return New Access Token| API;
    API -->|Serve Request| User;
```

---
## 5. Low-Level Design (LLD)
### Client-Managed Token Refresh
- The client checks token validity before making API calls.
- Refreshes the token when necessary.

#### **Implementation (React + Axios)**
```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: 'https://your-api.com',
  withCredentials: true,
});

api.interceptors.request.use(async (config) => {
  let accessToken = localStorage.getItem('accessToken');

  if (isTokenExpired(accessToken)) {
    accessToken = await refreshToken();
  }

  config.headers.Authorization = `Bearer ${accessToken}`;
  return config;
}, (error) => Promise.reject(error));

async function refreshToken() {
  try {
    const response = await axios.post('https://your-api.com/refresh-token', {}, { withCredentials: true });
    localStorage.setItem('accessToken', response.data.accessToken);
    return response.data.accessToken;
  } catch (error) {
    console.error('Session expired. Please log in again.');
  }
}
```

---
### Backend-Managed Token Refresh
- The backend checks token validity before processing API requests.
- Issues a new token if the existing one is expired.

#### **Implementation (Node.js + Express)**
```javascript
app.use(async (req, res, next) => {
  let accessToken = req.headers.authorization?.split(" ")[1];
  if (!accessToken) return res.sendStatus(401);

  try {
    jwt.verify(accessToken, ACCESS_SECRET);
    return next();
  } catch (err) {
    if (err.name === 'TokenExpiredError') {
      const refreshToken = req.cookies.refreshToken;
      if (!refreshToken) return res.sendStatus(403);

      try {
        const payload = jwt.verify(refreshToken, REFRESH_SECRET);
        const newAccessToken = jwt.sign({ userId: payload.userId }, ACCESS_SECRET, { expiresIn: '15m' });
        res.setHeader('Authorization', `Bearer ${newAccessToken}`);
        req.headers.authorization = `Bearer ${newAccessToken}`;
        return next();
      } catch (refreshErr) {
        return res.sendStatus(403);
      }
    } else {
      return res.sendStatus(401);
    }
  }
});
```

---
## 6. Conclusion
- Choose an authentication pattern based on security and user experience needs.
- Implement authorization models (RBAC, ABAC) based on access control requirements.
- Always store refresh tokens securely using **HttpOnly cookies**.

---
## 7. Future Enhancements
- Implement **OAuth 2.0 with PKCE** for enhanced security.
- Use **adaptive authentication** based on user behavior.
- Apply **fine-grained access control** using ABAC models.


<html><head></head><body><p>There are <strong>two main strategies</strong> for handling token refresh, each with its own pros and cons:</p>
<h2>1️⃣ <strong>Client-Managed Token Refresh (Best for Frontend-Heavy Apps)</strong></h2>
<blockquote>
<p>The client checks token validity and refreshes it <strong>before making API calls</strong>.</p>
</blockquote>
<h3><strong>How it Works</strong></h3>
<ul>
<li>Before every API call, the client checks if the access token is expired.</li>
<li>If expired, it <strong>calls the refresh token API</strong> to get a new access token.</li>
<li>Stores the new access token and proceeds with the original API request.</li>
</ul>
<h3><strong>Implementation Steps</strong></h3>
<ol>
<li>
<p><strong>Store Tokens Securely</strong>:</p>
<ul>
<li>Store the <strong>access token</strong> in memory (or localStorage if necessary).</li>
<li>Store the <strong>refresh token</strong> in <strong>HttpOnly Secure Cookies</strong> (so it's not accessible via JavaScript).</li>
</ul>
</li>
<li>
<p><strong>Intercept Requests (Axios Example)</strong>:</p>
<ul>
<li>Use an <strong>Axios interceptor</strong> (or similar for Fetch API) to check token validity before each request.</li>
</ul>
</li>
</ol>
<h4><strong>Code Example (React + Axios)</strong></h4>
<pre><code class="language-javascript">import axios from 'axios';

// Create Axios instance
const api = axios.create({
  baseURL: 'https://your-api.com',
  withCredentials: true,  // Important for sending cookies
});

// Request interceptor for automatic refresh
api.interceptors.request.use(
  async (config) =&gt; {
    let accessToken = localStorage.getItem('accessToken');

    // Check if token is expired
    if (isTokenExpired(accessToken)) {
      accessToken = await refreshToken();
    }

    // Attach new access token to request
    config.headers.Authorization = `Bearer ${accessToken}`;
    return config;
  },
  (error) =&gt; Promise.reject(error)
);

// Function to refresh token
async function refreshToken() {
  try {
    const response = await axios.post('https://your-api.com/refresh-token', {}, { withCredentials: true });
    const { accessToken } = response.data;
    localStorage.setItem('accessToken', accessToken);
    return accessToken;
  } catch (error) {
    console.error('Session expired. Please log in again.');
    // Redirect to login
  }
}

// Function to check if token is expired
function isTokenExpired(token) {
  if (!token) return true;
  const { exp } = JSON.parse(atob(token.split('.')[1]));
  return exp &lt; Date.now() / 1000;
}

export default api;
</code></pre>
<hr>
<h3>✅ <strong>Pros of Client-Managed Approach</strong></h3>
<ul>
<li><strong>Lower backend load</strong> (tokens are refreshed only when needed).</li>
<li><strong>Faster responses</strong> as API calls don’t wait for the server to refresh tokens.</li>
<li>Works well for <strong>frontend-heavy</strong> applications.</li>
</ul>
<h3>❌ <strong>Cons</strong></h3>
<ul>
<li>Relies on <strong>client storage</strong>, which is <strong>less secure</strong> than backend-managed solutions.</li>
<li>More logic on the client side.</li>
</ul>
<hr>
<h2>2️⃣ <strong>Backend-Managed Token Refresh (Best for Secure APIs)</strong></h2>
<blockquote>
<p>The backend checks the token's validity and refreshes <strong>before every API response</strong>.</p>
</blockquote>
<h3><strong>How it Works</strong></h3>
<ol>
<li>The client <strong>sends the access token</strong> in the request.</li>
<li>The backend:
<ul>
<li>Validates the access token.</li>
<li>If expired, <strong>uses the refresh token</strong> (sent via <strong>cookies</strong>) to get a new access token.</li>
<li>Sends the new <strong>access + refresh token</strong> in the API response.</li>
</ul>
</li>
<li>The client updates the stored tokens.</li>
</ol>
<hr>
<h3><strong>Implementation Steps</strong></h3>
<ol>
<li><strong>Client sends access token (or gets auto-refreshed)</strong></li>
<li><strong>Backend verifies token &amp; refreshes if expired</strong></li>
<li><strong>Backend responds with new access token (if refreshed)</strong></li>
</ol>
<h4><strong>Backend Code Example (Node.js + Express)</strong></h4>
<pre><code class="language-javascript">app.use(async (req, res, next) =&gt; {
  let accessToken = req.headers.authorization?.split(" ")[1];
  
  if (!accessToken) return res.sendStatus(401);

  try {
    // Verify access token
    jwt.verify(accessToken, ACCESS_SECRET);
    return next(); // Token valid, proceed with API request
  } catch (err) {
    if (err.name === 'TokenExpiredError') {
      // Try to refresh token
      const refreshToken = req.cookies.refreshToken;
      if (!refreshToken) return res.sendStatus(403); // No refresh token, force login

      try {
        const payload = jwt.verify(refreshToken, REFRESH_SECRET);
        const newAccessToken = jwt.sign({ userId: payload.userId }, ACCESS_SECRET, { expiresIn: '15m' });

        // Send new token in response headers
        res.setHeader('Authorization', `Bearer ${newAccessToken}`);
        req.headers.authorization = `Bearer ${newAccessToken}`; // Set for next middleware
        return next();
      } catch (refreshErr) {
        return res.sendStatus(403); // Refresh token invalid, force login
      }
    } else {
      return res.sendStatus(401);
    }
  }
});
</code></pre>
<hr>
<h3>✅ <strong>Pros of Backend-Managed Approach</strong></h3>
<ul>
<li><strong>More secure</strong> (refresh logic is handled on the server).</li>
<li>Client doesn’t have to manage token refresh logic.</li>
<li>Works well for <strong>backend-heavy</strong> applications or APIs.</li>
</ul>
<h3>❌ <strong>Cons</strong></h3>
<ul>
<li>Every API call might involve token refresh (adds latency).</li>
<li>Increases <strong>backend load</strong> due to frequent refresh token checks.</li>
</ul>
<hr>
<h2>🚀 <strong>Which One to Choose?</strong></h2>

Feature | Client-Managed Refresh | Backend-Managed Refresh
-- | -- | --
Security | 🔸 Moderate (tokens stored on client) | ✅ High (tokens refreshed on backend)
Performance | ✅ Faster (refresh only when needed) | 🔸 Slightly slower (refresh checked in backend)
Backend Load | ✅ Lower load | 🔸 Higher load
Works for Web Apps | ✅ Yes | ✅ Yes
Works for APIs | 🔸 Requires client handling | ✅ Fully managed
Best for... | Frontend-heavy apps | Secure API systems


<h3><strong>My Recommendation</strong></h3>
<ol>
<li>If you want <strong>better security</strong>, go for <strong>backend-managed</strong>.</li>
<li>If you need <strong>better performance</strong>, use <strong>client-managed</strong> with refresh before API calls.</li>
</ol>
