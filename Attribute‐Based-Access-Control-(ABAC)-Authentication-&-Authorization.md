<html><head></head><body><h1><strong>System Design: Attribute-Based Access Control (ABAC) Authentication &amp; Authorization</strong></h1>
<h2><strong>1. Overview</strong></h2>
<p><strong>Attribute-Based Access Control (ABAC)</strong> is an <strong>authorization model</strong> that makes access decisions based on <strong>user attributes, resource attributes, and environment conditions</strong>, instead of just predefined roles.</p>
<p>🔹 <strong>Example:</strong></p>
<ul>
<li>A <strong>Manager in Finance</strong> can approve <strong>expenses over $1000</strong>.</li>
<li>A <strong>User from the US</strong> can access <strong>US-based reports</strong> but not <strong>EU reports</strong>.</li>
<li>Access to a <strong>sensitive document</strong> is only granted <strong>during office hours (9 AM - 5 PM)</strong>.</li>
</ul>
<h3><strong>Why ABAC?</strong></h3>
<p>✅ <strong>Fine-grained access control</strong> → More flexible than RBAC.<br>
✅ <strong>Dynamic policies</strong> → Access changes based on real-time conditions (location, time, device).<br>
✅ <strong>Improved security &amp; compliance</strong> → Ensures <strong>least privilege</strong> access.</p>
<hr>
<h2><strong>2. Functional &amp; Non-Functional Requirements</strong></h2>
<h3><strong>Functional Requirements</strong></h3>
<p>✅ Users authenticate and receive a <strong>JWT token with attributes</strong>.<br>
✅ Policies enforce access control based on <strong>user attributes (e.g., department, seniority), resource attributes (e.g., document sensitivity), and environmental attributes (e.g., time, location, IP)</strong>.<br>
✅ Admins can define and update <strong>attribute-based policies dynamically</strong>.<br>
✅ Logging and monitoring of <strong>access decisions</strong>.</p>
<h3><strong>Non-Functional Requirements</strong></h3>
<p>⚡ <strong>Security</strong> – Prevent unauthorized access using real-time policy evaluation.<br>
⚡ <strong>Scalability</strong> – Efficiently process millions of attribute-based decisions.<br>
⚡ <strong>Performance</strong> – Optimize attribute checks with caching &amp; indexing.<br>
⚡ <strong>Compliance</strong> – Meet <strong>GDPR, HIPAA, ISO27001</strong> security standards.<br>
⚡ <strong>Flexibility</strong> – Allow easy addition of new attributes and policies.</p>
<hr>
<h2><strong>3. High-Level Design (HLD)</strong></h2>
<h3><strong>Architecture Components</strong></h3>
<ol>
<li><strong>Authentication Server</strong> – Handles login, assigns user attributes.</li>
<li><strong>ABAC Policy Engine</strong> – Evaluates attribute-based rules before granting access.</li>
<li><strong>Resource Server</strong> – Hosts protected resources, validates access requests.</li>
<li><strong>Policy Management System</strong> – Allows admins to create/update ABAC policies.</li>
<li><strong>Logging &amp; Monitoring</strong> – Tracks all access decisions for auditing.</li>
</ol>
<h3><strong>ABAC Workflow</strong></h3>
<ol>
<li><strong>User logs in</strong> → Receives a JWT token with attributes (e.g., <code inline="">{ "role": "manager", "department": "finance", "location": "US" }</code>).</li>
<li><strong>Client sends API request</strong> → Includes JWT in headers (<code inline="">Authorization: Bearer &lt;token&gt;</code>).</li>
<li><strong>ABAC Middleware extracts attributes</strong> → Evaluates <strong>user, resource, and environment conditions</strong>.</li>
<li><strong>ABAC Policy Engine checks rules</strong> → If the user’s attributes match the policy, access is granted.</li>
<li><strong>Access granted or denied</strong> → If permitted, request proceeds; otherwise, access is denied.</li>
</ol>
<hr>
<h2><strong>4. Low-Level Design (LLD)</strong></h2>
<h3><strong>Database Schema</strong></h3>
<pre><code class="language-sql">CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    department VARCHAR(50),
    location VARCHAR(100),
    clearance_level INT
);

CREATE TABLE abac_policies (
    id SERIAL PRIMARY KEY,
    resource VARCHAR(255) NOT NULL,
    attribute VARCHAR(50) NOT NULL,
    operator VARCHAR(10) CHECK (operator IN ('=', '!=', '&gt;', '&lt;', 'IN')),
    value TEXT NOT NULL
);
</code></pre>
<h3><strong>Example ABAC Policy Rules</strong></h3>

Resource | Attribute | Operator | Value | Rule Explanation
-- | -- | -- | -- | --
/finance-reports | department | = | Finance | Only Finance users can access reports
/hr-dashboard | clearance_level | > | 2 | Only high-clearance employees can access HR data
/sensitive-data | location | != | China | Users from China cannot access sensitive data
/admin | role | = | Admin | Only Admins can access the admin panel


<hr>
<h2><strong>6. Diagrams</strong></h2>

<p>Here is the <strong>ABAC Authorization Flowchart</strong>:</p>
<p><img src="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/abac.png" alt="ABAC Authorization Flow"></p>
<p><a href="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/abac.png">View or edit this diagram in Whimsical.</a></p>
<hr>
<h2><strong>7. Code Implementation (Node.js + Express + JWT + ABAC Policy Engine)</strong></h2>
<h3><strong>1. Install Dependencies</strong></h3>
<pre><code class="language-bash">npm install express bcrypt jsonwebtoken dotenv
</code></pre>
<h3><strong>2. Setup Express Server with ABAC Middleware</strong></h3>
<pre><code class="language-javascript">require("dotenv").config();
const express = require("express");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");

const app = express();
app.use(express.json());

// Mock database with attributes
const users = [
  { id: 1, username: "admin", passwordHash: bcrypt.hashSync("password", 10), department: "IT", clearance_level: 3 },
  { id: 2, username: "manager", passwordHash: bcrypt.hashSync("password", 10), department: "Finance", clearance_level: 2 }
];

// ABAC Policies
const abacPolicies = [
  { resource: "/finance-reports", attribute: "department", operator: "=", value: "Finance" },
  { resource: "/admin", attribute: "clearance_level", operator: "&gt;", value: "2" }
];

// ABAC Middleware
const authorize = (resource) =&gt; (req, res, next) =&gt; {
  const token = req.headers.authorization?.split(" ")[1];
  if (!token) return res.status(401).json({ message: "Unauthorized" });

  const user = jwt.verify(token, process.env.JWT_SECRET);
  const policy = abacPolicies.find(p =&gt; p.resource === resource);

  if (!policy || user[policy.attribute] !== policy.value) {
    return res.status(403).json({ message: "Access Denied" });
  }
  next();
};

// Protected Route
app.get("/finance-reports", authorize("/finance-reports"), (req, res) =&gt; res.json({ message: "Accessing Finance Reports" }));

app.listen(3000, () =&gt; console.log("ABAC Server running on port 3000"));
</code></pre>
<hr>

---

## **5. Trade-offs & Scalability**  

| Factor | Trade-off |
|--------|----------|
| **Security** | ABAC is highly secure but requires well-defined policies. |
| **Performance** | Real-time policy evaluation can slow requests; caching helps. |
| **Flexibility** | More flexible than RBAC but harder to manage manually. |
| **Scalability** | Works well at scale but may require **policy indexing** for large datasets. |

---

## **8. Conclusion**  
ABAC **provides fine-grained, dynamic access control** and is ideal for **high-security enterprise systems**.  

