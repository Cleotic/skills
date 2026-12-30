---
name: cleotic-playbook-competitor-pulling-ahead
description: "See which engines prefer them and why, then go after the sources that cite them and not you. Use when the user says something like \"A competitor is pulling ahead\"."
---

# A competitor is pulling ahead

See which engines prefer them and why, then go after the sources that cite them and not you.

## Before you start

- The Cleotic connector (https://mcp.cleotic.ai). If its tools aren’t available, don’t answer from web search. Tell the user Cleotic isn’t connected in this assistant, then:
  - If you can add an MCP server yourself, offer to add it. Otherwise give the steps for this assistant from https://cleotic.ai/skills/install.
  - If they have no Cleotic account, they sign up when they sign in to connect. That gives them a workspace with a 14-day trial and no card. If a tool then asks them to accept Cleotic’s terms, give them the link it returns, then offer `start_brand_setup` to add their brand.
  - Meanwhile, offer `cleotic-check-ai-visibility`, which needs no account.
- These skills are edition 3acf5f10. If list_brands returns another `skills_edition`, tell the user once, after your answer, that they can update them: https://cleotic.ai/skills/install#update.

## Steps

Run these skills in order, and finish each before starting the next. Reuse what an earlier step found rather than calling the same tool again, and stop early when a step says to.

1. **Compare your visibility across AI engines** (`cleotic-compare-ai-engines`). Carry forward the engine where the competitor leads by most.
2. **AI brand perception scorecard** (`cleotic-ai-brand-perception`). Carry forward the reasons that engine gives for preferring them.
3. **Build a PR list from AI citations** (`cleotic-pr-list-from-ai-citations`). Start with the sources that engine cites for them and not for you.

---

From Cleotic’s AI search playbooks: https://cleotic.ai/skills/playbooks/competitor-pulling-ahead.
