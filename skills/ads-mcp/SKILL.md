---
name: ads-mcp
description: Use Ads Uploader saved builds, presets, bulk launches, duplication, Agent Inbox approvals and History. Preview changes, upload media, read connected ad accounts and query performance reports.
homepage: https://adsuploader.com
---

## Setup

### Connect

Add this URL as a custom MCP connector in Claude.ai, ChatGPT, or Cursor, then complete the sign-in and consent screen in your browser:

```text
https://adsuploader.com/api/mcp
```

In Antigravity, this plugin adds it for you. Without the plugin, run:

```bash
agy mcp add ads-uploader https://adsuploader.com/api/mcp
```

The hosted server authenticates through OAuth in your browser. No CLI login or token copying is needed. Ask the agent to list your ad accounts to check the connection.

For automations and servers, the hosted MCP also accepts `Authorization: Bearer adk_...`. Create a key under **Account > MCP, CLI & API**; each key is for one person. Signing in with OAuth remains the normal way to connect AI apps like Claude or ChatGPT.

### Files on the user's computer

The hosted server launches ads from local files too. If you can read the user's files and make HTTP requests (Antigravity, Claude Code, Codex and other coding agents), call `ads_upload` with `presigned: true` and each file's `name`, `contentType` and `size`, PUT each file's bytes to its returned URL with `curl -T <file> '<url>'` (part by part for multipart files), then call `ads_upload_finalize`. In chat apps without file access, send a couple of small images inline as base64, or use Google Drive, Dropbox or Frame.io links. The `paths` option (point at a folder) only works in the Ads Uploader CLI (https://adsuploader.com/docs/automation/cli). Never install software on the user's behalf and never add another MCP server.

## Workflow

1. Use `ads_list_accounts` to pick an `accountId`.
2. Use `ads_upload` with local `paths`, public HTTPS `files[].url` sources, a public Google Drive `driveFolderUrl`, a public Dropbox `dropboxFolderUrl`, or a Frame.io `frameioFolderUrl`. URL and folder modes return a `jobId`; poll it with `ads_get_upload` until complete and use the final `batchId`.
   Dropbox: use `dropboxFolderUrl` for a public folder or `files[].url` for public Dropbox file links; the same background job flow applies. No Dropbox connection is needed. Keep the full link, including `rlkey`.

   Frame.io: the user must connect Frame.io in the web uploader (or on Account > Integrations) first; the import uses that connection. Use `frameioFolderUrl` alone for a share, project or folder link (`next.frame.io/share/...`, `next.frame.io/project/...`, or a short `f.io` link), or Frame.io file links in `files[].url`. The CLI command is `ads upload:frameio <folderUrl>`. The connected user must belong to the source Frame.io account. Only originals are imported, newest version of each version stack; preview-only files fail per file and restricted shares are refused. Poll the returned `jobId`, report per-file failures and `result.blocked`, and ask the user to reconnect Frame.io in the web uploader if access expires.
3. Use `ads_preview` with `accountId`, `uploadId`, and ad configuration JSON.
4. Use `ads_create` with the same body when the preview is correct.

## Tools at a glance

