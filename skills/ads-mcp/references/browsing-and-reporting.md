# Browsing, lookup and performance reporting

- `ads_list_campaigns` / `ads_list_adsets` / `ads_list_ads` - each takes `accountId` (and optionally `campaignId`/`adSetId`; omit it to list or search ad sets and ads across the whole account), plus `search` (name text), `status` (`active` by default; other values mean no filter for campaigns and parent-scoped lists; account-wide lists also support `inactive` and `archived`), optional `fields`, `limit` (1-100, default 25), `after`, `offset`, and `fresh`. Use fields to return only the columns you need; large pages are trimmed to fit the output budget. Follow `pagination.nextOffset` with the same input `after` to consume trimmed rows before advancing the cursor (see Resource reads below).
`detail: "full"` adds `full` with every copied Meta field under its snake_case name; `compareTo` reads the source too and adds `comparison` with `unexpected` and `expected` differences plus the `ignored` field names. `expectedChanges` accepts Meta field names or dotted prefixes such as `promoted_object` and `targeting.geo_locations`. Full read-back and comparison are not available in demo mode.

- `ads_get_adset({ accountId, adSetId, detail?, compareTo?, expectedChanges? })` - one ad set with full targeting and settings (`GET /api/v1/adsets/:id`). `adSet` uses camelCase fields and account-currency budgets with `Minor` twins. Targeting includes `locations`, `excludedLocations`, `ageMin`, `ageMax`, `genders`, `locales`, `detailedTargeting` groups, `detailedExclusions`, `customAudiences`, `excludedCustomAudiences`, `advantageAudience` and `placements` (`automatic` when no placement or device fields are set). Audience names and IDs and every targeting entry are retained without the Insights summary caps. Read this before copying or duplicating an ad set.
- `ads_get_ad({ accountId, adId, detail?, compareTo?, expectedChanges? })` - one ad with full creative details. Handy to find an ad ID for `copyFromAd` or `ads_save_preset`. For a DISAPPROVED or WITH_ISSUES ad it also returns `reviewFeedback` (`global` and `placementSpecific` lists of `{ policy, reason }`) and `issues` (`errorCode`, `errorSummary`, `errorMessage`, `level`); both are null when Meta's reasons could not be read.
- `ads_list_pages({ accountId })` - Facebook Pages plus their connected Instagram accounts, for `profile` overrides.
- `ads_search_targeting({ accountId, query, type, limit })` - `type` is `city` or `detailed`; `query` needs 2+ characters; `limit` is 1-25 (default 8). The only correct way to get city keys and detailed-targeting IDs.
- `ads_list_presets({ accountId, type })` - `type` is `api` (default) or `adText`. `ads_get_preset({ accountId, presetId })` reads one. `ads_save_preset({ accountId, fromAdId, name, shareWithTeam })` saves an existing ad as a reusable API preset (`shareWithTeam` default false).

## Performance reporting

Discovery without filters returns groups and recommended fields. Use `search`, `group`, `kind`, or `ids` for full entries. Optional `accountId` adds custom conversion definitions and names, refreshed after 24 hours.

