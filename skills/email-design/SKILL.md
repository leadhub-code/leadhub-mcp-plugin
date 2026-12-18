---
name: email-design
description: "Create a campaign email or change one: texts, buttons, images, structure, or a translation. Use when the user asks to create a new email or email campaign, or to change, rewrite, restyle, or translate the email of a campaign."
---

For a new email, ask what it is about unless the user said, read the newsletter the business sent last, if there is one, with `get_campaign_email_content` and follow its tone and structure, and create the campaign with `create_email_campaign`. To change an email, find its campaign with `list_campaigns` or `search_campaigns`.

Then call `get_email_editing_guide` and follow its steps.

Show the user the edited email with `get_campaign_email_preview`, `use_newest_editor_revision` true. For a new campaign, say that the user picks the recipients and launches it in Leadhub.
