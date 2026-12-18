---
name: rfm-design
description: "Set up an RFM profile: its score bounds and its named customer segments. Use when the user wants to set up or change an RFM profile, its score bounds, or its segments."
---

Read `references/rfm-profile.md`.

Ask what the segments should tell apart unless the user said. `list_rfm_profiles` and `get_rfm_profile` show the profiles; `get_rfm_analysis` shows how the customers fall into a saved profile now.

Propose the bounds and the segments, say how many customers each segment has now, and which segments change. RFM conditions of audiences and campaigns find a segment by its name, so a renamed or removed segment matches nobody there.

Save only after the user approves: a new profile with `create_rfm_profile`, a change with `update_rfm_profile`. `get_rfm_analysis` counts only a saved profile, so show the new counts after the save and offer to adjust the bounds.

The files named above are in the `references/` folder of this skill. They are copies of the resources the Leadhub MCP server serves, so the skill does not need to read those resources.