| Tool | What it does | Key inputs |
|------|--------------|-----------|
| `ads_whoami` | Show the authenticated user, API host and access level | none |
| `ads_list_accounts` | List Meta ad accounts you can use | none |
| `ads_list_campaigns` | List campaigns in an account | `accountId`, `search`, `status` (`active`, `inactive`, `archived`, `all`), `fields`, `limit`, `offset`, `after`, `fresh` |
| `ads_list_adsets` | List ad sets in a campaign, or across the account without `campaignId` (find ad sets by name; rows include `campaignId`, `campaignName`) | `accountId`, `campaignId` (optional), `search`, `status` (`active`, `inactive`, `archived`, `all`), `fields`, `limit`, `offset`, `after`, `fresh` |
| `ads_list_ads` | List ads in an ad set, or across the account without `adSetId` (find ads by name; rows include `adsetName`, `campaignId`, `campaignName`). Name `reviewFeedback` / `issues` in `fields` for Meta's rejection reasons | `accountId`, `adSetId` (optional), `search`, `status` (`active`, `inactive`, `archived`, `all`), `fields`, `limit`, `offset`, `after`, `fresh` |
| `ads_get_adset` | Read one ad set's settings and full targeting, including included and excluded custom audiences, before copying or duplicating; `detail: "full"` adds raw Meta fields and `compareTo` verifies a copy | `accountId`, `adSetId`; optional `detail`, `compareTo`, `expectedChanges` |
| `ads_get_ad` | Get one ad with its creative details; DISAPPROVED / WITH_ISSUES ads add `reviewFeedback` and `issues` (Meta's reasons); `detail: "full"` adds raw Meta fields and `compareTo` verifies a copy | `accountId`, `adId`; optional `detail`, `compareTo`, `expectedChanges` |
| `ads_list_pages` | List Facebook Pages + connected Instagram | `accountId`, `limit`, `offset` |
| `ads_search_targeting` | Look up city keys and detailed-targeting IDs | `accountId`, `query`, `type`, `limit` |
| `ads_list_insight_fields` | Discover supported Insights fields and query options | `accountId`, `search`, `kind`, `group`, `ids`, `recommended`, `limit`, `offset` |
| `ads_get_insights_job` | Check or page an Insights report | `accountId`, `jobId`, `waitSeconds`, `after`, `limit` |
| `ads_query_insights` | Read bounded Ads Insights pages | `accountId` or `accountIds`, `compare`, `include`, fields, date, breakdown, filter, attribution, sort, paging inputs |
| `ads_list_presets` | List saved API or ad-text presets | `accountId`, `type`, `limit`, `offset` |
| `ads_get_preset` | Get one preset | `accountId`, `presetId` |
| `ads_save_preset` | Save an existing ad as a reusable preset | `accountId`, `fromAdId`, `name`, `shareWithTeam` |
| `ads_list_builds` | List saved uploader builds | `accountId`, `limit`, `offset` |
| `ads_save_build` | Save a durable build (spec and/or webState) | `accountId`, `name`, `notes`, `spec`, `webState` |
| `ads_get_build` | Get one build (full spec and webState by default) | `buildId`, `include` |
| `ads_fork_build` | Duplicate a build into a new draft | `buildId` |
| `ads_update_build` | Rename/patch/replace a build | `buildId`, `expectedRevision`, `name`, `notes`, `specPatch`, `spec`, `webState` |
| `ads_delete_build` | Delete a build | `buildId` |
| `ads_discard_launch` | Discard a launch waiting in the Agent Inbox; the build stays | `accountId`, `buildId` |
| `ads_list_uploads` | List recent media upload batches | `accountId`, `limit`, `offset` |
| `ads_get_upload` | Get a batch, or poll an ingest job | `batchId` (or its alias `uploadId`) or `jobId`, `compact` |
| `ads_upload` | Upload media (paths / URLs / Drive / Dropbox / Frame.io / base64 / presigned) | `accountId`, `paths`, `files`, `driveFolderUrl`, `dropboxFolderUrl`, `frameioFolderUrl`, `presigned`, `batchId`, `cwd` |
| `ads_upload_refresh_urls` | Refresh expired upload links in the same batch | `accountId`, `batchId`, `files` (optional multipart `partNumbers`) |
| `ads_upload_finalize` | Finalize a presigned upload batch | `accountId`, `batchId`, `files`, `thumbnailMap` |
| `ads_preview` | Dry-run with `lifetimeBudget` when applicable and an always-present `warnings` array | same body as `ads_create` |
| `ads_create` | Create ads from a spec body or saved build | see `references/create-inputs.md` |
| `ads_get_job` | Get/resume an ad-creation job | `jobId`, `operations`, `compact` |
| `ads_cancel_job` | Cancel an ad-creation or ingest job | `jobId` |
| `ads_duplicate_preview` | Preview regular duplication (the default), including tree, names and overrides, requiring explicit daily ad set budgets for CBO-to-ABO copies | `accountId`, `level`, `ids`, optional destination, rename, status, childStatus, overrides |
| `ads_duplicate` | Submit a previewed regular duplication; returns `pending_approval` with `reviewUrl` under Launch Approval, otherwise a copy job | `resolvedRequest` plus approved confirmation flags |
| `ads_duplicate_by_post_preview` | Preview social-proof duplication only when keeping engagement was requested | see "Duplicate by post ID" |
| `ads_duplicate_by_post` | Duplicate ads keeping engagement via the same Page post; only when explicitly requested | see "Duplicate by post ID" |
| `ads_get_duplication` | Get/resume a duplication job | `jobId` |

Tool inputs follow the public `/api/v1/` contracts. Campaign, ad set, ad and resource reads account cursor paging as described under Resource reads. Existing Page, preset, build and upload browse tools retain offset paging. The Insights field catalog uses offset paging with a default limit of 100; Insights queries use opaque `paging.after` cursors.

## Full reference

Read the matching file before using those tools or fields:

- [`references/create-inputs.md`](references/create-inputs.md): every `ads_preview` / `ads_create` / `ads_save_build` field: campaign, ad set, budget, targeting, profile, texts, CTA, carousel, flexible, Multi Media, enhancements, AI disclosure, naming, status and scheduling.
- [`references/browsing-and-reporting.md`](references/browsing-and-reporting.md): listing accounts, campaigns, ad sets, ads, pages, audiences and conversions, and `ads_query_insights` reporting.
- [`references/builds-uploads-duplicates.md`](references/builds-uploads-duplicates.md): saved builds, uploading media (including `presigned` local files), choosing a duplicate tool, duplicating by post ID, and jobs.
- [`references/tool-notes-and-access.md`](references/tool-notes-and-access.md): tool notes, CLI-only features, History, resource reads, and access, trial and capacity limits.
- [`references/edits-and-safety.md`](references/edits-and-safety.md): editing live campaigns, ad sets and ads (including changing an ad creative), edit review in the Agent Inbox, saved-build safety, reporting issues and requesting features.
- [`references/product-showcase.md`](references/product-showcase.md): Product Showcase: catalogs, product sets and recommendations under a single image or video ad.
