<html><head></head><body><h1><strong>Extending Role-Based Access Control (RBAC) with Dynamic Role Management &amp; Attribute-Based Access Control (ABAC)</strong></h1>
<p>Now, let’s enhance our <strong>RBAC system</strong> by adding:<br>
✅ <strong>Dynamic Role Management</strong> – Admins can create and update roles &amp; permissions at runtime.<br>
✅ <strong>Attribute-Based Access Control (ABAC)</strong> – Access decisions based on <strong>user attributes (e.g., department, location, seniority, etc.)</strong>, not just roles.</p>
<hr>
<h2><strong>1. Overview</strong></h2>
<h3><strong>RBAC vs. ABAC</strong></h3>

Feature | RBAC | ABAC
-- | -- | --
Access Control | Based on predefined roles | Based on user attributes & policies
Flexibility | Static & predefined | Dynamic & context-aware
Example | Admin can delete users | Manager can approve expenses over $1000 if in Finance department


<hr>
<h2><strong>6. Diagrams</strong></h2>

<p>Here is the <strong>RBAC + ABAC Authorization Flowchart</strong>:</p>
<p><img src="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/rbac%2Babac.png" alt="RBAC + ABAC Authorization Flow"></p>
<p><a href="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/rbac%2Babac.png">View or edit this diagram in Whimsical.</a></p>
<hr>
<h2><strong>7. Code Implementation (Node.js + Express + JWT + Redis for Caching + ABAC)</strong></h2>
<h3><strong>1. Install Dependencies</strong></h3>
<pre><code class="language-bash">npm install express bcrypt jsonwebtoken redis dotenv
</code></pre>
<h3><strong>2. Setup Express Server with RBAC + ABAC Middleware</strong></h3>
<pre><code class="language-javascript">require("dotenv").config();
const express = require("express");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
const redis = require("redis");

const app = express();
app.use(express.json());

const redisClient = redis.createClient({ url: process.env.REDIS_URL });

// Mock database with attributes
const users = [
  { id: 1, username: "admin", passwordHash: bcrypt.hashSync("password", 10), role: "admin", department: "IT" },
  { id: 2, username: "manager", passwordHash: bcrypt.hashSync("password", 10), role: "manager", department: "Finance" }
];

// ABAC Policy Engine
const abacPolicies = {
  manager: { department: "Finance" }
};

// RBAC + ABAC Middleware
const authorize = (role, attributeKey, attributeValue) =&gt; (req, res, next) =&gt; {
  const token = req.headers.authorization?.split(" ")[1];
  const { role: userRole, department } = jwt.verify(token, process.env.JWT_SECRET);

  if (userRole !== role || (abacPolicies[userRole]?.[attributeKey] &amp;&amp; abacPolicies[userRole][attributeKey] !== attributeValue)) {
    return res.status(403).json({ message: "Access Denied" });
  }
  next();
};

// Protected Route
app.get("/finance-reports", authorize("manager", "department", "Finance"), (req, res) =&gt; res.json({ message: "Accessing Finance Reports" }));

app.listen(3000, () =&gt; console.log("RBAC + ABAC Server running on port 3000"));
</code></pre>
<hr>

---

## **5. Trade-offs & Scalability**  

| Factor | Trade-off |
|--------|----------|
| **Security** | ABAC increases security but requires careful policy management. |
| **Performance** | Policy evaluation can slow down requests; caching helps. |
| **Flexibility** | More dynamic than RBAC, but requires policy updates. |
| **Scalability** | Scales better than RBAC alone, but needs **efficient policy indexing**. |


---

## **8. Conclusion**  
By **combining RBAC & ABAC**, we get **fine-grained, dynamic access control**, ideal for **large-scale enterprise applications**.  

Would you like **policy-based caching for faster access control checks**? 🚀