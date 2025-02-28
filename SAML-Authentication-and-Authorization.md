<html><head></head><body><h1><strong>System Design: SAML Authentication and Authorization</strong></h1>
<h2><strong>1. Overview</strong></h2>
<p>SAML (<strong>Security Assertion Markup Language</strong>) is an <strong>XML-based</strong> authentication and authorization protocol used for <strong>Single Sign-On (SSO)</strong>. It allows users to log in once and access multiple applications without re-entering credentials.</p>
<p>🔹 Example: Logging into multiple enterprise applications (e.g., Google Workspace, AWS, Salesforce) using a single corporate identity provider (IdP).</p>
<hr>
<h2><strong>2. Functional &amp; Non-Functional Requirements</strong></h2>
<h3><strong>Functional Requirements</strong></h3>
<p>✅ Users can log in using a <strong>Single Sign-On (SSO)</strong> mechanism.<br>
✅ The system must support an <strong>Identity Provider (IdP)</strong> and <strong>Service Provider (SP)</strong>.<br>
✅ Authentication requests are sent via <strong>SAML Assertions (XML-based messages)</strong>.<br>
✅ Users can access multiple applications without re-authenticating.<br>
✅ Users can log out, and their session is invalidated across all applications.</p>
<h3><strong>Non-Functional Requirements</strong></h3>
<p>⚡ <strong>Security</strong> – Use <strong>signed and encrypted assertions</strong>, prevent replay attacks.<br>
⚡ <strong>Scalability</strong> – Supports multiple service providers and federated identities.<br>
⚡ <strong>Performance</strong> – Optimized SAML response handling to avoid latency.<br>
⚡ <strong>Availability</strong> – Redundant IdP setups to ensure reliability.<br>
⚡ <strong>Compliance</strong> – Supports <strong>GDPR, HIPAA, and enterprise security policies</strong>.</p>
<hr>
<h2><strong>3. High-Level Design (HLD)</strong></h2>
<h3><strong>Architecture Components</strong></h3>
<ol>
<li><strong>User (Employee/Customer)</strong> – Initiates login using SSO.</li>
<li><strong>Identity Provider (IdP)</strong> – Authenticates users and issues SAML assertions.</li>
<li><strong>Service Provider (SP)</strong> – Validates assertions and grants access to the application.</li>
<li><strong>SAML Assertions</strong> – Contains authentication and authorization details (signed XML).</li>
<li><strong>SSO Session Management</strong> – Manages active sessions across applications.</li>
</ol>
<h3><strong>SAML Authentication Flow</strong></h3>
<ol>
<li><strong>User Accesses a Service Provider (SP)</strong> – The user tries to access a protected resource.</li>
<li><strong>SP Redirects to IdP</strong> – The SP generates a <strong>SAML AuthnRequest</strong> and redirects the user.</li>
<li><strong>User Authenticates with IdP</strong> – The user enters credentials at the IdP.</li>
<li><strong>IdP Issues a SAML Assertion</strong> – If authentication is successful, the IdP generates a signed <strong>SAML Response</strong>.</li>
<li><strong>SP Validates the Assertion</strong> – The SP verifies the response signature and user details.</li>
<li><strong>User Gains Access</strong> – The SP grants access to the protected resource.</li>
<li><strong>SSO Session Maintained</strong> – The user remains logged in across multiple SPs.</li>
<li><strong>Logout (Single Logout – SLO)</strong> – Logging out at IdP logs the user out from all SPs.</li>
</ol>
<hr>
<h2><strong>4. Low-Level Design (LLD)</strong></h2>
<h3><strong>Database Schema</strong></h3>
<pre><code class="language-sql">CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE saml_sessions (
    session_id UUID PRIMARY KEY,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    sp_entity_id VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL
);
</code></pre>
<h3><strong>API Endpoints</strong></h3>

Method | Endpoint | Description
-- | -- | --
GET | /sso/login | Redirects user to IdP for authentication
POST | /sso/callback | Handles IdP response (SAML Assertion)
GET | /protected | Access protected resource (validates session)
POST | /sso/logout | Logs the user out from all sessions


<hr>
<h2><strong>6. Diagrams</strong></h2>
<h3><strong>Flowchart – SAML Authentication Workflow</strong></h3>

<p>Here is the <strong>SAML Authentication Flowchart</strong>:</p>
<p><img src="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/saml.png" alt="SAML Authentication Flow"></p>
<p><a href="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/saml.png">View or edit this diagram in Whimsical.</a></p>
<hr>
<h2><strong>7. Code Implementation (Node.js + Express + SAML2)</strong></h2>
<h3><strong>1. Install Dependencies</strong></h3>
<pre><code class="language-bash">npm install express passport passport-saml express-session xml2js dotenv
</code></pre>
<h3><strong>2. Setup Express Server with SAML Authentication</strong></h3>
<pre><code class="language-javascript">require("dotenv").config();
const express = require("express");
const session = require("express-session");
const passport = require("passport");
const SamlStrategy = require("passport-saml").Strategy;

const app = express();

// Session setup
app.use(session({ secret: "saml_secret", resave: false, saveUninitialized: true }));
app.use(passport.initialize());
app.use(passport.session());

// SAML Strategy Configuration
passport.use(
  new SamlStrategy(
    {
      entryPoint: process.env.SAML_ENTRY_POINT,
      issuer: process.env.SAML_ISSUER,
      cert: process.env.SAML_CERT, // Public certificate from IdP
      callbackUrl: process.env.SAML_CALLBACK_URL,
    },
    (profile, done) =&gt; done(null, profile)
  )
);

passport.serializeUser((user, done) =&gt; done(null, user));
passport.deserializeUser((user, done) =&gt; done(null, user));

// SAML Routes
app.get("/sso/login", passport.authenticate("saml"));
app.post("/sso/callback", passport.authenticate("saml", { failureRedirect: "/" }), (req, res) =&gt; {
  res.redirect("/profile");
});

app.get("/profile", (req, res) =&gt; {
  if (!req.isAuthenticated()) return res.status(401).json({ message: "Unauthorized" });
  res.json({ user: req.user });
});

app.post("/sso/logout", (req, res) =&gt; {
  req.logout(() =&gt; res.json({ message: "Logged out from SAML session" }));
});

app.listen(3000, () =&gt; console.log("Server running on port 3000"));
</code></pre>
<hr>

### **SAML Assertion Structure (XML Example)**  
```xml
<saml:Assertion xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion">
    <saml:Issuer>https://idp.example.com</saml:Issuer>
    <saml:Subject>
        <saml:NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">
            user@example.com
        </saml:NameID>
    </saml:Subject>
    <saml:AttributeStatement>
        <saml:Attribute Name="Role">
            <saml:AttributeValue>Admin</saml:AttributeValue>
        </saml:Attribute>
    </saml:AttributeStatement>
</saml:Assertion>
```

---

## **5. Trade-offs & Scalability**  

| Factor | Trade-off |
|--------|----------|
| **Scalability** | Can support multiple SPs but requires federated identity management. |
| **Security** | Requires **digital signatures, encryption, and proper session handling**. |
| **Performance** | XML-based communication is slower than JWT-based authentication. |
| **Compliance** | Enterprises prefer SAML for **corporate SSO and security policies**. |

---

## **8. Conclusion**  
SAML is the **enterprise standard** for **SSO and federated identity management**, widely used in **corporate and government environments**. It provides **secure authentication** but has **higher complexity** and **overhead** than OAuth 2.0 or JWT-based authentication.  

Would you like me to add **SAML metadata configuration or multi-provider support**? 🚀