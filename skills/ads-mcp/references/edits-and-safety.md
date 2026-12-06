# Edits, edit review and safety

**Agent Edit** defaults to **Approval**. Change it on the **Account Permissions** page: an account-wide default or a per-ad-account setting, which wins. **Approval** is review mode; **Allowed** applies changes directly. `ads_edit_preview` returns `mode: "review"`, `reviewUrl`, `reviewId` and proposal IDs on `items`. Share `reviewUrl` with the user, do not apply, and pass `reviewId` on later previews in the same conversation. The user chooses and approves items in their Agent Inbox. Reviews expire seven days after their last update.

Nine account-scoped tools cover edits: `ads_edit_cancel`, `ads_discard_launch`, `ads_edit_preview`, `ads_edit_apply`, `ads_edit_undo`, `ads_list_edits`, `ads_get_edit`, `ads_list_edit_reviews` and `ads_get_edit_review`. The last two are read-only and show proposal statuses and edit IDs. All require `accountId`. Hosted MCP hides these tools without edit access. `ads_get_account` shows effective settings and their source; MCP cannot change them.

Pass `idempotencyKey` (8–128 letters, digits, underscores or hyphens) to `ads_edit_preview` and reuse it after a timeout. Identical requests replay for 24 hours; `PREVIEW_IN_PROGRESS` means retry in a few seconds. A different body needs a new key. Pending suggestions deduplicate across reviews for the same user and account: reused `items` carry `reused: true`, and `summary.new`/`summary.reused` give counts; there is no top-level `reused` array. Items include `reviewId` only when it differs from the response review; `detail: "full"` adds `reusedProposalIds` when non-empty. A slow preview is visible as a `building` review, becoming `open` when complete.

Passing `reviewId` moves identical pending suggestions into that review with new proposal IDs and cancels their old copies; moved rows count in both `summary.reused` and `summary.moved`. Suggestions already being applied or in a building review stay there; without `reviewId`, identical pending suggestions are reused where they are.

`ads_list_edit_reviews` returns compact metadata and status counts without proposals by default; use `include: "proposals"` for full proposals. `ads_get_edit_review` returns compact rows, 50 per page by default. Use `limit` (maximum 200) and `paging.after` for more; use `detail: "full"` for full proposal fields. A suggestion shows `applying` while an approved change is being sent to Meta; read again shortly for `applied` or `failed`. Rows with the same `operationGroup` came from one operation; they are approved, cancelled and fail together.

Review mode queues proposals after batched reads and local checks, with zero Meta POSTs. Meta accepts or rejects each change when the user applies it; results show each item as applied, failed, skipped or pending. Pending means not sent yet, with a reason; apply the same review again to send these changes. Failed proposals retain a safe Meta reason. One ad's failure does not stop other ads; account errors stop the run. Direct previews also skip validate_only for status, archive, delete and rename; other direct edits still validate.

Preview responses are compact by default: `summary` contains proposal/change counts, `byOp`, object and irreversible counts, and `needsConfirmation`; `items` contains before/after rows and review proposal IDs. Warnings with the same code and message are grouped once with `ids`; differing messages stay separate. Targeting and creative items use `detail: "summary"` and `detailPaths` counts; targeting before/after values summarize the paths. Request `detail: "full"` for full `changes`, per-path `details`, individual warnings and any validation actually performed. Skipped validation has no passed rows. `currency` and `moneyUnit` appear only for money changes. Review responses keep the effective `settings.approvalRule` and omit the top-level rule. Both summary and full edit previews include `settings: { mode, approvalRule, approvalRuleAppliesTo: "edits", launch, source }`. `launch` is the separate Agent Launch mode (`allowed`, `approval` or `off`) applied to the caller; an edit review does not gate a new-ad launch. Older stored plans may omit `launch`.

Deleted, missing and archived objects that cannot take the requested operation are returned in `skipped` with their IDs, operations, reason codes and plain reasons, plus `summary.skipped`; eligible items continue, and archived objects can still be deleted. If every item is skipped, preview returns `422 NOTHING_TO_PREVIEW` with `details.skipped` and creates no review.

