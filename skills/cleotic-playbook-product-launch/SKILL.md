---
name: cleotic-playbook-product-launch
description: "Track the questions buyers will ask before launch day, publish the page that answers them, and watch what AI repeats. Use when the user says something like \"We’re launching something\"."
---

# We’re launching something

Track the questions buyers will ask before launch day, publish the page that answers them, and watch what AI repeats.

## Before you start

- The Cleotic connector (https://mcp.cleotic.ai). If its tools aren’t available, don’t answer from web search. Tell the user Cleotic isn’t connected in this assistant, then:
  - If you can add an MCP server yourself, offer to add it. Otherwise give the steps for this assistant from https://cleotic.ai/skills/install.
  - If they have no Cleotic account, they sign up when they sign in to connect. That gives them a workspace with a 14-day trial and no card. If a tool then asks them to accept Cleotic’s terms, give them the link it returns, then offer `start_brand_setup` to add their brand.
  - Meanwhile, offer `cleotic-check-ai-visibility`, which needs no account.
- These skills are edition 3acf5f10. If list_brands returns another `skills_edition`, tell the user once, after your answer, that they can update them: https://cleotic.ai/skills/install#update.

## Steps

Run these skills in order, and finish each before starting the next. Reuse what an earlier step found rather than calling the same tool again, and stop early when a step says to.

1. **Find the questions buyers ask AI** (`cleotic-questions-buyers-ask-ai`). Carry forward the questions you agreed to track.
2. **Plan a page AI will cite** (`cleotic-plan-a-page`). Plan the launch page around those questions.
3. **Monitor AI answers after a launch** (`cleotic-monitor-a-launch`). Compare what AI says with what you launched. Not now: run it a few days after launch day, once answers mention it.

---

From Cleotic’s AI search playbooks: https://cleotic.ai/skills/playbooks/product-launch.
