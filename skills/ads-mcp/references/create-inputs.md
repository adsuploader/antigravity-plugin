# Create and preview inputs

`ads_create` and `ads_preview` accept the same request body. Preview first, create when it looks right. You must supply media one of three ways, then layer the ad configuration on top.

`ads_preview` returns `newAdSets[].settings.customerLifecycle` with the copied customer lifecycle strategy and the audiences it excludes (Meta `ad_set_goal`), separate from `targeting.excludedCustomAudiences`.

### Required: pick a source

- `accountId` + `uploadId` - create from a completed upload batch.
- `accountId` + `mediaItems` - create from portable saved-build media metadata (images resolve by `mediaHash`, videos by `mediaId`; missing library-video thumbnails are recovered from Meta during preview/create).
- `buildId` - create from a saved build's portable spec. Runtime `accountId` is taken from the build unless you pass it.

Fields:

- `accountId` (string) - ad account ID, e.g. `act_123`.
- `uploadId` (string) - batch ID from `ads_upload` / `ads_get_upload`.
- `buildId` (string) - saved build ID; its spec becomes the create body.
- `mediaItems` (array) - saved-build media metadata; account-bound, so `accountId` must match the account the media was captured under.

### Reuse an existing ad or preset

Presets reuse their saved campaign and ad set when no destination is supplied, including preset-only creates and older saved builds. Preview and create return a non-fatal `PRESET_DESTINATION_USED` warning identifying the saved destination. To choose a different destination, pass `campaign.name` for a new campaign, named `campaign.campaigns` entries in duplicate/split mode, or `campaign.id` / `adSet.id` for an existing destination. With only an explicit `campaign.id`, new ad sets are created. With `copyFromAd` and no `campaign` or `adSet`, a new paused campaign and ad set are created from the template ad's settings; the template's own campaign and ad set are never used unless you pass their IDs.

Cross-campaign create/preview is available only for direct agent requests. Saved builds and Agent Inbox launches must use the template ad's campaign or a new campaign; to save a build for another existing campaign, copy from an ad in that campaign (campaign.id + adSet.id picks one). Existing stored cross-campaign builds can still launch, but cannot be re-saved.

- `copyFromAd` (string) - existing Meta ad ID to copy settings from. Mutually exclusive with `adPresetId`.
- `adPresetId` (string) - saved API preset settings. Mutually exclusive with `copyFromAd`. Without a destination it reuses the preset's saved campaign and ad set (`PRESET_DESTINATION_USED` warning).
- `textPresetId` (string) - saved text preset ID. Cannot be combined with `texts`.

### `campaign` - campaign structure

```json
{ "campaign": { "mode": "duplicate", "campaigns": [{ "name": "Campaign A" }, { "name": "Campaign B" }] } }
```

- `mode` (string, default `single`) - `single` (one campaign), `duplicate` (all media into each campaign), or `split` (media split across campaigns).
- `id` (string) - target an existing campaign.
- `name` (string) - create a new campaign with this name.
- `campaigns` (array) - for `duplicate`/`split`, each `{ id?, name?, mediaIds? }`.
- `dailyBudget` (number, > 0) - CBO daily campaign budget in whole account currency units (e.g. `100` = $100). Mutually exclusive with `lifetimeBudget` and ad-set budgets. Omit both campaign budget fields to inherit the source campaign's budget.
- `lifetimeBudget` (number, > 0) - CBO lifetime campaign budget in whole account currency units. Mutually exclusive with `dailyBudget` and ad-set budgets. Omit both campaign budget fields to inherit the source campaign's budget.

Single campaign is the default: ads go into the template ad's campaign, or a new one when you pass `campaign.name`.

### `adSet` - ad set structure, budget, naming

```json
{ "adSet": { "mode": "autoGroup", "adsPerAdSet": 5, "namePattern": "Ad Set {index:01}", "dailyBudget": 50 } }
```

