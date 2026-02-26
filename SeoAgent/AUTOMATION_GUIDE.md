# 🚀 SeoAgent — Complete Automation & Credentials Guide

This guide walks you through the **full setup** of the AI SEO Article Generator, from n8n workflow creation to credential configuration and deployment.

---

## 📐 Architecture Overview

```mermaid
flowchart LR
    A["index.html<br/>(Frontend)"] -->|POST /seo-agent| B["n8n Webhook<br/>(Trigger)"]
    B --> C["AI Agent Node<br/>(OpenAI GPT)"]
    C --> D["SerpAPI Tool<br/>(Keyword Research)"]
    C --> E["Format SEO Data<br/>(Set Node)"]
    E --> F["Google Sheets<br/>(Output)"]
    E --> G["Google Docs<br/>(Article)"]
    E --> H["Gmail<br/>(Email Report)"]
    E --> I["Webhook Response<br/>(to Frontend)"]
```

---

## 🔧 Step-by-Step Automation Setup

### Step 1: Create an n8n Account

1. Go to **[https://n8n.io](https://n8n.io)** and click **"Get Started Free"**
2. Sign up with your email or Google account
3. You'll land on the **n8n Cloud Dashboard**
4. Your instance URL will look like: `https://YOUR_USERNAME.app.n8n.cloud`

---

### Step 2: Create a New Workflow

1. In your n8n dashboard, click **"+ New Workflow"** (top-right)
2. Name it: **`SEO Article Generator Agent`**
3. Click the canvas to start adding nodes

---

### Step 3: Add the Webhook Trigger Node

1. Click **"+"** on the canvas → search for **"Webhook"**
2. Configure it:
   - **HTTP Method**: `POST`
   - **Path**: `seo-agent`
   - **Response Mode**: `Last Node`
3. This creates your endpoint: `https://YOUR_USERNAME.app.n8n.cloud/webhook/seo-agent`

> [!IMPORTANT]
> For testing, n8n uses `/webhook-test/seo-agent`. For production, activate the workflow to use `/webhook/seo-agent`.

---

### Step 4: Add the AI Agent Node

1. Click **"+"** after Webhook → search for **"AI Agent"**
2. Configure:
   - **Agent Type**: `Tools Agent`
   - **System Prompt**: Paste the SEO prompt below
   - Connect to an **OpenAI Chat Model** sub-node (see credentials)

#### SEO System Prompt Template

```text
You are a professional SEO content writer. You must:

1. Analyze the given topic/title thoroughly
2. Research top-ranking competitor keywords using the search tool
3. Write a comprehensive, SEO-optimized article (1500-2500 words)
4. Include the following structure:
   - Meta Title (max 60 characters)
   - Meta Description (max 160 characters)
   - H1 Title
   - Introduction (with primary keyword in first 100 words)
   - 4-6 H2 Sections with relevant H3 subsections
   - FAQ Section (5 questions in schema-ready format)
   - Conclusion with CTA
5. Use natural keyword placement (primary keyword density: 1-2%)
6. Include internal linking suggestions
7. Write in an engaging, authoritative tone

Output Format:
Return the complete article as formatted text ready for publishing.
```

---

### Step 5: Add the OpenAI Chat Model Sub-Node

1. Inside the AI Agent node, click **"Chat Model"** → select **"OpenAI Chat Model"**
2. Configure:
   - **Model**: `gpt-4o` (recommended) or `gpt-4o-mini` (cheaper)
   - **Temperature**: `0.7`
   - **Max Tokens**: `4096`
3. Click on **"Credential"** → **"Create New"** (see Credentials section below)

---

### Step 6: Add the SerpAPI Tool (Optional - for Keyword Research)

1. Inside the AI Agent node, click **"Tool"** → search for **"SerpAPI"**
2. This lets the AI search Google for competitor analysis
3. Configure credential (see Credentials section below)

---

### Step 7: Add Output Nodes (Optional Expansions)

#### 7a. Google Sheets Output
1. Click **"+"** after AI Agent → search for **"Google Sheets"**
2. **Operation**: `Append Row`
3. **Spreadsheet**: Select or paste your spreadsheet ID
4. Map the AI output fields to columns:
   - Column A: `Title`
   - Column B: `Meta Description`
   - Column C: `Article Content`
   - Column D: `Keywords`
   - Column E: `Date Generated`

#### 7b. Google Docs Output
1. Click **"+"** → search for **"Google Docs"**
2. **Operation**: `Create`
3. **Title**: `{{ $json.title }} - SEO Article`
4. **Content**: Map the full article output

#### 7c. Gmail Notification
1. Click **"+"** → search for **"Gmail"**
2. **Operation**: `Send Email`
3. **To**: Your email address
4. **Subject**: `New SEO Article Generated: {{ $json.title }}`
5. **Body**: Map the article summary + Google Docs link

---

### Step 8: Connect Nodes

Wire the nodes in this order:
```
Webhook → AI Agent → Set (Format Data) → Google Sheets
                                        → Google Docs
                                        → Gmail
                                        → Respond to Webhook
```

---

### Step 9: Update the Frontend Webhook URL

1. Open `index.html` in your editor
2. Find line **115** — the `fetch()` URL:
   ```javascript
   const res = await fetch("https://bilalkhan657.app.n8n.cloud/webhook-test/seo-agent", {
   ```
3. Replace with YOUR n8n instance URL:
   ```javascript
   const res = await fetch("https://YOUR_USERNAME.app.n8n.cloud/webhook/seo-agent", {
   ```

> [!WARNING]
> Use `/webhook/seo-agent` (not `/webhook-test/`) for production. The test URL only works while the workflow editor is open.

---

### Step 10: Activate & Test

1. In n8n, click **"Activate"** (toggle in top-right) to enable the production webhook
2. Open `index.html` in your browser
3. Type a test title: `"Best CRM for Small Businesses 2025"`
4. Click **Submit** and wait 1-2 minutes
5. The AI-generated SEO article should appear in the response area

---

## 🔑 Credentials Setup — Step by Step

### Credential 1: OpenAI API Key

| Field | Value |
|-------|-------|
| **Where** | n8n → OpenAI Chat Model node → Credentials |
| **Required For** | AI article generation |

**Steps:**
1. Go to **[https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)**
2. Click **"Create new secret key"**
3. Name it: `n8n-seo-agent`
4. **Copy the key immediately** (it won't be shown again!)
5. In n8n, click the OpenAI Chat Model node → **Credentials** → **"Create New"**
6. Paste your API key in the **"API Key"** field
7. Click **Save**

> [!CAUTION]
> OpenAI charges per token. GPT-4o costs ~$2.50 per 1M input tokens. Monitor usage at [https://platform.openai.com/usage](https://platform.openai.com/usage).

---

### Credential 2: SerpAPI Key (Optional — for keyword research)

| Field | Value |
|-------|-------|
| **Where** | n8n → SerpAPI Tool node → Credentials |
| **Required For** | Real-time Google search data |

**Steps:**
1. Go to **[https://serpapi.com](https://serpapi.com)** and create a free account
2. Navigate to **Dashboard** → **API Key**
3. Copy your API key
4. In n8n, click the SerpAPI node → **Credentials** → **"Create New"**
5. Paste the key in the **"API Key"** field
6. Click **Save**

> [!TIP]
> SerpAPI free tier gives you **100 searches/month** — enough for testing. Upgrade for production use.

---

### Credential 3: Google OAuth2 (for Sheets, Docs, Gmail)

| Field | Value |
|-------|-------|
| **Where** | n8n → Google Sheets / Docs / Gmail nodes → Credentials |
| **Required For** | Saving articles to Google Sheets/Docs, sending Gmail notifications |

**Steps:**

#### A. Create a Google Cloud Project
1. Go to **[https://console.cloud.google.com](https://console.cloud.google.com)**
2. Click **"Select a Project"** → **"New Project"**
3. Name it: `SEO Agent` → Click **Create**

#### B. Enable Required APIs
1. Go to **APIs & Services** → **Library**
2. Enable these APIs (search and click "Enable" for each):
   - **Google Sheets API**
   - **Google Docs API**
   - **Gmail API**

#### C. Create OAuth2 Credentials
1. Go to **APIs & Services** → **Credentials**
2. Click **"+ Create Credentials"** → **"OAuth Client ID"**
3. If prompted, configure the **OAuth Consent Screen** first:
   - **User Type**: External
   - **App Name**: `SEO Agent`
   - **Support Email**: Your email
   - **Scopes**: Add `spreadsheets`, `documents`, `gmail.send`
   - **Test Users**: Add your email
   - Click **Save**
4. Back in Credentials → **"OAuth Client ID"**:
   - **Application Type**: `Web application`
   - **Name**: `n8n SEO Agent`
   - **Authorized Redirect URI**: Copy from n8n (shown when creating Google credential in n8n)
5. Click **Create** → Copy the **Client ID** and **Client Secret**

#### D. Add to n8n
1. In any Google node (Sheets/Docs/Gmail), click **Credentials** → **"Create New"**
2. Select **"Google OAuth2 API"**
3. Paste:
   - **Client ID**: `(from step C.5)`
   - **Client Secret**: `(from step C.5)`
4. Click **"Sign in with Google"** → Authorize access
5. Click **Save**
6. This credential is now shared across all Google nodes

---

## 📋 Quick Credential Checklist

| # | Credential | Provider | Free Tier | Required? |
|---|-----------|----------|-----------|-----------|
| 1 | OpenAI API Key | OpenAI | $5 credit for new accounts | ✅ Yes |
| 2 | SerpAPI Key | SerpAPI | 100 searches/month | ⚡ Optional |
| 3 | Google OAuth2 | Google Cloud | Free | ⚡ Optional |

---

## 🛠️ Troubleshooting

| Problem | Solution |
|---------|----------|
| "Error generating article" | Check if n8n workflow is **activated** and webhook URL is correct |
| Webhook returns empty | Make sure you're using `/webhook/` (not `/webhook-test/`) with workflow activated |
| OpenAI timeout | Try `gpt-4o-mini` for faster responses, or increase n8n timeout |
| Google auth fails | Verify redirect URI in Google Console matches n8n's redirect URI exactly |
| CORS error in browser | Deploy `index.html` on a web server (not `file://`) or configure n8n CORS headers |

---

## 📂 File Structure

```
SeoAgent/
├── index.html                    ← Frontend (user interface)
├── n8n_workflow_template.json    ← n8n workflow (import into n8n)
├── AUTOMATION_GUIDE.md           ← This guide
├── footer_logo.png               ← Logo asset
└── ChatGPT Image *.png           ← Background image
```
