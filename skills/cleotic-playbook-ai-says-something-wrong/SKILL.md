---
name: cleotic-playbook-ai-says-something-wrong
description: "Find how widely it’s repeated, trace it to its source, and fix it there and on your own site. Use when the user says something like \"AI is saying something wrong about us\"."
---

# AI is saying something wrong about us

Find how widely it’s repeated, trace it to its source, and fix it there and on your own site.

## Before you start

- The Cleotic connector (https://mcp.cleotic.ai). If its tools aren’t available, don’t answer from web search. Tell the user Cleotic isn’t connected in this assistant, then:
  - If you can add an MCP server yourself, offer to add it. Otherwise give the steps for this assistant from https://cleotic.ai/skills/install.
  - If they have no Cleotic account, they sign up when they sign in to connect. That gives them a workspace with a 14-day trial and no card. If a tool then asks them to accept Cleotic’s terms, give them the link it returns, then offer `start_brand_setup` to add their brand.
  - Meanwhile, offer `cleotic-check-ai-visibility`, which needs no account.
- These skills are edition aca7f2bb. If list_brands returns another `skills_edition`, tell the user once, after your answer, that they can update them: https://cleotic.ai/skills/install#update.

## Steps

Run these skills in order, and finish each before starting the next. Reuse what an earlier step found rather than calling the same tool again, and stop early when a step says to.

1. **Monitor what AI claims about you** (`cleotic-monitor-ai-claims`). Carry forward the wrong claim that appears in the most answers.
2. **Fix wrong information AI gives about you** (`cleotic-fix-wrong-ai-answers`). Carry forward the correction you drafted for your own site.
3. **Fact-check a draft** (`cleotic-fact-check-a-draft`). Check that correction before anyone publishes it.

---

From Cleotic’s AI search playbooks: https://cleotic.ai/skills/playbooks/ai-says-something-wrong.