- `mode` (string, default `single`) - `single`, `perUpload` (one ad set per file), `autoGroup` (split evenly, pair with `adsPerAdSet`), or `custom` (use `groups`).
- `id` (string) - target an existing ad set.
- `name` (string) - name for a single new ad set.
- `namePattern` (string) - naming template for multi-ad-set modes, e.g. `Ad Set {index:01}`.
- `adsPerAdSet` (integer, min 1) - ads per ad set in `autoGroup`.
- `groups` (array) - explicit `custom` groups, each `{ name, mediaIds? }`.
- `groupVariations` (boolean) + `variationIdentifier` (string) - group variant files (same prefix before the identifier) into one ad set.
- `dailyBudget` (number, > 0) - ABO daily budget in account currency units (e.g. `50` = $50). Do not set this for CBO campaigns (budget lives on the campaign; Meta rejects an ad-set budget).
- `bidAmount` (number, > 0) - bid cap in account currency units. Bid-cap strategies (`COST_CAP`, `LOWEST_COST_WITH_BID_CAP`, `TARGET_COST`) need this. `dailyBudget` and `bidAmount` are independent Meta fields; set either or both.
- `minimumRoas` (number, > 0) - minimum ROAS ratio for `LOWEST_COST_WITH_MIN_ROAS` (e.g. `1.5` = 1.5x). Mutually exclusive with `bidAmount`; it can coexist with an ABO daily budget or a CBO campaign budget.
- `minSpend` (number, >= 0) - minimum spend under CBO in whole account currency units. Positive values require `campaign.dailyBudget` or `campaign.lifetimeBudget` in the same request; `0` removes the limit inherited from the source ad set. Mutually exclusive with `minSpendPercentage`.
- `maxSpend` (number, >= 0) - maximum spend under CBO in whole account currency units. Positive values require `campaign.dailyBudget` or `campaign.lifetimeBudget` in the same request; `0` removes the limit inherited from the source ad set. Mutually exclusive with `maxSpendPercentage`.
- `minSpendPercentage` (number, 5-100 in steps of 5, matching Ads Manager) - minimum spend as a percentage of the CBO campaign budget. Also valid when the destination is an existing CBO campaign. Mutually exclusive with `minSpend`.
- `maxSpendPercentage` (number, 5-100 in steps of 5, matching Ads Manager) - maximum spend as a percentage of the CBO campaign budget. Also valid when the destination is an existing CBO campaign. Mutually exclusive with `maxSpend`.

### Advertiser & Payer

For new ad sets, MCP, CLI and API use `adSet.advertiser`: `eu` holds advertiser and payer names, and `verified` holds numeric `advertiserId` and `payerId` values or a `fromAdSetId` donor. Omit a section to copy the source ad set as-is, supply an object to override it, or set that section to `null` to remove its identities. Meta's copied categories remain when verified identities are removed. Payer defaults to advertiser. Names must be 1-512 characters; a payer needs an advertiser in the same section. Categories travel with the source ad set or `fromAdSetId`, except Singapore and Taiwan: their declarations (`SINGAPORE_UNIVERSAL`, `TAIWAN_UNIVERSAL`) follow each new ad set's own targeting and are added or dropped for you. Check `newAdSets[].advertiser.verified.categories` in preview (`requiredForTargeting` marks the Singapore and Taiwan ones): pass `verified.categories` to choose what to declare (CLI `--verified-categories`), for example `["VOLUNTARY_VERIFICATION"]` to attach a verified advertiser without a regulated industry. Omitted, the applicable copied categories are used; country-tied ones are dropped for ad sets that don't target that country. Use verified settings when Meta asks for them, and whenever an ad set targets Singapore or Taiwan, which always need a verified advertiser (Meta errors 3858548 for Singapore and 3858495 for Taiwan). These settings cannot change an existing destination ad set.

Use `adSet.advertiserPerAdSet` for individual planned ad sets, keyed by ad set name, ID or collision-safe `campaign::key`. Omitted sections inherit the build default; a `null` map entry keeps the build default. Preview returns the request in `adSetAdvertiser` and, when supplied, `adSetAdvertiserPerAdSet`, plus resolved values and their origins in each `newAdSets[].advertiser`.

```json
{
  "adSet": {
    "advertiser": {
      "eu": { "advertiser": "Acme LLC", "payer": "Acme Media LLC" },
      "verified": { "fromAdSetId": "123456789" }
    },
    "advertiserPerAdSet": { "Campaign::Ad Set 02": { "verified": null } }
  }
}
```

On Meta error **3858634 (Advertiser is missing)**, call MCP `ads_list_adsets` on the account with `fields: ["regionalRegulationIdentities", "regionalRegulatedCategories"]` and `status: "all"` to include paused ad sets. Follow pagination and choose an ad set that has the required identities and categories. Pass its ID as `adSet.advertiser.verified.fromAdSetId`, then preview again. Requesting `regionalRegulationIdentities` also returns `regionalRegulationIdentityNames` with the same keys and Meta's names, or `null` for names your token cannot read. IDs remain available when names are missing. The same read can include `dsaBeneficiary` and `dsaPayor` for EU names. These fields are fetched only when requested. For the API, use `GET /api/v1/adsets?account_id=act_123&status=all&include=regionalRegulationIdentities,regionalRegulatedCategories` and send the same nested create spec.

