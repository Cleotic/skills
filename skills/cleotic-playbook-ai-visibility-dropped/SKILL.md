---
name: cleotic-playbook-ai-visibility-dropped
description: "Check it’s real before anyone panics, find the model and questions behind it, then take one question back. Use when the user says something like \"Our AI visibility dropped\"."
---

# Our AI visibility dropped

Check it’s real before anyone panics, find the model and questions behind it, then take one question back.

## Before you start

- The Cleotic connector (https://mcp.cleotic.ai). If its tools aren’t available, don’t answer from web search. Tell the user Cleotic isn’t connected in this assistant, then:
  - If you can add an MCP server yourself, offer to add it. Otherwise give the steps for this assistant from https://cleotic.ai/skills/install.
  - If they have no Cleotic account, they sign up when they sign in to connect. That gives them a workspace with a 14-day trial and no card. If a tool then asks them to accept Cleotic’s terms, give them the link it returns, then offer `start_brand_setup` to add their brand.
  - Meanwhile, offer `cleotic-check-ai-visibility`, which needs no account.
- These skills are edition aca7f2bb. If list_brands returns another `skills_edition`, tell the user once, after your answer, that they can update them: https://cleotic.ai/skills/install#update.

## Steps

Run these skills in order, and finish each before starting the next. Reuse what an earlier step found rather than calling the same tool again, and stop early when a step says to.

1. **Is this AI visibility change real?** (`cleotic-is-this-change-real`). If Cleotic doesn’t mark the drop as a real change, stop here and say there’s nothing to fix yet.
2. **Why did we drop in ChatGPT?** (`cleotic-chatgpt-visibility-drop`). Carry forward the question that lost the most answers.
3. **Get cited by ChatGPT instead of a competitor** (`cleotic-get-cited-by-chatgpt`). Work on that question, not a new one.

---

From Cleotic’s AI search playbooks: https://cleotic.ai/skills/playbooks/ai-visibility-dropped.