Use `ads_edit_cancel` to cancel pending suggestions in one review. Supply `accountId` and required `reviewId`, plus optional `proposalIds`; omit IDs to cancel every pending suggestion in that review. Nothing changes in Meta. The result contains `reviewId`, `cancelled`, per-suggestion `results` (`cancelled` or `refused`, with a reason), and `pendingCount`. Applied suggestions are refused with an `editId` and an `ads_edit_undo` pointer. In-progress and other non-pending suggestions are refused. Cancelled suggestions leave your Agent Inbox.

`ads_get_edit_review` marks pending copies in other open reviews with `duplicateOf` and reports `summary.duplicates`. To clean up older copies, call `ads_edit_cancel` with the older `reviewId` and `duplicatesOnly: true` (CLI: `--duplicates-only`), without `proposalIds`; only duplicate pending suggestions are cancelled and nothing changes in Meta.

Each call supports up to 100 objects (50 IDs per bulk operation). Append two 100-object previews with the same `reviewId` for up to 200 proposals. `reviewUrl` opens `/dashboard/inbox?account_id=...&review=...` at that review.

In **Apply Directly** mode, always show the preview's changes and warnings before applying its 15-minute plan. Set `confirmSpend`, `confirmLiveChange`, `confirmIrreversible` and `allowLargeChange` only after explicit approval of the corresponding change. `EDITS_REVIEW_REQUIRED` means approval must happen on the linked review page, including after an account switches modes. Never retry a partial apply blindly; inspect `ads_get_edit` and current Meta values first.

Archive and delete cannot be undone. `ads_edit_undo` previews reversible changes and creates review proposals in review mode. Money inputs are major units; edit preview/detail money values are minor units; History rows use readable currency amounts. See https://adsuploader.com/docs/automation/edits.

`ads_edit_preview` also accepts ad set `set_targeting` and `set_adset_settings`, plus `set_bid` with `LOWEST_COST_WITH_MIN_ROAS` and `roas_floor` (2.5 means 250%). Use `ads_search_targeting` for location and detailed-targeting IDs. Targeting uses `add`, `remove` and `set` patches on the current audience; `detail: "full"` includes per-path `details` and the full resulting audience, including all detailed-targeting types. Supply a zero-based `group` when several `flexible_spec` groups exist. Undo restores the full recorded audience; internal restore operations are not public inputs.

Ad set settings cover optimization, billing, promoted object, Standard attribution, incremental attribution, DSA beneficiary and payor. Turn incremental attribution off before changing Standard attribution. `destination_type` is read-only. Minimum ROAS requires `VALUE` optimization: campaign-budget accounts change the strategy on the campaign and floors on ad sets. Targeting and settings do not increase spend; `all_live_changes` still requires live-change approval. New operations follow the same Edit Review queue; Meta decides at apply.

### Changing An Existing Ad Creative

Use `ads_edit_preview` with `{ "operations": [{ "op": "set_creative", "level": "ad", "id": "<AD_ID>", "primary_text": "Updated primary text" }] }`. Single-text fields are `primary_text`, `headline`, `description`; multi-text creatives use `texts.bodies`, `texts.headlines`, `texts.descriptions` arrays instead. Link fields are `call_to_action`, HTTPS `link`, `display_link`, and `url_tags` without `?`. Duplicate text variants are refused.

You can edit placement-customised creatives (for example a 4:5 feed + 9:16 story/reels pair) and dynamic asset feeds with several images or videos. Edits preserve every media asset and placement rule. A text field with one row accepts its single-text field; several rows require `texts.bodies`, `texts.headlines` or `texts.descriptions`. Labelled rows require the same number of entries, matched in order; unlabelled dynamic text allows 1 to 5. Non-carousel placement feeds allow only one description. Link and display-link edits update every link row; CTA edits require a single CTA.

To change an image or video, create a new ad in the Uploader. Text-only edits keep the existing image or video.

`existing_post: { post_id: "<pageId>_<postId>" }` switches to an existing Page post; only URL tags can accompany it.

Show `ENGAGEMENT_RESET` prominently: old-post likes, comments and shares stay with the old post. Switching to an existing post avoids that warning. Also explain Meta review and possible learning reset. With `detail: "full"`, the creative row has readable `details`, the current ID in `before`, and `after: null` until apply. The prepared payload is stored for direct apply and rebuilt from current source values during review approval; up to 10 creative edits fit in a plan. These are not spend increases; live-change approval still applies. In review mode share `reviewUrl` and reuse `reviewId`.

