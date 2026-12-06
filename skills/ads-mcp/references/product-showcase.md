# Product Showcase

Product Showcase shows products from a catalog under a single image or video ad. Full catalog (dynamic/DPA) ads are not supported yet.

IDs must be strings of digits. Recommendations require Sales campaigns (`OUTCOME_SALES`); manual catalog/set choices also work on other objectives. Carousel, flexible, multi-media, existing-post and Partnership ads cannot enable Product Showcase.

Discover catalogs and sets, then request a recommendation:

- `ads_list_catalogs({ accountId })`
- `ads_list_product_sets({ accountId, catalogId, productSetId? })`
- `ads_get_product_showcase_recommendation({ accountId, adUrl, pageId?, pixelId? })`

Create and preview accept `productShowcase: { enabled?, catalogId?, productSetId?, useRecommendation? }`; `enabled` defaults to true. Omit the field to inherit the source creative. `RECOMMENDED` selects Meta’s default (`choiceSource: "DEFAULT"`); `MUST_PICK` requires a returned candidate ID as `productSetId` (`"MANUAL"`). `MANUAL` requires a catalog and product set. A validated override of Meta’s default uses `"MANUAL"`.

CLI create and preview flags: `--product-showcase <on|off|recommended>`, `--catalog <id>`, `--product-set <id>`. IDs alone mean on; recommended maps to `useRecommendation: true`. Off maps to `{ enabled: false }` and cannot include IDs; it disables showing products while keeping the source ad’s own set attached.

Preview returns `productShowcase` with enabled, catalog/set IDs, optional set name, choiceSource and source (`recommendation`, `manual`, `source_ad`), or null when omitted. Recommendations are read-only and do not enable the feature. Test Mode makes no catalog calls, requires explicit catalog/set IDs when enabled and notes that membership/recommendations were not verified. Saved UI choices map to Product Showcase; saved defaults are checked again before launch.
