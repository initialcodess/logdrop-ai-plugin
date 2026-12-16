# LogDrop AI plugin

Connect Codex, Claude Code, Cursor, or GitHub Copilot to LogDrop and investigate app health, crashes, device logs, HTTP requests, and security findings. Supported project management features stay within the permissions you grant.

## How it works

The plugin connects to the hosted LogDrop MCP server. You sign in with your LogDrop account in the browser and choose the projects and permissions to share. The plugin contains no account credentials, and installing it does not grant access by itself.

Tool definitions, access checks, and the main usage instructions come from the MCP server. Shared skills add focused investigation, integration, and marketing workflows. No agents, hooks, or scripts are included.

The plugin never asks for passwords, API keys, tokens, or other credentials. Integrations that need them, such as push providers, messaging channels, Slack, Jira, or webhooks, are set up by a person in the LogDrop panel through a link the plugin returns.

## Example requests

- "Use LogDrop to check my app's health over the last 24 hours."
- "Investigate the latest crashes in my project."
- "Show failed HTTP requests for this device."
- "Review my app's security findings."

Specify the project and time range when you know them. The available tools depend on your LogDrop role, selected projects, and permissions. Actions such as sending a push or publishing a customer journey are prepared as a panel review link; a person confirms them in the panel.

## Skills

| Skill | When to use it |
| --- | --- |
| logdrop-integrate-sdk | Install or upgrade the SDK, implement the requested features, and verify real signals. |
| logdrop-plan-event-tracking | Design the business-event contract, reuse existing instrumentation, and register requested missing schemas. |
| logdrop-investigate-crash | Trace a crash occurrence into logs and source, and fix it when requested. |
| logdrop-debug-logs | Reconstruct an application or HTTP failure using logs and session context. |
| logdrop-investigate-anomaly | Test a stored anomaly assessment against actual evidence and plan a remedy. |
| logdrop-review-app-health | Review broad app health or release quality and prioritize the main issues. |
| logdrop-review-security | Investigate static findings, runtime risk events, and Threat Score with coverage limits. |
| logdrop-manage-alerts | Build or tune alert rules, preview conditions, and investigate matching, suppression, and delivery. |
| logdrop-analyze-funnel | Calculate conversion and drop-off, preview a funnel, or save a requested definition. |
| logdrop-build-customer-journey | Design and validate a journey draft, or edit a flow with its runtime effects explained. |
| logdrop-prepare-push | Prepare an audience and content form for a person to send, or inspect an existing campaign. |
| logdrop-review-campaign-performance | Evaluate campaign engagement and journey run outcomes without inventing attribution or reach. |

The skills distinguish diagnosis from a requested change, drafts from publication, and observed evidence from assumptions. They do not close incidents or publish or send campaigns on their own.

## License

The plugin source is available under the MIT License. LogDrop service access is subject to LogDrop's own terms and privacy policy.

Maintainer notes, packaging, and local testing instructions are kept on the `tooling` branch of this repository.
