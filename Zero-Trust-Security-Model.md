<html><head></head><body><h1><strong>System Design: Zero Trust Security Model</strong></h1>
<h2><strong>1. Overview</strong></h2>
<p>The <strong>Zero Trust Security Model (ZTSM)</strong> is a security framework that assumes <strong>no entity—inside or outside the network—should be trusted by default</strong>. Every request must be <strong>verified, authenticated, and continuously monitored</strong> before access is granted.</p>
<p>🔹 <strong>Core Principle:</strong> <strong>"Never Trust, Always Verify."</strong></p>
<p>🔹 <strong>Why Zero Trust?</strong><br>
✅ Prevents <strong>insider threats</strong> and lateral movement of attackers.<br>
✅ Protects against <strong>data breaches</strong> and unauthorized access.<br>
✅ Enforces <strong>least privilege</strong> access for users, devices, and applications.</p>
<hr>
<h2><strong>2. Functional &amp; Non-Functional Requirements</strong></h2>
<h3><strong>Functional Requirements</strong></h3>
<p>✅ <strong>Identity Verification</strong> – Authenticate users with <strong>Multi-Factor Authentication (MFA)</strong>.<br>
✅ <strong>Device Trust</strong> – Ensure only secure, <strong>compliant devices</strong> can access resources.<br>
✅ <strong>Least Privilege Access</strong> – Grant access <strong>dynamically based on policies</strong>.<br>
✅ <strong>Continuous Monitoring</strong> – Analyze user behavior and <strong>re-evaluate access</strong>.<br>
✅ <strong>Micro-Segmentation</strong> – Restrict lateral movement <strong>between network resources</strong>.<br>
✅ <strong>Logging &amp; Auditing</strong> – Track all access requests for <strong>security analytics</strong>.</p>
<h3><strong>Non-Functional Requirements</strong></h3>
<p>⚡ <strong>Security</strong> – Enforce <strong>end-to-end encryption, strong authentication, and anomaly detection</strong>.<br>
⚡ <strong>Scalability</strong> – Support large-scale deployments across <strong>cloud and on-premise</strong> environments.<br>
⚡ <strong>Performance</strong> – Minimize authentication delays with <strong>caching and smart policies</strong>.<br>
⚡ <strong>Compliance</strong> – Ensure <strong>GDPR, HIPAA, SOC2 compliance</strong> for security and privacy.<br>
⚡ <strong>Flexibility</strong> – Adapt to <strong>hybrid and multi-cloud environments</strong>.</p>
<hr>
<h2><strong>3. High-Level Design (HLD)</strong></h2>
<h3><strong>Architecture Components</strong></h3>
<ol>
<li><strong>Identity Provider (IdP)</strong> – Authenticates users and enforces MFA.</li>
<li><strong>Policy Decision Point (PDP)</strong> – Evaluates access policies dynamically.</li>
<li><strong>Policy Enforcement Point (PEP)</strong> – Intercepts requests and verifies authorization.</li>
<li><strong>Device Trust Engine</strong> – Ensures that only secure devices can access resources.</li>
<li><strong>Behavioral Analytics</strong> – Uses AI/ML to detect <strong>anomalous activity</strong>.</li>
<li><strong>Micro-Segmentation Controller</strong> – Restricts lateral movement within networks.</li>
<li><strong>Logging &amp; Security Information and Event Management (SIEM)</strong> – Monitors access logs for threats.</li>
</ol>
<h3><strong>Zero Trust Workflow</strong></h3>
<ol>
<li><strong>User requests access</strong> → Sends request with credentials &amp; device info.</li>
<li><strong>Identity &amp; Device Verification</strong> → MFA + Device Trust Check.</li>
<li><strong>Policy Evaluation</strong> → The system checks <strong>role, device, location, risk score</strong>.</li>
<li><strong>Access Decision</strong> → If conditions are met, access is <strong>granted with least privilege</strong>.</li>
<li><strong>Continuous Monitoring</strong> → Behavior is analyzed for <strong>suspicious activity</strong>.</li>
<li><strong>Dynamic Enforcement</strong> → If risk is detected, <strong>access is revoked or re-authenticated</strong>.</li>
</ol>
<hr>
<h2><strong>4. Low-Level Design (LLD)</strong></h2>
<h3><strong>Database Schema</strong></h3>
<pre><code class="language-sql">CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role VARCHAR(50),
    mfa_enabled BOOLEAN DEFAULT TRUE
);

