<hr>
<h2>📋 Overview</h2>
<p>This guide helps <strong>Zluri administrators</strong> integrate <strong>Grammarly</strong> via the <strong>OAuth 2.0 Set up via API Tokens (REST API calls)</strong> authentication method. After completing the setup, you'll be able to:</p>
<ul>
<li>
<p>📊 Retrieve Grammarly usage data using the <strong>Analytics API</strong></p>
</li>
<li>
<p>👥 Manage licenses and user data via the <strong>License Management API</strong></p>
</li>
<li>
<p>✍️ Score user-generated documents through the <strong>Writing Score API</strong></p>
</li>
</ul>
<hr>
<h2>✅ Prerequisites</h2>
<p>Before starting, ensure the following:</p>
<ul>
<li>
<p>Grammarly <strong>Enterprise</strong> or <strong>Education</strong> subscription</p>
</li>
<li>
<p>Admin privileges in Grammarly dashboard</p>
</li>
<li>
<p>Zluri admin account with access to the <strong>Integrations</strong> panel</p>
</li>
</ul>
<hr>
<h2>🔐 Step 1: Create OAuth 2.0 Credentials in Grammarly</h2>
<ol>
<li>
<p>Log into your <strong>Grammarly Admin Panel</strong>.</p>
</li>
<li>
<p>Go to: <code inline="">Organization &gt; OAuth 2.0 Credentials</code></p>
</li>
<li>
<p>Click <strong>Add Credential</strong></p>
</li>
<li>
<p>Name the credential (e.g., <code inline="">Zluri Integration</code>)</p>
</li>
<li>
<p>Select the scopes:</p>
<ul>
<li>
<p><code inline="">analytics-api</code></p>
</li>
<li>
<p><code inline="">users-api</code></p>
</li>
<li>
<p><code inline="">scores-api</code></p>
</li>
</ul>
</li>
<li>
<p>Click <strong>Create</strong></p>
</li>
<li>
<p>Copy your <strong>Client ID</strong> and <strong>Client Secret</strong></p>
</li>
</ol>
<blockquote>
<p>⚠️ <strong>Note</strong>: Keep these secure. Do not expose them in client-side code.</p>
</blockquote>
---

## 🔁 Step 2: Get OAuth Access Token

Use the following `curl` command to obtain an **Access Token**:

```bash
curl -X POST https://auth.grammarly.com/v4/api/oauth2/token \
  -d "grant_type=client_credentials" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "scope=analytics-api:read users-api:read scores-api:write"
```

### ✅ Example Response

```json
{
  "access_token": "YOUR_ACCESS_TOKEN",
  "token_type": "bearer",
  "expires_in": 3600,
  ...
}
```

Use the `access_token` in the Authorization header as:
`Authorization: Bearer YOUR_ACCESS_TOKEN`

---

## 🔍 Step 3: Use Grammarly APIs

### 📈 A. Analytics API

Retrieve Grammarly usage statistics for licensed users.

**Endpoint:**

```http
GET https://api.grammarly.com/ecosystem/api/v2/analytics/users
```

**Example:**

```bash
curl -X GET \
'https://api.grammarly.com/ecosystem/api/v2/analytics/users?limit=10&date_from=2024-10-01&date_to=2024-10-10' \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 🔄 Response:

Returns usage data like:

* Days Active
* Sessions Count
* Sessions Improved %
* Prompt Count

---

### 👥 B. License Management API

#### ➤ List Users

```http
GET https://api.grammarly.com/ecosystem/api/v1/users
```

#### ➤ Delete a User

```http
DELETE https://api.grammarly.com/ecosystem/api/v1/users/{userId}
```

#### ➤ List Invitees

```http
GET https://api.grammarly.com/ecosystem/api/v1/invitees
```

#### ➤ Delete an Invitee

```http
DELETE https://api.grammarly.com/ecosystem/api/v1/invitees/{inviteeId}
```

---

### ✍️ C. Writing Score API

1. **Create a score request:**

```http
POST https://api.grammarly.com/ecosystem/api/v2/scores
```

```json
{
  "filename": "example.docx"
}
```

2. **Upload file (within 120 seconds):**

```bash
curl -T example.docx "<file_upload_url_from_previous_step>"
```

3. **Get score results:**

```http
GET https://api.grammarly.com/ecosystem/api/v2/scores/{score_request_id}
```

### 📊 Score Components:

* `general_score`
* `correctness`
* `clarity`
* `delivery`
* `engagement`

---

## 🧪 Supported File Types

| Format         | Extension        | MIME Type                                                                                       |
| -------------- | ---------------- | ----------------------------------------------------------------------------------------------- |
| Microsoft Word | `.doc` / `.docx` | `application/msword`, `application/vnd.openxmlformats-officedocument.wordprocessingml.document` |
| OpenDocument   | `.odt`           | `application/vnd.oasis.opendocument.text`                                                       |
| Text           | `.txt`           | `text/plain`                                                                                    |
| Rich Text      | `.rtf`           | `application/rtf`                                                                               |

---

## ⚠️ Constraints & Recommendations

| Limit              | Value                               |
| ------------------ | ----------------------------------- |
| Max File Size      | 4 MB                                |
| Max Text Length    | 100,000 characters                  |
| Upload Timeout     | 120 seconds                         |
| API Request Rate   | 50 req/sec (GET), 10 req/sec (POST) |
| Score Retention    | 30 days                             |
| Document Retention | ≤ 24 hours                          |
| Pagination         | Use `limit` and `cursor`            |

> 🧠 Use exponential backoff for 429 (Rate Limit Exceeded) responses.

---
<hr>
<h2>📚 References</h2>
<ul>
<li>
<p><a href="https://developer.grammarly.com/">Grammarly Developer Docs</a></p>
</li>
<li>
<p><a href="https://zluri.com/integrations/">Zluri Integrations</a></p>
</li>
<li>
<p><a href="https://oauth.net/2/">OAuth 2.0 Specification</a></p>
</li>
</ul>
<hr>

Got questions? Feel free to [submit a ticket](https://support.zluri.com/support/tickets/new) or contact us directly at support@zluri.com.

