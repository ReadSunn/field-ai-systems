# Personal finance dashboard

- **For:** me
- **Stack:** Next.js, TypeScript, Prisma, Postgres, Plaid, Tailwind, Vitest, Vercel, an MCP server
- **Status:** live and in use. The repo is private because it sits next to my real accounts.

The screenshots are from the app's demo mode. Every bank name, balance, paycheck, target and date in them is made up.

![Overview](../assets/dashboard-overview.png)

## The problem

My pay changes week to week with the rotation I work, and I wanted one number I could trust for how much is safe to spend before the next check after bills, card statements and every savings goal have taken their share. I also wanted the order of operations for my money written down as code and run against every check.

## What I built

- An engine that runs a fixed order of operations against every paycheck. It's nine steps plus a card payoff step, top to bottom, and each step only draws from what the ones above it leave. Whatever's left after all of them is the good-to-spend number.
- Live balances through Plaid, with the access tokens encrypted at rest.
- Reconciliation, so each modeled paycheck gets matched to the real deposit when it lands and the actual number replaces the estimate.
- Scheduled jobs for syncing, weekly net worth snapshots, and alerts by email and web push.
- A read-only connector for Claude. It's a small MCP server inside the app behind OAuth, so I can ask "can I afford this" from my phone and get an answer off live data.

![Planning](../assets/dashboard-planning.png)

```mermaid
flowchart LR
  A[Banks via Plaid] --> B[Postgres]
  B --> C[Engine: nine-step order]
  C --> D[Dashboard pages]
  C --> E[Read-only MCP connector]
  E --> F[Claude on my phone]
  C --> G[Alerts]
```

## The numbers

- About 36,000 lines of TypeScript
- 1,076 tests in 53 files, all passing
- 46 pull requests with 44 merged, and 207 commits since June 2026

Most of the commits are authored by Claude. I set the requirements, made the calls on the questions that came up and reviewed the results.

## How a change gets built

The bigger features each have a folder in the repo with the same four kinds of file:

1. A spec that says what it has to do in plain language.
2. Build notes on what got built and the defaults that got picked.
3. Grades. A separate agent that never saw the build reviews it against the spec, and it runs as many passes as it takes. The last feature took five. The one before it passed on its third, and a follow-up to it took two more.
4. Rulings on the questions the spec didn't answer, written down so they don't get argued twice.

After that the pull request carries a checklist for before and after merging.

## The connector

It has five tools and all of them are marked read-only. They cover balances, good-to-spend, the status of each step, what's coming up, and whether I can afford a given amount.

- Every tool calls the same function the pages call and then trims the result down. Nothing gets recomputed, so my phone and the dashboard can't disagree.
- There are no writes anywhere in it.
- Responses only carry display names and computed values. No account numbers, bank tokens or internal ids.
- Every response says when the banks last synced and whether the data is stale.

## What broke

### Reimbursements looked like income

A travel reimbursement landed in the same deposit as a paycheck, and the earnings model read it as one very large check. Deposits are capped per pay week at the modeled check now, so a reimbursement can't inflate the year.

### Paying a card looked like spending

A card payment shows up twice, once leaving checking and once arriving at the card. Excluding only one side left the other one counted as spending. Both legs get excluded now, including payments where the other leg falls outside the date window.

### A build sat unfinished for 18 days

I was waiting on a pull request that didn't exist. The session had died with the work committed locally and never pushed, and I only found out when I went and checked the remote for the branch.

![Cash flow](../assets/dashboard-cash-flow.png)
