<html><head></head><body><h1><strong>System Design: Multi-Factor Authentication (MFA)</strong></h1>
<h2><strong>1. Overview</strong></h2>
<p>Multi-Factor Authentication (<strong>MFA</strong>) enhances security by requiring users to verify their identity using <strong>two or more authentication factors</strong> before accessing a system.</p>
<p>🔹 Common MFA factors:</p>
<ol>
<li><strong>Something You Know</strong> – Password, PIN, security questions.</li>
<li><strong>Something You Have</strong> – OTP (One-Time Password via SMS, Email, Authenticator App).</li>
<li><strong>Something You Are</strong> – Biometrics (Fingerprint, Face Recognition).</li>
</ol>
<p>🔹 <strong>Example:</strong> Logging into a banking app with a <strong>password</strong> and then confirming the login with a <strong>one-time code sent to your phone</strong>.</p>
<hr>
<h2><strong>2. Functional &amp; Non-Functional Requirements</strong></h2>
<h3><strong>Functional Requirements</strong></h3>
<p>✅ Users can enable or disable MFA.<br>
✅ Supports multiple authentication factors (TOTP, SMS, Email, Push Notification, Biometrics).<br>
✅ After entering a password, the user must complete a second verification step.<br>
✅ Users can reset MFA settings if they lose access to their second factor.<br>
✅ Remember device option for a seamless login experience.</p>
<h3><strong>Non-Functional Requirements</strong></h3>
<p>⚡ <strong>Security</strong> – Protect against phishing, replay attacks, and brute-force attacks.<br>
⚡ <strong>Scalability</strong> – Efficiently handle large numbers of MFA requests.<br>
⚡ <strong>Performance</strong> – Generate and validate OTPs quickly without delay.<br>
⚡ <strong>Availability</strong> – Ensure fallback methods (backup codes) in case primary MFA is unavailable.<br>
⚡ <strong>Compliance</strong> – Must follow <strong>GDPR, PCI-DSS, HIPAA</strong> for sensitive authentication data.</p>
<hr>
<h2><strong>3. High-Level Design (HLD)</strong></h2>
<h3><strong>Architecture Components</strong></h3>
<ol>
<li><strong>User (Client)</strong> – Initiates login and completes MFA verification.</li>
<li><strong>Authentication Server</strong> – Handles login, generates and verifies MFA codes.</li>
<li><strong>MFA Provider</strong> – Sends OTPs via SMS, Email, or Authenticator App (e.g., Google Authenticator).</li>
<li><strong>MFA Storage</strong> – Stores user MFA settings (enabled methods, backup codes).</li>
</ol>
<h3><strong>MFA Authentication Flow</strong></h3>
<ol>
<li><strong>User logs in with username &amp; password</strong> → If correct, proceed to MFA.</li>
<li><strong>MFA challenge</strong> → The system sends an OTP via SMS, Email, or an Authenticator App.</li>
<li><strong>User enters OTP</strong> → The authentication server verifies it.</li>
<li><strong>Success</strong> → User gains access, and a session is created.</li>
<li><strong>Failure</strong> → User is denied access and may retry or use a backup method.</li>
</ol>
<hr>
<h2><strong>4. Low-Level Design (LLD)</strong></h2>
<h3><strong>Database Schema</strong></h3>
<pre><code class="language-sql">CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20),
    mfa_enabled BOOLEAN DEFAULT FALSE,
    mfa_method VARCHAR(20) CHECK (mfa_method IN ('totp', 'sms', 'email'))
);

CREATE TABLE mfa_codes (
    id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    otp_code VARCHAR(10) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    used BOOLEAN DEFAULT FALSE
);
</code></pre>
<h3><strong>API Endpoints</strong></h3>

