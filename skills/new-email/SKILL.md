---
name: new-email
description: "Create an email campaign with a new email, built in the email editor. Use when the user asks to create a new email or email campaign."
---

Ask what the email is about unless the user said. Before you write it, read the newsletter the business sent last, if there is one, with `get_campaign_email_content` and follow its tone and structure.

Create the campaign with `create_email_campaign`. Read its email with `get_campaign_email_for_editing`, call `get_email_editing_guide`, and build the email with add operations in one `edit_campaign_email`.

Show the user the email with `get_campaign_email_preview` and say that the user picks the recipients and launches the campaign in Leadhub.
