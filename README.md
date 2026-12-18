# GoHighLevel and n8n Automation Templates

Three importable n8n workflow templates that connect common lead and booking events to GoHighLevel CRM: lead capture, missed-call text-back, and appointment reminders.

> **Demo templates.** These workflows are portfolio templates built with placeholder credentials and fictional logic. They are not client case studies and they do not claim client results. Replace every placeholder with your own account values and test carefully before using them for a real business.

## Templates

### 1. Lead capture to GoHighLevel

`workflows/01-lead-capture-to-gohighlevel.json`

A website form or funnel sends a webhook to n8n. The workflow normalises the fields, scores the lead with a simple points table, and upserts the contact in GoHighLevel with source and tier tags. The form gets a clean JSON response back.

Best for: landing pages, quote request forms, and funnel opt-ins that should land in the CRM with consistent fields instead of messy raw form data.

### 2. Missed-call text-back

`workflows/02-missed-call-text-back.json`

When a call is missed, your phone system or GoHighLevel workflow sends a webhook to n8n. The workflow builds a friendly text-back message and sends it as an SMS through GoHighLevel conversations, so the caller can reply instead of ringing a competitor.

Best for: local service businesses that cannot always answer the phone during jobs or after hours.

### 3. Appointment reminder

`workflows/03-appointment-reminder.json`

A daily schedule trigger fetches upcoming appointments, shapes a reminder message for each contact, and sends it by SMS through GoHighLevel. The fetch step is a placeholder for your own calendar query, so you can adapt it to your GoHighLevel setup and reminder timing.

Best for: reducing no-shows for booked appointments without manual reminder calls.

## How they fit together

```mermaid
flowchart LR
    A[Website form] --> D[n8n workflows]
    B[Missed call] --> D
    C[Daily schedule] --> D
    D --> E[GoHighLevel contacts]
    D --> F[GoHighLevel conversations]
    E --> G[Pipeline and follow-up tasks]
```

## Setup

Full steps are in `docs/setup-guide.md`. The short version:

1. In n8n, import the workflow JSON file you want.
2. Replace `YOUR_GHL_API_KEY`, `YOUR_GHL_LOCATION_ID`, and the other placeholders with your own values. Prefer n8n credentials or environment variables over pasting keys into nodes.
3. Copy the webhook URL into your form, phone system, or GoHighLevel workflow.
4. Send a test event with fictional data and check the execution and the CRM record.
5. Activate the workflow only after the test looks right.

## Safety notes

- Never commit real API keys to a repository.
- Test with fictional contacts first, so real customers do not get test messages.
- Check SMS consent and messaging rules for your country before sending automated texts.
- The appointment reminder template needs your real calendar query before it can run. Treat it as a starting point, not a finished production job.

## Author

Built by **Muhammad Haris**, AI Automation Developer working with AI voice agents, GoHighLevel CRM, and n8n.

- LinkedIn: https://www.linkedin.com/in/muhammad-haris-009090235/
- Upwork: https://www.upwork.com/freelancers/automatewithharis
- GitHub: https://github.com/muhaharis610

## Licence

MIT. See `LICENSE`.
