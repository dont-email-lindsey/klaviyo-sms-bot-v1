# ClickUp → Klaviyo SMS Campaign

When a ClickUp custom field hits a trigger value (e.g. `Campaign Status` → `"Ready to Send"`), this server automatically creates a draft SMS campaign in Klaviyo.

---

## How it works

```
You update a ClickUp field
  └─ ClickUp sends a message to your server
       └─ Server reads the task's Campaign Name + SMS Body fields
            └─ Draft SMS campaign appears in Klaviyo
```

The campaign is created as a **draft** — nothing sends until you review and schedule it in Klaviyo.

---

## Deploy to Railway (recommended)

Railway is a hosting platform — your server runs in the cloud 24/7, no laptop needed.

### Step 1 — Put the code on GitHub

1. Go to [github.com](https://github.com) and create a free account if you don't have one
2. Click **+** → **New repository** → name it `clickup-klaviyo` → **Create repository**
3. On your Mac, open Terminal and run these commands one by one:

```bash
cd ~/Desktop
# if you downloaded the project folder here, cd into it first:
cd clickup-klaviyo

git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/clickup-klaviyo.git
git push -u origin main
```

(Replace `YOUR_USERNAME` with your GitHub username.)

### Step 2 — Deploy on Railway

1. Go to [railway.app](https://railway.app) and sign up with your GitHub account
2. Click **New Project** → **Deploy from GitHub repo**
3. Select your `clickup-klaviyo` repo
4. Railway detects it's a Node.js app and deploys it automatically

### Step 3 — Set your environment variables

In Railway, open your project → **Variables** tab → add each of these:

| Variable | What to put |
|---|---|
| `CLICKUP_API_TOKEN` | Your ClickUp API token (Settings → Apps → API Token) |
| `CLICKUP_WEBHOOK_SECRET` | Make up any random string — you'll use this again in Step 4 |
| `TRIGGER_FIELD_NAME` | Exact name of the ClickUp dropdown field to watch (e.g. `Campaign Status`) |
| `TRIGGER_FIELD_VALUE` | The value that triggers it (e.g. `Ready to Send`) |
| `CAMPAIGN_NAME_FIELD` | ClickUp field name that holds the campaign name |
| `SMS_BODY_FIELD` | ClickUp field name that holds the SMS text |
| `KLAVIYO_API_KEY` | Your Klaviyo private API key (Settings → API Keys) |
| `KLAVIYO_LIST_ID` | The Klaviyo list ID to send to (visible in the list's URL) |

### Step 4 — Get your server URL

In Railway, click **Settings** → **Networking** → **Generate Domain**. You'll get a URL like:
```
https://clickup-klaviyo-production.up.railway.app
```

Your webhook endpoint is that URL + `/webhook`:
```
https://clickup-klaviyo-production.up.railway.app/webhook
```

### Step 5 — Register the webhook in ClickUp

1. In ClickUp, go to **Settings** → **Integrations** → **Webhooks**
2. Click **Add Webhook**
3. Paste your webhook URL from Step 4
4. Under events, select **Custom Field Updated**
5. Set the secret to the same value you used for `CLICKUP_WEBHOOK_SECRET`
6. Save

That's it! Test it by updating your trigger field on a ClickUp task.

---

## ClickUp task setup

Each task that should create an SMS campaign needs these custom fields:

| Field | Type | Purpose |
|---|---|---|
| `Campaign Status` | Dropdown | Set to your trigger value to fire the automation |
| `Campaign Name` | Text | Becomes the Klaviyo campaign name |
| `SMS Message Body` | Long text | The actual SMS text |

Field names must exactly match what you set in your Railway environment variables.

---

## Making changes later

1. Edit the code on your computer
2. Run `git add . && git commit -m "your change" && git push`
3. Railway auto-redeploys in about 30 seconds

---

## Checking logs

In Railway, click your service → **Logs** tab. You'll see a line like this every time it runs:

```
✅ Trigger matched on task abc123. Fetching task details…
🎉 Klaviyo SMS campaign created! ID: 01J3X... — "June Flash Sale"
```