### `targeting` - audience for new ad sets

One audience applied to every new ad set in the launch. Omit `targeting` entirely to inherit the source ad set's audience unchanged. This is an AdSpec-shaped override, not raw Meta `flexible_spec`.

```json
{
  "targeting": {
    "selectionVersion": 4,
    "countries": ["US", "CA"],
    "cities": [{ "key": "2525495", "name": "Austin", "region": "Texas", "countryCode": "US", "radius": 25, "distance_unit": "mile" }],
    "ageSelected": true, "ageMin": 27, "ageMax": 52,
    "genderSelected": true, "genders": "women",
    "detailedTargetingSelected": true,
    "detailedTargetingGroups": [[
      { "id": "6003700363290", "name": "Performance-based advertising", "type": "interests" }
    ]]
  }
}
```

- `countries` (array of strings) - ISO 3166-1 alpha-2 codes, e.g. `["US","CA"]`.
- `cities` (array) - each needs `key` (from `ads_search_targeting` type `city`); optional `radius` (10-50 miles or 17-80 km) and `distance_unit` (`mile`|`kilometer`). Cities are added to countries, not subtracted: to target only a city, send no countries.
- `ageMin` / `ageMax` (integers 13-65) - opt-in: set `ageSelected: true` or the values are ignored. `ageMin` must be <= `ageMax`.
- `genders` (string) - `all`, `men`, or `women`. Opt-in: set `genderSelected: true`.
- `detailedTargetingGroups` (array, one OR group for now) - each selection needs `id` and `type`, plus `name` or `value`. `type` is the Meta `flexible_spec` key (`interests`, `behaviors`, `work_employers`, `work_positions`, `industries`, `life_events`, and so on). Get `id`/`name`/`type` from `ads_search_targeting` type `detailed`; never guess them. Detailed targeting replaces, it does not merge - any type you omit is dropped.
- `detailedTargetingSelected` (boolean) - set `true` to override detailed targeting. `true` with an empty `detailedTargetingGroups` array clears the source's detailed targeting; omit or `false` inherits it.
- `selectionVersion` (integer 2|3|4) - metadata version. Use `4` for mixed detailed targeting (required when you send `detailedTargetingGroups`/`detailedTargetingSelected`). `3` is for legacy interest-only builds (`interestGroups`/`interestsSelected`); `2` is for legacy age/gender-only builds. Does not reach Meta.
- `interestGroups` (array) + `interestsSelected` (boolean) - legacy version-3 interest-only shape, kept so older saved builds still launch. Prefer `detailedTargetingGroups` for new work.

Use `ads_search_targeting({ accountId, query, type })` to discover values: `type: "city"` returns the `key` for `cities[]`; `type: "detailed"` returns `{ id, name, type }` for `detailedTargetingGroups`. IDs and city keys must never be guessed.

### `profile` - Page / Instagram / Threads override

By default created ads inherit the Page, Instagram, and Threads identity from the template ad or preset. Override with `profile`:

```json
{ "profile": { "pageId": "123456789012345", "instagramId": "17841400000000000", "threadsId": "987654321098765" } }
```

- `pageId` (string or null) - Facebook Page ID. List available pages with `ads_list_pages`.
- `instagramId` (string or null) - Instagram account ID.
- `useFacebookPage` (boolean) - use the Facebook Page as the Instagram identity when it has no linked Instagram account. Cannot be combined with `instagramId`.
- `threadsId` (string or null) - Threads profile ID.
- `campaigns` (object) - per-campaign identity overrides keyed by campaign ID or unambiguous campaign name, each `{ pageId?, instagramId?, useFacebookPage?, threadsId? }`, for multi-campaign launches.

If you override only `pageId`, the API automatically uses that Page's linked Instagram account, or the Facebook Page identity when no account is linked. Threads still resets because it may belong to the old Page; set `threadsId` explicitly when needed. `ads_list_pages` returns each Page's connected Instagram account.

### `texts` - headlines, bodies, descriptions, CTAs, links

To remove a copied headline, primary text or description, send an empty list (`[]`) for that field. Omitting the field, or `[""]`, keeps the copied text. This applies to `texts.common`, `texts.perAd`, `texts.perAdset` and `texts.perAdSet`.

