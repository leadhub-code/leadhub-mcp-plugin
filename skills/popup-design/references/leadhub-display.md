# Showing the user the result

Leadhub tools can show the result of your work in several forms. The order below is Leadhub's recommendation; choose
by your own judgment from what your client can show at this moment and what the user asks for. Leadhub recommends one
form for a result, and another only when that one failed (the HTML did not render) or the user asks for it.
Next to any form, add a short text: what changed, what you could not change, and when it takes effect.

## 1. MCP App

- When: the tool you called links a page to its result and your client shows MCP Apps: the page opens as a panel in the chat.
- How: the panel already shows the result, so Leadhub recommends no other form of it unless the user asks for one, and a short text of what changed. When the panel does not open (a client without MCP Apps gets the same result as data), choose another form. Emails: `get_campaign_email_preview`, on a desktop and a phone with the subject, the preheader and the A/B variants; set `use_newest_editor_revision` true to show a change you just saved. Popups: `create_custom_html_popup`, `update_custom_html_popup`, `edit_custom_html_popup`, `create_popup_draft`, `update_popup_content`, and `get_popup_preview` for a saved popup, with a launch button the user confirms for one in draft or paused (a popup built from widgets without its pages, with a link to its preview in the Leadhub editor), and `validate_custom_html_popup` for pages not saved yet.

## 2. HTML in the chat

- When: the user should see how an email or a popup looks, and your client can show HTML (an artifact, a canvas, or an inline visual).
- How: an email: `get_campaign_email_content` with `include_html` true, its html 700 px wide and 390 px wide; set `use_newest_editor_revision` true to show a change you just saved, leave it false to show what recipients got. A popup: the previews of `get_popup_preview` or `validate_custom_html_popup`, desktop_html 1280 px wide and mobile_html 390 px wide. Render the HTML exactly as returned, without added styles; do not draw your own version from its text.

## 3. Page in Leadhub

- When: the user wants to look at it or work on it in Leadhub.
- How: the web_app_url a tool returned; it opens with the usual sign-in. A campaign, email, popup, audience, or interest list has its own; any other page is the web_app_url of the business from `list_businesses` + "/<page>" from leadhub://capabilities.

## 4. Text

- When: no other form is available or fits.
- How: say it in a few sentences.

## When to leave the order

- The user wants to work on it in Leadhub: give the page link, also when a preview is available.
- The user only wants to know what changed: describe it in text, without a preview.
