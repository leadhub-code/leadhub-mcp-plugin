# Directory submission and maintainer notes

This folder is the plugin. It lives in the Leadhub API repository as `plugins/leadhub`, and `make publish-plugin` copies it to the root of the public repository [leadhub-code/leadhub-mcp-plugin](https://github.com/leadhub-code/leadhub-mcp-plugin).

## ChatGPT review

`make plugin-zip-openai` builds the ZIP for the portal from the committed plugin, without the Claude, Cursor, and Gemini manifests. The review test cases and the release note of the current version are in `.codex-plugin/plugin.json` under `extensions.com.openai`, where the OpenAI submission docs put them; the portal imports and validates them with the ZIP. The test account goes into the review form, and the demo video URL goes into `review.demo_recording_url` once it is recorded.

The test account needs a business whose newest newsletter (`targeted-emailing`) is a draft or scheduled, so the email design case can say when recipients get the change. For a sent campaign the edit changes only the email kept in the editor.

The business must have popups available and an email interest list, so the popup case can design a sign-up popup that subscribes to that list. Its website must be a test site: a reviewer who approves a launch shows the popup to that site's visitors within seconds.

## Tool hints

Each tool has one of six sets of annotations (`lh_api/mcp/annotations.py`):

| Tools | `readOnlyHint` | `destructiveHint` | `openWorldHint` | Why |
| --- | --- | --- | --- | --- |
| Read: analytics, campaigns, products, lists, RFM, `list_audiences`, `get_audience`, `get_popup_definitions`, `get_popup_content`, `validate_popup_launch`, previews such as `get_popup_preview` and `validate_custom_html_popup`, `upload_image` | true | false | false | They only read the Leadhub account the token can access. A popup preview loads only from Leadhub and a fixed list of font services. `upload_image` opens a panel where the user uploads an image; the tool itself uploads nothing. |
| Read from the web: `get_web_page_design` | true | false | true | It measures the colors, buttons, and fonts of a page on the website of a business of the account (its `link` or a subdomain of it) in a browser outside Leadhub, and changes nothing there. It refuses any other URL, and a page that redirects to another website. |
| Read from the web: `get_campaign_email_preview` | true | false | true | It shows a campaign email in a preview panel. Images from other websites, such as product photos from the shop, load through the image proxy of Leadhub, which downloads them from those websites. It changes nothing. |
| Write from the web: `upload_image_from_url` | false | false | true | It copies an image from a public URL the agent names to Leadhub, for use in a popup, and changes nothing on that website. |
| Write: `create_audience` | false | false | false | It adds an audience in Leadhub and changes no existing one. It does not turn ad syncs on. |
| Write: `create_rfm_profile` | false | false | false | It adds an RFM profile in Leadhub. With is_default it also becomes the default profile in place of the current one, which stays unchanged otherwise. No customer gets anything from it. |
| Write: `edit_campaign_email`, `restore_campaign_email_revision` | false | false | false | They save a new revision of a campaign email in the Leadhub email editor and never launch or send a campaign. Earlier revisions stay in the editor history, and `restore_campaign_email_revision` brings one back. |
| Write: `send_campaign_email_preview` | false | false | false | It sends the email of a campaign as a test message only to the address of the user's own Leadhub account, like "Send preview" in the email editor. It never sends the campaign to its recipients. |
| Write: `create_email_campaign`, `duplicate_campaign` | false | false | false | They add an email campaign as a draft, with an empty email or as a copy of another campaign, and change no existing one. They never launch, schedule, or send a campaign. |
| Write: `create_popup_draft`, `create_popup_from_template`, `update_popup_content`, `create_custom_html_popup`, `update_custom_html_popup`, `edit_custom_html_popup`, `restore_campaign` | false | false | false | They add a popup draft, or save a draft or paused popup with a new revision in its history; earlier revisions stay. `restore_campaign` brings an archived popup or automated campaign back paused or as a draft. Nothing is shown on the shop's website until a launch. |
| Write: `create_image_upload`, `complete_image_upload` | false | false | false | The image upload panel calls them to store an image the user picked on their computer in Leadhub. They change no existing image. |
| Destructive: `set_popup_rules` | false | true | false | It overwrites the audience (segment and interest lists) of a popup in draft or paused, which keeps no revision, and saves its display rules with a new revision. It never launches a popup. The app asks the user first. |
| Destructive: `set_campaign_targeting` | false | true | false | It overwrites the segment, the interest lists, or for an automation whether contacts who match at launch get it, of an email or SMS campaign in draft. It never launches, schedules, or sends a campaign. The app asks the user first. |
| Destructive: `update_audience`, `delete_audience` | false | true | false | `update_audience` overwrites the name or the segment; an audience the user syncs to an ad platform passes a new segment there. `delete_audience` also deletes the audience on Facebook. The app asks the user first. |
| Destructive: `rename_campaign` | false | true | false | It overwrites the name of a campaign. A campaign without its own UTM campaign tag carries the new name in the links it sends from then on. It sends nothing. |
| Destructive: `update_rfm_profile`, `delete_rfm_profile`, `restore_rfm_profile` | false | true | false | `update_rfm_profile` overwrites the bounds, segments, or name of a profile. `delete_rfm_profile` stops the RFM conditions that name the profile from matching anyone, and `restore_rfm_profile` makes them match its segments again. RFM conditions of audiences and campaigns find a segment by its name, so a renamed or removed segment matches nobody there. The app asks the user first. |
| Destructive, open-world: `launch_popup`, `pause_popup`, `cancel_popup_schedule`, `archive_campaign` | false | true | true | They change what visitors of the shop's website see: a launch or schedule starts a popup, a pause, schedule cancel, or archive stops it (`archive_campaign` also stops an automated email or SMS campaign). The app asks the user first. |

`openWorldHint` is true for the tools that read the public web and for the destructive tools that change what visitors or recipients get. `get_web_page_design` reads only the websites of the account's businesses, `upload_image_from_url` the one public image URL the agent passes, `get_campaign_email_preview` the images an email links; no tool searches the web. Anyone who visits the shop's website sees the popup they start or stop, and `archive_campaign` also stops the emails or texts an automated campaign sends to recipients. `update_audience` and `delete_audience` stay closed-world: they change one audience in the ad account the user connected, and only the user's own ad campaigns, run outside these tools, decide who sees an ad.

## Plugin files

| File | App | Role |
| --- | --- | --- |
| `.claude-plugin/plugin.json` | Claude Code, Cowork | plugin identity |
| icon in `.claude-plugin/` | Claude directory | the listing icon, where the directory looks for it; the same image as the logo in `assets/`, which Cursor and ChatGPT use |
| `.claude-plugin/marketplace.json` | Claude Code | makes the public repository a marketplace with this one plugin |
| `.mcp.json` | Claude Code, Cowork | remote MCP URL (`type: http`) |
| `.codex-plugin/plugin.json` | ChatGPT, Codex | identity, listing text, three starter prompts, review test cases and the release note for the ChatGPT review |
| `mcp.codex.json` | ChatGPT, Codex | remote MCP URL (`type: http`) |
| `.cursor-plugin/plugin.json` | Cursor | plugin identity, paths to skills and MCP |
| `mcp.cursor.json` | Cursor | remote MCP URL (`url` only; Cursor infers the transport) |
| `gemini-extension.json` | Gemini CLI | extension identity and remote MCP URL (`httpUrl`, Streamable HTTP) |
| `skills/*/SKILL.md` | every app | when to use the workflow and which tools to call |
| `skills/*/agents/openai.yaml` | ChatGPT, Codex | skill name and MCP binding (`transport: streamable_http`) |
| `skills/*/references/` | every app | the notes a skill reads (metrics, categories, comparisons, RFM, segment conditions, capabilities, popups), next to its `SKILL.md` |

Skills and their references are one shared copy. Only the manifests and MCP links differ per app. A reference two skills read is copied into both, because the Agent Skills format resolves a skill's relative paths from its own folder.

`streamable_http` in `agents/openai.yaml` uses an underscore. `http` in `mcp.codex.json` and `.mcp.json` is the same Streamable HTTP transport. In `gemini-extension.json`, `httpUrl` is Streamable HTTP. A `url` field in that file would mean SSE.

The only network call is the MCP client talking to the Leadhub server. The plugin does not call any other host, and it does not read tokens from the machine.

The Gemini CLI gallery needs the GitHub topic `gemini-cli-extension` and a git tag equal to `version` in the manifests (`1.0.0`).

Run the plugin from a local folder:

```bash
claude --plugin-dir plugins/leadhub
gemini extensions link plugins/leadhub
```

From a clone of the public repository, use `.` instead of `plugins/leadhub`. Restart Gemini CLI after linking.

## Release notes

`make publish-plugin` takes the GitHub release text from the line of the manifest version. The release note in `.codex-plugin/plugin.json` matches it.

0.1.0 — First listing. Read-only Leadhub MCP: businesses, campaigns, products, interest lists, RFM, and analytics, plus six analytics workflows.
0.1.1 — Adds skills for campaign content and segmentation.
0.1.2 — Listing fixes for the OpenAI review: a 30-character short description, a composer icon, and expected tools for each test prompt. Every manifest names its homepage, repository, and license. Adds SECURITY.md, .codexignore, and a Claude Code marketplace file, so the public repository installs with one command.
0.2.0 — Edits campaign emails. New tools change the texts, buttons, images, and layout of an email and save a new revision in the Leadhub email editor, without launching or sending the campaign; earlier revisions can be restored. Audiences can be created, edited, copied, and deleted; a delete is confirmed by the user first. Adds the email editing and marketing strategy skills.
1.0.0 — First directory release. Reads Leadhub businesses, campaigns, products, interest lists, RFM, and analytics. Creates, edits, copies, and deletes audiences, and creates, edits, deletes, and restores RFM profiles. Creates email campaigns as drafts, sets who gets them, and edits their emails: a change saves a new revision in the Leadhub email editor and never sends the campaign; a test email goes only to the user's own address. Drafts, edits, launches, pauses, and archives website popups, also in custom HTML with uploaded images, and archives or restores automated email and SMS campaigns. Anything that overwrites, deletes, starts, or stops something is confirmed by the user first. Includes thirteen workflows: reviews of KPIs, channels, campaigns, segments, RFM, retention, and traffic, design of emails, popups, segments, and RFM profiles, and a marketing plan.
