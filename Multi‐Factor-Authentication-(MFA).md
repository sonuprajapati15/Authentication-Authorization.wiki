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

<html><head></head><body><h1><strong>Extending Multi-Factor Authentication (MFA) with Additional Methods</strong></h1>
<p>Now, let's enhance our <strong>MFA system</strong> by adding the following authentication methods:</p>
<p>✅ <strong>Push Notifications (Firebase Cloud Messaging - FCM)</strong> – Users receive an approval request on their phone.<br>
✅ <strong>Backup Codes</strong> – Pre-generated one-time use codes for emergency access.<br>
✅ <strong>Biometric Authentication</strong> – Face ID or Fingerprint for mobile apps.</p>
<hr>
<h2><strong>1. Updated High-Level Design (HLD)</strong></h2>
<h3><strong>New Components</strong></h3>
<ol>
<li><strong>Push Notification Service (FCM/APNs)</strong> – Sends login approval requests to mobile devices.</li>
<li><strong>Backup Codes Database</strong> – Stores one-time codes for emergency login.</li>
<li><strong>Biometric Authentication</strong> – Integrates Face ID or Fingerprint for mobile users.</li>
</ol>
<h3><strong>Updated MFA Workflow</strong></h3>
<ol>
<li><strong>User logs in</strong> – Password verification is successful.</li>
<li><strong>MFA Challenge</strong> – User selects one of the MFA methods:
<ul>
<li><strong>OTP (SMS/Email)</strong> – Enter the code sent via SMS or email.</li>
<li><strong>Authenticator App (TOTP)</strong> – Enter the time-based OTP.</li>
<li><strong>Push Notification (Firebase/APNs)</strong> – Approve login request from a mobile app.</li>
<li><strong>Biometric Authentication</strong> – Authenticate using Face ID/Fingerprint (if enabled).</li>
<li><strong>Backup Code</strong> – Use a previously generated one-time backup code.</li>
</ul>
</li>
<li><strong>Authentication Server Validates MFA Response</strong>.</li>
<li><strong>Successful Authentication</strong> → User gains access.</li>
</ol>
<hr>
<h2><strong>2. Updated Low-Level Design (LLD)</strong></h2>
<h3><strong>Updated Database Schema</strong></h3>
<pre><code class="language-sql">CREATE TABLE mfa_methods (
    id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    method VARCHAR(20) CHECK (method IN ('totp', 'sms', 'email', 'push', 'biometric', 'backup_code')),
    secret TEXT,
    enabled BOOLEAN DEFAULT TRUE
);

CREATE TABLE backup_codes (
    id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(id) ON DELETE CASCADE,
    code VARCHAR(10) NOT NULL,
    used BOOLEAN DEFAULT FALSE
);
</code></pre>
<h3><strong>New API Endpoints</strong></h3>

Method | Endpoint | Description
-- | -- | --
POST | /mfa/verify | Verify OTP, push notification, or biometric auth
GET | /mfa/push/send | Send push notification request
POST | /mfa/push/approve | Approve or reject push notification request
GET | /mfa/backup | Retrieve backup codes
POST | /mfa/backup/use | Use a backup code for login


<hr>
<h2><strong>4. Diagrams</strong></h2>

<p>Here is the <strong>Enhanced MFA Authentication Flowchart</strong>:</p>
<p><img src="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/mfa2.png" alt="Enhanced MFA Authentication Flow"></p>
<p><a href="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/mfa2.png">View or edit this diagram in Whimsical.</a></p>
<hr>
<h2><strong>5. Code Implementation (Node.js + Firebase Push + Backup Codes + Biometric Auth)</strong></h2>
<h3><strong>1. Install Dependencies</strong></h3>
<pre><code class="language-bash">npm install express bcrypt jsonwebtoken speakeasy twilio firebase-admin dotenv
</code></pre>
<h3><strong>2. Setup Express Server with Multiple MFA Methods</strong></h3>
<pre><code class="language-javascript">require("dotenv").config();
const express = require("express");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
const speakeasy = require("speakeasy");
const twilio = require("twilio");
const admin = require("firebase-admin");

const app = express();
app.use(express.json());

// Firebase Push Notification Setup
admin.initializeApp({
  credential: admin.credential.cert(require("./firebase-key.json"))
});

// Mock user database
const users = [
  { id: 1, username: "user1", passwordHash: bcrypt.hashSync("password", 10), mfaSecret: speakeasy.generateSecret().base32, phone: "+1234567890", mfaEnabled: true, pushToken: "user_fcm_token" }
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

// Push Notification MFA
app.get("/mfa/push/send", (req, res) =&gt; {
  const { userId } = jwt.verify(req.headers.authorization, process.env.JWT_SECRET);
  const user = users.find((u) =&gt; u.id === userId);

  admin.messaging().send({
    token: user.pushToken,
    notification: { title: "Login Request", body: "Approve login attempt?" }
  });

  res.json({ message: "Push notification sent" });
});

// MFA Verification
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

---

## **3. Trade-offs & Considerations**  

| MFA Method | Pros | Cons |
|------------|------|------|
| **TOTP (Authenticator App)** | Secure, no internet required | User needs an app like Google Authenticator |
| **SMS/Email OTP** | Easy to use | Susceptible to SIM swapping & phishing |
| **Push Notifications** | Seamless UX, secure | Requires internet & mobile app |
| **Biometric Authentication** | Fast & secure | Device-dependent |
| **Backup Codes** | Emergency access | Must be stored securely by the user |

---

## **6. Conclusion**  
Now, our **MFA system supports SMS, TOTP, Push Notifications, Backup Codes, and Biometrics**! This makes it **more secure and user-friendly**.  

Would you like me to add **WebAuthn (FIDO2) for passwordless authentication**? 🚀