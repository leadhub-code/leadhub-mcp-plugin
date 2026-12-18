---
name: popup-design
description: "Design a popup or a web form for the shop's website: collect subscribers, announce an offer, or show a notice. Set who sees it and when, and launch it after approval. Use when the user wants a popup or a web form on the shop's website, to collect subscribers, announce an offer, or show a notice."
---

Read `references/popup-custom-html.md`, `references/popup-types.md`, `references/popup-rules.md`, and `references/leadhub-display.md`.

Ask the user what changes the popup and you cannot find out yourself, and show a first version on your assumptions in the same reply. When the form is not clear (a window, a bar, a slide-in, a teaser), offer the two or three from popup://custom-html that suit the goal.

Subscribing needs the code of an interest list of the right channel from `list_interest_lists`.

The business may already run popups (`list_campaigns` with `campaign_types` ["popup"], `get_popup_campaign_statistics`): two on the same pages compete for the visitor, and their class names must not collide. Change an existing popup only when the user means that one.

Write a new popup as custom HTML with `create_custom_html_popup`. Build it from widgets with `create_popup_draft` only when the user wants marketers to edit it in the Leadhub editor without code. Change a popup the way it was made: `edit_custom_html_popup` or `update_custom_html_popup` for custom HTML, `update_popup_content` for widgets.

Fit it to the shop's website: measure its colors, buttons, and fonts with `get_web_page_design`. Write its copy in the business language.

For the user's own graphics (a logo, a photo, a banner), use the https URL the user gives or one from the shop's website. When the user has the file only on their computer, or attached it to the chat, open `upload_image`: the user uploads it there and you get its URL. Do not make up an image URL.

Before saving, check the pages with `validate_custom_html_popup`. In Claude and ChatGPT its result opens as the preview panel, so show the previews yourself only in a client without it, as its result says. Then wait for the user's feedback and create the popup only when the user approves it. Save a draft (visitors do not see it) without approval only in a client that can show neither the panel nor HTML, and let the user check it through `web_app_url`. In Claude and ChatGPT every save of a popup's content (not a copied onboarding set) opens the saved popup in the preview panel with the launch (a popup built from widgets with a link to its preview in the editor), so do not show it again; elsewhere show a custom HTML popup with `get_popup_preview`, not a preview of your own. Give `web_app_url` after every save, so the user can check it before launch.

Propose where, when, and to whom it shows, and set it with `set_popup_rules` after the user approves: it overwrites the audience of the popup.

Before asking to launch, run `validate_popup_launch` and fix what it lists. Launch with `launch_popup` only after the user approves that exact popup; visitors see it within seconds. A client with MCP Apps lets the user launch it from the preview panel, and a launch, a pause, or a cancelled schedule opens the panel with the new state.

The files named above are in the `references/` folder of this skill. They are copies of the resources the Leadhub MCP server serves, so the skill does not need to read those resources.
