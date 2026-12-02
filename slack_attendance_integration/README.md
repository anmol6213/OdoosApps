# Slack Attendance Integration (Odoo 19)

Employees mark their attendance from Slack: check-in, check-out and break. The data is saved in Odoo `hr.attendance`.

## Features

- `/login` and `/logout`: check-in / check-out
- `/break` and `/resume`: break start / end
- **Login grace minutes**: this many minutes are subtracted from the login time (default `0`)
- **Minimum break minutes**: breaks shorter than this are not counted (default `5`)
- Net working hours = total hours minus counted breaks
- Per-employee timezone (employee first, then company, then `Asia/Kolkata`)
- Daily summary and optional AI summary (Gemini / Claude)
- HMAC-SHA256 Slack signature verification (5 minute replay protection)

## Slash commands

| Command | Action | Reply |
|---|---|---|
| `/login` | Check-in | Logged in at HH:MM |
| `/break` | Start break | Break started |
| `/resume` | End break | Break ended, or "under N min, not counted" |
| `/logout` | Check-out | Logged out at HH:MM |

## Requirements

- Odoo 19.0, modules: `base`, `hr`, `hr_attendance`
- Python library: `certifi`
- A public HTTPS URL for Odoo (Odoo.sh has this automatically)
- Slack workspace

---

## Slack app setup (from scratch)

### Step 1: Create the app

1. Go to https://api.slack.com/apps → **Create New App**.
2. Choose **Paste a manifest** → **Continue**.
3. Select your workspace → **Next**.
4. In the **JSON** tab, paste the manifest below. Replace `<your-odoo-domain>` (for example `mycompany.odoo.com`).
5. **Next** → **Create**.

```json
{
  "display_information": {
    "name": "Attendance",
    "description": "Employee attendance tracking",
    "background_color": "#151715"
  },
  "features": {
    "bot_user": {
      "display_name": "odoo bot attendance",
      "always_online": false
    },
    "slash_commands": [
      {
        "command": "/login",
        "description": "Check in to work",
        "should_escape": false,
        "url": "https://<your-odoo-domain>/slack/attendance"
      },
      {
        "command": "/logout",
        "description": "Check out from work",
        "should_escape": false,
        "url": "https://<your-odoo-domain>/slack/attendance"
      },
      {
        "command": "/break",
        "description": "Start break",
        "should_escape": false,
        "url": "https://<your-odoo-domain>/slack/attendance"
      },
      {
        "command": "/resume",
        "description": "End break",
        "should_escape": false,
        "url": "https://<your-odoo-domain>/slack/attendance"
      }
    ]
  },
  "oauth_config": {
    "scopes": {
      "bot": [
        "commands",
        "chat:write",
        "users:read",
        "chat:write.customize",
        "incoming-webhook"
      ]
    }
  },
  "settings": {
    "org_deploy_enabled": false,
    "socket_mode_enabled": false,
    "token_rotation_enabled": false
  }
}
```

The **Request URL must be the same** for all four commands: `https://<your-odoo-domain>/slack/attendance`.

### Step 2: Install the app in your workspace

1. Left menu → **Install App** → **Install to <workspace>** → **Allow**.
2. Copy the **Bot User OAuth Token** (`xoxb-...`). This goes into "Slack Bot Token" in Odoo.

### Step 3: Signing Secret

**Basic Information** → App Credentials → **Signing Secret** → **Show** → copy.

You only need the **Signing Secret**. Do not use the Client Secret or Verification Token.

### Step 4: Incoming Webhook URL

On the **Incoming Webhooks** page you will see the webhook URL for your channel (`https://hooks.slack.com/services/...`). If you don't have one, click **Add New Webhook to Workspace** → choose the channel → Allow. Copy the URL.

---

## Odoo setup

### 1. Install the module

In Apps, install **Slack Attendance Integration**.

### 2. Slack Settings

Attendance → **Slack Settings** → New:

| Field | Value |
|---|---|
| Slack Signing Secret | From Step 3 |
| Slack Bot Token | `xoxb-...` from Step 2 |
| Incoming Webhook URL | From Step 4 |
| Login Grace Minutes | `0` |
| Minimum Break Minutes | `5` |
| Send Daily Summary / Summary Time | optional |
| AI Summary | optional (provider and API key) |

Save. Keep only one record **Active**.

### 3. Link employees to Slack

1. In Slack, open the employee's profile → **More (⋮)** → **Copy member ID** (for example `U0A674MRS11`).
2. In Odoo, open the Employee form and paste it into the **Slack User ID** field.
3. Employee form → **Settings** tab → **Timezone** = `Asia/Calcutta`. Otherwise the time in Slack replies is shown in UTC.

### 4. Test

Send `/login` in any Slack channel. Reply: "Logged in at HH:MM". Then send `/logout`.

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `/login failed with the error "dispatch_unknown_error"` | Slack did not get a valid response from Odoo | Check the Request URL, domain and `/slack/attendance` path |
| `Invalid Slack signature` in Odoo log | Wrong Signing Secret, or from a different app | Paste the correct Signing Secret from Basic Information |
| No `/slack/attendance` request in Odoo log | Request URL is wrong or points to a different server | Check the URL in Slash Commands |
| Time in Slack shows UTC (12:31 PM instead of 6 PM) | Employee timezone is `UTC` | Employee → Settings → Timezone = `Asia/Calcutta` |
| Command runs but there is no reply | Employee has no Slack User ID | Fill the Slack User ID on the Employee form |
| Command appears twice in autocomplete | Slack desktop cache | `Ctrl+R` or Help → Troubleshooting → Clear Cache and Restart |
| Changed login grace/break defaults but old records are not affected | Defaults apply only to new records | Change the values manually in the old Slack Settings record |

## Security

- Every request's signature is verified, and requests older than 5 minutes are rejected.
- The Signing Secret and Bot Token are stored as password fields in Odoo.
- Never commit secrets to Git.

## License

LGPL-3. Author: Anmol Patil.
