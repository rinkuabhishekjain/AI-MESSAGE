# Workflow: Appointment Reminder SMS (WndowServe)

**Client:** WndowServe (window blind installation)
**Purpose:** The day before each scheduled installation, automatically send the customer a personalized SMS reminder via GoHighLevel (GHL).
**Owner:** Shop owner / dispatcher
**Mode:** Set `dry_run: true` for first runs. Flip to `false` after testing.

---

## Settings

| Setting | Value |
|---|---|
| `dry_run` | `true` (change to `false` to go live) |
| `time_zone` | America/Chicago (Central) |
| `daily_run_time` | 5:00 PM CT |
| `send_window_start` | 9:00 AM CT |
| `send_window_end` | 7:00 PM CT |
| `company_name` | WndowServe |
| `sms_template_file` | resources/sms-templates.md |
| `output_folder` | output/ |

---

## Steps the Agent Follows

### 1. Trigger
Run every day at **5:00 PM Central Time**.
If the current time is outside the send window (before 9 AM or after 7 PM CT), hold and resume at the next valid moment inside the window. Never send outside this window.

### 2. Pull Tomorrow's Appointments from GHL
- Query GHL calendar for all appointments where `appointment_date = today + 1 day` (Central Time).
- For each appointment, collect:
  - `first_name`
  - `phone` (must be a valid mobile number)
  - `time_window` (e.g. "9–11 AM")
  - `service_address`
  - `service_type` (e.g. "window blind installation" — used for future variants)
  - `installer_name` (if assigned in GHL)
  - Custom field flags: `reminder_sent`, `sms_opt_out`, `language`, `confirmed_at_booking`

### 3. Filter the List
Skip any appointment that matches any of these:

| Skip reason | Condition |
|---|---|
| Already reminded | `reminder_sent = true` |
| Opted out of SMS | `sms_opt_out = true` |
| Invalid phone | `phone` is empty, landline, or fails E.164 validation |
| Already confirmed at booking | `confirmed_at_booking = true` |

Log each skip with reason in the daily summary.

### 4. Dedupe Same-Customer Same-Day
If the same phone number has multiple appointments tomorrow, combine into one message listing both windows. Do not send two separate texts to the same person.

### 5. Build Each Message
- Pull the matching template from `resources/sms-templates.md`:
  - `language = "es"` → use Spanish template
  - Otherwise → use English template
- Fill placeholders: `{first_name}`, `{time_window}`, `{service_address}`, `{installer_name}` (omit gracefully if missing).
- Verify final message is under **320 characters** (2 SMS segments). If it exceeds, drop optional lines (installer name first, then access reminder) until it fits.

### 6. Optional: Weather Check
- Look up the forecast for `service_address` (or city/state) for tomorrow.
- If forecast = rain, snow, or severe weather → prepend: `Heads up — even with the weather, we're still on for tomorrow. `
- If weather lookup fails for any reason, skip this step silently. Do not block the send.

### 7. Send via GHL SMS
- For each customer, send the built message through GHL's SMS API on the company's registered number.
- If `dry_run = true`: do NOT send. Just write to the daily summary what *would* have been sent.

### 8. Post-Send Updates
After each successful send:
- Set GHL custom field `reminder_sent = true` on that contact.
- Add a contact note in GHL: `SMS reminder sent at {timestamp} CT — message: "{first 60 chars}…"`.

If a send fails (bad number, delivery error, API failure):
- Log the failure in the daily summary with reason.
- Add a GHL contact note flagging the issue.
- Add the contact to a GHL tag called `needs-manual-followup` so the owner can call them.

### 9. Reply Handling (Background, via GHL Webhook)
The GHL workflow side handles inbound replies separately:
- Reply contains `C`, `Y`, `YES`, `CONFIRM` → mark appointment `confirmed`, no further action.
- Reply contains `R`, `RESCHEDULE` → mark appointment `reschedule-requested`, send GHL internal notification to owner.
- Reply contains `STOP`, `UNSUBSCRIBE`, `END` → set `sms_opt_out = true`, send GHL-required compliance auto-reply.
- Any other reply → forward to owner's GHL inbox for human review.

(See `resources/ghl-setup-notes.md` for how to wire the webhook.)

### 10. Daily Summary Output
At end of run, write a file to `output/` named `sms-reminders-YYYY-MM-DD.md` with:
- Run timestamp + mode (live or dry-run)
- Total appointments tomorrow
- Messages sent (count + list of first names + phones, last 4 digits only)
- Messages skipped (count + reasons grouped)
- Failures (count + contact names + reason)
- Any weather override applied

Keep it bullet-point format. No paragraphs.

---

## Failure Modes & Fallbacks

| Failure | Behavior |
|---|---|
| GHL API down | Retry 3 times with 5-min backoff. If still failing, write failure report to output/ and notify owner via email. |
| Template file missing | Halt run, write error to output/, notify owner. Don't send half-built messages. |
| Single contact send fails | Log it, tag contact, continue with the rest. Do NOT halt the whole batch. |
| Cron fires outside send window | Hold and resume inside window. |

---

## Edit Notes for the Owner

- To change the SMS copy: edit `resources/sms-templates.md` — no need to touch this file.
- To pause the agent for a day: set `dry_run: true` in the Settings table above.
- To add a new language: add a new template block in `resources/sms-templates.md` and use the matching `language` code in GHL.