Use canonical arrays `headlines`, `bodies`, and `descriptions`. For uploaded media, string aliases `headline`, `primaryText` (or `body`), and `description` are accepted. Legacy aliases `title` / `titles` → `headlines` and `linkDescription` → `descriptions` accept strings or string arrays; `websiteUrl` → `link` accepts a string. These aliases work in common, per-ad and per-ad-set text blocks. Unknown text keys, invalid types, an alias with its canonical field, and multiple aliases for the same field are rejected.

```json
{
  "texts": {
    "mode": "common",
    "strategy": "flexible",
    "common": { "headlines": ["Headline 1", "Headline 2"], "bodies": ["Primary text"], "descriptions": ["Description"] }
  }
}
```

- `mode` (string, default `common`) - `common` (same text for all ads), `perAdset` (text per ad set), or `perAd` (text per file).
- `strategy` (string, default `flexible`) - `flexible` (Meta mixes multiple headlines/bodies inside one ad) or `separate` (each text combination becomes a separate ad).
- `common` (text block) - shared text (see text-block fields below).
- `perAd` (object) - text keyed by **filename** (not full path); unspecified fields inherit from the template ad. Preferred shape for one-ad-per-ad-set builds because filenames always match.
- `perAdset` (object) - text keyed by the **final planned ad-set name or ID**. Ad-set names are often generated at create time (e.g. `Ad Set 01`), so a descriptive key that does not match the planned name will not resolve. Use `perAd` unless an ad set genuinely holds multiple ads.
- `urlVariants` (array) - 2-5 destination URLs for a landing-page A/B test; each `{ link, label? }`. Every generated ad set is duplicated once per URL so Meta optimizes each ad+URL pair independently. `label` is optional (falls back to the URL slug). Your ad set budget is multiplied by the number of variants. Each URL must be distinct.

**Text block fields** (used in `common`, each `perAd`/`perAdset` entry):

- `headlines` (array of strings), `bodies` (array of strings), `descriptions` (array of strings).
- `cta` or `callToAction` (string) - CTA button type (see CTA values below); both keys are accepted.
- `link` (string) - destination URL.
- `displayUrl` (string) - display link shown on the ad.
- `urlTags` (string) - query-string tracking params, e.g. `utm_content=hero`.
- `aiDisclosure` (boolean) - per-ad or per-ad-set AI self-disclosure override (see AI disclosure below).

`textPresetId` cannot be combined with `texts`.

### `cta` - top-level call to action and links

```json
{ "cta": { "type": "SHOP_NOW", "link": "https://example.com", "displayUrl": "example.com" }, "urlTags": "utm_source=facebook&utm_medium=paid" }
```

- `cta.type` (string) - CTA button type. Applies to all ads unless a per-ad `cta` overrides it.
- `cta.link` (string) / `cta.displayUrl` (string) - destination and display URL.
- `urlTags` (string, top-level) - tracking query string appended to every ad's link.

**Common CTA values:** `LEARN_MORE`, `SHOP_NOW`, `SIGN_UP`, `SUBSCRIBE`, `GET_OFFER`, `GET_QUOTE`, `CONTACT_US`, `GET_IN_TOUCH`, `BOOK_TRAVEL`, `ORDER_NOW`, `BUY_NOW`, `APPLY_NOW`, `DOWNLOAD`, `SEE_DETAILS`, `WATCH_MORE`, `LISTEN_NOW`, `PLAY_GAME`, `DONATE_NOW`, `OPEN_LINK`, `MESSAGE_PAGE`, `WHATSAPP_MESSAGE`, `INSTAGRAM_MESSAGE`. Other Meta-valid CTA values are also accepted. Objective-specific CTAs (`MESSAGE_PAGE`, `WHATSAPP_MESSAGE`, `INSTAGRAM_MESSAGE`, `CALL_NOW`) require a matching source ad/objective and are normally inherited, not set by hand.

### `carousel` - carousel ads

A carousel takes one headline and one description. Set per-card text with `cards[].cardText` or `cardTexts`; several primary texts (`bodies`) are allowed. Multiple own headlines or descriptions warn at preview/save and are refused at create. Inherited variants warn and use only the first on carousel cards. When every card has a size pair (for example `_4x5` + `_9x16`), the carousel launches as a placement-variant carousel, as it does in the uploader, and uses only its first primary text; preview warns with `CAROUSEL_PRIMARY_TEXT_LIMITED`.

