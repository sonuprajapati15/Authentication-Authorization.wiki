<html><head></head><body><h1><strong>System Design: Role-Based Access Control (RBAC) Authentication &amp; Authorization</strong></h1>
<h2><strong>1. Overview</strong></h2>
<p>Role-Based Access Control (<strong>RBAC</strong>) is an authorization model where users are assigned roles, and roles have <strong>specific permissions</strong> to access resources. This provides <strong>structured access control</strong> and prevents unauthorized actions.</p>
<p>🔹 <strong>Example:</strong></p>
<ul>
<li><strong>Admin</strong> → Can create, read, update, and delete users.</li>
<li><strong>Editor</strong> → Can create and edit content but cannot delete.</li>
<li><strong>Viewer</strong> → Can only read content.</li>
</ul>
<hr>
<h2><strong>2. Functional &amp; Non-Functional Requirements</strong></h2>
<h3><strong>Functional Requirements</strong></h3>
<p>✅ Users can authenticate and receive an access token.<br>
✅ Users have <strong>roles</strong> (Admin, Editor, Viewer, etc.).<br>
✅ Roles have <strong>permissions</strong> (create, read, update, delete).<br>
✅ API endpoints enforce <strong>role-based access control</strong>.<br>
✅ Admins can manage roles and permissions dynamically.</p>
<h3><strong>Non-Functional Requirements</strong></h3>
<p>⚡ <strong>Security</strong> – Prevent unauthorized access using proper role validation.<br>
⚡ <strong>Scalability</strong> – Support thousands of users with efficient role checks.<br>
⚡ <strong>Performance</strong> – Optimize role validation with caching (e.g., Redis).<br>
⚡ <strong>Compliance</strong> – Ensure GDPR, HIPAA compliance for sensitive data.<br>
⚡ <strong>Flexibility</strong> – Allow easy addition of new roles and permissions.</p>
<hr>
<h2><strong>3. High-Level Design (HLD)</strong></h2>
<h3><strong>Architecture Components</strong></h3>
<ol>
<li><strong>User Management Service</strong> – Handles authentication &amp; role assignment.</li>
<li><strong>RBAC Middleware</strong> – Validates roles &amp; permissions before granting access.</li>
<li><strong>Resource Server</strong> – Hosts protected endpoints that require role-based access.</li>
<li><strong>Database</strong> – Stores user roles, permissions, and assignments.</li>
<li><strong>Caching Layer (Redis)</strong> – Caches role-permission mappings for performance.</li>
</ol>
<h3><strong>RBAC Workflow</strong></h3>
<ol>
<li><strong>User logs in</strong> – Receives a JWT token with role information.</li>
<li><strong>Client sends request</strong> – Includes JWT in headers (<code inline="">Authorization: Bearer &lt;token&gt;</code>).</li>
<li><strong>RBAC Middleware validates role</strong> – Checks if the role has required permissions.</li>
<li><strong>Access granted or denied</strong> – If permitted, request proceeds; otherwise, access is denied.</li>
</ol>
<hr>
<h2><strong>4. Low-Level Design (LLD)</strong></h2>
<h3><strong>Database Schema</strong></h3>
<pre><code class="language-sql">CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role_id INT REFERENCES roles(id)
);

