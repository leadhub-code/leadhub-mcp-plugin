---
name: retention-review
description: "Review repeat-purchase timing and first-purchase cohort retention. Use when the user asks how buyers come back."
---

Read `references/metrics.md`.

The question is how first-time buyers come back.

`get_repeat_purchase_cycle` shows how fast they return and `get_first_purchase_cohorts` how cohorts retain and spend; other order tools can fill in the picture.

Worth a look, for example: when most returns happen, and whether later cohorts do better or worse than earlier ones. LTV is in the business primary currency from `list_businesses`.

The files named above are in the `references/` folder of this skill. They are copies of the resources the Leadhub MCP server serves, so the skill does not need to read those resources.