```json
{
  "carousel": [{
    "name": "My Carousel",
    "cards": ["slide1.jpg", "slide2.jpg", "slide3.jpg"],
    "headlines": ["Overall Carousel Headline"], "bodies": ["Overall primary text"], "descriptions": ["Overall description"],
    "cta": "SHOP_NOW", "link": "https://example.com/carousel", "displayUrl": "example.com", "urlTags": "utm_content=my_carousel",
    "cardTexts": [{ "name": "slide1.jpg", "headline": "Card 1", "description": "Card 1 desc", "link": "https://example.com/1", "callToAction": "LEARN_MORE" }]
  }]
}
```

Each group: `name` (string), `cards` (array of 2-10 media references by filename), optional overall `headlines`/`bodies`/`descriptions`, `cta`, `link`, `displayUrl`, `urlTags`, and `cardTexts` (per-card `{ name, headline, description, link, callToAction/cta }`).

### `flexible` - flexible-format ads

```json
{ "flexible": [{ "name": "Flex Ad", "assets": ["hero.jpg", "promo.mp4", "banner.jpg"] }] }
```

Each group: `name` (string) and `assets` (array of 2-10 media references by filename).

### `multimedia` - Multi Media ads

```json
{
  "multimedia": [{
    "name": "Mixed Media Ad",
    "assets": ["hero.jpg", "promo.mp4", "banner.jpg"],
    "assetTexts": [{ "headline": "Hero headline", "primaryText": "Hero primary text", "description": "Hero desc", "link": "https://example.com/hero", "displayUrl": "example.com/hero" }]
  }]
}
```

Each group: `name`, `assets` (2-10 media references), optional `assetTexts` lined up with `assets` by index (each field a single per-asset override; blank fields fall back to the ad's main text). Videos use a public thumbnail URL, recovered from Meta when missing.

Each aspect-ratio size is sent as its own entry, and every placement goes to the size the single-image and video placement rules pick, including the account's saved placement priorities (for example 4x5 for Feeds, 9x16 for Stories, Reels and Audience Network, and 1x1 for Marketplace, Search and Right Column). Sizes do not count toward the limit of 2-10 visuals.

### `creativeEnhancements` - Advantage+ creative features

Website highlights is copied from the source ad and can't be changed yet. All Off, `"none"`, and an empty features list do not cover Website highlights. Preview and saved-build display report it separately as `websiteHighlights`, on or off (copied from the source ad). To change it, edit the source ad in Ads Manager. Sending `texts.common.websiteHighlights`, a `websiteHighlights` value in any text block, or `site_extensions`, `websiteHighlights`, or `website_highlights` in `creativeEnhancements` is rejected.

For uploaded media, set `texts.common.multiAdvertiserAds` to `true` or `false`, or omit it to copy the source ad: on when the source ad has it on, off when the source ad has it off or does not say. The ad is always created with an explicit setting, so off is sent to Meta as an opt-out. This is a whole-build setting and is rejected in per-ad or per-ad-set text blocks. When omitted, it is off while the ad keeps site links, either through copied Website highlights or a source format, because Meta does not allow both together. An explicit `true` is rejected in that case. Source formats can be excluded with `creativeEnhancements.excludedFormats`; Website highlights cannot be changed here. Imported posts keep their existing per-row `multiAdvertiserAds` option. Preview and saved builds show `multiAdvertiserAds` as `on`, `off` or `off: site links`. A saved build that has it on while the ad keeps site links shows `on: not allowed with site links`, and preview and create reject it until `multiAdvertiserAds` is set to `false` or left out.

`video_uncrop` (Expand video) and `translate_voiceover` (Translate voiceover) can only copy an enabled source setting to uploaded video ads. `"all"` uses their source state; requesting one without an enabled source setting is rejected. `"none"` or leaving them out of a features list turns them off. Image animation and image templates are ordinary enhancements.


Via MCP, pass this as an **object** (the string shorthand `"all"`/`"none"`/`"metaDefaults"` and bare feature arrays are CLI-only):

```json
{ "creativeEnhancements": { "useMetaDefaults": false, "features": ["text_translation", "image_touchups"] } }
```

- `{ "useMetaDefaults": true }` - enhancements off, with source formats and Website highlights copied. Omit `creativeEnhancements` to copy the source enhancement settings.
- `{ "useMetaDefaults": false, "features": [...] }` - turn on the listed enhancements, other enhancements off; inherit source formats.
- `{ "text_translation": true, "enhance_cta": false }` - explicit per-feature on/off (any feature key is accepted).

Available features: `text_translation`, `inline_comment`, `enhance_cta`, `text_optimizations`, `reveal_details_over_time`, `show_destination_blurbs`, `image_brightness_and_contrast`, `image_touchups`, `video_auto_crop`, `video_filtering`, `image_animation`, `image_templates`, `adapt_to_placement`, `product_extensions`, `description_automation`, `add_text_overlay`, `music`, `carousel_to_video`, `carousel_dynamic_description`, `multi_share_end_card`, `multi_share_optimized`. Only list features relevant to the media type (`video_auto_crop`/`video_filtering` are video-only; `carousel_*` are carousel-only). `product_tags` only works when the source ad has a catalog with positioned product tags.

`show_destination_blurbs` is displayed as **Show spotlights**.

Source format display options inherit even with an empty or omitted `features` list. To turn one or both off, use `{ "useMetaDefaults": false, "features": [], "excludedFormats": ["format_carousel", "format_collection"] }`. `format_carousel` is Show as carousel and `format_collection` is Show as collection. Omit `excludedFormats` to inherit. A per-feature object such as `{ "format_carousel": false }` also works. Excluded formats must be cloneable on the source (catalog-backed formats require a catalog), cannot also be enabled in `features` or the per-feature object, and are unsupported for existing-post creatives. Non-arrays and unknown IDs are rejected. Formats cannot be enabled if the source lacks them.

### `aiDisclosure` - Meta AI-content self-disclosure

```json
{ "aiDisclosure": true }
```

Self-disclose that an ad's creative was made or significantly edited with AI (Meta's GenAI transparency). Type: boolean. **Off by default and never auto-enabled** - if you omit it, no disclosure is sent. When `true`, every ad in the launch opts in. An explicit value (including `false`) always wins; if you only copy from an existing ad and set nothing, the disclosure state is inherited from that source ad. This matches the CLI `--ai-disclosure` behaviour.

