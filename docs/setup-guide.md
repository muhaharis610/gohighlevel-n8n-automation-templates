# Setup Guide

This guide covers all three templates in this repository. Work through the shared steps first, then the notes for the template you are importing.

## Before you start

You need:

- An n8n instance, self-hosted or cloud, where you can import workflows
- A GoHighLevel account with API access for your location
- Your GoHighLevel API key and location ID, kept private

Keep credentials out of the workflow JSON. Where a template shows `YOUR_GHL_API_KEY` in a header, replace it with an n8n credential or an environment variable reference if your n8n setup supports it. Never commit a real key to git.

## Shared steps

1. In n8n, open **Workflows** and choose **Import from File**.
2. Select the JSON file for the template.
3. Open each HTTP Request node and replace the placeholders:
   - `YOUR_GHL_API_KEY` with your GoHighLevel API key or credential
   - `YOUR_GHL_LOCATION_ID` with your location ID
   - Any contact, calendar, or business name placeholders with your own values
4. Save the workflow, but do not activate it yet.
5. Send a test event using fictional data, then check the n8n execution log and the GoHighLevel record it created.
6. Activate the workflow once the test result is correct.

## Template 1: Lead capture

File: `workflows/01-lead-capture-to-gohighlevel.json`

1. Copy the production webhook URL from the **Lead Capture Webhook** node.
2. Point your website form or funnel webhook at that URL. Send JSON with fields such as `name`, `phone`, `email`, and `service`. Common field aliases are handled by the normalise step.
3. Submit a fictional test lead. Confirm the contact appears in GoHighLevel with the `website-lead` tag and a lead tier tag such as `lead-hot`.
4. Adjust the scoring points in the **Normalise Lead** code node if your business values different signals.

## Template 2: Missed-call text-back

File: `workflows/02-missed-call-text-back.json`

1. Copy the production webhook URL from the **Missed Call Webhook** node.
2. In your phone system or GoHighLevel workflow, add a webhook action for missed calls that posts the caller number as `from_number` or `phone`.
3. Replace `YOUR_BUSINESS_NAME` in the **Build Text-Back Message** node, and set a real contact ID flow. In production you will usually upsert the contact first, then use the returned contact ID in the SMS node instead of the placeholder.
4. Test with your own mobile number. Confirm the text arrives and that replies land in GoHighLevel conversations.
5. Check SMS consent rules for your country before using this with real callers.

## Template 3: Appointment reminder

File: `workflows/03-appointment-reminder.json`

1. Set the schedule in the **Daily Schedule Trigger** node to a time that suits your reminder window, for example 9am for same-day or next-day reminders.
2. Replace the placeholder calendar request in **Fetch Upcoming Appointments** with your real GoHighLevel calendar query, including `YOUR_GHL_LOCATION_ID` and `YOUR_GHL_CALENDAR_ID`.
3. Make sure each item reaching **Build Reminder Messages** has a contact ID, a first name, and an appointment time. Rename fields in the code node if your API response uses different names.
4. Run the workflow manually with fictional appointment data and confirm the message text before activating the schedule.

## Troubleshooting

- **401 or 403 from GoHighLevel:** the API key is wrong, expired, or not allowed for that location. Re-check the credential and location ID.
- **Contact created with empty fields:** your form sends different field names. Add the names to the alias lists in the normalise code node.
- **Webhook never fires:** check you copied the production URL, not the test URL, and that the workflow is active.
- **SMS not delivered:** confirm the contact ID is real, the number is in international format, and your GoHighLevel messaging setup can send SMS.
