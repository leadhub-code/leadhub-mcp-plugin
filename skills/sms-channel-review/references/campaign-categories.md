# Campaign categories

The emailing and SMS analytics tabs group campaign types like this.

Email:
- newsletters: targeted-emailing, targeted-emailing-ab
- automations: incremental-emailing
- technical: double_optin
- programmable: transactional_emailing

SMS:
- newsletters: targeted-sms
- automations: incremental-sms
- programmable: transactional_sms

Pass those type strings as `campaign_types`. Pass a group to `*_campaign_type_statistics` as
`campaign_type_groups`, for example {"newsletters": ["targeted-emailing", "targeted-emailing-ab"]}.
Null `campaign_types` means every type of that channel.

`get_targeted_email_campaign_statistics`, `get_incremental_email_campaign_statistics`, and `get_campaign_statistics`
are not these tabs. They load a campaign's own stats (lifetime for a targeted send), filtered by
when the campaign was scheduled. Use the `get_email_*` and `get_sms_*` tools to answer
"what did email do in this period".