You can also set it per ad or per ad set inside a `texts` block: put `"aiDisclosure": true` (or `false`) inside a `texts.perAd["file.jpg"]` or `texts.perAdset["Ad Set 01"]` entry. Per-entry values override the top-level flag for those ads.

### `adNamePattern` and ad naming

```json
{ "adNamePattern": "{filename} - {date}", "resetAdNameIndexPerAdSet": true }
```

- `adNamePattern` (string) - ad name template. Placeholders: `{filename}`, `{index:01}`, `{variation}`, `{group}`, `{adset}`, `{campaign}`, `{date}`, `{date:short}`, `{timestamp}`. Transforms: `{clean:...}` (strips a trailing aspect-ratio suffix), `{lowercase:...}`, `{uppercase:...}`, `{titlecase:...}`, `{split:DELIM:POS}`.
- `resetAdNameIndexPerAdSet` (boolean) - restart the `{index}` counter in each ad set.

### `options` - status, scheduling, pause level

```json
{ "options": { "status": "PAUSED", "pauseAt": "ad", "schedule": { "startTime": "2026-04-01T09:00:00", "endTime": "2026-04-30T23:59:59" } } }
```

- `status` (string) - `ACTIVE` (default) or `PAUSED`.
- `pauseAt` (string) - which level `PAUSED` applies to: `ad` (default), `adSet`, or `campaign`.
- `schedule.startTime` / `schedule.endTime` (strings) - scheduled start/end. Account-local `YYYY-MM-DDTHH:mm` or `YYYY-MM-DDTHH:mm:ss`, or ISO 8601 with an offset or `Z` (converted to the account time zone).
- New campaigns/ad sets with lifetime budgets are blocked at create with HTTP 400; preview marks these warnings `blocking: true`: `LIFETIME_BUDGET_END_MISSING`, `LIFETIME_BUDGET_END_PASSED`, `LIFETIME_BUDGET_END_BEFORE_START`, `LIFETIME_BUDGET_END_TOO_SOON` can be fixed with `options.schedule.endTime` at least 24 hours after the start or by using a daily budget. `EXISTING_AD_SET_ENDED` and `EXISTING_AD_SET_ENDS_SOON` stay non-blocking and require extending the existing ad set in Ads Manager.

### Saved-build metadata (ignored on create)

`launchable` and `launchBlockers` may appear on a spec read back from a saved build. They are metadata only and are ignored when creating ads; do not set them by hand.
