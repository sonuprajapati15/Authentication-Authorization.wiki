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
<p>I will generate a <strong>flowchart</strong> to visualize the SAML authentication flow.</p>
<p>Creating now... 🎨</p>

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
<h2><strong>8. Conclusion</strong></h2>
<p>SAML is the <strong>enterprise standard</strong> for <strong>SSO and federated identity management</strong>, widely used in <strong>corporate and government environments</strong>. It provides <strong>secure authentication</strong> but has <strong>higher complexity</strong> and <strong>overhead</strong> than OAuth 2.0 or JWT-based authentication.</p>
<p>Would you like me to add <strong>SAML metadata configuration or multi-provider support</strong>? 🚀</p></body></html># **System Design: SAML Authentication and Authorization**  

## **1. Overview**  
SAML (**Security Assertion Markup Language**) is an **XML-based** authentication and authorization protocol used for **Single Sign-On (SSO)**. It allows users to log in once and access multiple applications without re-entering credentials.  

🔹 Example: Logging into multiple enterprise applications (e.g., Google Workspace, AWS, Salesforce) using a single corporate identity provider (IdP).  

---

## **2. Functional & Non-Functional Requirements**  

### **Functional Requirements**  
✅ Users can log in using a **Single Sign-On (SSO)** mechanism.  
✅ The system must support an **Identity Provider (IdP)** and **Service Provider (SP)**.  
✅ Authentication requests are sent via **SAML Assertions (XML-based messages)**.  
✅ Users can access multiple applications without re-authenticating.  
✅ Users can log out, and their session is invalidated across all applications.  

### **Non-Functional Requirements**  
⚡ **Security** – Use **signed and encrypted assertions**, prevent replay attacks.  
⚡ **Scalability** – Supports multiple service providers and federated identities.  
⚡ **Performance** – Optimized SAML response handling to avoid latency.  
⚡ **Availability** – Redundant IdP setups to ensure reliability.  
⚡ **Compliance** – Supports **GDPR, HIPAA, and enterprise security policies**.  

---

## **3. High-Level Design (HLD)**  

### **Architecture Components**  
1. **User (Employee/Customer)** – Initiates login using SSO.  
2. **Identity Provider (IdP)** – Authenticates users and issues SAML assertions.  
3. **Service Provider (SP)** – Validates assertions and grants access to the application.  
4. **SAML Assertions** – Contains authentication and authorization details (signed XML).  
5. **SSO Session Management** – Manages active sessions across applications.  

### **SAML Authentication Flow**  
1. **User Accesses a Service Provider (SP)** – The user tries to access a protected resource.  
2. **SP Redirects to IdP** – The SP generates a **SAML AuthnRequest** and redirects the user.  
3. **User Authenticates with IdP** – The user enters credentials at the IdP.  
4. **IdP Issues a SAML Assertion** – If authentication is successful, the IdP generates a signed **SAML Response**.  
5. **SP Validates the Assertion** – The SP verifies the response signature and user details.  
6. **User Gains Access** – The SP grants access to the protected resource.  
7. **SSO Session Maintained** – The user remains logged in across multiple SPs.  
8. **Logout (Single Logout – SLO)** – Logging out at IdP logs the user out from all SPs.  

---

## **4. Low-Level Design (LLD)**  

### **Database Schema**  
```sql
CREATE TABLE users (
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
```

### **API Endpoints**  

| Method | Endpoint       | Description |
|--------|---------------|-------------|
| GET    | `/sso/login`  | Redirects user to IdP for authentication |
| POST   | `/sso/callback` | Handles IdP response (SAML Assertion) |
| GET    | `/protected`  | Access protected resource (validates session) |
| POST   | `/sso/logout` | Logs the user out from all sessions |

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

## **6. Diagrams**  

### **Flowchart – SAML Authentication Workflow**  
I will generate a **flowchart** to visualize the SAML authentication flow.  

Creating now... 🎨

Here is the **SAML Authentication Flowchart**:  

![SAML Authentication Flow](https://imgr.whimsical.com/thumbnails/YNVj3jJ2Q4pvpbDqn9Lr1i/2JgWwfhqzjSjQk4MyAcfJo)  

[[View or edit this diagram in Whimsical.](https://whimsical.com/saml-authentication-flow-YNVj3jJ2Q4pvpbDqn9Lr1i?ref=chatgpt)](https://whimsical.com/saml-authentication-flow-YNVj3jJ2Q4pvpbDqn9Lr1i?ref=chatgpt)  

---

## **7. Code Implementation (Node.js + Express + SAML2)**  

### **1. Install Dependencies**  
```bash
npm install express passport passport-saml express-session xml2js dotenv
```

### **2. Setup Express Server with SAML Authentication**  
```javascript
require("dotenv").config();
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
    (profile, done) => done(null, profile)
  )
);

passport.serializeUser((user, done) => done(null, user));
passport.deserializeUser((user, done) => done(null, user));

// SAML Routes
app.get("/sso/login", passport.authenticate("saml"));
app.post("/sso/callback", passport.authenticate("saml", { failureRedirect: "/" }), (req, res) => {
  res.redirect("/profile");
});

app.get("/profile", (req, res) => {
  if (!req.isAuthenticated()) return res.status(401).json({ message: "Unauthorized" });
  res.json({ user: req.user });
});

app.post("/sso/logout", (req, res) => {
  req.logout(() => res.json({ message: "Logged out from SAML session" }));
});

app.listen(3000, () => console.log("Server running on port 3000"));
```

---

## **8. Conclusion**  
SAML is the **enterprise standard** for **SSO and federated identity management**, widely used in **corporate and government environments**. It provides **secure authentication** but has **higher complexity** and **overhead** than OAuth 2.0 or JWT-based authentication.  

Would you like me to add **SAML metadata configuration or multi-provider support**? 🚀