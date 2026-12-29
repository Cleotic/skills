---
name: cleotic-playbook-new-agency-client
description: "For agencies: a snapshot for the kick-off, the questions to track, and the first weekly report. Use when the user says something like \"We’ve won a new client\"."
---

# We’ve won a new client

For agencies: a snapshot for the kick-off, the questions to track, and the first weekly report.

## Before you start

- The Cleotic connector (https://mcp.cleotic.ai). If its tools aren’t available, don’t answer from web search. Tell the user Cleotic isn’t connected in this assistant, then:
  - If you can add an MCP server yourself, offer to add it. Otherwise give the steps for this assistant from https://cleotic.ai/skills/install.
  - If they have no Cleotic account, they sign up when they sign in to connect. That gives them a workspace with a 14-day trial and no card. If a tool then asks them to accept Cleotic’s terms, give them the link it returns, then offer `start_brand_setup` to add their brand.
  - Meanwhile, offer `cleotic-check-ai-visibility`, which needs no account.
- These skills are edition aca7f2bb. If list_brands returns another `skills_edition`, tell the user once, after your answer, that they can update them: https://cleotic.ai/skills/install#update.

## Steps

Run these skills in order, and finish each before starting the next. Reuse what an earlier step found rather than calling the same tool again, and stop early when a step says to.

1. **AI visibility audit for a prospect** (`cleotic-prospect-ai-visibility-audit`). Keep the snapshot: it’s the before picture for the kick-off.
2. **Find the questions buyers ask AI** (`cleotic-questions-buyers-ask-ai`). Track the questions the snapshot showed the client losing.
3. **Weekly AI visibility report** (`cleotic-weekly-ai-visibility-report`). Compare it with the kick-off snapshot. Not now: run it a week after setup, once Cleotic has a week of answers.

---

From Cleotic’s AI search playbooks: https://cleotic.ai/skills/playbooks/new-agency-client.
