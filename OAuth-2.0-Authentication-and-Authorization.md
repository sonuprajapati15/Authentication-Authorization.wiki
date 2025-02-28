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

## **8. Conclusion**  
OAuth 2.0 is the **gold standard** for secure authentication in modern web applications. It enables seamless **third-party logins**, enhances **security**, and improves **user experience** while providing fine-grained control over permissions.  
