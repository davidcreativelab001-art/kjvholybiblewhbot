# KJV Holy Bible — WhatsApp Bot

The WhatsApp twin of **@kjvholybiblebot** (Telegram): same content, same 6 languages
(English KJV, हिन्दी, Èdè Yorùbá, Français, Hausa, العربية), same features —
Daily Verse, Bible Search, Read a Chapter (every verse on its own line, numbered
1. 2. 3., with a 🔊 Listen audio button), Topics, 14 Devotionals, Bible Quiz with
scores, Prayer Requests, a Text-size setting (Normal / Large / Extra Large),
Support/Donate (Zenith Bank details by default), and a hidden admin panel
(admins type `admin`).

Unlike Telegram, WhatsApp bots are **web services**: Meta sends each message to
your server by webhook. Deploy this folder as its own Railway project (separate
from the Telegram bot's project).

## Files
- `whatsapp_bot.py` — the whole bot (one file)
- `requirements.txt` — only aiohttp
- `Dockerfile` — build/run definition
- `Procfile` — `web: python whatsapp_bot.py`

## Setup — step by step

### 1. Get a phone number for the bot
Use a number that is **not** currently registered on WhatsApp (a fresh SIM is
easiest). You will receive one SMS/voice code on it during setup.

### 2. Create the Meta app (free)
1. Go to **developers.facebook.com** → log in with Facebook → **My Apps → Create App**
   → choose **Other** → **Business** type → name it e.g. "KJV Holy Bible".
2. In the app dashboard, find **WhatsApp** → **Set up**.
3. **WhatsApp → API Setup**: Meta gives you a free *test number* and a temporary
   token so you can start immediately. For the real bot, click **Add phone number**,
   register your bot's number, choose its display name (e.g. "KJV Holy Bible") and
   category (Religion/Utility). Note the **Phone number ID** (not the number itself).
4. Create a **permanent token**: Meta Business Settings → **Users → System Users**
   → Add → create an Admin system user → **Add Assets → Apps** → your app →
   Full control → **Generate New Token** → pick the app → permissions
   `whatsapp_business_messaging` (and `whatsapp_business_management`) → copy the token.

### 3. Deploy on Railway
1. New Railway project → deploy this folder (GitHub repo or CLI upload).
2. Variables:
   - `WHATSAPP_TOKEN` = the permanent token from step 2
   - `WHATSAPP_PHONE_NUMBER_ID` = the Phone number ID from step 2
   - `WHATSAPP_VERIFY_TOKEN` = any secret word you invent, e.g. `kjv-bible-verify-2026`
   - `ADMIN_NUMBERS` = your own WhatsApp number with country code, no `+`
     (e.g. `2348012345678`) — you receive prayer/support notifications here and
     can open the admin panel by typing `admin`
   - Optional: `SUPPORT_LINK` (payment link), `SUPPORT_DETAILS` (override the
     default Zenith Bank text), `DAILY_HOUR=7`, `DATABASE_PATH=whatsapp_bible.db`
3. Railway → Settings → Networking → **Generate Domain**. Your webhook is:
   `https://<that-domain>/webhook` — opening `https://<that-domain>/` in a browser
   should show "KJV Holy Bible WhatsApp bot is running ✅".

### 4. Connect the webhook in the Meta app
WhatsApp → **Configuration** → Webhook → **Edit**:
- Callback URL: `https://<your-domain>/webhook`
- Verify token: the same `WHATSAPP_VERIFY_TOKEN` value → **Verify and save**
- Webhook fields → **Manage** → tick **`messages`** → Done.

### 5. Test
Message the bot's number on WhatsApp: send `hi`. You should get the language
picker. Pick a language, then use the menu lists and buttons.

## The daily verse & WhatsApp's 24-hour rule
WhatsApp lets a business send free-form messages only within **24 hours** of a
person's last message. This bot handles it automatically:
- Users who chatted within the last ~23 hours get the 07:00 verse free-form (free).
- For everyone else it uses a **template message** — only if you set
  `DAILY_TEMPLATE_NAME`. To create one: WhatsApp Manager → Message templates →
  Create → **Utility** → name it `daily_verse`, language English, body:
  `🌅 {{1}}\n\n{{2}}\n\nOpen the bot and type menu for today's devotional and quiz.`
  Submit for approval (usually quick), then set the variable and redeploy.
- Without a template, outside-window users simply don't get that day's verse —
  everything they ask for in chat still works and is free. A free alternative
  for broadcasting the verse to unlimited people is a **WhatsApp Channel**.

## Notes
- Prayer requests and supporter alerts are sent to `ADMIN_NUMBERS` — WhatsApp's
  24-hour rule applies to those too: if an alert can't be delivered, the request
  is still saved and visible in the admin panel (`admin` → New prayer requests).
- Add a Railway **Volume** mounted at the app folder if you want the database
  (users, scores, prayers, supporters) to survive redeploys.
- Test-number limits: Meta's free test number can only message up to 5 verified
  recipient numbers. Register your own number (step 2.3) for public use; new
  WhatsApp Business accounts start with a messaging limit (e.g. 250–1,000 unique
  users/day) that rises automatically with good standing.