CREATE TABLE devices (
    id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    device_id VARCHAR(255) UNIQUE NOT NULL,
    os VARCHAR(50),
    last_seen TIMESTAMP
);

CREATE TABLE access_policies (
    id SERIAL PRIMARY KEY,
    role VARCHAR(50) NOT NULL,
    resource VARCHAR(255) NOT NULL,
    condition TEXT NOT NULL
);

CREATE TABLE access_logs (
    id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id),
    resource VARCHAR(255),
    action VARCHAR(50),
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20)
);
</code></pre>
<h3><strong>Policy Examples</strong></h3>

Role | Resource | Condition | Rule Explanation
-- | -- | -- | --
Admin | /admin-panel | Device is corporate-managed | Only secure devices can access admin panel
HR | /payroll | Location is corporate network | HR staff can only access payroll from office
User | /sensitive-doc | MFA is verified | Users need MFA for sensitive files
Manager | /dashboard | Risk Score < 50 | Managers with normal behavior can access


<hr>
<h2><strong>6. Diagrams</strong></h2>
<p><img src="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/ztsm.png" alt="Zero Trust Security Flow"></p>
<p><a href="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/ztsm.png">View or edit this diagram in Whimsical.</a></p>
<hr>
<h2><strong>7. Code Implementation (Node.js + Express + JWT + Zero Trust Policies)</strong></h2>
<h3><strong>1. Install Dependencies</strong></h3>
<pre><code class="language-bash">npm install express bcrypt jsonwebtoken dotenv
</code></pre>
<h3><strong>2. Setup Express Server with Zero Trust Policies</strong></h3>
<pre><code class="language-javascript">require("dotenv").config();
const express = require("express");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");

const app = express();
app.use(express.json());

// Mock Users &amp; Policies
const users = [
  { id: 1, username: "admin", passwordHash: bcrypt.hashSync("password", 10), role: "admin", mfaEnabled: true, deviceTrusted: true }
];

const zeroTrustPolicies = [
  { resource: "/admin-panel", condition: "mfa_verified &amp;&amp; device_trusted" },
  { resource: "/sensitive-doc", condition: "mfa_verified" }
];

// Zero Trust Middleware
const authorize = (resource) =&gt; (req, res, next) =&gt; {
  const token = req.headers.authorization?.split(" ")[1];
  const user = jwt.verify(token, process.env.JWT_SECRET);
  const policy = zeroTrustPolicies.find(p =&gt; p.resource === resource);

  if (!policy || !(user.mfaVerified &amp;&amp; user.deviceTrusted)) {
    return res.status(403).json({ message: "Access Denied" });
  }
  next();
};

// Protected Route
app.get("/admin-panel", authorize("/admin-panel"), (req, res) =&gt; res.json({ message: "Admin Panel Access Granted" }));

app.listen(3000, () =&gt; console.log("Zero Trust Server running on port 3000"));
</code></pre>
<hr>

---

## **5. Trade-offs & Scalability**  

| Factor | Trade-off |
|--------|----------|
| **Security** | Strongest security model, but requires careful policy management. |
| **Performance** | Continuous verification may slow requests; caching helps. |
| **Flexibility** | Adapts to hybrid environments, but complex to implement. |
| **Scalability** | Works well for enterprises, but requires **distributed enforcement points**. |


---

## **8. Conclusion**  
The **Zero Trust Security Model** provides **the highest level of security** by ensuring **continuous authentication & least privilege access**. It is ideal for **enterprise, government, and cloud security**.  

