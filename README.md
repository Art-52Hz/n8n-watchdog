# n8n Watchdog

Three n8n workflows that tell you when your automations break, before a client does.

Tested on self-hosted n8n 2.50.11 on December 15, 2026, with workflows broken on purpose and a test mailbox.

Free. No account, no tracking: three JSON files you import into your own n8n.

**Download:** [latest release](https://github.com/Art-52Hz/n8n-watchdog/releases/latest) or the green Code button. Screens and background: https://aiprofreelancer.com/tools/n8n-watchdog/

## What's inside

| File | What it does |
|---|---|
| `workflows/01-error-alert.json` | Emails you the workflow, the failed step, the error and a link to the run. Identical errors are muted for 30 minutes, so a broken loop sends one email instead of fifty. |
| `workflows/02-heartbeat.json` | Checks every hour for workflows that should have run and did not, or that are no longer published. An error alert cannot catch those, because nothing failed. Reports each problem once, and again when it recovers. |
| `workflows/03-daily-report.json` | One email every morning: ok and failed runs per workflow over the last 24 hours. |

## Requirements

- n8n with access to the n8n API (workflows 2 and 3 use it). Workflow 1 works without it.
- An SMTP email account.

## Setup

1. **Credentials.** Create an SMTP credential. Then go to Settings > n8n API, create an API key, and add an **n8n API** credential. The base URL ends in `/api/v1`. If n8n calls itself on the same machine, use `http://127.0.0.1:5678/api/v1`: `localhost` can resolve to IPv6 and be refused.
2. **Import** the three JSON files from `workflows/` (Workflows > Import from File).
3. **Edit CONFIG** at the top of the Code node in each workflow: your email addresses, and in the heartbeat the workflows to watch with their limit in hours. List each workflow by its ID, the last part of its URL (`.../workflow/<ID>`), so renaming it later does not break the check. An exact name also works, but after a rename you get one email saying the name is gone and the workflow is no longer watched. For a daily job, 26 hours leaves room for a slow day.
4. **Select your credentials** in the email nodes and the n8n nodes.
5. **Publish** all three. Do not skip Watchdog 1: on n8n 2.x an unpublished error workflow never runs, even when other workflows point to it, so no alert ever arrives. Confirmed on n8n 2.50.11 on December 24, 2026; the [Error Trigger docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.errortrigger/) say the same.
6. **Connect the error alert.** In every workflow you care about, including Watchdog 2 and 3: Settings > Error workflow > Watchdog 1 - Error alert.

## Check that it works

Make a small workflow with a Webhook node and a Code node containing `throw new Error('test')`. Set its error workflow, publish it, and open the production webhook URL. The alert should arrive within a minute. Manual test runs do not trigger error workflows.

## Extra: find retiring OpenAI models

OpenAI shuts down `gpt-4o`, `gpt-4.1`, `tts-1` and `whisper-1` in its API between January 6 and February 26, 2027. `extras/openai-model-scanner.json` lists every workflow and node that uses them. It also flags two cases a text search misses: the OpenAI node's Transcribe and Translate actions, which have `whisper-1` built in (n8n 3.6.4), and Generate Audio left on its `tts-1` default.

Import it, pick your n8n API credential, and run it by hand. It only reads. Tested on n8n 3.6.4 on December 16, 2026. Dates and fixes: https://aiprofreelancer.com/posts/n8n-openai-model-shutdown/

## Limits to know about

- If n8n or the server is down, nothing here can run. The missing morning report is your sign. For instant notice, add a free external uptime check on your n8n URL.
- The heartbeat and report read saved executions. If a workflow is set not to save successful runs, it looks silent. Turn saving on for the workflows you watch, or put them in `ignore`.
- Heartbeat looks at the 20 newest saved runs per workflow. The report counts up to 250 per workflow and says so when it hits that limit.

## License

Free to use on your own and your clients' n8n instances, and free to change. Please link to https://aiprofreelancer.com/tools/n8n-watchdog/ instead of re-uploading or selling the files.

## Questions and bugs

Open an issue with your n8n version and the error text. Remove API keys and client data first.

## More free workflows

[n8n Safe Runs](https://github.com/Art-52Hz/n8n-safe-runs): a warning before API keys expire, no duplicate records when a run is retried, and a check for broken AI JSON.

## Also from us

We make [AI Pro Freelancer](https://aiprofreelancer.com/), and sell one n8n product: the [Freelancer Client Pack](https://aiprofreelancer.com/store/), with client intake, HTML quotes and invoice reminders.
