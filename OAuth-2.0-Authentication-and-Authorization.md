<html><head></head><body><h1><strong>System Design: OAuth 2.0 Authentication and Authorization</strong></h1>
<h2><strong>1. Overview</strong></h2>
<p>OAuth 2.0 is an <strong>authorization framework</strong> that enables third-party applications to access user data from another service <strong>without exposing user credentials</strong>. It is widely used for authentication in <strong>APIs, Single Sign-On (SSO), and third-party integrations</strong>.</p>
<p>🔹 Example: Logging into a website using <strong>Google, Facebook, or GitHub</strong> credentials.</p>
<hr>
<h2><strong>2. Functional &amp; Non-Functional Requirements</strong></h2>
<h3><strong>Functional Requirements</strong></h3>
<p>✅ Users can log in using an OAuth provider (Google, GitHub, etc.).<br>
✅ The system must support multiple OAuth providers.<br>
✅ Access tokens are issued and validated before granting access.<br>
✅ Tokens have expiration times and can be refreshed.<br>
✅ Users can revoke permissions at any time.</p>
<h3><strong>Non-Functional Requirements</strong></h3>
<p>⚡ <strong>Security</strong> – Use HTTPS, PKCE (for public clients), secure token storage.<br>
⚡ <strong>Scalability</strong> – Handle multiple OAuth providers with token validation.<br>
⚡ <strong>Performance</strong> – Optimize token verification with caching.<br>
⚡ <strong>Compliance</strong> – Follow GDPR and data privacy laws.<br>
⚡ <strong>User Experience</strong> – Seamless authentication flow with minimal user friction.</p>
<hr>
<h2><strong>3. High-Level Design (HLD)</strong></h2>
<h3><strong>Architecture Components</strong></h3>
<ol>
<li><strong>Client (Web/Mobile App)</strong> – Initiates authentication with an OAuth provider.</li>
<li><strong>OAuth Provider (Google, GitHub, etc.)</strong> – Authenticates users and issues tokens.</li>
<li><strong>Authorization Server</strong> – Manages OAuth flows, stores tokens, and handles access control.</li>
<li><strong>Resource Server (API, Backend Service)</strong> – Verifies access tokens before granting access.</li>
</ol>
<h3><strong>OAuth 2.0 Workflow</strong></h3>
<ol>
<li><strong>User Initiates Login</strong> – Redirects to the OAuth provider (e.g., Google).</li>
<li><strong>User Grants Permission</strong> – OAuth provider asks the user to authorize access.</li>
<li><strong>Authorization Code Exchange</strong> – The client receives an authorization code.</li>
<li><strong>Access Token Request</strong> – The client exchanges the code for an <strong>access token</strong>.</li>
<li><strong>Access Protected Resources</strong> – The access token is used to access APIs.</li>
<li><strong>Token Expiry &amp; Refresh</strong> – Refresh tokens can be used to get new access tokens.</li>
<li><strong>Logout &amp; Revocation</strong> – Users can revoke access at any time.</li>
</ol>
<hr>
<h2><strong>4. Low-Level Design (LLD)</strong></h2>
<h3><strong>Database Schema</strong></h3>
<pre><code class="language-sql">CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    oauth_provider VARCHAR(50) NOT NULL,
    oauth_id VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    profile_picture TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE oauth_tokens (
    id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    access_token TEXT NOT NULL,
    refresh_token TEXT,
    expires_at TIMESTAMP NOT NULL
);
</code></pre>
<h3><strong>API Endpoints</strong></h3>

Method | Endpoint | Description
-- | -- | --
GET | /auth/google | Redirects to Google OAuth login
GET | /auth/callback | Handles OAuth provider response
GET | /profile | Fetches user profile (protected route)
POST | /logout | Revokes access token and logs out


<hr>
<h2><strong>6. Diagrams</strong></h2>
<h3><strong>Flowchart – OAuth 2.0 Authentication Workflow</strong></h3>
<p>I will generate a <strong>flowchart</strong> to visualize the OAuth authentication flow.</p>
<p>Creating now... 🎨</p>

