# PromptDesk

A CRM for solo freelancers. It tracks clients, projects, time and invoices, and turns that data into ready-to-paste prompts for ChatGPT, Claude or any other AI tool.

**[Live site](https://promptdesk-green.vercel.app)** · [Architecture](docs/architecture.md) · [MCP setup](docs/mcp.md)

![PromptDesk landing page](docs/images/landing.jpg)

## What it does

- **Clients and pipeline.** A client's stage is derived from their projects instead of set by hand.
- **Projects, time and money.** Budgets, a running timer, weekly timesheets, and profit and loss per project.
- **Invoicing through Stripe.** Build an invoice from logged time. Stripe numbers it, emails it, hosts the payment page and reports back by webhook.
- **Prompt generation.** Picks the most relevant CRM records for a question and fits them to a token budget.
- **MCP server.** AI clients can search clients, read financials and, with a token that allows it, log notes and create tasks. Nothing can be deleted over MCP.

The app never calls an AI API itself.

## How the prompt engine works

`lib/prompt-engine/` is pure TypeScript with no I/O:

1. Remove duplicate notes by content hash, then by Jaccard similarity (0.85 or higher).
2. Score each record on recency, deal value, pipeline stage, staleness and match to the objective.
3. Add records from the highest score down. Use the full version if it fits, a summary if not, and otherwise leave it out.
4. Render the template, and record what was included, omitted and why.

## Security

- **Account isolation.** Every query is scoped to an owner ID taken from the session, never from user input. End-to-end tests try to read and write across accounts.
- **Stripe keys** are encrypted with AES-256-GCM. Each user has their own webhook endpoint and signing secret.
- **MCP tokens** are stored only as SHA-256 hashes and are read-only by default.

## Stack

Next.js 16, React 19, TypeScript, Tailwind CSS, PostgreSQL (Supabase), Prisma, Stripe, Vitest, Sentry, Vercel

## Run it locally

You need a Supabase project. Stripe and Sentry are optional.

```bash
npm install
# add the variables listed in docs/architecture.md, section 13, to .env.local
npx prisma generate
npx prisma migrate deploy
npm run dev
```

## Tests

```bash
npm test           # unit tests
npm run test:e2e   # real HTTP requests against a real Postgres, no Docker or credentials needed
```

The end-to-end suite builds its database by replaying every migration. Writing it exposed four defects the unit tests had missed, including Stripe webhooks that had never reached their handler. [Details](docs/architecture.md#what-it-found).

## License

MIT