CREATE TABLE roles (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE permissions (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE role_permissions (
    role_id INT REFERENCES roles(id) ON DELETE CASCADE,
    permission_id INT REFERENCES permissions(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);
</code></pre>
<h3><strong>API Endpoints</strong></h3>

Method | Endpoint | Description
-- | -- | --
POST | /login | Authenticate user and return JWT token
GET | /users | (Admin) List all users
POST | /roles | (Admin) Create a new role
POST | /permissions | (Admin) Define new permissions
POST | /assign-role | Assign role to a user
GET | /dashboard | (Editor, Admin) Access dashboard
GET | /reports | (Viewer, Admin) View reports


<hr>
<h2><strong>6. Diagrams</strong></h2>

<p>Here is the <strong>RBAC Authorization Flowchart</strong>:</p>
<p><img src="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/rbac.png" alt="RBAC Authorization Flow"></p>
<p><a href="https://github.com/sonuprajapati15/Authentication-Authorization/blob/main/rbac.png">View or edit this diagram in Whimsical.</a></p>
<hr>
<h2><strong>7. Code Implementation (Node.js + Express + JWT + Redis for Caching)</strong></h2>
<h3><strong>1. Install Dependencies</strong></h3>
<pre><code class="language-bash">npm install express bcrypt jsonwebtoken redis dotenv
</code></pre>
<h3><strong>2. Setup Express Server with RBAC Middleware</strong></h3>
<pre><code class="language-javascript">require("dotenv").config();
const express = require("express");
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
const redis = require("redis");

const app = express();
app.use(express.json());

const redisClient = redis.createClient({ url: process.env.REDIS_URL });

// Mock database
const users = [
  { id: 1, username: "admin", passwordHash: bcrypt.hashSync("password", 10), role: "admin" },
  { id: 2, username: "editor", passwordHash: bcrypt.hashSync("password", 10), role: "editor" },
  { id: 3, username: "viewer", passwordHash: bcrypt.hashSync("password", 10), role: "viewer" }
];

const permissions = {
  admin: ["manage_users", "create_content", "view_reports"],
  editor: ["create_content", "edit_content"],
  viewer: ["view_reports"]
};

// RBAC Middleware
const authorize = (requiredPermission) =&gt; (req, res, next) =&gt; {
  const token = req.headers.authorization?.split(" ")[1];
  if (!token) return res.status(401).json({ message: "Unauthorized" });

  try {
    const { role } = jwt.verify(token, process.env.JWT_SECRET);
    if (!permissions[role]?.includes(requiredPermission)) {
      return res.status(403).json({ message: "Access Denied" });
    }
    next();
  } catch {
    return res.status(401).json({ message: "Invalid Token" });
  }
};

// Login Route
app.post("/login", async (req, res) =&gt; {
  const { username, password } = req.body;
  const user = users.find((u) =&gt; u.username === username);
  if (!user || !(await bcrypt.compare(password, user.passwordHash))) {
    return res.status(401).json({ message: "Invalid credentials" });
  }

  const token = jwt.sign({ role: user.role }, process.env.JWT_SECRET);
  res.json({ message: "Login successful", token });
});

// Protected Routes
app.get("/users", authorize("manage_users"), (req, res) =&gt; res.json({ message: "User Management" }));
app.get("/dashboard", authorize("create_content"), (req, res) =&gt; res.json({ message: "Dashboard Access" }));
app.get("/reports", authorize("view_reports"), (req, res) =&gt; res.json({ message: "Report Viewing" }));

app.listen(3000, () =&gt; console.log("RBAC Server running on port 3000"));
</code></pre>
<hr>

### **RBAC Middleware (Role Validation Logic)**  
- **Admin** → Can manage users, roles, permissions.  
- **Editor** → Can manage content but not users.  
- **Viewer** → Can only read content.  

### **Caching Strategy**  
- **Redis** stores role-permission mappings for fast lookup.  
- Cache invalidation occurs when a role or permission changes.  

---

## **5. Trade-offs & Scalability**  

| Factor | Trade-off |
|--------|----------|
| **Security** | RBAC is strong, but requires careful role management. |
| **Performance** | Using caching (e.g., Redis) reduces DB queries for role validation. |
| **Flexibility** | Adding new roles & permissions is easy but requires schema updates. |
| **Scalability** | Works well for large-scale systems but may need **distributed caching** in microservices. |


---

## **8. Conclusion**  
RBAC **enhances security** by ensuring users can only access what they are authorized for. It is **efficient, scalable, and widely used in enterprise applications**.  

Would you like to add **Dynamic Role Management or Attribute-Based Access Control (ABAC)?** 🚀