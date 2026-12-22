# Windsor.ai plugin for Gemini Agent

This plugin connects Gemini Agent to [Windsor.ai](https://windsor.ai). Gemini Agent can then report on data from more than 350 sources: ad platforms, organic social accounts, web analytics, CRM, e-commerce and finance. On many of these sources, it can also make changes that you approve.

The skills in `skills/` tell the agent how to use the Windsor.ai MCP server at `https://mcp.windsor.ai`.

## Requirements

- A Windsor.ai account. You can create one during the first sign-in.
- At least one source connected to Windsor.ai, for example Google Ads, Meta Ads, Instagram or GA4. The agent can give you the link that connects a source.

## Set up the plugin

1. Add the Windsor.ai plugin in Gemini Agent.
2. When Gemini Agent asks you to sign in, sign in with your Windsor.ai account and approve the access.
3. Ask a question, for example "Which data sources do I have connected to Windsor.ai?".

## Required permissions

- **Windsor.ai sign-in (OAuth):** the agent reads data only from the accounts that you connected to Windsor.ai.
- **Source accounts:** to make a change on a platform, the account that you connected must have permission to make that change on the platform.

## Turn on write actions

Write actions are the changes that the agent can make, for example pause a campaign, change a budget or publish a post. To turn them on:

1. Open [Settings > Account](https://onboard.windsor.ai/app/settings/account) in Windsor.ai.
2. Under **API Access**, turn on **Enable write actions for Claude, ChatGPT & API**. The setting also applies to Gemini Agent.
3. If the switch shows "Your team owner manages write actions", ask the team owner to turn on write actions for you.

The setting applies to each team member. Before each change, the skills tell the agent to show you the change and to wait for your approval. Before a change that affects ad spend, Windsor.ai also requires your approval of a preview.

## Skills

The skills come from the [Windsor.ai plugin for Claude Code](https://github.com/windsor-ai/claude-windsor-ai-plugin). They have the `windsor-` prefix here.

| Skill | Name in the Claude Code plugin |
|---|---|
| `windsor-business-data` | `business-data` |
| `windsor-connect` | `windsor-connect` |
| `windsor-create` | `windsor-create` |
| `windsor-crm-insights` | `crm-insights` |
| `windsor-crm-manage` | `crm-manage` |
| `windsor-ecommerce-insights` | `ecommerce-insights` |
| `windsor-ecommerce-manage` | `ecommerce-manage` |
| `windsor-export` | `windsor-export` |
| `windsor-facebook-ads` | `facebook-ads` |
| `windsor-facebook-organic` | `facebook-organic` |
| `windsor-finance-insights` | `finance-insights` |
| `windsor-get-started` | `windsor-get-started` |
| `windsor-gohighlevel` | `gohighlevel` |
| `windsor-google-ads` | `google-ads` |
| `windsor-google-analytics-4` | `google-analytics-4` |
| `windsor-google-business-profile` | `google-business-profile` |
| `windsor-google-merchant-center` | `google-merchant-center` |
| `windsor-google-search-console` | `google-search-console` |
| `windsor-hubspot` | `hubspot` |
| `windsor-insights` | `windsor-insights` |
| `windsor-instagram` | `instagram` |
| `windsor-instagram-public` | `instagram-public` |
| `windsor-klaviyo` | `klaviyo` |
| `windsor-linkedin-ads` | `linkedin-ads` |
| `windsor-linkedin-pages` | `linkedin-pages` |
| `windsor-manage` | `windsor-manage` |
| `windsor-microsoft-ads` | `microsoft-ads` |
| `windsor-optimize` | `windsor-optimize` |
| `windsor-social-media-engage` | `social-media-engage` |
| `windsor-social-media-insights` | `social-media-insights` |
| `windsor-social-media-publish` | `social-media-publish` |
| `windsor-threads` | `threads` |
| `windsor-tiktok-ads` | `tiktok-ads` |
| `windsor-tiktok-organic` | `tiktok-organic` |
| `windsor-web-analytics-insights` | `web-analytics-insights` |
| `windsor-youtube` | `youtube` |

## Support and legal

- Documentation: [README](https://github.com/windsor-ai/windsor-ai-gemini-plugin#readme)
- Support: https://windsor.ai/contact-us/
- Privacy policy: https://windsor.ai/privacy-statement/
- Terms of service: https://windsor.ai/terms-of-service/

## License

MIT. See [LICENSE.txt](LICENSE.txt).