Use friendly metrics (`leads`, `purchases`, `cost_per_purchase`, `roas`) for business questions. Use `results`/`cost_per_result` to assess optimization goals at campaign, ad set or ad level. Missing native results can be derived from ad set setup and delivery, with `result_source: "derived"` and `result_indicator`; incomplete data stays unknown. Custom conversion fields are `custom_conversion.<id>`, `custom_conversion_value.<id>`, and `cost_per_custom_conversion.<id>`, using digits for the ID. See the [friendly metric formulas](https://adsuploader.com/docs/automation/insights#friendly-metrics-and-campaign-goals). Omitted counts and values are 0 with delivery (impressions > 0) and null otherwise; a positive count without an action value stays null. Native result indicators with empty values are 0 on delivered rows; cost per result stays null for zero results. Ratios with missing or zero denominators are null.

Queries and job reads default to `format: "table"`: row arrays follow `columns` order. Use `format: "objects"` for keyed rows and to distinguish absent keys from explicit nulls. Formatting shares the same cache. Native results preserve indicator and attributed-value indexes, such as `results.0.indicator` and `results.0.values.0.value`.

Use `where` for up to 5 typed `{ field, operator, value }` filters; `excludeZeroImpressions` defaults to true; false includes zero rows. Comparisons test delivery in either period after joining. Numeric comparisons use `gt/gte/lt/lte/eq/neq`; numeric metrics and effective statuses use `in/not_in` arrays. Names allow only `eq/neq/contains/not_contains` with string values; Meta rejects `starts_with` and `in/not_in` on names. Campaign objectives use `in` arrays.

Use asset breakdowns to analyze flexible/dynamic creative. Asset, media, and hourly breakdowns must each be used alone. Object assets flatten into string columns such as `title_asset.text`. Non-default `actionBreakdowns` return separate `actionColumns` and `actionRows` with a zero-based `row` index and `family`; do not combine them with friendly aliases. Both tables count toward the cell and output budgets. A truncated page must be re-requested at a smaller limit before following its cursor.

Use `ads_list_insight_fields` whenever a field ID, action family, date preset, or breakdown is uncertain. Breakdowns belong in `ads_query_insights.breakdowns`, never in `fields`.

`ads_list_insight_fields({ accountId?, search?, kind?, group?, ids?, recommended?, limit?, offset? })`:

- `search` (string) - text matched against field IDs, labels, kinds, and groups.
- `kind` (string) - `dimension`, `metric`, `action_family`, `alias`, `breakdown`, or `date_preset`.
- `group` (string) - exact catalog group such as `delivery`, `conversions`, `video`, `identity`, `breakdown`, or `date`.
- `recommended` (boolean) - when true, return the recommended catalog entries.
- `limit` (integer, 1-100, default 100) - field-catalog page size.
- `offset` (integer, minimum 0, default 0) - field-catalog page offset.

`ads_query_insights({ accountId, ...query })` returns a pending job or `meta`, dynamic `columns`, normalized `rows`, and cursor `paging`:

- `accountId` (string, required) - ad account ID, e.g. `act_123`.
- `mode` (string) - `auto` (default), `sync`, or `async`.
- `fresh` (boolean) - defaults to false; true refreshes the query cache.
- `level` (string) - `account` (default), `campaign`, `adset`, or `ad`.
- `fields` (array, 1-30) - Native metric, dimension, or friendly alias IDs. Request only needed columns.
- `actionBreakdowns` (array) - defaults to action_type; other dimensions produce separate action rows.
- `where` (array) - up to 5 typed value filters.
- `excludeZeroImpressions` (boolean, default true) - exclude zero-impression rows; false includes them. Compare retains delivery in either period.
- `format` (string) - table (default) or objects.
- `actionTypes` (array) - Meta `action_type` values used to select and flatten action-family fields such as `actions` or `cost_per_action_type`.
- `datePreset` (string) - a supported Meta date preset. Mutually exclusive with `timeRange`; defaults to `last_30d` when neither is supplied.
- `timeRange.since` / `timeRange.until` (`YYYY-MM-DD`) - inclusive explicit range in the account timezone. Mutually exclusive with `datePreset`.
- `timeIncrement` (string) - `all_days` (default), `daily`, `weekly`, or `monthly`. Daily ranges are limited to 90 days in sync mode or 400 in auto/async mode.
- `breakdowns` (array, maximum 2) - allowlisted dimensions discovered with `ads_list_insight_fields({ kind: "breakdown" })`.
- `filters.campaignIds` / `filters.adSetIds` / `filters.adIds` (arrays) - entity ID filters using Meta `IN` matching.
- `attribution.useAccountSetting` (boolean) - defaults to true and cannot be true with explicit windows.
- `attribution.windows` (array) - explicit action attribution windows such as `7d_click` and `1d_view`. Friendly metrics such as `purchases` and `roas` report the one window requested; several windows with friendly metrics are refused (`ALIAS_WITH_ATTRIBUTION_WINDOWS`), so request native `actions` or `action_values` with `actionTypes` to compare windows side by side.
- `attribution.reportTime` (string) - `conversion`, `impression`, `mixed`, or `lifetime`.
- `sort.field` / `sort.direction` - sort one native scalar field by `asc` or `desc`; action-family fields are not sortable.
- `limit` (integer, 1-100, default 25) - maximum rows in this Meta page.
- `after` (string) - opaque `paging.after` cursor from the previous response. Keep the query unchanged and use it only when another page is needed.

Example prompts:

- "Which ads spent the most in the last 7 days in account act_X?"
- "Daily CPA for campaign 1201 over the last 30 days."
- "Placement breakdown for ad set 55 over the last 14 days."
- "Compare last week with the week before."

One tool call returns one bounded page per account. Reach, frequency, and CTR are non-additive, so never sum them across rows. Empty rows are a successful response. Zero-impression rows are excluded by default (`excludeZeroImpressions: true`); set `excludeZeroImpressions: false` or use CLI `--include-zero-impressions` to include them. Comparisons keep a row when either period has impressions above zero, so drops to zero remain visible. If a result warns that rows were truncated for the MCP output budget, rerun the same page with fewer fields or a smaller limit before following its cursor. On a 429, report the Retry-After wait and do not retry in a loop. `INSIGHTS_REPORT_FAILED` / `INSIGHTS_JOB_FAILED` (422) mean Meta could not build the report; narrow it, do not retry as-is.

Use `compare: { type: "previous_period" }` for "vs last period", `previous_year` for last year, or `{ type: "custom", timeRange: { since, until } }` for explicit prior dates. Comparison requires `all_days`, sync execution, a bounded preset/range, and default action breakdowns. Previous-year dates clamp Feb 29 to Feb 28. Each numeric metric gets adjacent `.previous`, `.change`, and `.change_pct` columns. Missing matches remain null; a zero prior value yields a null percentage. `meta.compare` records the ranges. `COMPARE_PARTIAL` means prior coverage was bounded at 500 rows and three cursor pages.

Use `include: ["status", "budget", "creative"]` for context instead of separate list calls. With a non-empty `include`, the default limit is 10 rows; otherwise it remains 25. Explicit limits are unchanged. Tool results use compact JSON, and Insights and resource lists share a 40 KB output budget. Other categories are `schedule`, `setup`, and `targeting`. `entities` holds campaign, ad set, and ad maps; `meta.entityRefs` links them to each row by index, including table format. Parent budgets use major currency units and keep raw `<field>_minor` strings. Targeting and dynamic creative assets are summaries. Targeting summaries use `geo.countries`, `country_groups` (`{ key, label }`, including European Economic Area (EEA)), region and geo-market names, cities with radius/unit, zip and custom-location samples, and `location_types`. The same fields appear under `geo.excluded`. Lists contain at most 25 items with full counts (`country_count`, `country_group_count`, `region_count`, `city_count`, `geo_market_count`, `zip_count`, `custom_location_count`, `location_type_count`); `truncated: true` on the containing object marks a capped list. Additional geo dimensions are retained. `flexible_spec` preserves each detailed-targeting group with capped interest, behavior and demographic names, per-list counts, `flexible_spec_count` and truncation flags. Custom audience lists are capped and counted too. Metadata has its own 10-minute cache; missing entities are null with `ENTITY_METADATA_UNAVAILABLE` while performance rows remain available.

Requested compare fields are retained, including missing native `results` and `cost_per_result`. Friendly formulas are evaluated independently for each period. Native result values match by indicator and attribution window, preserving their expanded column paths. A field without comparable numeric values retains its current value and is listed in `COMPARE_FIELD_UNSUPPORTED`.

The cell estimate uses `min(limit, row upper bound)`: account level without breakdowns or time buckets is one row per account. Time buckets and known bounded breakdowns increase that bound; unknown breakdown sizes and entity levels use the page limit. The actual output still cannot exceed 2,000 cells.

Use `accountIds: ["act_123", "act_456"]` instead of `accountId` for 2 to 5 distinct accounts. Execution is sequential and synchronous, including per-account comparisons. Never add totals across accounts. Rows lead with `account_id` and `account_currency`; `meta.accounts` carries each account's currency, timezone, cache, warnings, paging, comparison ranges, and safe errors. `MIXED_CURRENCIES` flags different currencies. `PARTIAL_RESULTS` means some accounts failed; respect their retry waits and query them separately. If all accounts fail, return the error, preferring 429 for a throttle. Query heavy accounts separately rather than requesting async multi-account reports.

Multi-account pages use `paging.byAccount`. Keep the query unchanged and send `after: { act_123: "CURSOR", act_456: null }`; null marks an exhausted account, while an omitted key starts its first page. Keys use canonical `act_` IDs. `limit` is per account within the combined 2,000-cell bound. Comparison columns count toward the bound. If MCP truncates output, rerun that same page with fewer fields or a smaller limit before following a cursor; returned rows retain their complete entity metadata.

For single-account queries without comparison, `mode` is `auto` by default. Daily ranges over 90 and up to 400 days, or Meta "too much data" responses, become async jobs. `sync` preserves the 90-day daily cap; `async` always submits a report. The field catalog publishes modes and limits.

A `status: "pending"` response means call `ads_get_insights_job({ accountId, jobId: job.id, waitSeconds: 15 })`. Never repeat the query to poll. The job tool accepts `format`, `after`, `limit` (1-100), and `waitSeconds` (default 15, maximum 20). Running results include progress and `pollAfterSeconds`. Completed results use the normal rows/columns/paging contract with `meta.job`. Continue pages using this job tool and the same job ID. References expire after 24 hours.

Cached results include `meta.cache.ageSeconds` and `meta.cache.ttlSeconds`. Query cache lifetimes are 10 minutes for ranges including today, 15 minutes for 1 to 3 days ago, 1 hour for 4 to 28 days ago, and 24 hours for older ranges. Completed job pages use a 1-hour cache. Pass `fresh: true` to refresh a query instead of reading its existing cached result. `429 INSIGHTS_ACCOUNT_BUSY` means the account's concurrent request cap is full, with `Retry-After: 5`. Surface the wait rather than retrying in a loop.
