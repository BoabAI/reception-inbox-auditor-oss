# Reception Inbox Auditor

Watches a shared Microsoft 365 mailbox, classifies each email (Referral / Other) with Azure OpenAI, and upserts the result into a SharePoint list that a receptionist works from directly. Built for small clinics that want visibility over a shared reception inbox without changing how reception works.

All data stays inside your tenant. Pick an Azure OpenAI region that satisfies your own data-residency requirements.

Deployment guide: [docs/customer-deployment.md](docs/customer-deployment.md). Build notes: [docs/learnings.md](docs/learnings.md).

## Stack

- Bun + TypeScript (strict)
- Microsoft Graph for mail, `m365` CLI for SharePoint writes
- Azure OpenAI (`gpt-4.1-nano` by default), AAD auth via `DefaultAzureCredential`
- Optional Azure Functions + Bicep deployment (`functions/`, `infra/`)

## Setup

```bash
bun install
cp .env.example .env     # set tenant, mailbox, SharePoint site and Azure OpenAI endpoint
m365 login               # dev auth mode
az login
bun run list:create      # provision the SharePoint list
bun run start            # poll, classify, upsert once
```

For continuous polling, wrap `bun run start` in cron/launchd, or deploy the Function (see the deployment guide).

## Environment variables

All tenant, mailbox, site and endpoint values come from the environment. See [.env.example](.env.example) for the full list: `M365_TENANT_ID`, `M365_CLIENT_ID`, `WATCHED_MAILBOX`, `SP_HOSTNAME`, `SP_SITE_PATH`, `SP_LIST_NAME`, `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_DEPLOYMENT`, `GRAPH_AUTH_MODE`, `CURSOR_STORE` and friends.

## Scripts

`bun run list:create` / `list:teardown` (SharePoint list), `reclassify`, `stats`, `package:init` (interactive customer install), `typecheck`. Smoke tests: `scripts/test-graph.ts`, `scripts/test-classify.ts`, `scripts/test-sharepoint.ts`.

## Rollback

`bun run list:teardown` removes the list; `git revert` for code changes.

## Licence

MIT, see [LICENSE](LICENSE).