Plain and placement-customised carousels support primary text, whole-carousel link, CTA, display link and URL tags. Use `cards: [{ card: 2, headline: "Updated headline", description: "Updated description" }]` for per-card text; card numbers start at 1. Plain carousels also accept per-card `link`; placement-customised carousels refuse it. Scalar headline and description edits are refused on carousels. Existing-post sources accept only URL tags or another post. `CREATIVE_EDIT_UNSUPPORTED` gives a precise reason for flexible, catalog, partnership, language-customised or segment-customised creatives, and unknown asset-feed optimization types. Relaunch with `ads_create` (CLI: `ads create`) using the same media, or use the Uploader's **copy settings from this ad** flow. If attachment fails after creation, inspect `error.details.orphanCreativeId` and the ad; never retry blindly. Undo reattaches the recorded old creative without creating another. Public requests cannot use internal restore operations.

## Saved-build safety and issue reports

Save and update responses include `warnings` and `display` with `totalAdSets`, `totalAds`, and the ads in each ad set. The display uses the web uploader's grouping logic. Compare it with preview totals before launching. An imported-post configuration that the web editor cannot represent returns `display.complete: false` with a reason and null totals; resolve that limitation before comparing totals. Offer to report mismatches, contradictory results, silently ignored fields, or broken tool descriptions using `ads_report_issue` or `ads report:issue`. Show the exact summary and IDs to be sent and call only after the user agrees. Include no personal data.

Group media and per-ad text keys resolve by upload ID, Meta media ID/hash, exact file name, then variant base name. Ambiguous references fail. Unmatched custom groups fail at preview and create. To reuse an existing destination, supply its campaign/ad-set ID explicitly.

Per-ad copy names ignored shared headlines, primary text and descriptions in `warnings`. Shared link, CTA, display URL and URL tags still apply unless a row overrides them. Group `dailyBudget`, `lifetimeBudget` and `bidAmount` use whole account currency units; `minimumRoas` is a ratio. Daily and lifetime budgets are exclusive; lifetime budgets require `options.schedule.endTime`. Ad-set budgets cannot be used under a campaign budget. These group budget controls are currently server/spec-only.

Existing library videos keep their Meta video ID. At preview/create, the server recovers a missing thumbnail from Meta and uploads only that image for its hash. If Meta has no usable thumbnail, the request fails with the video ID.

```bash
ads report:issue --tool ads_preview --expected "Two ad sets" --actual "One ad set" --build-id build_123 --severity error --json
```

`POST /api/v1/issues` accepts `tool`, `expected`, `actual`, and optional `buildId`, `requestId`, `jobId`, `adIds`, `accountId`, and `severity` (`info`, `warning`, `error`, `critical`). Text and IDs are capped and redacted. Reports are logged for the Ads Uploader team to review. The response is `{ "reported": true, "reference": "report_...", "status": "queued" }`. The limit is 10 reports per user per hour. Reporting is available to all CLI/MCP users.

## Request missing capabilities

When a user goal needs a missing capability, offer `ads_request_feature` and continue with the best available workaround. Offer `ads_report_issue` for problems with an existing tool. Before calling either tool, show the user exactly what will be sent, including the summary text and any IDs, ask for permission, and call only after the user agrees. Include no names, emails, ad copy, tokens or other personal data.

Provide `goal` (up to 500 characters) and `missingCapability` (up to 300). Optional fields are `toolsTried` (up to 20 tool names), `accountId`, `level` (`account`, `campaign`, `adset`, `ad`, `creative`, `build`, `upload`, `insights`, or `other`), and `workaround`. Describe the capability; omit names, emails, ad copy, tokens, and other personal data.

Similar requests are grouped. The response includes `requested: true`, a `reference`, `status: 'recorded'`, `duplicate`, and `timesRequested`. A repeated request from the same user within 24 hours does not increase the count. Available to every MCP/CLI user, limited to 20 requests per user per hour.

Post-ID duplication follows the account’s Agent Launch setting, as for every agent copy: Allowed (the default) starts it directly, Approval sends it to the Agent Inbox for approval and Off refuses it. Agent Edit does not apply.
