<p align="center">
  <img src="assets/banner.png" alt="Ads Uploader for Meta Ads, in Google Antigravity" width="100%">
</p>

# Ads Uploader for Meta Ads

Launch new Meta ads that copy the settings of an ad you already run, straight from your computer or a Google Drive, Dropbox or Frame.io folder. Build carousels and Multi Media ads, run partnership ads, duplicate ads by post ID while keeping their likes, comments and shares, and edit live campaigns with preview and undo. Every change your agent proposes carries a note explaining why, which you read, edit and approve in your Agent Inbox.

It works on its own end to end, or alongside the Ads Uploader web app, where agent-created builds open for you to check and finish, and History shows changes from both.

**You need an Ads Uploader account and a connected Meta account with the permissions for the work you ask for. The 7-day free trial (no card needed) includes full MCP, CLI and API access.**

**You set the rules.** Teach Antigravity your business, how you buy media and your SOPs, and it decides within them. Ads Uploader carries out its changes and adds no AI optimisation or suggestions of its own.

[Setup for Antigravity](https://adsuploader.com/meta-ads-mcp/antigravity) · [MCP docs](https://adsuploader.com/docs/automation/mcp) · [Plans and pricing](https://adsuploader.com/pricing)

## Install

```text
agy plugin install https://github.com/adsuploader/antigravity-plugin
```

The plugin adds the hosted Ads Uploader MCP server (`https://adsuploader.com/api/mcp`) and eleven skills. The first time a tool runs, Antigravity opens Ads Uploader in your browser so you can sign in and approve access. No API keys or tokens go in the plugin.

To connect without the plugin, add the server in **Settings > Customizations > MCP Servers**, or run:

```text
agy mcp add ads-uploader https://adsuploader.com/api/mcp
```

## What's included

| Skill | What it does |
| --- | --- |
| `get-started` | Checks your account, picks the ad account and shows what you can do next. |
| `launch-like-my-best-ad` | Launches new creatives using the settings of an ad that already works. |
| `launch-from-folder` | Builds ads from a local, Google Drive, Dropbox or Frame.io folder. |
| `carousel-ads` | Builds carousel ads from your images and videos. |
| `multi-media-ads` | Builds Multi Media ads with several images or videos per ad. |
| `partnership-ads` | Runs partnership ads with creators and brand partners. |
| `duplicate-keep-engagement` | Duplicates ads by post ID so likes, comments and shares carry over. |
| `edit-live-campaigns` | Edits live campaigns, ad sets and ads with a preview and undo. |
| `agent-inbox-approvals` | Sends proposed changes to your Agent Inbox to approve. |
| `weekly-review` | Reviews last week's results against your rules and queues what to scale, fix or pause for your approval. |
| `ads-mcp` | The full reference for every Ads Uploader tool. |

## Safety

Your agent previews before it creates or edits anything. Launches and edits follow your account's approval settings, so changes can wait in your Agent Inbox until you approve them. New ads keep the status you choose.

## Support and policies

- Support: [adsuploader.com/docs/support/contact](https://adsuploader.com/docs/support/contact) or support@adsuploader.com
- [Privacy policy](https://adsuploader.com/privacy-policy) · [Terms of service](https://adsuploader.com/terms-of-service)
- Licence: MIT (this plugin bundle). The Ads Uploader service has its own terms.

Made by Pingzu Digital LLC.
