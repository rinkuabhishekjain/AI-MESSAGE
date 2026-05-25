# SMS Templates — WndowServe Appointment Reminder

These are the message templates used by `workflows/appointment-reminder-sms.md`.
Edit the copy freely — the workflow file does not need to change.

**Hard rule:** Keep each filled-in message under **320 characters** so it fits in 2 SMS segments. If you add lines, test the longest realistic combination.

---

## Placeholders

| Placeholder | Source | Example |
|---|---|---|
| `{first_name}` | GHL contact first name | Sarah |
| `{time_window}` | GHL appointment time window | 9–11 AM |
| `{service_address}` | GHL custom field `service_address` | 4421 Oak Lane |
| `{installer_name}` | GHL appointment assigned user (optional) | Mike |

If `{installer_name}` is missing, the agent removes that whole line from the template — no broken sentences.

---

## English (default)

```
Hi {first_name}, this is WndowServe — quick reminder that your window blind installation is tomorrow between {time_window} at {service_address}. Your installer {installer_name} will give you a call when on the way. Please make sure the rooms are accessible and any pets are secured. Reply C to confirm or R to reschedule.
Reply STOP to opt out.
```

**Without installer name (fallback):**

```
Hi {first_name}, this is WndowServe — quick reminder that your window blind installation is tomorrow between {time_window} at {service_address}. Please make sure the rooms are accessible and any pets are secured. Reply C to confirm or R to reschedule.
Reply STOP to opt out.
```

**Filled-in example:**

```
Hi Sarah, this is WndowServe — quick reminder that your window blind installation is tomorrow between 9–11 AM at 4421 Oak Lane. Your installer Mike will give you a call when on the way. Please make sure the rooms are accessible and any pets are secured. Reply C to confirm or R to reschedule.
Reply STOP to opt out.
```

---

## Spanish (`language = es`)

```
Hola {first_name}, somos de WndowServe — recordatorio rápido: su instalación de persianas es mañana entre las {time_window} en {service_address}. Su instalador {installer_name} le llamará cuando esté en camino. Por favor asegúrese de que las habitaciones estén accesibles y las mascotas estén seguras. Responda C para confirmar o R para reprogramar.
Responda STOP para cancelar.
```

**Without installer name (fallback):**

```
Hola {first_name}, somos de WndowServe — recordatorio rápido: su instalación de persianas es mañana entre las {time_window} en {service_address}. Por favor asegúrese de que las habitaciones estén accesibles y las mascotas estén seguras. Responda C para confirmar o R para reprogramar.
Responda STOP para cancelar.
```

---

## Weather Prepend (used when forecast = rain/snow/severe)

**English:** `Heads up — even with the weather, we're still on for tomorrow. `
**Spanish:** `Aviso — a pesar del clima, seguimos confirmados para mañana. `

The agent prepends this to the start of the message. Make sure the total stays under 320 chars after prepending.

---

## Reply Auto-Responses (sent by GHL, not this agent)

| Customer reply | Auto-response |
|---|---|
| `C` / `CONFIRM` / `Y` / `YES` | Thanks {first_name}! We've got you confirmed. See you tomorrow. — WndowServe |
| `R` / `RESCHEDULE` | Thanks {first_name} — we'll reach out shortly to find a new time that works. — WndowServe |
| `STOP` | (GHL sends the legally required opt-out confirmation automatically) |
