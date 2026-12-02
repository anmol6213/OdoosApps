# Slack Attendance Integration (Odoo 19)

Employees Slack madhun attendance mark kartat: check-in, check-out ani break. Data Odoo `hr.attendance` madhe save hoto.

## Features

- `/login` ani `/logout`: check-in / check-out
- `/break` ani `/resume`: break start / end
- **Login grace minutes**: login time madhun itke minutes kami karto (default `0`)
- **Minimum break minutes**: itkya peksha kami break count hot nahit (default `5`)
- Net working hours = total hours minus counted breaks
- Per-employee timezone (employee, mag company, mag `Asia/Kolkata`)
- Daily summary ani optional AI summary (Gemini / Claude)
- HMAC-SHA256 Slack signature verification (5 minute replay protection)

## Slash commands

| Command | Kaam | Reply |
|---|---|---|
| `/login` | Check-in | Logged in at HH:MM |
| `/break` | Break suru | Break started |
| `/resume` | Break end | Break ended, kiwa "under N min, not counted" |
| `/logout` | Check-out | Logged out at HH:MM |

## Requirements

- Odoo 19.0, modules: `base`, `hr`, `hr_attendance`
- Python library: `certifi`
- Odoo cha public HTTPS URL (Odoo.sh var automatic asto)
- Slack workspace

---

## Slack app setup (pasun)

### Step 1: App banva

1. https://api.slack.com/apps → **Create New App**.
2. **Paste a manifest** nivda → **Continue**.
3. Workspace nivda → **Next**.
4. **JSON** tab madhe khalcha manifest paste kara. `<your-odoo-domain>` badla (jase `mycompany.odoo.com`).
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

Chaarhi commands cha **Request URL same** pahije: `https://<your-odoo-domain>/slack/attendance`.

### Step 2: Workspace madhe install kara

1. Left menu → **Install App** → **Install to <workspace>** → **Allow**.
2. **Bot User OAuth Token** (`xoxb-...`) copy kara. Ha Odoo madhe "Slack Bot Token" madhe jato.

### Step 3: Signing Secret

**Basic Information** → App Credentials → **Signing Secret** → **Show** → copy.

Fakt **Signing Secret** pahije. Client Secret ani Verification Token vaparu nakos.

### Step 4: Incoming Webhook URL

**Incoming Webhooks** page var tumchya channel sathi webhook URL (`https://hooks.slack.com/services/...`) disto. Navin asel tar **Add New Webhook to Workspace** → channel nivda → Allow. URL copy kara.

---

## Odoo setup

### 1. Module install

Apps madhe **Slack Attendance Integration** install kara.

### 2. Slack Settings

Attendance → **Slack Settings** → New:

| Field | Value |
|---|---|
| Slack Signing Secret | Step 3 cha |
| Slack Bot Token | Step 2 cha `xoxb-...` |
| Incoming Webhook URL | Step 4 cha |
| Login Grace Minutes | `0` |
| Minimum Break Minutes | `5` |
| Send Daily Summary / Summary Time | optional |
| AI Summary | optional (provider ani API key) |

Save kara. Fakt ek record **Active** thevaa.

### 3. Employees la Slack shi jodaa

1. Slack madhe employee cha profile → **More (⋮)** → **Copy member ID** (jase `U0A674MRS11`).
2. Odoo madhe Employee form → **Slack User ID** field madhe paste kara.
3. Employee form → **Settings** tab → **Timezone** = `Asia/Calcutta`. Nahitar Slack reply madhe vel UTC madhe dakhavte.

### 4. Test

Slack madhe kuthlya hi channel madhe `/login` pathva. Reply: "Logged in at HH:MM". Mag `/logout`.

---

## Troubleshooting

| Problem | Karan | Upay |
|---|---|---|
| `/login failed with the error "dispatch_unknown_error"` | Slack la Odoo kadun valid response milala nahi | Request URL, domain ani `/slack/attendance` path tapasa |
| Odoo log madhe `Invalid Slack signature` | Signing Secret chuk kiwa dusrya app cha | Basic Information madhun sahi Signing Secret paste kara |
| Odoo log madhe `/slack/attendance` request ch nahi | Request URL chuk kiwa dusrya server cha | Slash Commands madhe URL tapasa |
| Slack madhe vel UTC dakhavte (6 PM aivaji 12:31 PM) | Employee timezone `UTC` ahe | Employee → Settings → Timezone = `Asia/Calcutta` |
| Command chalto pan kahich reply nahi | Employee la Slack User ID nahi | Employee form madhe Slack User ID bhara |
| Autocomplete madhe command doni vela | Slack desktop cache | `Ctrl+R` kiwa Help → Troubleshooting → Clear Cache and Restart |
| Login grace/break default badalle pan junya record war parinam nahi | Default fakt navin record la lagto | Junya Slack Settings record madhe manually value badla |

## Security

- Prattyek request chi signature verify hote, 5 minute peksha juni request reject hote.
- Signing Secret ani Bot Token Odoo madhe password field ahet.
- Secrets kadhi Git madhe commit karu nakos.

## License

LGPL-3. Author: Anmol Patil.