<p>Here is the <strong>OAuth 2.0 Authentication Flowchart</strong>:</p>
<p><img src="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/oath.png" alt="OAuth 2.0 Authentication Flow"></p>
<p><a href="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/oath.png">View or edit this diagram in Whimsical.</a></p>
<hr>
<h2><strong>7. Code Implementation (Node.js + Express + Passport.js + Google OAuth)</strong></h2>
<h3><strong>1. Install Dependencies</strong></h3>
<pre><code class="language-bash">npm install express passport passport-google-oauth20 express-session dotenv
</code></pre>
<h3><strong>2. Setup Express Server with Google OAuth</strong></h3>
<pre><code class="language-javascript">require("dotenv").config();
const express = require("express");
const passport = require("passport");
const session = require("express-session");
const GoogleStrategy = require("passport-google-oauth20").Strategy;

const app = express();

// Session setup
app.use(session({ secret: "mysecret", resave: false, saveUninitialized: true }));

// Initialize Passport
app.use(passport.initialize());
app.use(passport.session());

// Configure Google OAuth
passport.use(
  new GoogleStrategy(
    {
      clientID: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
      callbackURL: "/auth/callback",
    },
    (accessToken, refreshToken, profile, done) =&gt; {
      return done(null, profile);
    }
  )
);

passport.serializeUser((user, done) =&gt; {
  done(null, user);
});
passport.deserializeUser((user, done) =&gt; {
  done(null, user);
});

// OAuth Routes
app.get("/auth/google", passport.authenticate("google", { scope: ["profile", "email"] }));
app.get("/auth/callback", passport.authenticate("google", { failureRedirect: "/" }), (req, res) =&gt; {
  res.redirect("/profile");
});

app.get("/profile", (req, res) =&gt; {
  if (!req.isAuthenticated()) return res.status(401).json({ message: "Unauthorized" });
  res.json({ user: req.user });
});

app.post("/logout", (req, res) =&gt; {
  req.logout(() =&gt; res.json({ message: "Logged out" }));
});

app.listen(3000, () =&gt; console.log("Server running on port 3000"));
</code></pre>
<hr>
<h2><strong>8. Conclusion</strong></h2>
<p>OAuth 2.0 is the <strong>gold standard</strong> for secure authentication in modern web applications. It enables seamless <strong>third-party logins</strong>, enhances <strong>security</strong>, and improves <strong>user experience</strong> while providing fine-grained control over permissions.</p>
<p>Would you like me to add anything, such as <strong>PKCE implementation for mobile apps</strong> or <strong>OAuth with multiple providers</strong>? 🚀</p></body></html># **System Design: OAuth 2.0 Authentication and Authorization**  

## **1. Overview**  
OAuth 2.0 is an **authorization framework** that enables third-party applications to access user data from another service **without exposing user credentials**. It is widely used for authentication in **APIs, Single Sign-On (SSO), and third-party integrations**.  

🔹 Example: Logging into a website using **Google, Facebook, or GitHub** credentials.  

---

## **2. Functional & Non-Functional Requirements**  

### **Functional Requirements**  
✅ Users can log in using an OAuth provider (Google, GitHub, etc.).  
✅ The system must support multiple OAuth providers.  
✅ Access tokens are issued and validated before granting access.  
✅ Tokens have expiration times and can be refreshed.  
✅ Users can revoke permissions at any time.  

### **Non-Functional Requirements**  
⚡ **Security** – Use HTTPS, PKCE (for public clients), secure token storage.  
⚡ **Scalability** – Handle multiple OAuth providers with token validation.  
⚡ **Performance** – Optimize token verification with caching.  
⚡ **Compliance** – Follow GDPR and data privacy laws.  
⚡ **User Experience** – Seamless authentication flow with minimal user friction.  

---

## **3. High-Level Design (HLD)**  

### **Architecture Components**  
1. **Client (Web/Mobile App)** – Initiates authentication with an OAuth provider.  
2. **OAuth Provider (Google, GitHub, etc.)** – Authenticates users and issues tokens.  
3. **Authorization Server** – Manages OAuth flows, stores tokens, and handles access control.  
4. **Resource Server (API, Backend Service)** – Verifies access tokens before granting access.  

### **OAuth 2.0 Workflow**  
1. **User Initiates Login** – Redirects to the OAuth provider (e.g., Google).  
2. **User Grants Permission** – OAuth provider asks the user to authorize access.  
3. **Authorization Code Exchange** – The client receives an authorization code.  
4. **Access Token Request** – The client exchanges the code for an **access token**.  
5. **Access Protected Resources** – The access token is used to access APIs.  
6. **Token Expiry & Refresh** – Refresh tokens can be used to get new access tokens.  
7. **Logout & Revocation** – Users can revoke access at any time.  

