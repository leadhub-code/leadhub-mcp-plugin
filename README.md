# Leadhub plugin for Claude

Leadhub is a marketing automation platform for e-shops. It collects orders, products, and website visits from the shop, builds customer segments and RFM profiles from them, and reaches customers with targeted email and SMS campaigns, automated journeys, and popups. Every campaign is measured by the orders and revenue it brings.

This plugin brings your Leadhub account into Claude. Today it can:

- Analyze how the shop, products, and email and SMS campaigns performed in any period, compared with an earlier one, including RFM segments and repeat purchases.
- Find the customers you want to reach and save them as an audience.
- Set up RFM profiles: the score buckets and the named customer segments of the RFM analysis.
- Prepare email campaigns as drafts, choose who gets them, rename or copy them, and archive or restore automated email and SMS campaigns.
- Edit campaign emails: the texts, buttons, images, and layout, and send yourself a test email.
- Draft website popups and sign-up forms, also in your own HTML design with your images, choose where and to whom they show, and launch, pause, or archive them.

You stay in control: anything that overwrites, deletes, starts, or stops something (an audience, an RFM profile, who gets a campaign, a popup, or an automated campaign) waits for your confirmation. A new campaign is a draft and an email edit is saved as a new version in the Leadhub editor. No campaign email or SMS is ever sent to customers; a test email goes only to your own Leadhub address. A changed audience that syncs to ad platforms is updated there too, and a deleted one is deleted there.

Thirteen workflows are bundled as skills. Reviews: KPIs, the email channel, the SMS channel, campaigns, segments, RFM, retention, and traffic. Design: emails, popups, segments, and RFM profiles. And a marketing plan.

You sign in with your Leadhub account. The plugin talks only to the Leadhub MCP server at `https://api.leadhub.co/mcp` and sees only the businesses your account can access.

## Install

Claude Code: install Leadhub from the Claude plugin directory, or from the Leadhub marketplace:

```
/plugin install leadhub --marketplace leadhub-code/leadhub-mcp-plugin
```

Then try `/leadhub:kpi-review`.

Claude apps (web, desktop, mobile) and Cowork: install Leadhub from the Claude directory, or add a custom connector with the URL `https://api.leadhub.co/mcp`. The workflows are available there as prompts from the server.

This branch holds only the files Claude reads. The plugin for ChatGPT, Gemini CLI, and Cursor is on the `main` branch.

## Support and privacy

- Documentation: [api.leadhub.co/mcp/docs](https://api.leadhub.co/mcp/docs)
- Help: [podpora.leadhub.co](https://podpora.leadhub.co/)
- Privacy policy: [leadhub.co/zasady-zpracovani-osobnich-udaju](https://www.leadhub.co/zasady-zpracovani-osobnich-udaju)
- Terms of service: [leadhub.co/podminky-pouziti](https://www.leadhub.co/podminky-pouziti)
- Security issues: [SECURITY.md](SECURITY.md)