Method | Endpoint | Description
-- | -- | --
POST | /login | Authenticate user with username/password
POST | /mfa/verify | Verify OTP from SMS, Email, or Authenticator App
POST | /mfa/setup | Enable/disable MFA for a user
GET | /mfa/backup | Retrieve backup codes for MFA recovery
POST | /logout | Terminate session


<hr>
<h2><strong>6. Diagrams</strong></h2>

<p>Here is the <strong>MFA Authentication Flowchart</strong>:</p>
<p><img src="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/mfa.png" alt="MFA Authentication Flow"></p>
<p><a href="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/mfa.png">View or edit this diagram in Whimsical.</a></p>
<hr>
<h2><strong>7. Code Implementation (Node.js + Express + TOTP + Twilio SMS)</strong></h2>
<h3><strong>1. Install Dependencies</strong></h3>
<pre><code class="language-bash">npm install express bcrypt jsonwebtoken speakeasy twilio dotenv
</code></pre>
<h3><strong>2. Setup Express Server with MFA (TOTP &amp; SMS)</strong></h3>
<pre><code class="language-javascript">require("dotenv").config();
const express = require("express");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
const speakeasy = require("speakeasy");
const twilio = require("twilio");

const app = express();
app.use(express.json());

// Mock user database
const users = [
  { id: 1, username: "user1", passwordHash: bcrypt.hashSync("password", 10), mfaSecret: null, phone: "+1234567890", mfaEnabled: false }
];

// Twilio Client
const twilioClient = new twilio(process.env.TWILIO_SID, process.env.TWILIO_AUTH_TOKEN);

// Login Route
app.post("/login", async (req, res) =&gt; {
  const { username, password } = req.body;
  const user = users.find((u) =&gt; u.username === username);

  if (!user || !(await bcrypt.compare(password, user.passwordHash))) {
    return res.status(401).json({ message: "Invalid credentials" });
  }

  if (user.mfaEnabled) {
    const token = jwt.sign({ userId: user.id }, process.env.JWT_SECRET, { expiresIn: "5m" });
    return res.json({ mfaRequired: true, token });
  }

  res.json({ message: "Login successful", token: jwt.sign({ userId: user.id }, process.env.JWT_SECRET) });
});

// MFA Verification Route
app.post("/mfa/verify", (req, res) =&gt; {
  const { token, otp } = req.body;
  const decoded = jwt.verify(token, process.env.JWT_SECRET);
  const user = users.find((u) =&gt; u.id === decoded.userId);

  if (!speakeasy.totp.verify({ secret: user.mfaSecret, encoding: "base32", token: otp })) {
    return res.status(400).json({ message: "Invalid OTP" });
  }

  res.json({ message: "MFA Successful", token: jwt.sign({ userId: user.id }, process.env.JWT_SECRET) });
});

app.listen(3000, () =&gt; console.log("MFA Server running on port 3000"));
</code></pre>
<hr>


### **MFA Types Supported**  
✅ **TOTP (Time-based One-Time Passwords)** – Google Authenticator, Authy.  
✅ **SMS/Email OTP** – Sends a one-time code to registered phone/email.  
✅ **Push Notifications** – Approve login from a trusted device.  
✅ **Biometric Authentication** – Face ID, fingerprint scan (for mobile apps).  

---

## **5. Trade-offs & Scalability**  

| Factor | Trade-off |
|--------|----------|
| **Security** | TOTP is more secure than SMS, as SMS is vulnerable to SIM-swapping. |
| **User Experience** | Too many MFA prompts can frustrate users; "Remember this device" helps. |
| **Performance** | OTPs should expire quickly and be rate-limited to prevent brute-force attacks. |
| **Scalability** | MFA providers (Twilio, Google Authenticator) must handle high request volumes. |

---


## **8. Conclusion**  
MFA **greatly enhances security** by adding an extra verification step. It is **essential for banking, enterprise applications, and admin access**.  

Would you like additional MFA methods such as **Push Notifications (Firebase), Backup Codes, or Biometric Authentication**? 🚀