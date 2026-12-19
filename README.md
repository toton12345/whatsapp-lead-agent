# WhatsApp Lead Agent

An AI assistant that answers a business's WhatsApp messages, collects lead details
(name, interest, budget, location), scores each lead hot / warm / cold, and logs it.
The AI model runs on the server itself with Ollama, so there is no OpenAI or Claude bill.

```
Customer ─► WhatsApp Cloud API ─► Caddy (HTTPS) ─► app (FastAPI) ─► Ollama (qwen3:4b)
                                                     │
                                                     ├─► reply sent back on WhatsApp
                                                     └─► SQLite  (+ optional Google Sheet, CSV export)
```

## What it does

- Replies within the customer's language, using only facts from `business.md`.
- Asks for one missing detail at a time and never re-asks a known one.
- Remembers the last 12 turns of each conversation.
- Flags `wants_human` when the customer asks for a person or the model fails.
- Verifies Meta's webhook signature, ignores duplicates and status events, and only
  answers messages sent to its own phone number ID (no reply loops).
- Exports leads at `https://DOMAIN/admin/leads.csv` and can mirror them to a Google Sheet.

## Requirements

| Item | Notes |
|---|---|
| Linux VPS | 4 vCPU and 8 GB RAM minimum; Ubuntu 22.04/24.04. A GPU is not required. |
| Domain | A subdomain (e.g. `bot.client.com`) with an A record pointing at the VPS IP. |
| Docker | Docker Engine and the Compose plugin. |
| Meta | A verified Meta Business account, a Meta app with the WhatsApp product, and the client's number added to the Cloud API. |

On a CPU-only VPS, `qwen3:4b` takes roughly 5–20 seconds per reply. That is normal for
WhatsApp. For faster replies use a bigger VPS or a smaller model (`qwen3:1.7b`), at some
cost in quality.

## 1. Meta setup

1. In [developers.facebook.com](https://developers.facebook.com), open the app and go to
   **WhatsApp → API Setup**. Copy the **Phone number ID** of the client's real number.
2. Create a **permanent token**: Business Settings → Users → System users → Add (Admin) →
   Assign assets (the app, full control) → Generate token with the permissions
   `whatsapp_business_messaging` and `whatsapp_business_management`.
   The 24-hour temporary token from the API Setup page stops working the next day.
3. Copy the **App secret**: App settings → Basic.
4. Make up a verify token: `openssl rand -hex 24`.

## 2. Server setup

```bash
# On the VPS
curl -fsSL https://get.docker.com | sh
git clone <your-repo> whatsapp-lead-agent   # or scp this folder
cd whatsapp-lead-agent
cp .env.example .env
nano .env            # fill in DOMAIN, WA_*, ADMIN_PASSWORD
nano business.md     # the client's services, area, hours, prices
docker compose up -d --build
docker compose logs -f ollama-pull   # wait for the model download (~2.5 GB) to finish
curl https://YOUR_DOMAIN/health      # -> {"ok":true}
```

Open only ports 80 and 443 (plus SSH) in the VPS firewall. Ollama is never exposed.

## 3. Connect the webhook

In the Meta app, go to **WhatsApp → Configuration → Webhook → Edit**:

- Callback URL: `https://YOUR_DOMAIN/webhook`
- Verify token: the `WA_VERIFY_TOKEN` value from `.env`

Click **Verify and save**, then under Webhook fields **subscribe to `messages`**.
Send a WhatsApp message to the client's number and watch `docker compose logs -f app`.

## 4. Optional: Google Sheet

1. In Google Cloud Console, create a project, enable the **Google Sheets API**, and create a
   **service account**. Download its JSON key to `secrets/google-service-account.json`.
2. Create a sheet and share it (Editor) with the service account's `client_email`.
3. Put the sheet ID (the long part of its URL) in `SHEET_ID`, then run `docker compose up -d`.

The app writes the header row itself and keeps one row per phone number, updated on every message.

## Operating it

| Task | Command |
|---|---|
| View logs | `docker compose logs -f app` |
| Change bot knowledge | edit `business.md`, then `docker compose restart app` |
| Download leads | browser: `https://YOUR_DOMAIN/admin/leads.csv` (user `admin`) |
| Back up data | `docker compose cp app:/data/agent.db ./backup-$(date +%F).db` |
| Update | `git pull && docker compose up -d --build` |

## WhatsApp rules to tell the client

- **24-hour window.** The bot can send free-form replies only within 24 hours of the
  customer's last message. To contact someone after that, the client needs an approved
  template message (paid). This app does not send templates.
- **Charges.** Replies inside the customer-initiated window are free as of Meta's current
  pricing. Templates and marketing messages are charged per message. Check Meta's pricing
  page for the client's country.
- **Consent.** Only customers who message first get replies. Do not use this to send bulk
  messages to bought lists; Meta bans numbers for that.

## Development

```bash
pip install -r requirements.txt pytest
python -m pytest -q    # 11 tests, fake Ollama and Meta APIs, no network needed
```

## Limits

- A 4B model is good at short sales chat and data extraction. It is weaker at long,
  multi-step support questions; it will flag `wants_human` instead of guessing if the
  prompt is followed, but small models can still make mistakes. Review leads regularly.
- Images, voice notes and documents get a "please type your question" reply.
- Run one app container only (the per-customer ordering lock is in memory).
