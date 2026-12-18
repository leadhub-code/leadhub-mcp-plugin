---
name: segment-design
description: "Build a segment of contacts and save it as an audience or as the recipients of a campaign. Use when the user wants to save an audience or set who a campaign goes to."
---

Read `references/segment-conditions.md`.

Ask whom the user wants to reach unless the user said. `list_segment_conditions` lists the conditions this business can use. An audience from `list_audiences` that already matches can be reused.

Build the segment tree, check it with `validate_segment_query`, and count the contacts it reaches with `count_segment_audience`, for the recipients of a campaign together with its interest lists.

Show the user the conditions in plain language, the count, and a name for a new audience, and save only after the user approves: a new audience with `create_audience`, a change with `update_audience`, or the recipients of an email or SMS campaign in draft with `set_campaign_targeting`. An audience synced to an ad platform passes a changed segment there.

The files named above are in the `references/` folder of this skill. They are copies of the resources the Leadhub MCP server serves, so the skill does not need to read those resources.