---

## **4. Low-Level Design (LLD)**  

### **Database Schema**  
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    oauth_provider VARCHAR(50) NOT NULL,
    oauth_id VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    profile_picture TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE oauth_tokens (
    id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    access_token TEXT NOT NULL,
    refresh_token TEXT,
    expires_at TIMESTAMP NOT NULL
);
```

### **API Endpoints**  

| Method | Endpoint         | Description |
|--------|-----------------|-------------|
| GET    | `/auth/google`  | Redirects to Google OAuth login |
| GET    | `/auth/callback` | Handles OAuth provider response |
| GET    | `/profile`       | Fetches user profile (protected route) |
| POST   | `/logout`        | Revokes access token and logs out |

### **Token Storage Options**  
- **Access tokens** – Stored in memory, Redis, or HTTP-only cookies.  
- **Refresh tokens** – Stored securely in the database.  

### **OAuth 2.0 Grant Types**  
1. **Authorization Code Flow** (recommended for web apps).  
2. **Implicit Flow** (deprecated due to security issues).  
3. **Client Credentials Flow** (for machine-to-machine authentication).  
4. **Password Grant** (not recommended, only for first-party clients).  

---

## **5. Trade-offs & Scalability**  

| Factor | Trade-off |
|--------|----------|
| **Scalability** | OAuth is scalable but requires efficient token storage. |
| **Security** | PKCE, HTTPS, and refresh tokens mitigate attacks. |
| **Performance** | Caching tokens improves API response times. |
| **Compliance** | OAuth helps with GDPR compliance, but requires proper user consent tracking. |

---

## **6. Diagrams**  

### **Flowchart – OAuth 2.0 Authentication Workflow**  
I will generate a **flowchart** to visualize the OAuth authentication flow.  

Creating now... 🎨

Here is the **OAuth 2.0 Authentication Flowchart**:  

![OAuth 2.0 Authentication Flow](https://imgr.whimsical.com/thumbnails/Bq3JE3NLnrSZP4R8jFCLwz/GNFURCM7nb2V5ZQ8aYvQ4o)  

[[View or edit this diagram in Whimsical.](https://whimsical.com/oauth-2-0-authentication-flow-Bq3JE3NLnrSZP4R8jFCLwz?ref=chatgpt)](https://whimsical.com/oauth-2-0-authentication-flow-Bq3JE3NLnrSZP4R8jFCLwz?ref=chatgpt)  

---

## **7. Code Implementation (Node.js + Express + Passport.js + Google OAuth)**  

### **1. Install Dependencies**  
```bash
npm install express passport passport-google-oauth20 express-session dotenv
```

### **2. Setup Express Server with Google OAuth**  
```javascript
require("dotenv").config();
const express = require("express");
const passport = require("passport");
const session = require("express-session");
const GoogleStrategy = require("passport-google-oauth20").Strategy;

const app = express();

// Session setup
app.use(session({ secret: "mysecret", resave: false, saveUninitialized: true }));

// Initialize Passport
app.use(passport.initialize());
app.use(passport.session());

// Configure Google OAuth
passport.use(
  new GoogleStrategy(
    {
      clientID: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
      callbackURL: "/auth/callback",
    },
    (accessToken, refreshToken, profile, done) => {
      return done(null, profile);
    }
  )
);

passport.serializeUser((user, done) => {
  done(null, user);
});
passport.deserializeUser((user, done) => {
  done(null, user);
});

// OAuth Routes
app.get("/auth/google", passport.authenticate("google", { scope: ["profile", "email"] }));
app.get("/auth/callback", passport.authenticate("google", { failureRedirect: "/" }), (req, res) => {
  res.redirect("/profile");
});

app.get("/profile", (req, res) => {
  if (!req.isAuthenticated()) return res.status(401).json({ message: "Unauthorized" });
  res.json({ user: req.user });
});

app.post("/logout", (req, res) => {
  req.logout(() => res.json({ message: "Logged out" }));
});

app.listen(3000, () => console.log("Server running on port 3000"));
```

---

## **8. Conclusion**  
OAuth 2.0 is the **gold standard** for secure authentication in modern web applications. It enables seamless **third-party logins**, enhances **security**, and improves **user experience** while providing fine-grained control over permissions.  

Would you like me to add anything, such as **PKCE implementation for mobile apps** or **OAuth with multiple providers**? 🚀