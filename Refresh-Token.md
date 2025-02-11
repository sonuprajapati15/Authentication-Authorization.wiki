<html><head></head><body><h1>Authentication Token Expiry &amp; Refresh Strategy</h1>
<h2>1. Introduction</h2>
<p>This document provides a solution for handling authentication token expiration and refresh without requiring the user to log in again. It describes two approaches:</p>
<ol>
<li><strong>Client-Managed Token Refresh</strong></li>
<li><strong>Backend-Managed Token Refresh</strong></li>
</ol>
<p>The document also includes <strong>High-Level Design (HLD)</strong>, <strong>Low-Level Design (LLD)</strong>, and <strong>Architecture Diagrams</strong>.</p>

<img width="889" alt="refrsh_token" src="https://github.com/user-attachments/assets/a1258916-1346-42ee-8356-581f833e383d" />


<h2>2. High-Level Design (HLD)</h2>
<h3>Problem Statement</h3>
<ul>
<li>Access tokens expire after a fixed duration (e.g., 30 minutes).</li>
<li>Users should not have to log in again if they are active before the refresh token expires.</li>
<li>Ensure security while minimizing latency.</li>
</ul>
<h3>Solution Overview</h3>
<ul>
<li><strong>Access Token</strong> (Short-lived, e.g., 15-30 mins) - Used for API authentication.</li>
<li><strong>Refresh Token</strong> (Long-lived, e.g., 30 days) - Used to obtain a new access token when it expires.</li>
<li>Two strategies:
<ul>
<li><strong>Client-Managed Refresh:</strong> The client checks token expiry and refreshes before making API requests.</li>
<li><strong>Backend-Managed Refresh:</strong> The backend handles token refresh before responding to the client.</li>
</ul>
</li>
</ul>
<h3>Architecture Diagram</h3>
<pre><code class="language-mermaid">graph TD;
    User --&gt;|Login| AuthServer;
    AuthServer --&gt;|Generate Access &amp; Refresh Token| User;
    User --&gt;|Send Access Token| API;
    API --&gt;|Validate Token| AuthServer;
    AuthServer --&gt;|Token Expired?| CheckExpiration;
    CheckExpiration --&gt;|Yes| RefreshToken;
    RefreshToken --&gt;|Return New Access Token| API;
    API --&gt;|Serve Request| User;
</code></pre>
<hr>
<h2>3. Low-Level Design (LLD)</h2>
<h3>3.1 Client-Managed Token Refresh</h3>
<h4><strong>Flow</strong></h4>
<ol>
<li>Client stores access and refresh tokens securely.</li>
<li>Before making an API call, the client checks if the access token is expired.</li>
<li>If expired, the client requests a new access token using the refresh token.</li>
<li>The client updates the stored token and proceeds with the request.</li>
</ol>
<h4><strong>Implementation</strong> (React + Axios)</h4>
<pre><code class="language-javascript">import axios from 'axios';

const api = axios.create({
  baseURL: 'https://your-api.com',
  withCredentials: true,
});

api.interceptors.request.use(async (config) =&gt; {
  let accessToken = localStorage.getItem('accessToken');

  if (isTokenExpired(accessToken)) {
    accessToken = await refreshToken();
  }

  config.headers.Authorization = `Bearer ${accessToken}`;
  return config;
}, (error) =&gt; Promise.reject(error));

async function refreshToken() {
  try {
    const response = await axios.post('https://your-api.com/refresh-token', {}, { withCredentials: true });
    localStorage.setItem('accessToken', response.data.accessToken);
    return response.data.accessToken;
  } catch (error) {
    console.error('Session expired. Please log in again.');
  }
}
</code></pre>
<hr>
<h3>3.2 Backend-Managed Token Refresh</h3>
<h4><strong>Flow</strong></h4>
<ol>
<li>Client sends an API request with the access token.</li>
<li>Backend validates the token.</li>
<li>If expired, backend uses the refresh token (stored in HttpOnly cookies) to generate a new access token.</li>
<li>Backend responds with a new access token.</li>
</ol>
<h4><strong>Implementation</strong> (Node.js + Express)</h4>
<pre><code class="language-javascript">app.use(async (req, res, next) =&gt; {
  let accessToken = req.headers.authorization?.split(" ")[1];
  if (!accessToken) return res.sendStatus(401);

  try {
    jwt.verify(accessToken, ACCESS_SECRET);
    return next();
  } catch (err) {
    if (err.name === 'TokenExpiredError') {
      const refreshToken = req.cookies.refreshToken;
      if (!refreshToken) return res.sendStatus(403);

      try {
        const payload = jwt.verify(refreshToken, REFRESH_SECRET);
        const newAccessToken = jwt.sign({ userId: payload.userId }, ACCESS_SECRET, { expiresIn: '15m' });
        res.setHeader('Authorization', `Bearer ${newAccessToken}`);
        req.headers.authorization = `Bearer ${newAccessToken}`;
        return next();
      } catch (refreshErr) {
        return res.sendStatus(403);
      }
    } else {
      return res.sendStatus(401);
    }
  }
});
</code></pre>
<hr>
<h2>4. Comparison of Strategies</h2>

Feature | Client-Managed Refresh | Backend-Managed Refresh
-- | -- | --
Security | Moderate (client storage) | High (server-controlled)
Performance | Faster | Slightly slower (extra backend processing)
Backend Load | Lower | Higher
Works for APIs | Requires client logic | Fully managed by server


<hr>
<h2>5. Conclusion</h2>
<ul>
<li><strong>Use Client-Managed Refresh</strong> for frontend-heavy applications.</li>
<li><strong>Use Backend-Managed Refresh</strong> for secure API-driven applications.</li>
<li>Always store refresh tokens securely using <strong>HttpOnly cookies</strong>.</li>
</ul>
<hr>
<h2>6. Future Enhancements</h2>
<ul>
<li>Implement <strong>token revocation</strong> for better security.</li>
<li>Use <strong>OAuth 2.0 with PKCE</strong> for enhanced security.</li>
<li>Implement <strong>rate limiting</strong> to prevent abuse of refresh token endpoints.</li>
</ul></body></html>