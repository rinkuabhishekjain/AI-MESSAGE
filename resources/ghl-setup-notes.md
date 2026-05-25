# GoHighLevel Setup Notes — WndowServe Appointment Reminder Agent

One-time setup checklist for the WndowServe GHL sub-account before the SMS reminder agent goes live.

---

## 1. SMS-Capable Phone Number

- [ ] WndowServe has a GHL phone number with SMS enabled
- [ ] A2P 10DLC brand + campaign is registered and **approved** (required for US business texting — without this, messages will be filtered or blocked)
- [ ] Brand name registered as "WndowServe" matches what's in the templates

> If A2P registration isn't done yet, do this FIRST. It takes 1–3 weeks for approval and nothing should go live until it's approved.

---

## 2. Custom Fields to Create

Create these on the Contact object in GHL (Settings → Custom Fields → Contact):

| Field name | Type | Purpose |
|---|---|---|
| `service_address` | Text | The home address where the install happens (often ≠ billing address) |
| `reminder_sent` | Checkbox | Set to true after the agent texts. Reset to false when a new appointment is booked. |
| `sms_opt_out` | Checkbox | True if customer replied STOP. Excludes them from all future SMS. |
| `language` | Dropdown (`en`, `es`) | Picks template language |
| `confirmed_at_booking` | Checkbox | True if customer confirmed verbally on the booking call (skip reminder) |

Create on the Appointment object (or use existing fields if available):

| Field | Purpose |
|---|---|
| `time_window` | The booked window (e.g. "9–11 AM"). If GHL only stores exact times, derive the window in the workflow. |
| `installer_name` | Assigned user / installer (use the built-in "Assigned to" if available) |

---

## 3. Reset `reminder_sent` When a New Appointment Is Booked

Inside GHL, create a small workflow:

- **Trigger:** Appointment Booked
- **Action:** Update Contact → `reminder_sent = false`

Without this, a returning customer's flag stays `true` from their last visit and they never get the reminder for their next appointment.

---

## 4. Inbound Reply Webhook (for two-way reply handling)

- [ ] Create a GHL workflow triggered on **Inbound SMS**
- [ ] Add an If/Else branch matching the reply text:
  - Contains `C`, `Y`, `YES`, `CONFIRM` → Update Appointment Status = "Confirmed"
  - Contains `R`, `RESCHEDULE` → Update Appointment Status = "Reschedule Requested" + Internal Notification to owner
  - Contains `STOP`, `UNSUBSCRIBE`, `END` → Update Contact `sms_opt_out = true` (GHL also has a built-in DNC list — flip both)
  - No match → forward to owner's conversation inbox

---

## 5. API Access for the Agent

- [ ] Generate a GHL Private Integration Token for WndowServe sub-account (Settings → Private Integrations)
- [ ] Scopes needed: `contacts.readonly`, `contacts.write`, `calendars/events.readonly`, `conversations/message.write`, `custom-fields.readonly`
- [ ] Store the token in the agent's secrets store (never commit to the workspace folder)

---

## 6. Test Plan (Run This Before Going Live)

1. [ ] Create a test contact with your own phone, `language = en`, no opt-out
2. [ ] Book a test appointment for tomorrow with a time window and `service_address` filled in
3. [ ] Run the agent in `dry_run: true` mode → verify the output file shows the correct message
4. [ ] Flip `dry_run: false` → run again → confirm SMS arrives on your phone with correct copy
5. [ ] Reply `C` from the test phone → confirm appointment status updates in GHL
6. [ ] Reply `STOP` from a second test → confirm `sms_opt_out` flips true and contact is excluded on next run
7. [ ] Reply `R` from a third test → confirm owner gets internal notification

---

## 7. Things That Will Break the Agent if Skipped

- A2P 10DLC not approved → messages silently filtered (customers won't get them, no error)
- `service_address` field empty on a contact → message says "at" with nothing after it. Recommend making the field required on the booking form.
- Phone number stored as landline → GHL will return a delivery error. The agent flags these, but better to validate at booking.
- Time zone mismatch between GHL account settings and the workflow's `time_zone` setting → reminders go out for the wrong day
