# Get an email when an n8n workflow stops running (heartbeat check)

An error workflow only fires when a run fails. It never fires when a workflow simply stops running: the webhook that nobody calls any more, the schedule someone switched off, the trigger whose credential expired, or the workflow that was renamed or unpublished. Clients usually notice those first.

This template checks every hour that the workflows you care about really ran.

## How it works
- Every hour it reads your published workflows and their last 20 executions through the n8n API.
- Each workflow you list gets a limit in hours. If it has no run inside that limit, you get an email. Manual test runs are not counted as a sign of life.
- A listed workflow that is no longer published is reported too, with its last known name.
- Each problem is emailed once, and once more when it recovers, so you are not spammed every hour.

## Setup (about 5 minutes)
1. In n8n go to Settings > n8n API and create an API key. Add an **n8n API** credential (the base URL ends in `/api/v1`) and select it in both n8n nodes.
2. Open the **Settings** node: enter the email to alert, the sender address, and the workflows to watch with their limit in hours, for example `{"aB3dE5fG7hJ9kL1m": 26}`. Use the workflow ID (the end of its URL, `.../workflow/<ID>`), so a rename does not break the check.
3. Select an SMTP credential in **Send alert email** and publish the workflow.

## Requirements
- n8n with the public API enabled (self-hosted or Cloud plans that include the API)
- An SMTP account for the alert email

## Limitations
- It reads saved executions. If you turned off saving successful executions, a healthy workflow will look silent.
- The "already reported" memory uses workflow static data, which n8n only saves in published runs, not manual tests.

Tested on self-hosted n8n 2.50.11 on December 24, 2026, importing this exact file: silent workflow reported, unpublished workflow reported with its last name, no repeat email on the next two runs, recovery reported.
