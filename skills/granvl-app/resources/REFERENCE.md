# Granvl — Reference

Detailed reference for the MCP surface, schema conventions, runtime behavior, and HTML templates. Read [../SKILL.md](../SKILL.md) first for the high-level mental model and decision tree.

---

## Table of contents

1. [MCP tool reference](#mcp-tool-reference)
2. [Schema model](#schema-model)
3. [Page type semantics](#page-type-semantics)
4. [Runtime page-serving behavior](#runtime-page-serving-behavior)
5. [Form submission pipeline](#form-submission-pipeline)
6. [Conversion-tracking matrix](#conversion-tracking-matrix)
7. [Lead qualification](#lead-qualification)
8. [Variant version history](#variant-version-history)
9. [Session journeys + audience cohorts](#session-journeys--audience-cohorts)
10. [Analytics — what's captured](#analytics--whats-captured)
11. [HTML templates](#html-templates)
12. [Form-validation snippets](#form-validation-snippets)
13. [Common pitfalls](#common-pitfalls)
14. [Error catalog](#error-catalog)

---

## MCP tool reference

All tools require Bearer auth via the user's API key. Per-user scoping is enforced server-side — you cannot see or mutate another user's data even if you guess an ID. **Audit-logged**: every successful call writes a row to `AiActivity` (visible to the user in `/dashboard`).

### Funnels

#### `list_funnels` `{ brand_id?, limit?, cursor? }`

Returns the workspace's funnels, most recently updated first, with embedded page + variant counts. **Use first** in any new conversation. Paged: `limit` defaults to 100 (max 500); the response carries `next_cursor` — when it isn't `null`, call again with `cursor: next_cursor` (same `brand_id`) for the rest.

#### `get_funnel` `{ funnel_id }`

Funnel structure: pages, variants, preview tokens, metadata tags. Cheap way to get IDs you need for downstream calls. **Note**: structure only — for stats use `get_funnel_stats`.

#### `get_funnel_summary` `{ funnel_id }`

Slim navigation payload: `{ id, name, status, domain, pages: [{ id, name, slug, type, variantCount }] }`. No brand kit, no legal URLs, no per-variant metadata — much smaller than `get_funnel`, cheap on context (safe to call repeatedly). Use it to orient: "what's in this funnel?", which page/variant to work on. When you're going to **build or edit** a variant (and need the brand kit, legal URLs, or full variant metadata), call `get_funnel` instead.

#### `create_funnel` `{ name, funnel_type, platform, description? }`

`funnel_type` and `platform` are both REQUIRED (the call rejects without them — ask the user first; see SKILL.md's platform enum + mapping).

A `name` you choose follows SKILL.md "Naming" (`northline_delivery_hiring`), and never names the platform.

- `funnel_type: "standard"` → 2 pages (LANDING + THANK_YOU). Pick when the funnel collects on-site form submissions that land on a thank-you page.
- `funnel_type: "quiz"` → 3 pages (LANDING + QUIZ + THANK_YOU).
- `funnel_type: "click_through"` → 1 page (LANDING only) and `isClickThrough: true` is set on the funnel. Pick this for ANY single-page funnel where the CTA goes off-site (booking link, checkout, app store, external signup). The serve route auto-tags every external `<a>` with `data-pages-convert` so click conversions track without manual wiring. Picking the wrong type means a leftover Thank You page you'd have to delete — when in doubt about a single-page off-site CTA, choose `click_through`.

Pages come back empty (no variants yet) — call `create_variant` next.

#### `update_funnel` `{ funnel_id, name?, platform?, domain_id?, conversion_type?, thank_you_view_conversion?, validate_phone_enabled?, validate_email_enabled?, trusted_form_enabled?, cookie_banner?, goal?, phone_tap_converts?, call_tracking_enabled?, send_qualified_calls_to_ads? }`

Provide `domain_id: null` to disconnect. No `status` arg — `publish_funnel` / `unpublish_funnel` own status. `conversion_type` (`LEAD | PURCHASE | SIGN_UP | SUBSCRIBE | ADD_TO_CART | INITIATE_CHECKOUT | CONTACT | SCHEDULE | SUBMIT_APPLICATION | null`) is the event every connected ad platform receives on a conversion (Meta Lead, GA4 generate_lead, …); `null` sends none. Lead funnels and booking-widget funnels get one on their own (see `publish_funnel`); click-through and thank-you-only funnels need it set here (live pages switch within minutes, no re-publish). The other args: `thank_you_view_conversion` (count TY-page arrival as a conversion — for third-party iframe-embed forms that redirect to the TY page, see PAGE-BUILDING §2d), `validate_phone_enabled` / `validate_email_enabled` (silent real-number / real-mailbox checks at submit, inline error, no texted code), `trusted_form_enabled` (TrustedForm snippet + `xxTrustedFormCertUrl` field on every lead for TCPA consent proof) — a submit is held up to 2 s for the cert, and each lead row records cert present / missing (Lead capture tab flag + banner), `goal` ∈ `LEAD | SALE | BOOKING | null` (the funnel's outcome goal — drives which KPIs dashboards lead with). Qualification rules go through `set_qualification_rule`, not here; the integration phone format (E.164 / 10-digit / etc.) is set in the dashboard funnel **Integrations** tab, not via MCP.

Phone calls (default off; "Phone call outcomes" below): `phone_tap_converts` (a `tel:` tap also fires the conversion, like `data-pages-convert`; taps count either way), `call_tracking_enabled` (the page hands its session id to the call platform), `send_qualified_calls_to_ads` (qualified calls go to the ad platforms as `conversion_type`). The reply's `phone_calls` echoes them.

`cookie_banner: { mode?, position?, policy_url?, text?, notice_text? }`: **off by default**, change it only when the user asks. Modes: PAGE-BUILDING §1c.

#### Two-step confirmation (irreversible tools)

Every delete tool plus `publish_funnel`, `unpublish_funnel`, `publish_website` and `unpublish_website` takes an optional `confirmation_token`. The call **without** one changes nothing and returns:

```json
{ "confirmation_required": true, "executed": false, "tool": "delete_funnel",
  "action": "Delete \"Roof Quiz\"", "summary": "Deletes \"Roof Quiz\" with its 2 pages and 3 variants, and takes it offline at https://roof.example.com immediately. …",
  "irreversible": false, "details": { … }, "confirmation_token": "gct1.…", "expires_at": "…", "next_step": "…" }
```

Show `summary` to the user. Only after they explicitly say yes, repeat the call with the **same arguments** plus `confirmation_token` (10 minutes; bound to workspace + tool + arguments). A bad, expired or mismatched token returns a fresh preview with `token_rejected` and changes nothing. `confirm` is deprecated and ignored.

#### `delete_funnel` `{ funnel_id | template_slug, confirmation_token? }`

Two-step (above). Takes the funnel offline and removes it with its pages and variants. Funnels with meaningful history are archived (analytics kept); the rest go to the deletion bin. The preview's `summary` says which. With `template_slug` (a `ws-…` slug from `list_templates`' `workspaceTemplates`) instead of `funnel_id` it deletes that saved workspace template, permanently; funnels made from it keep working. granvl's own library templates can't be deleted.

#### `publish_funnel` `{ funnel_id, confirmation_token? }`

Two-step: the first call returns the go-live preview (domain, page and variant counts) and a token; publish with the token after the user's yes.

Validates every variant's HTML, auto-fixes mechanical issues (form-action stripping, missing meta tags, etc.), optimizes (Tailwind precompile + image rehost), bakes, and flips the funnel to `ACTIVE`. Returns `{ liveUrl, validation: { autoFixes, warnings }, budgetViolations? }`. **Archived or deleted funnels are refused** (restore first — funnel Settings → Danger zone); the preview call says so instead of minting a token. Each page's split is its **non-archived** variants only: their weights must sum to 100 — an archived variant's leftover weight neither counts nor blocks. If the funnel is archived, deleted or unpublished while the publish runs, it is refused and nothing goes live. `liveUrl` is only returned when the funnel is live after the publish — never relay a URL from anywhere else. Walk warnings via `update_variant` + re-publish. A funnel with no conversion type gets one before the bake when its content proves the event (`validation.funnelFixes[]` `conversion_type_defaulted`: Lead for any lead form, Schedule for a booking widget); otherwise each variant on its conversion path carries the `conversion_type_missing` warning, fixed with `update_funnel conversion_type`, not an HTML edit (PAGE-BUILDING §6). **`budgetViolations[]` is the speed fix-list** — warn-only checks (your own HTML ≤150 KB and your own inline JS ≤80 KB, granvl's injected scripts not counted; images ≤300 KB; zero render-blocking externals), each with a ready `fix`; apply them in the same session and re-publish until empty.

#### `unpublish_funnel` `{ funnel_id, confirmation_token? }`

Two-step. The funnel becomes a draft (`status: DRAFT`) — every live page 404s at once. History preserved; `publish_funnel` puts it back live.

#### `create_preview_link` `{ funnel_id }`

Mints (or refreshes) the funnel's **shareable stakeholder preview URL** — one link covering the whole draft funnel (internal nav works, each page shows its highest-weight variant) on the cookieless preview origin: noindex, zero tracking. Valid 7 days; re-calling **keeps the same URL** and resets the window, so already-shared links never break. Use when the user wants a teammate/client to review a draft ("send this to my client", "get sign-off") — do **not** `publish_funnel` just to show someone work-in-progress. Returns `{ url, expiresAt, created }`.

#### `create_test_link` `{ funnel_id }`

**Test-drive the LIVE funnel without delivering leads.** Returns the live page URLs with a signed `?gv_test` token (24h expiry). Visits through those URLs run the whole real flow (forms, validation, qualification, thank-you redirect, tracking) but nothing is delivered to the user's destinations, no ad-platform/pixel fires happen, and every analytics row is tagged as test. Test mode covers the whole visit (survives the TY redirect). SMS verification is skipped in test mode. Requires an active domain (drafts: use `create_preview_link`). Caveat: a test submit can't prove the CRM field mapping; use `send_test_lead` for the one final delivery check. **Get this link before anyone tests**, you or the user: a submit on the plain live URL is a real lead (delivered to their CRM, counted as a conversion, reported to the ad platforms).

#### `cleanup_test_data` `{ funnel_id, session_ids?, dry_run? }`

Without `session_ids`: deletes every test-drive row for the funnel (tagged analytics events, form-submission audit rows, their lead qualifications, and the journeys of sessions that were only test traffic) and recomputes the affected rollups. **Call this as the last step of every test session**: deletion is what keeps the funnel's stats clean. A retention cron purges test rows older than 24h as a backstop; don't rely on it.

With `session_ids` (up to 50 per call): removes REAL sessions the user made while testing on the plain live URL. Each session on this funnel goes whole: its analytics events (the conversion among them), form-submission audit row, lead qualification, the lead capture row in the Leads tab with its delivery records, and its session journey; then the rollup days those events were on are recomputed. Ids not on this funnel come back in `notFound` (never an error).

1. Find the candidates: `list_session_journeys` (start time, device, variants, UTMs, converted) or `get_analytics_events` with `type: CONVERSION` and a time window around the user's test. MCP exposes session ids only (`sess_…`); no submission id or contact detail.
2. Call with `dry_run: true`. Nothing changes; the reply lists each session (`firstSeen`, `variantIds`, `device`, `source`, `conversions`, `leads`, `qualified`) and `wouldRemove`. Show it to the user and let them say which sessions are theirs.
3. Call again without `dry_run`, naming only the confirmed sessions. That call returns a summary and a `confirmation_token` instead of deleting (the two-step contract); relay the summary, and send the token only after the user says yes.
4. Relay `cannotUndo`: the lead already sent to their destinations stays there, and a conversion already reported to an ad platform stays counted there (and in the platform numbers granvl syncs back). `adPlatformSends` counts the server-side sends granvl recorded for those sessions.

A lead can sit under a different session id than its conversion (the visitor's IP changed between viewing and submitting). If the reply's message says a lead may still show in the Leads tab, the user removes it there: **Mark as test lead** in the lead's sidebar (Owners and Admins).

### Pages

#### `list_pages` `{ funnel_id }`

Pages with slugs, types, variant counts. Lighter than `get_funnel` when you only need the page list.

#### `create_page` `{ funnel_id, name, slug, type, qualification_audience? }`

`type` ∈ `LANDING | QUIZ | THANK_YOU | FORM | MAGNET` (MAGNET = post-conversion lead-magnet content — never a funnel step, never a conversion). Slug must be lowercase alphanumeric + hyphens, OR `"/"` to serve at the connected domain root. Unique within the funnel, and — the root `"/"` included — unique across all LIVE funnels on the same domain (see the error catalog). A root already live on the domain is refused at create/rename/attach; archive or unpublish the other funnel first. `qualification_audience` ∈ `qualified | unqualified | booked` — THANK_YOU pages only, at most one TY per audience per funnel (see PAGE-BUILDING §8). You usually don't need this — `create_funnel` bootstraps the standard pages.

#### `update_page` `{ page_id, name?, slug?, type?, qualification_audience? }`

Renames or changes the page type; `qualification_audience` (`qualified | unqualified | booked | null`) retargets a THANK_YOU page's audience routing. Same slug rules as `create_page` (incl. `"/"` for the domain root). **Changing slug breaks any deep links** — confirm with the user if the funnel is published.

#### `delete_page` `{ page_id, confirmation_token? }`

Two-step. Cascades variants + events for that page (archived instead when it has meaningful traffic).

### Variants

#### `get_page_scaffold` `{ page_type, thank_you_kind? }`

`page_type` ∈ `LANDING | QUIZ | THANK_YOU | MAGNET`. Returns the canonical, contract-perfect HTML skeleton for that page type — guaranteed zero audit warnings and zero publish auto-fixes. **Call this before authoring any new variant** and replace its `REPLACE:` markers with real content, keeping the structure (control-field placement, form shape, `data-step` sections, `<main>`) exactly as given.

`thank_you_kind` ∈ `booked | qualified_not_booked | not_a_fit`: a finished THANK_YOU page (PAGE-BUILDING §8).

#### `create_variant` `{ page_id, name, html_content, headline, angle_hypothesis, value_proposition, target_audience, form_factor, weight?, headline_type?, cta_type?, angle?, page_style?, embedded_widget?, embedded_widget_config?, allow_new_fields? }`

The five attribution fields (`headline` verbatim H1, `angle_hypothesis`, `value_proposition`, `target_audience`, `form_factor`) are **required** — the call rejects without them (see SKILL.md "Variant metadata"). Status defaults to `DRAFT`. `weight` defaults to 50; sums across active variants must reach 100. `embedded_widget` ∈ `calendly | cal_com | hubspot_meetings | acuity | savvycal | tidycal | gohighlevel | custom | null` — set it whenever the variant embeds a booking widget (with `custom`, also provide `embedded_widget_config: { originPattern, matcherJs }`); see PAGE-BUILDING §2c.

#### `bulk_create_variants` `{ page_id, variants: [{ name, html_content, headline, angle_hypothesis, value_proposition, target_audience, form_factor, weight?, embedded_widget?, ... }] }`

Same shape as `create_variant`, batched — including the five required attribution fields **per item**. 1–10 variants per call. Faster than N round-trips when generating a fresh test.

**Variant cap:** a page holds a limited number of non-archived variants (15 by default; granvl support can set a different cap for a workspace). `create_variant`, `duplicate_variant` and `bulk_create_variants` refuse past it with a message naming the cap in force; archive a variant (`delete_variant`) or ask the user to contact support. Never work around it.

#### `update_variant` `{ variant_id, name?, html_content?, weight?, headline?, angle_hypothesis?, value_proposition?, target_audience?, form_factor?, headline_type?, cta_type?, angle?, page_style?, embedded_widget?, embedded_widget_config?, change_summary?, acknowledge_stat_pollution?, allow_new_fields? }`

On a funnel whose primary destination is map-driven (LeadProsper, HubSpot, ActiveCampaign, Lead Distro, Juiced), a write that ADDS a form field the map does not deliver is refused with the unmapped names (existing names are never respelled either). Fix: use the funnel's existing names, or add the mapping first; `allow_new_fields: true` only for a genuinely new question the CRM should not receive yet. `patch_variant_html` takes the same flag.

**When `html_content` differs from the current value**, a new `VariantVersion` row is written automatically with `source: AI_EDITED`. Provide `change_summary` (one-liner like "Tightened headline; swapped CTA color") so the version timeline tells the iteration story, and re-articulate the attribution fields whenever the edit shifts headline / angle / value-prop / form. `acknowledge_stat_pollution: true` is the guardrail escape hatch — only after the USER explicitly consents (see SKILL.md).

#### `get_variant` `{ variant_id }`

Variant fields + preview URL + **`pinnedUrl` / `pinToken`** (also on every variant in `get_funnel`).

**Variant pin for ads (message match).** `pinnedUrl` is the live page URL with `?gv_pin=<token>`: a visitor arriving through it always gets THIS variant, whatever the split says (weight 0 included), and stays on it for the browser session (a session cookie), so one funnel can serve a different variant per ad. Use it as the ad's destination URL; append the platform UTM template after it (`gv_pin` is not a UTM key, so every template builder keeps it). The token is opaque, never the variant id, and stable for the variant's life: a URL already in an ad keeps working through edits and re-publishes. A duplicated variant gets its own token. Only a non-archived variant of that page can be pinned: a token for another page, an archived variant or a typo is ignored and the visitor gets the normal split (never an error page). `pinnedUrl` is null when the funnel has no active domain, the variant or its page is archived, or it is a website page. Conversion attribution (`_cv`, the thank-you redirect) works as for any visit. **A variant made after the funnel's last publish starts pinning once you `publish_funnel` again** (publish validates, bakes and routes it); until then its pinned URL lands on the normal split. So the order for a new ad variant is: `create_variant` at weight 0 → `publish_funnel` → read `pinnedUrl` → put it in the ad.

**A/B caveat.** Pinned visits are not randomized. Every event from a pinned visit carries `metadata.pinned: true`; the auto-optimizer (ab-analyze) leaves those sessions and their conversions out of its winner math, but `get_funnel_stats`, `get_variant_stats`, `get_optimization_suggestions` and the dashboard still count them. Keep an ad's pinned variant at weight 0 (out of the split), or tell the user its A/B numbers include ad traffic.

#### `get_variant_html` `{ variant_id }`

**The current HTML.** Use this when the user asks for a small change ("change the headline") — read first, edit, then `update_variant`. Saves regenerating the entire page from scratch and preserves iteration provenance.

#### `delete_variant` `{ variant_id, confirmation_token? }`

Two-step.

This archives (soft-deletes): the variant leaves routing but analytics history is preserved. There is no `status` field on `update_variant` — pause with `set_weights` weight=0, archive with `delete_variant`, activate via `publish_funnel`.

#### `set_weights` `{ page_id, weights: [{ variant_id, weight }] }`

Must list every variant on the page. Weights must sum to exactly 100. `weight: 0` keeps the variant in the routing table but stops sending traffic.

#### `duplicate_variant` `{ variant_id, target_page_id?, name?, weight? }`

Copy a variant (yours or a teammate's) to iterate without disturbing the original — defaults to the same page at `weight: 0` (paused). `target_page_id` enables cross-page/cross-funnel copies; the target page type must match the source's (`TYPE_MISMATCH` otherwise). See PAGE-BUILDING §7.

#### `duplicate_funnel` `{ funnel_id, name?, platform? }`

Clone an entire funnel — all pages + variants, and the whole setup: destinations with field maps and fallbacks, declared form fields, qualification rule, phone / state formats, address autocomplete, validation and TrustedForm toggles, cookie banner, stats settings — as a DRAFT copy owned by the caller. Keeps the source's domain reference (rename slugs or archive the source before publishing the copy). `platform` overrides the copy's channel (defaults to the source's). Nothing to rebuild afterwards; change the form only after the copy has landed, keeping every existing field name.

### Variant version history

#### `list_variant_versions` `{ variant_id, include_html?, limit? }`

Every saved version with provenance. Each row carries `source` (AI_GENERATED / AI_EDITED / HUMAN_EDITED / IMPORTED / BACKFILL), `change_summary`, `created_at`. HTML omitted by default — provide `include_html: true` to fetch it (use for diff-style comparisons).

#### `get_variant_html_at_time` `{ variant_id, timestamp }`

Resolve the HTML a visitor saw at a specific timestamp. Walks the `VariantVersion` timeline and returns the latest snapshot with `created_at <= timestamp`, plus the version's provenance. Use for retrospective inspection: "what did a converting visitor on Tuesday actually see?"

#### `get_variant_history` `{ variant_id, period?, granularity? }`

Change-mapped history: a per-bucket conversion-rate series (with Wilson confidence bands) correlated with the variant's edit markers, answering "did conversions move around an edit?". `period` ∈ `7d | 14d | 30d | 90d` (default 30d), `granularity` ∈ `day | week`. **Correlation surface, not causation** — relay the returned `caveats[]` verbatim.

### Domains

#### `list_brands` `{}`

The workspace's brands: `id`, `name`, `isDefault`, `funnelCount`, `domainCount`. Any `brand_id` arg (create_funnel, create_funnel_from_template, list_funnels, list_domains, update_funnel, the copy + strategy tools) accepts the brand's id OR its name (case-insensitive). Omitted = the default brand.

#### `move_domain_to_brand` `{ domain_id, brand_id, move_funnels? }`

Re-home a domain under another brand (`brand_id` = id, name, or `null` for the default). Organizational only: serving, tracking and connected funnels are untouched. `move_funnels: true` also re-homes every funnel served on the domain (returns `movedFunnels`); without it they stay in their current brand. Needs an OWNER or ADMIN role.

#### `move_creatives_to_brand` `{ ids, brand_id }`

Move ad creatives (1–200 ids from `list_ad_creatives`, `upload_ad_creative` or a video run's `creative_id`) to another brand, as the Creative page's Move to brand does (`brand_id` = id or name; the default brand by its id or name too). Returns `moved`, `skipped` (ids not in this workspace) and `brand { id, name, is_default }`. Folders and strategy are per brand, so each creative leaves its old brand's folder (and with it any auto-test bucket that folder feeds) and drops an angle / ICP stamp from the old brand's strategy. File them in the new brand afterwards with `move_to_folder` (`entity: 'creative'`, the same `brand_id`). Ads, campaigns and results that use the creatives are untouched.

#### `list_folders` `{ kind, brand_id? }`

Folders on one dashboard table: `kind` ∈ `funnel` | `strategy` | `copy` | `creative`.

#### `move_to_folder` `{ entity, ids, folder_id? | folder_name? | remove?, brand_id? }`

File rows (`entity` ∈ `funnel` | `product` | `icp` | `angle` | `copy_line` | `creative`) into a folder. `folder_name` reuses a same-named folder on that table or creates it (`created: true`); `ids: []` makes an empty folder; `remove: true` takes rows out. A row lives in at most one folder. Folders are per brand (`brand_id` = id or name; default brand when omitted): lookups, reuse-by-name and creation all stay inside that brand, rows from another brand are skipped (check `moved`), and a funnel that moves brand is taken out of its old folder. Deleting/renaming folders is dashboard-only.

#### `list_domains` `{ brand_id? }`

Account-level domains + which funnels are connected. `brand_id` narrows to one brand's domains.

#### `create_domain` `{ domain }`

Creates the domain in `PENDING`. Returns `records`, every DNS record in order: ownership TXT; routing (A `@` for a root domain, CNAME for a subdomain); a `_vercel` TXT when present (required: added beside any existing value, never replacing it); an optional www CNAME for a root domain. Relay `warnings`, give the user every required record, then `verify_domain`.

#### `get_domain` `{ domain_id }`

Verification progress. Don't poll faster than once per ~30 seconds. While `sslStatus` is not `ACTIVE`, the response includes `edgeRecords` + `sslPendingReason` when the edge is still waiting on a record — give the user that record. Also returns `tracking` (what's configured per platform) and `custom_scripts` (the three script slots' current contents + who last edited them).

#### `verify_domain` `{ domain_id }`

Checks the ownership TXT, where the domain points (root: every A ours, no AAAA; subdomain: its CNAME ours; Cloudflare proxying reported) and the edge. Returns `working` (= `verified`), `problems` (one sentence each: relay them) and `records` with each `status`. A domain is never marked working until all pass; attach a funnel only after `working: true`. Safe to call repeatedly.

#### `get_domain_dns_records` `{ domain_id }`

Returns `records`, the same list as `create_domain`. Pair with `verify_domain` after the user has set them.

#### `update_domain_tracking` `{ domain_id, meta_pixel_id?, ga4_measurement_id?, google_ads_conversion_id?, google_ads_conversion_label?, google_tag_id?, google_ads_tracking_mode?, attribution_consent_mode?, trusted_form_default?, lead_stages_to_meta?, lead_stages_custom_events?, tiktok_pixel_id?, google_tag_manager_id?, microsoft_ads_uet_tag_id?, sms_sender_name? }`

`trusted_form_default: true` turns TrustedForm on for EVERY funnel served on the domain (effective = the funnel's `trusted_form_enabled` OR this); use it on lead-selling / TCPA-sensitive domains. Read it back with `get_domain → trusted_form_default`. Changing it re-bakes the domain's funnels.

`lead_stages_to_meta`: send qualified, booked and won to the domain's Meta pixel as standard events. `lead_stages_custom_events` (only if the user asks): contacted, held and quoted too, as custom events Meta may block. Send these alone with `domain_id`. `true` is **two-step**: show the `summary`, send `confirmation_token` only after the user's yes. `false` is one call.

Per-domain ad-platform tracking IDs. Server-side (CAPI / Events API) AND client-side (pixel) are configured together. Provide `null` to clear any field. **Secrets are dashboard-only:** the Meta CAPI access token, GA4 API secret and TikTok Events API token are entered by the user in granvl → Settings → Tracking; the tool rejects them as arguments, and its `configured` summary reports whether each is set.

`google_ads_tracking_mode`: `ga4_import` (GA4 server event imported into Ads) · `gtag_legacy` (granvl fires the AW- conversion tag from the page) · `gtm` (the user's own Tag Manager container fires Google Ads — set `google_tag_manager_id`; granvl loads the container and pushes a `pages_conversion` dataLayer event with `transaction_id`, `value`, `currency` and consent-gated pre-hashed `user_data`, and does NOT load or fire the AW- tag itself). In `gtm` mode the user must build, in GTM: a **Google tag** for their AW- id (Initialization – All Pages, with "Allow user-provided data capabilities" on), a Google Ads Conversion Tracking tag on a Custom Event trigger `pages_conversion` (Value → `value`, Currency → `currency`, Transaction ID → `transaction_id`, and a User-Provided Data variable of type Code returning the `user_data` object, whose keys are already in Google's `sha256_*` format), plus a Conversion Linker on All Pages; and in Google Ads set Enhanced conversions' method to "Google Tag Manager". Leads a funnel withholds from ad platforms arrive as `pages_conversion_unqualified`. Never switch a domain to `gtm` until the user confirms the container's Ads tag is published — otherwise Google Ads conversions stop entirely. `google_tag_id` (GT-) is only needed when the GA4 measurement ID isn't standalone-loadable; `google_ads_tracking_mode` ∈ `ga4_import` (recommended, default behavior) `| gtag_legacy`. `microsoft_ads_uet_tag_id` is a single credential — it drives both the client-side UET pixel and the server-side fire (no separate token). `sms_sender_name` is the brand in SMS verification texts ("Your {name} verification code is: 123456") — letters/numbers/spaces, ≤30 chars, nothing bank/gov/urgent-sounding; `null` returns to the default derived from the hostname (`get_domain` → `sms_sender_name.effective`).

#### `update_domain_scripts` `{ domain_id, head?, body_start?, body_end?, upsert_block? }`

The domain's **custom scripts** — the same three slots as Domain settings → Scripts: `head` (before `</head>`), `body_start` (after `<body>`), `body_end` (before `</body>`). For pixels, chat widgets, consent tools or analytics granvl doesn't support natively (Meta / GA4 / Google Ads / TikTok / Microsoft / GTM belong in `update_domain_tracking`). Injected **verbatim, unsanitized**, into every page on the domain — paste exactly what the vendor gives, `<script>` tags included, and only from sources the user trusts. A slot value replaces the whole slot; `null` clears it; omit slots you aren't touching. Prefer `upsert_block { slot, marker, content }` to add or update one vendor's snippet without disturbing what else is in the slot (`content: null` removes it). Read the current contents first via `get_domain` → `custom_scripts`. `consent_gated { head?, body_start?, body_end? }` makes a slot wait for the visitor's consent (granvl's cookie banner, or the customer's own consent tool calling `window.__gvSetConsent('granted')`; where granvl's banner asks first (Europe, the UK, Quebec, or everyone if so set), only the visitor's answer to it counts as a yes) — use it for identity-resolution / retargeting scripts on domains that show a consent banner; without a banner in standard mode consent is granted on arrival, so the slot runs. 32 KB per slot; every funnel on the domain rebakes. Owners/admins only.

#### `update_domain_legal` `{ domain_id, privacy_policy_url?, terms_of_service_url?, business_legal_name? }`

The domain's **legal footer**: the privacy policy link, terms link and business legal name the bake puts in the footer of every page on the domain, and the values a variant's own footer should use (`get_funnel` → `legal` reads them back). Same rules as Settings → Domains → Manage → About: a path on the domain (`/privacy-policy`) is saved as `https://<domain>/privacy-policy`, a bare host gets `https://`, `http://` and other link types are refused; 500 characters per URL, 120 for the name; `null` clears (an empty string counts as omitted). Each field is checked on its own: a refused one comes back in `rejected` with the reason and is left as it was, while the others in the call still save; when every field is refused nothing changes and the call errors. Returns `legal` (the stored values), `saved` and `rejected`. Every funnel on the domain re-bakes. Owners/admins only, audit-logged.

#### `get_brand_kit` `{ domain_id }`

Read the domain's brand kit (colors, fonts, radius, logo, voice, tagline, `brandMode`) as reference data — bake the values into HTML; nothing is injected at serve time. Returns null when unconfigured. Full shape + usage in PAGE-BUILDING §3b.

#### `update_brand_kit` `{ domain_id, tokens?, name?, logo_url?, voice?, tagline?, brand_mode? }`

Write the brand kit — include only the fields you're changing (`tokens` = `{ colors, fonts, radius }`; upload the logo via `upload_image` first). `brand_mode: true` hard-locks brand styling; only toggle on explicit user request.

#### `test_tracking_pixel` `{ domain_id }`

Fires a synthetic CONVERSION through Meta CAPI / GA4 / TikTok Events API. Returns per-platform success/failure. Validates credentials before relying on real conversions.

### Template library

#### `list_templates` `{ category? }`

granvl-authored, conversion-tested funnel starting points. **Check this before building a funnel from scratch** — instantiating a template is faster and inherits structures that already convert. Returns `{ slug, name, description, category, pageCount, variantCount, previewUrl }` per template, plus **`workspaceTemplates[]`**: this workspace's own saved templates (`{ slug, name, description, scope: 'workspace', pageCount, variantCount, sourceFunnelId, createdAt }`). Workspace template slugs always start with `ws-`; they are private to the workspace (no other workspace can list, read or use them) and work in every template tool below.

#### `get_template` `{ slug }`

One template's structure: pages, page types, per-variant metadata (headline/angle/style). No raw HTML — instantiate first, then `get_variant_html` on the copy. `scope` is `granvl` or `workspace`; a workspace template has no category or preview URL.

#### Saving a workspace template — `duplicate_funnel { funnel_id, save_as_template: true, name?, template_description? }`

"Save this funnel as a template" / "make this our starting point": saves the funnel as a private workspace template instead of copying it (no new funnel). `name` names the template (default: the funnel's name). Returns `templateSlug` (`ws-…`), page / variant counts, and `copied` / `notCopied` lists to relay to the user.

- **Copied:** pages (name, slug, type), every non-archived variant's source HTML (what the editor holds, not the served page), name, code, weight, headline and design metadata (headline type, CTA type, angle, page style, form factor, booking widget), the click-through setting.
- **Never copied:** form destinations and every delivery credential (forms point at the built-in fallback; LeadProsper / Lead Distro / Juiced keys are stripped), tracking pixels and server-side secrets, the domain, analytics, leads, form submissions, learnings, the qualification rule and its webhook, SMS / validation / TrustedForm / cookie-banner settings, archived pages and variants.
- A variant whose own HTML still holds a posting key (a hand-written `lp_key` or `x-api-key`) or a pasted copy of the live page code is refused by name: remove it from the variant and save again.
- Up to **25** saved templates per workspace; past that the save is refused with a plain message. Delete one with `delete_funnel { template_slug }` (two-step confirmation; funnels already made from it are untouched).
- Websites can't be saved as templates.

#### `get_template_html` `{ slug, page_slug?, variant_code? }`

One template variant's raw HTML from the blueprint (heavy response; one variant per call; defaults to the first page's first variant). Use it to study or adapt template code without instantiating. If you're building from the template anyway, prefer `create_funnel_from_template` + `get_variant_html` on the copy.

#### `create_funnel_from_template` `{ template_slug, name? }`

Clones the template (a granvl template, or a `ws-…` workspace template of THIS workspace) into the workspace as an unpublished funnel (quota-checked). Then: adapt every variant's copy/images to the user's business + brand kit (`get_brand_kit` → `update_variant`), wire lead delivery (template forms point at the built-in fallback until configured), connect a domain, `publish_funnel`.

### Assets

#### `upload_lead_magnet` `{ source_url? | html? | data?, domain?, funnel_id?, filename?, name?, slug? }`

Add a **PDF or HTML** lead magnet to the workspace's Lead magnets library (the same one as the dashboard's Resources → Lead magnets page). granvl hosts it on a workspace domain at the path `/{slug}` (also `/d/{slug}`), ungated, and counts each time it is served. Provide the file exactly one way: `source_url` (a public URL the granvl server retrieves, max 20 MB), `html` (the full HTML document as a string — for an HTML ebook on disk or one you just wrote), or `data` (base64 PDF/HTML bytes, max 4 MB). Domain: `domain` (hostname or id), or `funnel_id` to use that funnel's domain; a one-domain workspace needs neither. Returns `url` + `type` (`pdf`/`html`). The slug must not collide with a funnel page slug on that domain.

#### `list_lead_magnets` `{ domain?, funnel_id? }`

Every hosted magnet in the workspace library — id, name, slug, `type`, `domain`, full `url`, size, download count. Filter by `domain` or `funnel_id` (that funnel's domain; also returns any legacy per-funnel `/d/{slug}` PDFs under `funnel_downloads`). Check here before uploading a duplicate; link an existing `url` from the thank-you page.

#### `delete_lead_magnet` `{ magnet_id }`

Removes a library magnet; its link 404s immediately. Update thank-you pages that reference it.

#### `start_image_upload` `{ filename, size_bytes }` → `finish_image_upload` `{ storage_key }`

Two-step direct upload for LOCAL image files: `start_image_upload` returns a single-use signed `upload_url` (PUT the raw bytes; up to 25 MB, nothing rides your context window), then `finish_image_upload` runs the same pipeline as `upload_image` (WebP re-encode, EXIF strip, dedup) and returns the permanent CDN URL. For images already on the web, use `upload_image` with `source_url` instead.

### Workspace members

#### `list_workspaces` `{}`

Every workspace the signed-in user belongs to (`id`, `name`, `slug`, `role`) plus `activeWorkspaceId`. Read-only. With none: `{ activeWorkspaceId: null, workspaces: [], next }` — `next` points at `create_workspace`.

#### `create_workspace` `{ name, business_type?, website_url?, allow_additional? }`

Onboarding from the agent: creates a workspace owned by the signed-in user in the dashboard's transaction (OWNER seat, default brand, first-workspace credits) — and makes it the **active workspace for this connection**, so the next call is scoped to it. Call it when a tool answers `No workspace yet. Call create_workspace …` (that exact text is the error every workspace-scoped tool returns while the connection has none).

- `name` — 2–60 characters, usually the business or brand name.
- `business_type` — `agency` | `business` | `solo`, optional; recorded for the account, not stored in granvl.md.
- `website_url` — optional (`acme.com` or a full URL); normalized and echoed back for the intake. **No brand kit is extracted** from it.
- `allow_additional` — default `false`: an existing workspace is returned (`created: false`) and nothing is created or counted. `true` creates another (an agency's next client) and switches to it; refused on Starter (one workspace).

Returns `{ workspace_id, name, created, active: true, website_url?, next }`; `next` says what to do: the intake → `update_workspace_context`, then the first page (SKILL.md "Brand-new workspace"). Refused on API-key connections (a key is bound to one workspace) and for accounts pending approval. At most 5 new workspaces per user per day, shared with the dashboard.

#### `switch_workspace` `{ workspace }`

Make another workspace active for this connection: `workspace` is its id or exact name (case-insensitive) from `list_workspaces`. Membership is verified; the switch takes effect on the **next** call and moves the user's dashboard too, so say which workspace you switched to. Refused on API-key connections (a key is bound to one workspace). Agency pattern: `list_workspaces` → `switch_workspace` → work → switch back when the user asks about another client.

#### `list_team_members` `{}`

Members with role (OWNER / ADMIN / MEMBER), join date, `isYou`, plus pending invitations. **MEMBER** builds, publishes and wires destinations / SMS verification; **ADMIN** adds credentials, domains, API keys, billing, invitations and member roles; **OWNER** is ADMIN plus ownership.

#### `set_team_member_role` `{ membership_id, role }`

OWNER/ADMIN only. Sets ADMIN or MEMBER; the owner's role and your own can't be changed. Confirm with the user before promoting to ADMIN.

### Form integrations

#### `get_form_destinations` `{ funnel_id }`

**Call BEFORE generating any variant with a form** — to learn which fields the destination expects (`fieldShape`, LeadProsper field map), NOT to hardcode wiring. Returns `{ delivery, destinations: [...], domainDestinations: [...], formFields, guidance }`. **`delivery` is where the leads actually go** — read it, not the arrays: `delivery.source` is `funnel` (its own enabled destinations), `domain` (it has none of its own and **inherits the domain's set** — it IS delivered; don't add one), `fallback` (click-through / sale funnel — no destination needed) or `none` (leads reach nobody — warn the user; this includes a funnel whose own destinations are **all disabled**, because a funnel's own set overrides the domain's even when it is all off). `delivery.destinations[]` is the effective list in order (each tagged `level: funnel | domain`), `delivery.summary` says it in one sentence, `delivery.awaitingSetup` counts pasted destinations still missing a value. `destinations[]` is the funnel's **own** rows only; `domainDestinations[]` the domain's. Whatever they contain, **author a bare `<form>`** (no `action`/`method`/vendor hidden fields): granvl wires `delivery.destinations[0]`'s adapter, mirrors submissions to every other destination browser-side, and injects credentials at serve time. Hardcoded actions are stripped at publish (`form_action_stripped`); the live DOM may show `action="/api/form-submit"` while deliveries still reach every vendor — verify with `send_test_lead`, not the DOM.

#### `set_form_destination` `{ funnel_id, input, replace_all?, api_key?, field_mappings? }`

Paste a vendor URL or embed; the extractor parses + saves. **Non-destructive:** updates the funnel's existing destination of the SAME provider in place, or adds a new one alongside the rest (the funnel fans out to all of them) — destinations of other providers are never touched unless you provide `replace_all: true` (call `get_form_destinations` first and confirm with the user before removing anything you didn't add). Provide empty string to disconnect all of the funnel's own destinations (it then inherits its domain's set, if any — the result's `delivery` says which). **Shadowing:** on a funnel whose `delivery.source` is `domain`, the first destination you save gives it its own set, which **replaces the domain's whole fan-out for this funnel** — only do it when the user wants a funnel-specific override. The result names what it shadowed (`shadowedDomainDestinations`, plus a NOTE in `message`); tell the user. `set_leadprosper_destination` / `set_leaddistro_destination` behave the same way. **Klaviyo** (newsletter / waitlist sign-ups on ecommerce pages): paste the public API key (site id / `company_id`) and the list id, e.g. `company_id=AbC123 list_id=XyZ789` — the page subscribes the profile browser → Klaviyo (client subscriptions API, 202 = delivered); only `email` (plus `first_name` / `last_name` / `phone`) is mapped onto the profile, every other input lands as a profile property. **Lead Distro:** paste the Inbound API Specs curl sample (or the spec URL plus the `x-api-key`); missing pieces come back as `meta.requiresSetup` + `meta.missing[]`; for a field map or test leads use `set_leaddistro_destination`. **Juiced** (usejuiced.com lead distribution): `input` is `https://usejuiced.com/api/v1/leads` or the source's curl example; `api_key` is the source's API token (Juiced → the source → Authentication) when the paste has no `Authorization: Bearer` header — omit it, or pass the masked value `get_form_destinations` shows, to keep the saved token; `field_mappings: [{ juiced_field, form_field, fallback_form_field? }]` maps the source's own field titles (case-sensitive, e.g. `trusted_form_cert_url ← xxTrustedFormCertUrl`) to form inputs or `static:<value>` — it replaces the saved map, `[]` clears it, omit it to keep it; with no map every input is sent under its own name. `zip` is always required; the source decides the rest (Juiced → the source → Fields, the Post column), which granvl cannot read, so ask the user and map those too — a test post (`send_test_lead` with `deliver_to`) reports every one that is missing. Without a token the result says `meta.requiresSetup` + `meta.missing: ["api_key"]`; a map without `zip` comes back in `unmappedRequired`. The token is sent from the visitor's browser as `Authorization: Bearer` and never shown again (`get_form_destinations` masks it); Juiced's verdict (accepted / rejected / duplicate) is recorded. `api_key` / `field_mappings` on any other provider is an error. **LeadProsper:** paste the "Get API Specs" curl/JSON sample (carries `lp_campaign_id` + `lp_supplier_id` + `lp_key`); if only the key parses, the response returns `meta.requiresSetup: true` + `meta.missing[]` and asks for the full sample. LeadProsper field names are case-sensitive and `FirstName` + `LastName` are required. A pasted LeadProsper destination has no field map (inputs post under their own names) — for a real map use `set_leadprosper_destination` below.

#### `list_leadprosper_campaigns` `{ campaign_id? }`

The LeadProsper campaigns the workspace's dev API key can see (Settings → Integrations → LeadProsper; `notConnected: true` when missing). Without `campaign_id`: id, name, suppliers (id + nickname, `hasPostingKey`), required fields. With `campaign_id`: the full field list with `required` flags. The posting key never leaves the server.

#### `set_leadprosper_destination` `{ funnel_id, campaign_id, supplier_id, field_mappings, destination_id? }`

Full LeadProsper control — the dashboard mapper over MCP. `field_mappings` is the complete map: `[{ lp_field, form_field }]` where `lp_field` is the campaign's exact, case-sensitive field name and `form_field` is a form input name from `get_form_destinations.formFields`, or `static:<value>` for a constant (e.g. `TargetingSource → static:Meta`), or `name:first` / `name:last` to split a single name input. **Idempotent:** updates the funnel's existing LeadProsper destination in place (or `destination_id`), else adds one alongside the others. Mappings to fields the campaign lacks are dropped and returned in `droppedMappings`; required campaign fields you left out come back in `unmappedRequired` — LeadProsper rejects leads until they are mapped, so fix the map before you finish. `FirstName` + `LastName` are always required and must be separate.

#### `set_leaddistro_destination` `{ funnel_id, campaign_id, supplier_id, api_key, test_lead?, field_mappings?, destination_id? }`

Lead Distro AI (leaddistro.ai) — the three values come from the source's **Inbound API Specs** page (`flo_campaign_id`, `flo_supplier_id`, the `x-api-key`). `field_mappings` is optional: `[{ ld_field, form_field, fallback_form_field? }]` with snake_case Lead Distro names (`first_name`, `last_name`, `phone`, `email`, `state`, `zip_code`, custom fields) and `static:<value>` for constants; omit it to pass every input through under its own name. `test_lead: true` delivers test leads (no billing / routing) while you verify — save again with it off before launch. Required fields you left unmapped come back in `unmappedRequired`. **Idempotent:** updates the funnel's existing Lead Distro destination (or `destination_id`), else adds one. The page posts straight to Lead Distro with the key as the `x-api-key` header (their CORS policy allows it); the verdict (ACCEPTED / UNMATCHED / DUPLICATE) is readable and recorded. `get_form_destinations` shows the key masked (`meta.apiKey: "••••1234"`, like Juiced's token); pass that masked value back as `api_key` to keep the saved key while changing the map or `test_lead` for the same `supplier_id`. A re-pasted spec without the key in `set_form_destination` also keeps the saved key for the same campaign + source.

#### `update_form_destination` `{ funnel_id, destination_id, enabled?, label?, sort_order?, hidden_fields?, field_map? }`

`field_map` (ActiveCampaign destinations only) replaces the field mapping — `{ "<form input name>": "<AC field name>" }`; AC's field names + `required` flags are in `get_form_destinations` → `meta.acFields`, the current map in `meta.fieldMap`. Copy a mapping between funnels by reusing the source's `meta.fieldMap` unchanged. The response warns when a required AC field is left unmapped. `{}` clears the map.

Edit a saved destination without re-pasting: `enabled: false` pauses delivery but keeps the config (prefer this over deleting); `label` renames it; `sort_order: 0` makes it the primary (the adapter that owns the submit — others are mirrored browser-side), the rest re-sequence; `hidden_fields` replaces the injected hidden inputs (`{ name, value }` static, `{ name, source: 'cookie', cookie_name }`, `{ name, source: 'page', page_property }`). Posting keys among them come back masked in every tool result (LeadProsper `lp_key: "••••1234"`); pass the masked value back unchanged to keep the stored key (a mask that isn't that key's is refused, never saved). Only the fields you include change.

#### `delete_form_destination` `{ funnel_id, destination_id, confirmation_token? }`

Two-step. Remove one destination by id; the others stay. If none remain, the funnel inherits its domain's destinations when the domain has any; otherwise forms fall back to the built-in handler and leads are **not delivered anywhere** — the result's `delivery.summary` says which; warn the user when it is nowhere. `update_form_destination` results carry the same `delivery` (disabling the last enabled one sends the funnel nowhere — it does not fall back to the domain's set).

#### `send_test_lead` `{ funnel_id, dry_run?, deliver_to?, destination_ids?, webhook_url?, custom_utm_keys? }`

The delivery check a test-drive submit can't do: for **every destination the funnel's leads go to** (its own, or the domain's it inherits), "would a real lead arrive, and with which fields". The payload is built by the **page's own submit code** (phone format, field maps + aliases + fallbacks, name split, hidden credentials) from the union of every variant's form fields plus the attribution fields live leads carry, with a fake identity (`Granvl Test`, `granvl.test@example.com`, a 555 number). Each destination comes back in one of two modes:

- **Delivered** — actually posted, marked as a test, vendor verdict reported. Default for **Webhook / Zapier / GoHighLevel** (posted form-encoded like the page, plus `granvl_test=true`; un-sticks GHL's "waiting for a sample request" mapper).
- **Dry run** — nothing posted; the exact mapped `payload` (keys masked) and `problems`. Default for every other type.

`deliver_to: ["<destination id or provider>"]` opts a dry-run type into a real test post, per call: **LeadProsper** goes with `lp_action=test` and **Lead Distro** with `test_lead=true` (their official test modes; granvl refuses to post either without the flag). **Juiced** has no request flag — its Test mode is a switch on the source in Juiced — so it is posted with zip `00001` (answered accepted in Test mode) and is a test **only** when the user switched Test mode on first; otherwise it is a real lead that may be sold, so ask the user first. **HubSpot / ActiveCampaign / Klaviyo / Formspree / Supabase create a real contact or record** — ask the user before opting in, then relay `cleanup` (what to delete). `dry_run: true` posts nothing at all, webhooks included. `destination_ids` limits the run. `webhook_url` tests a URL before saving it (a redirect or error there is a tool error, as before).

Reply: `destinations[]` — one per destination with `mode` (`delivered | dry_run | skipped`), `outcome` (`accepted | duplicate | unmatched | rejected | redirected | unreachable | ready | has_problems | not_set_up`), `postedBy` (`adapter | fan-out | form`), `endpoint` (shortened), `payload` (vendor field → value as sent), `headers`, `testMarkers`, `vendorStatus` / `vendorVerdict` / `vendorDetail`, `vendorErrors` (a Juiced 422: every refused field with Juiced's message), `problems[]` (`vendor_field_error` — one per field a delivered post was refused for, naming the form field mapped to it or saying none is; `missing_required` — no form field fills a required vendor field, e.g. LeadProsper `FirstName`/`LastName` or the campaign's own required fields, Lead Distro `first_name`/`last_name`/`phone`/`email`, Juiced `zip`; `missing_required_some_variants` — with the `variants` that lack it; `unmapped_fields`; `map_not_applied`; `supplier_test_mode` / `saved_as_test` — a test mode left on that will swallow real leads; `awaiting_setup`), a one-line `summary`, `howToDeliver` on dry runs, `cleanup` on delivered ones. Top level: `deliveredCount`, `dryRunCount`, `fields`, `testIdentity`, `cleanup[]`, `message`. Nothing is stored and nothing counts (no analytics, lead-capture, qualification or ad-platform conversion). Relay each destination's `summary` and every `error` problem; fix the form or the map, then run it again.

#### `set_sms_verification` `{ funnel_id, enabled }`

Toggle SMS phone verification (texted 6-digit code gates every form submit — filters bots/burners on high-CPL paid traffic). Each verification uses one SMS credit from the team's balance (Billing page); fails OPEN at 0 credits. Surface the returned credit balance when low. Skipped in test mode.

#### `set_funnel_form_fields` `{ funnel_id, fields: [{ name, type, label?, options? }] }`

Declare the typed form-field schema for the funnel (funnel-level — variants share it). Powers the qualification rule UI's dropdown pickers. Call it whenever you build or change a form; each call replaces the full set (empty array clears). `type` ∈ `text | number | email | select | checkbox | radio`; `options` required for select/radio/checkbox.

### Stats

> **Date windows (all stats tools).** Provide `range` (`24h | 7d | 30d | 90d`, default `7d`) for a quick window, **or** an exact span with ISO-8601 `start` / `end` (e.g. `start: "2026-06-01T00:00:00Z"`). When `start`/`end` are present they override `range`; `end` defaults to now. Use this for "since I pushed that edit at 2pm" or a specific date range. Responses carry `windowStartIso` / `windowEndIso`.

#### `get_funnel_stats` `{ funnel_id, range?, start?, end? }`

Visitors, views, conversions, click-throughs, bounces, plus per-variant breakdown over the window. Each variant row has `primaryMetric` (`conversions` | `clickThrus`) — use that to know which number is the optimization target. Sorted by primary metric desc (winner first). **This is the tool for "is this working?"** — `get_funnel` is structure-only.

Phone: when the window has phone taps or reported calls, `totals` and every variant row also carry `phoneTaps` (sessions that tapped a `tel:` link), `calls`, `callsConnected` and `callsQualified` (outcomes the call platform posted). The fields are absent when there were none; test traffic is left out.

Thank-you pages: `thankYouPages[]` and each row's `nextStep` carry the next-step rate (PAGE-BUILDING §8).

#### `get_variant_stats` `{ variant_id, range?, start?, end? }`

Single variant's metrics + funnel totals for context (with `phoneTaps` / `calls` / `callsConnected` / `callsQualified` when the funnel had any in the window).

#### `get_funnel_timeseries` `{ funnel_id, granularity?, range?, start?, end? }`

Trend line — `points[]` of `{ bucket, visitors, conversions, clickThrus, qualifiedConversions, convRatePct }` per **PST calendar day** (`granularity: 'day'`, default) or **ISO week** (`'week'`, Monday-start). Zero-filled across the window, so a no-traffic day is an explicit `0` (use it to spot _when_ traffic dropped). Same counting rules as `get_funnel_stats`, so the series reconciles with the totals. Capped at 400 points (most-recent kept). This is the tool for "plot my conversion rate over 30 days" / "did traffic drop, and when?".

#### `get_workspace_stats` `{ group_by?, range?, start?, end? }`

Portfolio rollup across **all** funnels in the workspace. `group_by: 'funnel'` (default) → one row per funnel; `'platform'` → aggregate by `Funnel.platform` (`GOOGLE_SEARCH`, `META`, … ; `UNSET` for untagged). Each group: `{ key, label, funnelCount, visitors, conversions, clickThrus, qualifiedConversions, convRatePct, qualifiedConvRatePct }`, plus workspace `totals` — `funnelsWithTraffic` (funnels with a visitor in the window; `funnels` is the same number, kept for compatibility) and `funnelsTotal` (every live funnel, traffic or not; this is the count `list_brands` reports). Same counting rules as `get_funnel_stats` (groups reconcile with each funnel's own stats). Top 100 groups. This is the tool for "which funnel converts best?" / "Meta vs Google across everything".

#### `get_analytics_events` `{ funnel_id?, variant_id?, type?, utm_source?, device?, range?, start?, end?, limit? }`

**Forensics / debugging** — individual raw events, newest first. Curated **zero-PII** projection per event: opaque session/visitor IDs, device/browser/OS, coarse geo (country+region), full UTM + click attribution, referer, scroll depth, time on page, conversion type/value/action/quality, and our structured `metadata` — **never** form field values. Filter by `type` (`VIEW | CONVERSION | CLICK_THROUGH | BOUNCE | CUSTOM | FORM_SUBMIT | STEP_VIEW | STEP_COMPLETE | PHONE_TAP`), `utm_source`, `device`, and a window. `limit` default 50, max 500 (`truncated` flag). For _analysis_ prefer the aggregating tools above — reach here to inspect "why didn't this session convert?".

#### `get_funnel_analysis` `{ funnel_id }`

**Read the latest SAVED analysis** written by Granvl's daily run — a stored row, no model call. Returns `{ cause: 'page' | 'traffic' | 'mixed' | 'insufficient_data', headlineFinding, recommendations[] (each tagged `target: 'page' | 'traffic'`), confidence, caveats[], generatedAt }`. Returns `hasAnalysis: false` if the daily run hasn't produced one yet. There is deliberately **no on-demand analysis tool**: you are the model — for a fresh read, reason over `get_funnel_stats` / `get_segmented_stats` / `get_step_funnel` yourself. Granvl never spends its hosted-model budget on the agent's behalf.

#### `record_ad_entities` `{ entities[], source?, note? }`

**Write the user's ad-account state into Granvl** — campaigns/adsets/ads from data read out of the user's own ad account. The stored copy is what spend and tracking reports read from; sync daily. Idempotent batch upsert (max 200/call). **Always include `destination_url` (the ad's final URL) and `configured_utms` (the raw url_tags string) when the source exposes them** — they power Tracking Health (dead-page + broken-UTM detection) and the spend→page join fallback. History is captured server-side: any change to status/URL/UTMs/names is auto-ledgered, and URL/UTM changes roll a validity period so spend joins to what the ad pointed at _on that date_. **When YOU just changed something on the ad platform (paused an adset, edited a URL), report it here with `source: 'agent'` + a short reason in `note`** ("paused — CPQL $84 over 7 days") — that provenance feeds change-mapped analytics.

#### `record_ad_spend` `{ rows[] }`

**Write daily spend facts** — one row per (platform, account, campaign[, adset][, ad], `date` YYYY-MM-DD), prefer ad/adset granularity. Idempotent: re-syncing a date range OVERWRITES, never double-counts — **always re-pull the last 3–7 days** to capture platform restatements. `platform_conversions` is optional and reconciliation-display only (never blended into Granvl's conversion math). Max 500 rows/call; batch longer ranges.

#### `get_ad_entities` `{ platform?, level?, campaign_id?, status? }`

Read the synced ad-account state — Granvl's **persistent memory** of the user's campaigns/adsets/ads (status, destination URLs, configured UTMs, `lastSyncedAt`). **Read from here** when you just need to know what exists. If `lastSyncedAt` is old, offer to run the sync recipe.

It is synced twice a day, so an ad set built minutes ago (or an ad still `IN_PROCESS` / `PENDING_REVIEW` at Meta) is not here yet — read a just-built ad set **live** with `verify_meta_build { adset_id }` (see [META-ADS.md](./META-ADS.md)).

#### `get_tracking_health` `{}`

Per-ad audit verdicts: `dead_destination` (points at a 404 or archived/unpublished Granvl page — **paying for clicks to a dead page**, fix first) · `missing_utms` · `nonconforming_utms` (missing utm_source/utm_campaign) · `missing_ad_id` (campaign-joinable but no `utm_ad_id` — can't attribute to a specific ad/lander variant; fix via the copy-URL template) · `no_destination` · `healthy`. Destination state is re-checked **fresh at read time** (a page archived after the sync is caught). Each entry carries `issues[]` + a `fix` instruction — act on it via the user's ad MCP and record what you changed with `record_ad_entities source='agent'`. Run after every sync; surface non-healthy counts. `unsentBookings[]` covers the whole workspace, not one ad: live pages whose calendar bookings of the last 30 days were counted but **not sent to ad platforms**, because the calendar is not declared (`embedded_widget`) and the funnel's conversion type is not Schedule. Each has `bookings` + `fix`; tell the user. `null` means it could not be checked.

#### `get_spend_summary` `{ window_days?, mode?, from_date?, to_date?, granularity? }`

Spend joined to first-party outcomes per campaign + adset (7/30d, or any date range up to 92 days, optionally day by day): spend/impressions/clicks + visitors/conversions/**qualified** + **CPL and CPQL** (cost per qualified lead — the number ad platforms can't give), plus **`revenue` and `roas`** per row and in totals for ecomm funnels (revenue credited as joined views × the lander variant's rollup revenue-per-visitor — off-platform Shopify orders count without over-crediting organic; `roas` null when no spend). `platform_conversions` is reconciliation-only. `joined=false` rows = broken/missing UTMs → `get_tracking_health`. **`mode='recognized'`** ALSO recovers UTM-stripped clicks (iOS/privacy strips `utm_*` off many clicks) by matching the ad's synced destination URL to the granvl page they hit — **deterministic** (we host the page), time-correct, finest unique grain (ad→campaign). Adds `recoveredVisitors`/`recoveredConversions` per row + a `recovery` summary (`strippedShare` = % of attributed visitors that arrived UTM-less). Default `mode='tracked'` (strict). **Always relay freshness, per account.** `accountFreshness[]` lists each connected ad account with `newestSpendDay`, `daysBehind`, `stale`, `state` and `syncConfirmedAt`; `freshnessCaveat` (also first in `caveats`) is one plain sentence naming every stale account, so relay it before quoting numbers and offer a re-sync. `state`: `fresh`; `no_recent_spend` (synced recently, spent nothing, usually paused campaigns: not a sync problem); `awaiting_first_sync`; `sync_behind` (stale). `lastSyncedAt`/`staleHours` stay as the workspace-wide newest sync, which a fresh account can make look healthy while another is behind. With no spend in the window (`hasData: false`) the `message` and `accountFreshness` say which of the two it is.

**Date ranges and daily rows.** For "last month", "spend by day" or any custom period, pass the dates instead of `window_days`:

- `from_date` / `to_date`: `YYYY-MM-DD`, both inclusive, at most **92 days** (any calendar quarter). `to_date` defaults to today; `to_date` alone reads `window_days` days ending on it. Days are **UTC**, the days ad platforms report spend on. Don't pass `from_date` together with `window_days`. A longer period: one call per month, then combine.
- The reply adds `range` `{ from, to, days, timeZone: 'UTC', note }`; `note` says when a `to_date` after today was moved back to today. Read `range` back to the user so they know which days the numbers cover.
- `granularity: 'daily'` adds `daily`: `totals[]` (one row per day of the range, zero days included; adds up to the window `totals`), `byCampaign[]` and `byAdset[]` (one row per day the campaign or ad set had spend or first-party outcomes, so a missing day means nothing happened). Each row: `date`, ids + names, `spend`, `impressions`, `linkClicks`, `platformConversions` (reconciliation only), `conversions`, `qualified`, `cplUsd`, `cpqlUsd`. Daily rows carry no visitors. Without dates, `daily` reads the last `window_days` days, today included.
- `byCampaign` and `byAdset` each stop at **300 rows**, keeping whole campaigns / ad sets, highest spend first. `truncated`, `omitted` (`campaigns`, `campaignRows`, `adsets`, `adsetRows`) and `note` say what was left out; a shorter range brings the rest. `daily.totals` and the window rows are never cut.
- Freshness for a range: `stale` is judged for **that range**. An account that is behind today but whose synced data reaches past `to_date` is complete for the range (`stale: false`, while `state` still describes today, and a line in `caveats` says so), so don't warn about it. A range that reaches past an account's stored spend still gets the `freshnessCaveat`.

#### `get_ad_to_lander_performance` `{ window_days?, ad_id?, account_id?, platform?, mode?, rank_by? }`

`rank_by` ∈ `cvr` (default, Wilson lower bound) | `rpv` | `roas` — orders the returned cells by the goal metric (use `rpv`/`roas` for SALE funnels); the confidence-gated winner stays Wilson-CVR regardless.
**THE ad↔lander analysis.** For each ad, the lander **variants** its traffic hit, ranked by conversion rate with a confidence-gated winner. Attribution is **session-resolved** (the ad = the landing click's `utm_ad_id`; a conversion anywhere later in that session counts), so multi-step funnels join correctly. `byAd[]` → `variants[]` (visitors/conversions/qualified/cvr + 95% Wilson band `cvrLow`/`cvrHigh`, allocated CPL), `winnerVariantId` (null until one variant's interval clears the runner-up's — **never crowned on noise**), `verdict`, `projectedExtraLeads` (routing losers→winner at flat spend). `byVariant[]` is the flip (per lander variant, which ads feed it best). Provide `ad_id` to focus one ad — the same ad held constant is a clean experiment, so CVR deltas across variants are attributable to the lander. Needs live ad URLs carrying `utm_ad_id` (`get_tracking_health` flags ads missing it) + synced spend; `hasData=false` otherwise. Relay `lastSyncedAt`.

#### `compare_ad_sets` `{ adset_a, adset_b, window_days?, account_id?, platform?, mode? }`

**AI head-to-head of two ad sets.** Resolves each by adset **id or name** (case-insensitive; unique substring ok) from synced spend joined to first-party outcomes (7/30d), derives each side's metrics (spend, impressions, link clicks, conversions + **CPM, link-CTR, CVR, cost-per-conversion**), then a senior-media-buyer model picks the winner and explains **why** — naming the exact layer (CPM / link-CTR / CVR) that drives the gap, grounded in general Meta diagnostic best-practices (not pooled customer data). Efficiency (CVR + cost-per-conversion) beats raw volume. Returns `a` + `b` (the metrics judged, so you can show the numbers), `comparison` `{ winner: 'a'|'b'|'tie', headline, reasons[], recommendation }`, plus `currency` + `lastSyncedAt`. Both must resolve to **different** ad sets in the window — an ambiguous name throws with the candidate list (provide the adset id). `hasData=false` until spend is synced. Read-only: deterministic metrics + one LLM verdict.

#### `get_ad_health` `{ grain?, window_days?, account_id?, platform?, mode? }`

**Health score (0–100) per ad set / ad / campaign**, benchmarked against the **account's own siblings** (self-benchmark — never Meta's industry benchmark, never pooled across customers). Scores the cost chain — cost-per-conversion, CVR, link-CTR, CPM — as within-account percentiles (1 = your best), blends to a composite, then penalizes a **fatiguing** creative (CPM rising while link-CTR falls, from its own daily trend). `entities[]` is sorted **worst-first** so problems surface: each has `score`, `band` (`healthy`|`ok`|`needs_attention`|`insufficient_data`), `confidence`, a plain-English `headline`, `factors[]` (which layer helped/hurt), `fatigued`, `platform`/`accountId`. Thin entities are scored only on the layers they have volume for (weights renormalize) and flagged low-confidence, not punished. Also returns `counts` per band + freshness. `grain` default `adset`. `hasData=false` until spend is synced.

**Google policy flags (`policy`).** Whenever Google is in scope (no `account_id`, or `platform: GOOGLE`), and even when `hasData` is false (a disapproved ad has no spend), the response carries what the Google sync read from Google twice a day:
- `ads[]`: ads Google does not plainly approve, worst first (`status` `disapproved` | `limited` | `area_of_interest_only` | `under_review`), with Google's own `approvalStatus` / `reviewStatus`, campaign / ad group / ad ids and names, a plain-English `headline`, and `issues[]`: `topic` (Google's string), `topicLabel` (plain words), `type` (`PROHIBITED`, `LIMITED`, …), `effect`, `countries` affected, and `actions[]` (what to do).
- A missing certificate action says which country, and when it is recognisable, which granvl attestation (`attestation.kind`, e.g. `GAMBLING_CERTIFIED`) an Owner or Admin confirms in Settings → Compliance once the account holds Google's certification. Other actions: Google won't serve in a country; the certificate doesn't cover the domain; edit the ad or landing page, or appeal.
- `counts` per status (`truncated` when more than 50 ads), `verification[]` (accounts Google asks to complete advertiser verification: `status` `action_needed` | `in_review` | `failed`, Google's `startDeadline` / `completionDeadline`, a `link` to Google's verification page; read once a day), and a `note`.
- Relay Google's labels as Google's. Never tell the user an ad or account is compliant, approved or certified; the platform makes the final call. A disapproved ad is fixed in the ad or the landing page (or appealed in Google Ads), not by retrying the build.

#### `get_ad_breakdowns` `{ account_id, breakdown_set, since, until, campaign_id?, metric?, limit?, platform? }`

**"What's working" by audience segment** — synced Meta breakdown performance (`breakdown_set`: `AGE_GENDER` | `PLACEMENT` | `REGION` | `DEVICE`) for an account over `since..until` (YYYY-MM-DD), aggregated per segment with spend/impressions/clicks + derived **CTR / CPC / CPM / CPA**. Provide `metric` to rank winners best-first (lowest CPC/CPM/CPA, highest CTR/spend/etc.); `limit` caps the count. Aggregates across campaigns unless `campaign_id` is set. Free read off the rollup. `hasData=false` until the **server-side Meta breakdown sync** (daily cron) has populated it. `reach` is an upper bound (not additive across segments).

#### `get_creative_performance` `{ window_days?, by_asset? }`

**Per-creative performance** — for each bucket creative granvl has run as an ad: aggregated spend / impressions / link CTR / CPC, Meta-reported conversions (`platformConversions`, `platformCpa`), and (where the ad's landing traffic is attributable) first-party conversions / CPL / revenue / ROAS, summed across every ad + campaign that used it. The "which creative actually works" read — use it to recommend promoting winners and retiring the expensive ones. Ranked by spend; creatives never run as ads come back as `unusedAssetIds`. `window_days` default 30.

**Ads with several videos / images** (dynamic, multi-media, flexible): once Meta has split such an ad by asset (the Meta sync pulls it daily), each creative gets its **own** spend, link clicks and Meta conversions from that split — `metaSource` says where a row's numbers come from (`asset` = Meta's per-asset split, `ad` = the ad's whole numbers credited to one creative, `mixed` = both). First-party conversions are attributed by ad id and **can't be split below the ad**: on split ads they come back as `sharedConversions`, never in `conversions`. `by_asset: true` adds `byAsset`: for every ad Meta split in the window, its own spend and Meta conversions plus each video / image (`assetType`, `assetKey` = Meta video id / image hash, `creativeAssetId` when it's in the bucket, `name`, spend, impressions, link clicks, `platformConversions`, `shareOfAdConversions` 0..1). Meta's numbers only; an ad with one asset, or not split yet, is absent.

#### `upload_ad_creative` `{ name, source_url? | data?, mime?, angle_id?, icp_id?, testing_flow_id? }`

`name` (and `filename` on the direct upload) follows SKILL.md "Naming": `{offer}_{angle}_{hook_type}_{format}_{aspect}_v{n}` plus the extension. A one-per-creative Meta ad takes it as its name.

**Upload an ad creative into the workspace's creative bucket** — the library campaigns attach from (either order: upload first, or create the campaign then attach). Distinct from `upload_image` (page assets, re-encoded): creatives are stored **as-is** (ad platforms want original bytes). Exactly one of `source_url` (public http(s) URL, fetched server-side — images **and video up to 100 MB**, the best path for a video you have a URL for) or `data` (base64 for a local file, **≤3 MB** — images in practice). Files **>100 MB (up to 250 MB video) go through the Creatives tab on the Ads page** — tell the user that when a file is too big. Content-hash deduped (identical re-upload returns the existing creative, zero quota). Bytes count against the shared workspace storage quota; the response includes usage.

#### `start_creative_upload` `{ filename, bytes, sha256, mime }` → `finish_creative_upload` `{ storage_key, filename, sha256, mime, … }`

Direct upload for LOCAL creative files — the path for any video on disk and for images over 3 MB. Caps match the dashboard: **images 30 MB, video 250 MB**. Compute `sha256` with `shasum -a 256 <file>` (a hash already in the bucket returns the existing creative, no upload). PUT the raw bytes to `upload_url` with `Content-Type: <mime>` exactly as given in `next_step`, then call `finish_creative_upload` with the `storage_key`. Every upload is sniffed: a file whose bytes are not the declared image/video type is deleted and the call errors — fix the file or the mime, don't retry blindly. `finish` takes the same optional persona stamp / `testing_flow_id` as `upload_ad_creative`.

#### `list_ad_creatives` `{ preview_ids?, kind?, folder_id? }`

**List the workspace's creative bucket** (uploaded images/videos, newest first) + shared storage usage vs quota. Check what exists before asking the user to upload; use it to pick creatives when building campaigns. `kind` (`IMAGE` | `VIDEO`) / `folder_id` filter it. **To look at creatives, pass `preview_ids`** (8 per call, extras in `not_previewed`): one picture per id comes attached; `previews[]` gives each id's `status`, `image` number, `note`. A video shows as a still if granvl has one, else a note. Never open a `url` yourself.

#### `delete_ad_creative` `{ creative_id }`

**Delete one creative from the bucket and free its storage** — e.g. when uploads fail on the storage quota. Two-step confirm like every delete; the reply carries `bytes_freed` and the updated `storage` usage vs quota. **Refused while the creative is in use** — an ad built from it (or the Meta ad it mirrors), a campaign it is attached to, or a saved campaign draft that lists it — with a message naming what holds it: relay that to the user, don't work around it. Its public file URL stops serving once deleted.

### Shopify store (read [SHOPIFY.md](./SHOPIFY.md) first)

#### `get_store_summary` `{ days?, store_id? }`

Daily store numbers for the window and the previous period: revenue (order total − tax, refunds applied), orders, AOV, ad spend (all synced platforms), MER, new-customer orders / share / nCAC, COGS, shipping, payment fees, contribution margin, attributed revenue + coverage, a daily series and a channel split, plus `health` (last webhook / sync, snippet coverage). `days` ∈ 7 | 30 | 90 (default 30). `store_id` only when the workspace has several stores.

#### `get_store_attribution` `{ level?, model?, days?, store_id? }`

Orders / revenue / new-customer orders / spend / contribution per `level` ∈ `channel` (default) | `campaign` | `adset` | `ad` | `page`, under `model` ∈ `lastNonDirect` (default) | `first` | `last`. Spend is joined by the ad ids granvl's URL template carries, falling back to campaign name; `joined: false` rows have no matching spend — report them as unknown, never invent a ROAS. Includes an `unattributed` bucket and `totalOrders` so rows reconcile to the summary.

#### `get_store_products` `{ days?, store_id? }`

Per-product units, orders, revenue, new-customer orders, unit cost and gross margin over the window, with `productUrl` + `imageUrl`. Sorted by revenue.

#### `list_store_products` `{ query?, store_id? }`

The synced catalog (incl. products with no sales): id, title, handle, variants (price / sku / unit cost), `productUrl`, `imageUrl`. The source for Shop-now links on pre-sell pages — use `productUrl` as a PLAIN link; the tracking script appends the ad context + gv_cid at click time.

#### `set_store_costs` `{ store_id?, payment_fee_pct?, payment_fee_fixed?, shipping_cost_per_order?, fallback_cogs_pct? }`

Cost inputs behind contribution margin (defaults 2.9% + $0.30, shipping = what was charged, fallback COGS 0%). Unit costs come from Shopify's Cost per item via the product sync.

#### `get_store_analytics` `{ days?, store_id? }`

Storefront analytics counted by granvl's consent-gated storefront script (daily totals, no visitor data, no Shopify analytics permission), one store at a time: `current` / `previous` (`sessions`, `visitors` (once per browser day, summed), `pageViews`, `addToCartSessions`, `checkoutSessions`, `purchases`, `purchasesFromCountedVisitors`, `revenue`, `aov`, `conversionRate`, `addToCartRate`, `checkoutRate`, `checkoutCompletion`), `daily[]`, `funnel[]` (`count`, `ofSessions`, `ofPrevious`), `pages[]` (top 20: `path`, `label`, `views`, `sessions`, `share`), `insights[]`, `notes[]`, `definitions`, `collection { state: on|off|paused, firstDay, lastDay, script { installed, version, collects } }`, `range { countingFrom, partial, previousComparable }`, `status` (`not_ready` = try later). `days` ∈ 1 | 7 | 30 | 90 (default 30). With several stores and no `store_id`: `stores[]` and a message, nothing summed.

#### `get_store_summary` also returns `experiments: { running, concludedLast30d }`

### Storefront A/B tests (read [SHOPIFY.md](./SHOPIFY.md) §5 first)

granvl never writes to the store or the theme; the merchant's Shopify MCP makes theme changes. Writes need EDIT_CONTENT (a CLIENT seat is refused). Every id is workspace-bound: an experiment or store from another workspace is "not found".

#### `create_store_experiment` `{ shop_domain?, store_id?, name, hypothesis?, kind, targeting, variants, allocation? }`

Saves a **DRAFT** (nothing live). `kind`: `content` | `template`. `targeting`: `{ type: 'product'|'collection'|'page', handles? }` (no handles = all), `{ type: 'index' }`, or `{ type: 'path', patterns: ['/blogs/news/*'] }` (content only; never cart / checkout / account / policies / apps). `variants`: control first (`config: {}`), up to 4 in all, integer `weight`s summing to 100; keys are assigned A, B, C, D. Content `config: { ops: [...] }` (max 40; `text {sel,value}`, `attr {sel,name,value}` with name ∈ href / src / srcset / alt / title / class / aria-label, `image {sel,src,srcset?,alt?}`, `show {sel}`, `hide {sel}`, `html {sel,value}` (data-gv-slot targets only), `redirect {to}` (alone, same-store path)). Template `config: { suffix: 'gv-b' }` (`^gv-[a-z0-9-]{1,20}$`, distinct). `allocation` 1–100 (default 100). Returns `{ experiment, snippet_status: { installed, current, last_seen_at, version, tag, where }, next_steps }` — for template tests `next_steps` names `templates/<type>.<suffix>.json`. Errors (nothing saved): a selector with `{ } ; <` or targeting script / iframe / style / the whole page; a `javascript:` / `data:` / `http:` / protocol-relative URL; html with a disallowed tag, attribute, `on*` handler, `style`, comment or unbalanced tag; weights not summing to 100; control config not `{}`; a template test on `path` targeting; several stores and no `shop_domain`.

#### `update_store_experiment` `{ id, name?, hypothesis?, targeting?, allocation?, weights?, variants? }`

`weights` `{ "A": 70, "B": 30 }` (every variant) or a full `variants` list — not both. Refused once concluded / archived. Once a test has run, `variants` must keep the same count and order (keys are positional and the data is keyed by them); set a weight to 0 to stop sending new visitors to a variant. Weight changes affect only visitors not yet assigned (assignments are sticky). On a running test, op / suffix edits go live within ~1 minute and are logged (`live_config_changed: true`); a targeting change re-checks overlap. Returns `{ experiment, config_changed, live_config_changed }`.

#### `set_store_experiment_status` `{ id, status, winner_key?, no_winner?, conclusion? }`

`status`: `running` | `paused` | `concluded` | `archived`. Transitions: draft → running | archived; running ↔ paused; running / paused → concluded | archived; concluded → archived. `running` is refused (409) when the storefront script has never been seen on the store, or when another running experiment covers the same pages (message names it); template tests return a `warnings` line (granvl can't see the theme — check `?view=<suffix>` renders). `concluded` needs `winner_key` (an existing variant) or `no_winner: true`. **`archived` is two-step**: the first call returns `confirmation_required` + a summary + `confirmation_token`; send it again with the token only after the user says yes.

#### `list_store_experiments` `{ shop_domain?, store_id?, status? }`

Experiments (archived hidden unless `status: 'archived'`) with key, kind, status, `targetingSummary`, variants (weights + config), dates, winner; plus each store's storefront `script` status.

#### `get_store_experiment_results` `{ id, range?: { from?, to? } }`

UTC days, `YYYY-MM-DD`; default start → today. Per variant: `exposures`, stamped `orders` / `revenue`, `conversionRate`, `aov`, `revenuePerVisitor`, `newCustomerShare`, `inferred { orders, revenue }` (separate — never add it in), `conversion { probabilityToBeatControl, expectedLift, liftInterval }`, `revenuePerVisitorStats { probabilityToBeatControl, difference, differenceInterval, lift, liftInterval }`, `projectedMer`. Plus `readiness { readiness: 'insufficient'|'ready', daysRun, daysRemainingEstimate, ordersToGo, rule }`, `projected { spend, storeRevenue, currentMer }`, `health { unstampedShare, ordersLast48h, scriptSeenAt, scriptVersion, consentApiFailures24h, status, reasons }`, `notes`. Don't call a winner before `ready`.

### Auto-testing (creative testing engine)

An **auto-test** is a creative bucket tied to one Meta campaign. Once a day the engine counts never-launched creatives in the bucket and, at or above the threshold, launches them as **PAUSED** ad sets in that campaign (up to 5 creatives per ad set, a flat daily budget per set). The human enables them in Ads Manager. Put creatives for **one angle** in one auto-test — the bucket is the unit of the angle.

#### `list_testing_flows` `{ account_id? }`

Every auto-test with its bucket (creatives, how many are waiting vs the threshold, `readyToLaunch`), launch settings, batches launched, and — for generated copy — approved / needs review (edited since its review; the engine reviews it before launch) / awaiting approval / held-by-compliance counts, by the same launch rule `list_copy_lines` returns as `launch`.

#### `create_testing_flow` `{ name, account_id, testing_campaign_id, link_url, copy_source?, primary_text?, headline?, call_to_action?, countries?, ad_format?, min_new_creatives?, max_ads_per_adset?, adset_daily_budget?, testing_max_daily_budget?, autopilot? }`

Name it after the angle in snake case (`mortgage_new_parents`, SKILL.md "Naming"); the name also names its bucket folder.

Creates the auto-test **and its empty bucket**. `copy_source` decides the ad text — a creative test should change one thing, so the default holds copy constant:

- `winners` (default) — the brand's **Active** ad copy + headline from the Copywriting library, angle-matched.
- `rotation` — the Active line pinned, plus up to 4 more library lines Meta rotates and reports on per text.
- `generate` — copy written from the brand voice, the bucket's angle and ICP, and the destination page, **reviewed against Meta's Advertising Standards before it is stored**. Lines land in the library as Paused; the engine launches only after a person approves them (`update_copy_line` with `status: "winner"`), or `autopilot: "full"` approves lines that clear the rules. **Flagged lines are never launched** — relay the reasons to the user. Archived lines are never launched or approved by autopilot. A line whose body is edited (`update_copy_line`) loses its verdict and is reviewed again before its next launch; if it is edited while a launch is running, the edit wins and the next run reviews the new text.
- `custom` — `primary_text` verbatim.

`ad_format` decides how each batch becomes ads: `one_per_creative` (default) builds one ad per creative so the rules can judge each creative; `multi_media` builds ONE Meta multi-media ad per batch carrying all of its creatives (Meta picks the asset per impression; works for lead campaigns). Say the trade-off out loud before choosing `multi_media`: the ad is the reporting unit, so per-creative results and creative-level rules are unavailable. Reading such an ad back: its videos and images sit in `media_sourcing_spec`, so its `asset_feed_spec` shows 0 videos.

#### `update_testing_flow` `{ testing_flow_id, ...any of the above, status? }`

Change thresholds, budgets, autopilot, launch settings, or pause/resume (`status: "active" | "paused"`).

#### `add_creatives_to_testing_flow` `{ testing_flow_id, creative_ids }`

File bucket creatives into the auto-test. Shortcut: `upload_ad_creative` accepts `testing_flow_id` and files in one step. Stamp creatives with `angle_id` / `icp_id` on upload — that is what the copy sources match on.

#### Rule execution (experimental, opt-in)

`update_testing_flow` with `rules_enabled: true` turns on the daily rule run for that auto-test — **only after the user has agreed to the disclaimer**, which you must state plainly: it is experimental; under autopilot it can pause ads and change ad set budgets in their Meta account on its own; outcomes are not guaranteed. Provide `accept_experimental: true` with the same call once they agree. Rules: **kill** (0 conversions and spend ≥ 3× the account's median CPL → pause the ad), **promote** (≥3 conversions at ≤ 0.8× median → scale that ad set +20% in place; winners are never moved or duplicated), **retire** (frequency ≥ 2.5 and CTR down ≥ 30% week over week → pause). With `autopilot: "off"` every verdict is a **proposal**; `"kills"` applies kill/retire on its own; `"full"` applies everything. `list_testing_flows` returns open `proposals`; `decide_testing_flow_action` applies or dismisses one. Every threshold is tunable per auto-test with `update_testing_flow`'s `rule_thresholds` (kill_spend_multiple, kill_fallback_spend, promote_min_conversions, promote_cpl_ratio, retire_frequency, retire_ctr_drop, scale_factor); the response echoes the effective `ruleThresholds`.

**Ceiling mode (ad-set rules).** Set `rule_thresholds.cpl_ceiling` to the user's cost-per-lead ceiling (ask for the number — it is theirs, never assumed) and the three ad-level rules step aside: each **ad set** in the testing campaign is judged against the ceiling over 7 / 14 / 30 days and the set — not a single ad — is **scaled** (≥ `promote_min_conversions` leads in 7 days at or under the ceiling; the budget rises by `scale_factor` at most every `raise_every_days`, default 2), **benched** (a fading winner: under the ceiling over 30 days, over it the last 7 → paused for `bench_days`, default 30) or **switched off** (over the ceiling on both windows after one ceiling's worth of spend). A set with fewer than `untested_impressions` (500) impressions in its first `untested_days` (3) is *untested* and is never switched off. `judge_by` picks what a lead is: `"platform"` (Meta-reported conversions) or `"qualified"` (first-party qualified leads from the qualify webhook / `mark_lead_qualified`). Scaling always waits for a person in the Auto-test drawer; off / bench follow `autopilot` like kills. `get_testing_flow_health { testing_flow_id }` is the weekly review: every set with its numbers and the call the rules make right now (`scale_adset | off_adset | bench_adset | watch | untested | benched`) — read it, walk the user through each set, then decide the open proposals.

#### `write_testing_flow_copy` `{ testing_flow_id }`

Write a batch of ad copy + headlines for the auto-test now (otherwise the engine writes one on its first check when `copy_source` is `generate`). Every line goes through the compliance review; the response lists what was held and why. Spends AI credits.

#### Platform campaign-build tools → per-platform resource files

The campaign-build tool docs live next to their playbooks — read the matching file before any build:

- **Meta** (`create_meta_campaign`, `create_meta_adset`, `update_meta_adset_budget` (+`name`, `ad_id`: rename), `create_meta_ad` (video builds run in the background → `poll_meta_ad_build` → `verify_meta_build`), `attach_creatives_to_campaign`, `set_ad_identity`, `list_ad_pixels`, `list_custom_audiences`, `search_ad_interests`, `search_meta_locations`, `list_meta_pages`, campaign drafts) → [META-ADS.md](./META-ADS.md). Targeting below the country (2026-12-09): `create_meta_adset` `region_keys`, `city_keys` (`{ key, radius?, distance_unit? }` or a plain key; radius 10 to 50 miles or 17 to 80 km, omitted = Meta's own distance) and `zip_keys` (`"US:94304"`), plus their `excluded_` versions, keys only from `search_meta_locations`. Each key is checked with Meta: a key of another kind is refused naming the place, `countries` must name each place's country, and a place inside another targeted place is refused as an overlap. On a special ad category campaign location exclusions are always refused; Meta also takes no ZIP codes there, and a US or Canadian city needs a radius of at least 15 miles (25 km): those two follow `AD_CATEGORY_ENFORCEMENT` (`location_warnings` to relay under `warn`, refused under `enforce`). Building from what already runs: `create_meta_adset` `template_adset_id` copies a live ad set's settings and `create_meta_ad` `copy_from_ad_id` a live ad's texts, link and CTA (explicit args win; the reply's `dropped` lists what didn't come across). Meta "Missing advertiser": copy it via `template_adset_id` or pass `verified_advertiser` (META-ADS.md "Verified advertiser"). The Instagram identity is picked from the ad account's own list (`list_meta_pages` → `instagramAccounts`, `source: "ad_account"` first, with `@handle`s) and set with `set_ad_identity` `{ account_id, instagram_account_id }`. **Instant-form (lead form) ads:** an `OUTCOME_LEADS` campaign → `create_meta_adset` `destination: 'lead_form'` (promotes the ad identity Page, which must own the form) → `create_meta_ad` `lead_form_id` (an existing form's id the user pastes from Ads Manager; granvl can't list forms) with no `link_url`, one creative and one text of each kind per ad. No landing page, so no UTMs and no live-page check. granvl never reads, syncs or stores the leads (they stay in Meta) and its own analytics can't count or attribute them; only Meta's reported lead counts arrive with the ad sync. Details in META-ADS.md "Instant-form (lead form) ads".
- **Google** (`create_google_search_campaign`, `create_google_ad_group`, `create_google_search_ad`, `create_google_demand_gen_campaign`, `create_google_demand_gen_ad_group`, `create_google_demand_gen_ad`, `create_google_demand_gen_video_ad`, `search_google_locations`, `set_google_location_targeting`, `create_google_custom_segment`, `list_google_audiences`, `attach_google_audiences`, `generate_keyword_ideas`, `add_google_keywords`, `add_google_negative_keywords`, `get_google_search_terms`, `update_google_campaign` (+`name`, `ad_group_id`: rename, same on `update_microsoft_campaign`; +`ad_copy_edit`: ad text)) → [GOOGLE-ADS.md](./GOOGLE-ADS.md). Device targeting (Demand Gen only): `create_google_demand_gen_campaign` `devices` (`MOBILE` / `DESKTOP` / `TABLET` / `CONNECTED_TV`; omit for every device) restricts the campaign to those devices at create, campaign-level at either `targeting_level`, in the same atomic create; the result's `devices` / `devicesOptedOut` / `devicesApplied` say what Google applied.
- **Microsoft** (`create_microsoft_search_campaign`, `create_microsoft_ad_group`, `create_microsoft_search_ad`, `add_microsoft_keywords`, `add_microsoft_negative_keywords`; keyword planning: `generate_microsoft_keyword_ideas` (live), `get_microsoft_search_terms` + `get_microsoft_keywords` (synced store); B2B LinkedIn targeting: `search_linkedin_companies`, `list_linkedin_profiles`, `set_microsoft_linkedin_targeting` — bid boosts by company/industry/job function) → [MICROSOFT-ADS.md](./MICROSOFT-ADS.md)
- **TikTok** (`create_tiktok_campaign`, `create_tiktok_ad_group`, `list_tiktok_identities`, `create_tiktok_ad`, `verify_tiktok_build`, `update_tiktok_ad_group_budget`, `pause_tiktok_entity`; pixels: `list_ad_pixels` with `platform: "TIKTOK"`; every level is created paused) → [TIKTOK-ADS.md](./TIKTOK-ADS.md)

#### Campaign hubs (cross-platform grouping)

A campaign HUB is granvl's grouping layer (dashboard → Campaigns): a named hub links funnels + ad campaigns from any platform so one view rolls up spend, sessions, conversions and KPIs per brand or initiative. Not a platform campaign — hubs link TO those.

- `list_campaign_hubs` `{}` — every hub with link counts + platforms. Check here first when the user mentions a campaign by name.
- `get_campaign_hub` `{ hub_id, range? }` — linked funnels + ad campaigns AND the measurement rollup (7d/30d/90d). The starting point for cross-platform measurement audits.
- `create_campaign_hub` `{ name, description?, funnel_ids?, ad_campaigns? }` — ad campaign refs are `{ platform, account_id, ad_campaign_id }` from `get_ad_entities` (level campaign).
- `update_campaign_hub` `{ hub_id, name?, description?, add_funnel_ids?, remove_funnel_ids?, add_ad_campaigns?, remove_ad_campaigns? }` — add/remove semantics, never replace.
- `delete_campaign_hub` `{ hub_id, confirmation_token? }` — two-step; archives the hub (soft delete, same as the dashboard). Linked funnels and ad campaigns are untouched; only the grouping goes away.

**Offer, don't impose:** after building a funnel and its ad campaigns, OFFER to group them into a hub ("want these grouped under one campaign view?"). Never create a hub as an unrequested side effect.

#### `record_external_conversion` `{ click_id, conversion_type?, value?, currency?, external_id?, occurred_at? }` | `{ session_id, funnel_id, dry_run?, event_changed_since? }`

**Report an off-platform conversion back into Granvl** — a Shopify/Stripe purchase, a booked call, any downstream sale that happens AFTER the visitor leaves the landing page. `click_id` is the **gv_cid** Granvl appended to the outbound link the visitor clicked (it rides the destination URL → the store carries it through to the order → echo it back here). Attributes the sale to the exact source **variant** AND forwards it to the funnel's ad platforms (Meta/Google/TikTok) with the recovered ad click id. **Idempotent on `external_id`** (the order/charge id) — safe to retry / re-sync; a repeat is a no-op. `value` + `currency` drive revenue & ROAS. **Zero PII** — never send customer identity. Use for any source without a native integration (directly, or via Zapier/Make). Also exposed as `POST /api/conversions/ingest` (same body, Bearer API key) for server-to-server webhooks.

**Send a past conversion** (`session_id` + `funnel_id`, no `click_id`; Owner / Admin): sends the conversion granvl ALREADY recorded on that visit to the funnel's ad platforms, under the conversion event the funnel has NOW, with its original time and the attribution granvl stored. Records nothing new: no conversion, lead or submission. For a lead that converted while the funnel had no conversion event, or another one than the campaign optimizes for (the platforms count by event name, so a send under a new name is not a repeat). Call `dry_run: true` first and show the user `platforms[]` (each `will_send`, `already_sent` or `skipped` with `reason`, the event name, what it `sends`); then the same call without `dry_run` returns each platform `sent` / `failed` / `already_sent` / `skipped`. Rules: each platform at most once per event. Since 2026-12-13 granvl records the event each conversion went out as: `event_then` says it, and `event_line` reads "Was sent as Purchase when it happened. Sends as Lead now." A conversion recorded as sent under the event the funnel still has is refused (`refusal.code: same_event_sent`); nothing overrides that. A conversion from before that record, which the live page probably sent (a page beacon, or the funnel was already sending other visits then), comes back `status: needs_confirmation` with `confirmation.message`: granvl cannot tell which event it went out as. Show the user that message and ask whether the funnel's conversion event was different when this lead came in. **Never assume it, never set it yourself.** Only on their yes, call again with `event_changed_since: true` (granvl records it with who confirmed); if it was the same event, the platform counts the lead twice, and Meta merges two sends of one event only when they share an event id within 48 hours. Also refused: a test, an unqualified lead on a funnel that keeps those away from ads, and a funnel with no conversion event or no connected platform. Meta and TikTok take up to 7 days, GA4 72 hours; Microsoft takes no past time and is always skipped. Meta also needs a Meta click id on the visit. granvl keeps no email, phone or IP address, so match quality is lower than a live send, and a platform accepting the event does not mean it credits an ad. Several conversions on the visit: the earliest form submit goes (`conversion.chosen_by`). The dashboard's **Send to ad platforms** (a lead's sidebar, Leads tab) does the same.

#### `get_page_speed` `{ funnel_id }`

Stored **Lighthouse (PSI) lab reports** per published page: score 0–100, LCP/CLS/TBT, top `opportunities[]` with ms savings. Measured against the **live URL** by an hourly cron after each publish — right after publishing expect `status: 'pending'` (≤1h). When PageSpeed Insights itself is busy (rate limited or a server error on Google's side) the page stays `pending` with a plain `note` and `attempts` / `maxAttempts` while the hourly run tries again (up to 3 runs per publish), then shows `failed` until the next publish. That is Google's side, not the page: don't edit the page for it. **The loop:** publish → read this → score < 90 → apply opportunities (pairs with `publish_funnel`'s `budgetViolations`) via `update_variant` → republish → cron re-scores. Free read. Fast pages lower ad CPC — treat the score as money. **TBT interpretation:** domain-configured ad pixels are interaction-gated and execute outside Lighthouse's measurement window — meaningful TBT means the variant's own inline JS or a hand-pasted third-party script, never the tracking config.

#### `get_daily_brief` `{ date? }`

Read the workspace's **Morning Brief** — one per PST day, written by a daily cron. Free read, no LLM call. Always has the `deterministic` layer (rolling 24h/7d/30d windows vs the prior period, top-moving funnels, yesterday's variant edits + ad changes + agent activity, 7-day spend with CPQL, tracking-health counts, recent analysis headlines); the `narrative` layer (headline, sections, ≤4 recommendations with ready-to-run prompts) is present only when the workspace opted into hosted AI analysis. **Call this at the start of a session to orient** — it's the same brief the user sees on their dashboard, so you and the user share one picture. `hasBrief: false` until the first daily run; mention staleness if `ageHours` > 26.

#### `get_step_funnel` `{ funnel_id, period? }`

Per-step drop-off for a quiz / multi-step funnel (from `data-step` STEP_VIEW events): visitors per step, % retained, drop-off %, dwell, abandons, and `largestDropIndex` — the step to rewrite. `period` ∈ `24h | 7d | 30d | all` (default 7d). `hasData=false` until step events land. A funnel with 2+ landing / quiz / form pages returns `level: "page"`: the steps are its pages in flow order, and a quiz / form page row carries `questions[]`, one breakdown per variant.

#### `get_segmented_stats` `{ funnel_id, dimension, range?, start?, end? }`

Break the funnel down by ONE dimension → per-bucket `{ visitors, conversions, clickThrus, qualifiedConversions, convRatePct, clickThruRatePct, qualifiedConvRatePct }`, sorted by visitors desc (top 50, `truncated` flag if more). This is the tool for channel / audience / creative questions `get_funnel_stats` can't answer. `dimension` ∈ **attribution** `utmSource | utmMedium | utmCampaign | refererSource | clickSource` · **audience** `device` · **creative (variant metadata)** `headlineType | ctaType | angle | pageStyle`. Unattributed traffic lands in a `(none)`/`(unset)` bucket. Same counting rules as `get_funnel_stats` (TY click-outs excluded from conversions; `clickThrus` = advanced-past-first-page, the right signal for LANDING buckets). Examples: "which `utmSource` converts best?", "mobile vs desktop?", "do `question` headlines beat `benefit`?".

#### `list_insights` `{ funnel_id?, limit? }`

Performance-Feed insights from the rules engine — mobile gaps, scale signals, channel mix, perf flags. Read BEFORE generating new variants so suggestions are informed by past wins/losses.

### Lead qualification

#### `set_qualification_rule` `{ funnel_id, rule }`

Stores `Funnel.qualificationRule` JSON. On every form submit, the rule evaluates against submission data; matching submissions get a `LeadQualification(source: RULE)` row. Provide `null` to clear.

A rule is a **group**. Each group has a combinator (`type: 'all'` = AND, `type: 'any'` = OR), zero or more leaf conditions, and zero or more child groups — at least one of conditions/children must be present. Nesting is bounded at 5 levels.

**Flat rule** (top-level AND/OR over a list of conditions):

```json
{
  "type": "all",
  "conditions": [
    { "field": "role", "op": "equals", "value": "CEO" },
    { "field": "employees", "op": "gte", "value": 100 }
  ]
}
```

**Nested rule** for HubSpot-style mixed boolean logic — `(CEO AND big company) OR (SaaS AND budget)`:

```json
{
  "type": "any",
  "children": [
    {
      "type": "all",
      "conditions": [
        { "field": "role", "op": "equals", "value": "CEO" },
        { "field": "employees", "op": "gte", "value": 100 }
      ]
    },
    {
      "type": "all",
      "conditions": [
        { "field": "industry", "op": "equals", "value": "SaaS" },
        { "field": "budget", "op": "gte", "value": 10000 }
      ]
    }
  ]
}
```

Operators: `equals`, `not_equals`, `contains`, `gte`, `lte`, `gt`, `lt`, `is_truthy`, `is_falsy`, `in`, `not_in`. Field names support dot notation.

> The dashboard rule builder currently only edits **flat** rules. Nested rules render read-only in the dashboard with an "Edit via MCP" prompt to prevent accidental clobber.

#### `get_qualification_rule` `{ funnel_id }`

Returns the rule + two count blocks: `counts` (LeadQualification ledger rows — server-side `/api/form-submit` path and deal-close webhooks) and `conversionCounts` (CONVERSION events by `conversionQuality` — where client-side rule eval on external-destination forms records its verdict). To verify a gate is live on an external-CRM funnel, read `conversionCounts`; the ledger stays 0 there by design.

#### `mark_lead_qualified` `{ session_id, funnel_id, qualified, value?, reason? }`

Manual override (`source: MANUAL`). Webhook updates beat manual; manual beats rule.

#### `get_qualify_webhook_url` `{ domain_id? }`

Returns the CRM postback URL. Paste into the user's CRM / Zapier; the CRM POSTs `{ lead_id, stage, qualified?, value?, reason? }` on every pipeline move. Also returns `gohighlevel.steps` and `last_update` (what became of the last post on this URL, and the fix if refused). Pass `domain_id` for a domain's own URL, re-readable any time; the workspace URL is returned once, then `url: null` + its prefix. The same URL takes phone call outcomes with `?source=callrail | ringba | call` (see "Phone call outcomes" below).

#### Phone call outcomes

A call platform posts each call to the qualify URL. granvl keeps the outcome only: vendor, a hash of its call id, connected, duration, qualified, value, stage, call time. **Dropped on arrival, whatever the field is called:** caller and tracking numbers, recording and transcript links, caller name, city or carrier, any free text.

Joining the visit: with `call_tracking_enabled` the page sets a first-party cookie `granvl_sid` and pushes the Ringba tag `{ type: 'User', granvl_sid }` (the visit's session id, `sess_` + 16 characters), only once consent allows; `window.granvl.sessionId` and the `granvl:session` event carry it too. The platform needs a number pool on the page to tie a call to a visit.

- **CallRail** (`?source=callrail`, read as CallRail sends it): Cookie Capture, add custom cookie `granvl_sid` (website pools only); Webhooks, the URL in **Post-Call** and **Call Modified** (a Call Modified post updates the stored call by its `id`). Read: `id`, `custom.granvl_sid`, `answered`, `duration`, `start_time`, `value`, `lead_status` (`good_lead` qualified, `not_a_lead` not).
- **Ringba** (`?source=ringba`): URL Parameters, add one with Reporting Menu Name `User` and key `granvl_sid`; Pixels, one POST JSON pixel per event: `{"call_id":"[Call:InboundCallId]","session_id":"[tag:User:granvl_sid]","event":"connected","duration":"[Call:ConnectionLengthInSeconds]","value":"[Call:ConversionAmount]","started_at":"[Call:CallDateTime]"}`, `event` set to `incoming`, `connected` or `converted` (counts as qualified). Ringba does not retry a failed pixel.
- **Any other** (`?source=call`): `{ call_id, session_id, connected?, qualified?, duration? (seconds), value?, started_at?, stage? }`. `stage` maps through the domain's CRM stage map; `funnel_id` narrows the match.

Not documented by the vendors, so confirm with one test call: when CallRail reads the cookie and whether a later Good lead mark sends Call Modified; whether a Ringba tag pushed after the number is assigned reaches the call (the page sets both a moment after load).

`call_id` is the idempotency key: a repeat updates the same call, and missing fields never erase stored ones. Reply: `{ ok, matched: true, call: { id, funnelId, variantId, connected, durationSec, qualified, value, stage, stageLabel, at, test, created } }`, or `{ ok, matched: false, reason, message }` (not stored) when no visit on the URL's domain matches. Credit goes to the variant of the last phone tap before the call, else the last page viewed. Test-drive calls are kept apart.

`send_qualified_calls_to_ads`: once per call, as the funnel's `conversion_type`, only with a connected platform, inside each platform's window (Meta 7 days with a Meta click id, GA4 72 h, TikTok 7 days, Microsoft within 1 h of the call), with the visit's consent, never when the visit already went out as the same event. Fire log rows say "Qualified call"; each send is audited.

### Sessions + journeys

#### `list_session_journeys` `{ funnel_id?, funnel_type?, qualified?, converted?, audience_cohort?, closed_only?, stage?, limit?, cursor? }`

One materialized row per session × funnel, newest sessions first (by `startedAt`). Paged: `limit` defaults to 50 (max 500 per page); the response carries `next_cursor` — when it isn't `null`, call again with `cursor: next_cursor` and the **same filters** to walk further back. There's no cap on the total, only on one page. Each row carries:

- **Funnel structure at time of visit**: `funnelType` (`CLICK_THROUGH | SINGLE_LANDING | LEAD_CAPTURE | QUIZ_FUNNEL | FORM_FUNNEL | MULTI_STEP_LEAD | OTHER`), `pageCount`, has{Quiz,Form,ThankYou}, isClickThrough
- **Path**: `pagePath: pageId[]`, `variantPath: variantId[]` (chronological)
- **Outcome**: `converted`, `convertedAt`, `qualified`, `qualifiedAt`, `qualificationSource`, `valueUsd`
- **Engagement**: `durationSec`, `pagesVisited`, `maxScrollDepth`, `bounced`, `isClosed`
- **Audience**: `audienceCohort` (e.g. `mobile_paid_meta`), device, geo, UTM, click attribution

Use for "why is this lead bouncing?" deep dives, cohort stratification, retrospective HTML lookup (pair with `get_variant_html_at_time`).

#### `get_cohort_comparison` `{ funnel_id }`

Pivots session journeys into a cohort × variant grid. Use when the user asks "is this winner real?" — the headline conv rate can hide cohort-mix flips. If a variant beats another in totals but loses on `mobile_paid_meta`, you should NOT promote until cohort-level data resolves.

### Learnings

#### `save_learning` `{ variant_id, title, outcome, notes?, hypothesis?, change_type?, change_summary?, metric?, baseline_value?, result_value? }`

Durable test conclusion. `outcome` ∈ `WINNER | LOSER | INCONCLUSIVE`. Use after declaring a test result. **Capture the experiment, not just the verdict** — fill the structured fields whenever you know them so `get_research_history` (and the future cross-customer pattern library) can reason over them: `change_type` ∈ `HEADLINE | CTA | HERO | COPY | LAYOUT | OFFER | ANGLE | FORM | PRICING | OTHER` (the lever pulled), `change_summary` (the specific change, e.g. "question → benefit headline"), `metric` (e.g. `"conversion_rate"`, `"rpv"`, `"roas"`), `baseline_value`→`result_value` (before→after; the history derives a signed % `lift`), and `hypothesis` (the bet you were testing).

#### `list_learnings` `{ funnel_id?, outcome?, limit? }`

Past lessons, raw + filterable. For the curated "what to repeat / what to avoid" read, prefer `get_research_history`.

#### `get_research_history` `{ funnel_id?, limit? }`

The workspace's research memory — **call BEFORE proposing or generating any experiment.** Returns concluded learnings grouped into `wins` (proven patterns to lean on), `avoid` (known dead ends — do NOT re-test these), and `inconclusive` (fair to revisit), each tagged `source` (`auto` from auto-optimize vs `agent`-authored). Each entry also carries the structured capture when present — `changeType`, `changeSummary`, `metric`, `baselineValue`/`resultValue`, a derived signed `lift` (%), and `hypothesis` — so you can reason over _what was changed and how much it moved_, not just the prose. Omit `funnel_id` for workspace-wide. This is the curated read; `list_learnings` is the raw list.

#### `list_optimization_actions` `{ funnel_id?, window_days?, limit? }`

**What the autonomous optimizer DID** — so you can report it + react. When auto-optimize is enabled on a page, a cron silently pauses underperformers, flags the current leader, and generates fresh variants. This returns those as a chronological `actions[]` feed: each has `type` (`paused` | `leader` | `generated`), `variant` / `pageName` / `funnelId` / `funnelName`, an ISO `at`, and a plain-English `detail` (the reason, or "promote it to start testing"); plus `counts` per type. `window_days` default 7. **Call it at the start of a session and when the user asks "what changed / what did you do?"** — narrate it ("overnight I paused X and shipped two new variants; B is leading"); it's the proof the system works _for_ them and tees up your next move. `hasData=false` when nothing autonomous happened (auto-optimize off, or too little traffic). **Paused platform-wide since 2026-10-28** (`AUTO_OPTIMIZE_ENABLED` off): the crons no longer pause variants or rotate generated ones in, so this list only shows history until it is switched back on; the winner rules in OPTIMIZATION.md and in code are being reconciled first.

#### `get_optimization_suggestions` `{ funnel_id, range? }`

**Deterministic NEXT MOVES for a funnel — it suggests, you act** (no autonomous edits). Runs the same verdict logic as the auto-optimize cron, per page, as advice: `promote_winner` (a variant cleared the bar — ≥50 sessions, leads >2× a loser), `pause_loser` (under half the leader's rate), `start_test` (a page with real traffic but only one variant in rotation). Each has `type`, `severity`, `pageId`/`pageType`, `variantId`/`variantName`, and a plain-English `title` + `detail` + `suggestedAction` (the exact tool to call). **History-aware:** also returns `history` `{ wins, failures }` from the funnel's past learnings, and `start_test`'s action tells you to avoid re-testing known failures — never repeat a dead end. Use when the user asks "what should I do / optimize?" `hasData=false` (with a `message`) when tests are still gathering data or everything's performing. Pairs with `list_optimization_actions` ("what was done") and `analyze_funnel` (the LLM narrative).

### Research library

Foundation documents are the workspace's written research: one document per brand or offer with `##` sections (Product, Market & competitors, Audience & customer voice, Offer, Beliefs & messaging, Research library). They live in folders, carry tags, a status (`template | draft | approved`), a star, and an `agent_context` flag (documents flagged as agent context are handed to agents as workspace context). Every content write keeps a version the user can restore. Evidence rows (`list_research`) can be filed under a document. **Read the library at the start of research or copy work, and write what you learn back into it** — it is the shared memory between the user, the dashboard and every agent.

#### `list_research_documents` `{ brand_id? }`

Folders (with counts) and documents (title, kind `foundation|supporting`, status, folder, tags, section titles, starred, agent_context, updated_at). No content. Omit `brand_id` for the whole workspace.

#### Research documents are built from blocks

A new research document is assembled ONLY from the research block library, never free markdown. Send `create_research_document { blocks }` with `{ "format": "blocks", "version": 1, "metadata"?: { "summary" }, "blocks": [ … ] }`; call `create_research_document { blocks_help: true }` (or `get_research_document { blocks_help: true }`) first for the catalog: all 22 blocks, when to use each, their fields and a valid example of each, plus a minimal valid document. The blocks, by purpose: **structure** `document_title` (first, once; it names the document), `review_question`, `chapter_heading`, `key_takeaways`; **findings and sources** `finding`, `participant_quote`, `annotated_quote`, `evidence_note`, `source_entry`; **exhibits** `annotated_artifact`, `paired_comparison`, `scenario_strip`, `bar_comparison`, `evidence_table`, `calendar_strip`, `portrait_ad`, `landing_checklist`, `offer_path`, `ad_copy`; **decisions** `recommendation`, `action_table`, `decision_branches`.

The document rules, checked whole on every write: blocks[0] is the one `document_title`; every source id a block cites (`sourceIds`, a quote's `sourceId`) has exactly one `source_entry`, and every `source_entry` is cited or marked `"background": true`; a `recommendation`, `action_table`, `decision_branches` or an `evidence_note` with `kind: "open_question"` closes the document, followed only by evidence notes, source entries and chapter headings (the sources chapter); chapters are unique and never empty; one `review_question` at most, before the first chapter; `measured`, `reported` and `observed` evidence cites a source (`illustrative` values are always printed as Illustrative; `proposed` is a hypothesis); Unknown is `null`, never `0` (a bar comparison only draws measured numbers: put unknowns in an evidence table or note); text is plain (no markdown, no HTML) and citations go in `sourceIds`, never typed as "[S1]"; quotes name an anonymized speaker (contact details in a quote are redacted). Images (`portrait_ad.image`, `ad_copy.creative`, `landing_checklist.screenshot`) are `{ "ref": { "kind": "competitor_ad" | "creative" | "asset", "id": "…" }, "alt": "…" }`: an id from `research_competitor_ads` / `list_competitor_ads`, a Creative library image, or an `asset_id` from `upload_image`, in this workspace; never a URL. A refused write saves nothing and lists every problem (`path`, `rule`, `message`, `expected`): fix them all and send the whole document again.

**The foundation template.** A foundation document created with a title only (yours, or the user's New document in the dashboard) is the block template, status `template`: the five chapters (Product · Market & competitors · Audience & customer voice · Offer · Beliefs & messaging), each part a `placeholder` slot `{ label, prompt, fillWith: [block types], fields?: [{ name, hint? }] }` and one closing open-question note. `get_research_document` lists the slots left under `template.remaining`. Fill a slot with `update_research_section { block_id, blocks, sources? }`: one or more of its `fillWith` blocks from this workspace's saved evidence and research, with the `source_entry` blocks they cite in `sources`. A field's `hint` is example wording, never a finding; ask the user for anything you cannot verify, and turn a slot the evidence cannot fill yet into an `evidence_note` (`missing_evidence`, with a `nextCheck`). Once the parts are filled, replace the closing note with the document's own open questions and decisions. Slots are allowed only while the status is `template` or `draft`; `update_research_document { status: "approved" }` is refused while any is left (the reply lists them). The people who open the document read it; they do not type into it, so the agent fills it.

Older foundation documents (ProseMirror, `##` sections) and research reports keep working as below; `replace_research_document { blocks }` rebuilds an older document from blocks.

#### `get_research_document` `{ document_id, format?, blocks_help? }`

A block document returns `format: "blocks"`, `blocks_document` (its JSON with every block's `id`: the shape `replace_research_document` takes back), its `markdown` projection and `sections` (its chapters); a template also returns `template: { filled, total, remaining: [{ block_id, label, fill_with, prompt, fields }] }`. Any other document: markdown plus its section list; a report also returns its structured `report` and `coverage` (`{ quotes, competitors, evidenceSources, sources, level: 'thin' | 'fair' | 'solid', below, autoDeepened }`), and `blocks_document`: the same report as the block document the dashboard shows, built from `report` when read. It is read-only: `replace_research_document` and `update_research_section` refuse a report (grow it with `deepen_offer_research`; file a source with `save_research_evidence`); keep reading `report` for its data. A supporting file returns its `file_url` and `file_mime` instead. `format: 'html'` returns `html` instead of markdown: a complete, styled, script-free page (a report's is its block page). **If your host has a browser pane (Claude Code, Codex): write it to a local `.html` file and open it there** — that is how the user reads a report comfortably; summarise the executive summary in chat alongside. Hosts without a browser read the markdown.

#### `create_research_document` `{ blocks?, blocks_help?, title?, folder_id?, tags?, brand_id?, file_url?, file_mime?, job_id? }`

`blocks`: a new research document from the block library (above); returns `id`, `sections`, `blocks` (each block's `id` and `type`), any `warnings` (a redacted contact detail) and the dashboard `url`. `markdown` is refused for a new document. Without `blocks`: `file_url` (an asset you uploaded to this workspace) files a supporting file, `job_id` returns a research run's filed report, and a `title` alone creates the block foundation template to fill (above; returns `template` and the slots).

#### `update_research_section` `{ document_id, chapter?, block_id?, operation?, blocks?, sources?, after?, before?, heading?, markdown? }`

Block documents: change one chapter (`chapter`, its heading and every block under it) or one block (`block_id`), `operation` `replace` (default) | `insert` | `remove`. Replace a chapter: `blocks` is its new body (start it with a `chapter_heading` to rename it). Replace a block: `blocks` is the new block (it keeps its id) or several blocks in its place (how a template slot is filled). Any edit may pass `sources`: `source_entry` blocks the new blocks cite, merged by `sourceId` into the sources chapter (created when there is none); a source the edit leaves uncited is removed with it. Insert: a chapter (`blocks` starting with its `chapter_heading`) or one block, `after` / `before` a chapter title or block id (default: before the sources chapter). The whole document is re-validated; a refused edit saves nothing and lists every problem. Older foundation documents: `heading` + `markdown` replace one `##` section's body (case-insensitive; a new heading is appended). Small, versioned, leaves the rest untouched: the preferred edit.

#### `replace_research_document` `{ document_id, blocks?, markdown?, summary? }`

Replace the whole body: `blocks` for a block document (or to rebuild an older one from blocks), `markdown` for an older foundation document. Versioned. Use only when restructuring the document.

#### `update_research_document` `{ document_id, title?, folder_id?, tags?, starred?, status?, agent_context? }`

Metadata only. `folder_id: null` moves it to the library root. Set `status: "approved"` when the user signs the document off; set `agent_context: true` so agents read it as context.

#### `delete_research_document` `{ document_id }`

Deletes the document; linked evidence rows are kept and unlinked. Ask first.

#### `list_research_document_versions` `{ document_id }` · `restore_research_document_version` `{ document_id, version_id }`

Saved versions (newest first, `source` `human|agent|restore`, `summary`, `created_at`) and roll-back. Restoring saves the current text as a version first.

#### `create_research_folder` `{ name, parent_id?, tags?, brand_id? }` · `update_research_folder` `{ folder_id, name?, parent_id?, tags? }` · `delete_research_folder` `{ folder_id }`

Folders nest. Delete only works on an empty folder.

#### `attach_research_evidence` `{ research_id, document_id }`

File an evidence row under a document (`document_id: null` unlinks). The document's Research library section lists it as a source record (E001…).

### Websites

The brand website (docs: Website tier). A fixed roster — Homepage `/`, Services `/services`, About `/about`, Contact `/contact`, one extra page — plus Privacy `/privacy` and Terms `/terms` that don't count. One website per brand. Every page shares one header, footer, navigation and **main website button**; the bake swaps `{{SITE_HEADER}}` and `{{SITE_FOOTER}}` into each page (put them right after `<body>` and right before `</body>`; they're inserted if missing) and `{{SITE_CTA}}` inside the header fragment becomes the button. Websites are deliberately simple: one version per page (no split tests), no ad attribution, at most one `<form>` and only on Contact (or the extra page), no quiz steps. Landing pages stay funnels — on the same domain, at their own slugs; the website owns `/`.

#### `create_website` `{ name, brand_id?, domain_id? }`

Creates the website with an empty roster and a default header / footer built from the brand kit. Refuses a second website on the same brand. Connect a domain here or later with `update_website` — publishing needs one.

#### `get_website` `{ website_id }` · `list_websites` `{}`

The roster (`role`, `status` `not_created | draft | published | changed`, `previewUrl`, `liveUrl`), the layout (header / footer HTML, `navLinks`, `cta`, `theme`, `searchVisible`), domain and publish state. `pagesCreated` of `pageCap`.

#### `create_website_page` `{ website_id, role, html, name? }` · `update_website_page` `{ website_id, role, html, change_summary? }` · `delete_website_page` `{ website_id, role, confirmation_token? }` (two-step)

Pages by role. `html` is the complete document. A page previews at once; on a published website an update waits for `publish_website` (the dashboard shows "Unpublished changes"). The homepage can't be deleted while the site is live.

#### `set_website_layout` `{ website_id, header_html?, footer_html?, nav_links?, theme?, search_visible? }`

The shared appearance. Omitted fields keep their value. `header_html` should contain `{{SITE_CTA}}` where the main button goes; `footer_html` should link `/privacy` and `/terms`. `search_visible: false` adds `noindex` to every page and disallows the domain in robots.txt.

#### `set_website_button` `{ website_id, label, funnel_id | page_id | url }`

The main button: one target. A funnel target links to that funnel's landing page (relative when it shares the domain) and its clicks count as **Funnel clicks** in the website analytics.

#### `publish_website` `{ website_id, confirmation_token? }` · `unpublish_website` `{ website_id, confirmation_token? }`

Both two-step (preview → user yes → token).

Bakes every page live on the domain (homepage + connected domain required) or takes the whole site offline. `robots.txt` and `sitemap.xml` are served per domain automatically.

### Workspace

#### `get_workspace_context` `{}`

The workspace's `granvl.md` memory document: `{ content, updatedAt, empty }`. Call first every session. `empty: true` → run the intake (SKILL.md "START HERE") and save it with `update_workspace_context`. With no workspace at all it answers `{ workspaceId: null, …, empty: true, next }` (no error) — call `create_workspace` first. `list_funnels` does the same (`{ count: 0, funnels: [], next }`).

#### `update_workspace_context` `{ content }`

Whole-file replace of `granvl.md` (≤64 KB). Read, modify, write the complete document back — never a fragment. Workspace-level context only; per-domain brand specifics go through `update_brand_kit`.

### Marketing capabilities

#### `list_capabilities` `{ kind? }`

Returns `{ balance_credits, allowed_regions, default_image_model, video_models_note, models: [{ id, kind, label, region, approx_credits, note }] }` (`default_image_model` only when `kind` is image or omitted; `video_models_note` only when `kind` is video or omitted). Video models are raw-clip models for `generate_video`: their `note` says so and points video ads at `setup_video` — never present them or their prices as video templates. `kind` ∈ image | video | research. Models outside the workspace's allowed regions (default: all, US + EU + SG) are omitted.

#### `generate_image` `{ brief, model?, reference_asset_ids?, use_product_images?, aspect_ratio?, resolution?, funnel_id? }`

Image models: nano-banana-2.1 (default) and gpt-image-2 (when the user asks for ChatGPT's image model). No others. `model` omitted → nano-banana-2.1; the old ids `nano-banana-2` / `nano-banana` resolve to it; any other id is rejected with an error naming the two.

When `reference_asset_ids` is omitted, the brand kit's product images (`update_brand_kit` `product_image_asset_ids`; the funnel's domain kit when `funnel_id` is set, else the active brand's) are attached as references automatically and come back as `product_reference_asset_ids` — the real product is always the reference, never a description of it. `use_product_images: false` opts out.

Generates one image and stores it as a workspace asset. Returns `{ asset_id, url, width, height, model, region, credits_charged, balance_credits, redactions }`. `resolution` ∈ 512 | 1K | 2K | 4K (default 1K). Up to 14 references, all workspace assets. Errors: an image model other than the two, a region the workspace disallows, not enough credits, provider failure (not charged).

#### `generate_video` `{ model, brief, first_frame_asset_id?, reference_asset_ids?, duration_seconds?, aspect_ratio?, resolution?, audio?, funnel_id? }`

**One raw clip only** (a single Seedance / Veo shot from a text / image prompt). NOT the way to make a video ad: for narration, captions, music and a template look use `setup_video`. Call it only when the user explicitly wants one raw clip. Starts an async video job. Returns `{ job_id, status: 'pending', model, region, estimated_seconds, redactions, next }`. `duration_seconds` 4–30 (model-dependent), `resolution` ∈ 480p | 720p | 1080p, `first_frame_asset_id` makes it image-to-video (wins over references).

#### `poll_video_generation` `{ job_id }`

Returns `{ job_id, status: 'pending' | 'completed' | 'failed', model, region, asset_id?, url?, bytes?, credits_charged?, balance_credits?, error? }`. Idempotent; the clip is stored and charged exactly once whoever asks first (poll, webhook or the 5-minute backstop cron). Jobs pending after 2 hours are written off unchanged.

#### `list_video_styles` `{}`

The video templates (styles) for storyboard videos: `{ styles: [{ id, label, summary, image_model, caption_preset }], caption_presets: [{ id, label, summary, mode }] }` — styles `comic-office`, `comic-bright`, `blueprint`, `clay`; caption presets `pill-orange`, `block-caps-yellow`, `karaoke`, `word-by-word`, `hormozi`. Static. For the guided pick (template, voice, music, captions on a card) call `setup_video` instead. Changed 2026-12-05: also `story_styles` (`story-clay`, `story-anime`, `story-sitcom`, the cartoon story looks, each with `music_track_id`, `caption_preset`, `aspect: '9:16'` and `scene_credits`), `story_note` and (2026-12-06) `narrator_options`, the six story narrators `{ voice_id, name, gender, description, model, preview_url }`; not on the setup_video card (SKILL.md "Cartoon story ads").

#### `setup_video` `{ picks?, sample_line?, kind?, brief?, script?, template? }`

**THE entry point for any video request** ("video", "video ad", "video templates"). The guided start. Renders the template picker: four templates, each a bundle of look + narrator + music bed + caption style (`{ templates: [{ id, label, summary, sample_url, palette, caption_preset, voice: { voice_id, model, name }, music_track_id, music_title }], caption_presets, voices (the ElevenLabs narrators — the wizard offers ElevenLabs only), music, usual, picks, sample_line, default_voice_id }`). The user picks a template and taps **Use template**, which walks the short stepper (look → voice → music → captions → review) with that template's voice, music and captions pre-selected to accept or change; Next between steps, Continue on the review step. Only Continue sends: one plain chat message arrives: `Video setup: Clay look, Square size (aspect: 1:1), Brian narrating, Inspiring Piano music, Yellow block caps captions. Ready for the script.` (or `no music`). Map the names back to ids from the setup_video result you already hold (`templates[].id`, `voices[].voice_id` + `model`, `music[].id`, `caption_presets[].id`). Size is chosen on the setup card (1:1 default; 9:16, 4:5); pass it as `aspect`. Parse it, then go straight to the script questions — never re-ask about the look, size or voice — and pass the ids to `create_video_storyboard` (`style_id`, `aspect`, `voice.voice_id` + `voice.model`, `music_track_id`, `caption_preset`). `picks` pre-selects what the user already said in chat (`picks.aspect` for a size they named); `usual` is what the workspace rendered with last time (shown as "your usual", outranks the template default). Call it FIRST for any new video unless the user named a look and a voice themselves. The result's `next` says the card shows the previews; never repeat their URLs as markdown images in chat.

UGC (feat/ugc-simple-flow, 2026-11-27; arguments changed, no new tool): with no `kind` the slideshow card first asks **Slideshow or UGC presenter**, and UGC there sends a chat message asking you to write the script with the user first (nothing is built on the card). `kind: 'ugc'` is the default UGC start: with a ready `script` and a `brief` you write after asking the user who the presenter should be (the presenter fields of `create_ugc_video`: `pronouns, who, person, clothing, movement, motion?, light, background, gesture, ambience, sounds, voice, country?, performance?`; changed 2026-11-27, no longer `create_ugc_presenters`' `place` / `indoors` / `look`) it saves the run and makes the photos at once, exactly as `create_ugc_video` does (below), and returns `{ kind: 'ugc', run_id, status, recipe, title, photos, photo_credits, photo_count, split, estimated_credits, estimated_total_credits, long_video?, ai_disclosure, next }`; the card is then the UGC card: the photos side by side as they are made (usually three, Photo A, Photo B and Photo C; changed 2026-11-27), each with **Use this photo · ~N credits** (it calls `approve_video_stills` with `pick`, `confirm: true` and that photo's cap itself; a `long_video` run first asks the length's own yes and adds `confirm_long: true`), **New photos · ~P credits**, then the video's progress, the backup question if it comes, and the finished video; it reports each step through model context. **One card per run per conversation (2026-11-27):** after this call make no further call for the run (no `poll_video_render`, `review_video_stills` or `list_video_runs`: each opens another card) until the user asks for something; answer "is it done?" from the card's latest note. Without a `script` it makes nothing and returns `{ needs_script: true, message, next }` (write the script with the user first; the card is one line). Without a `brief` it is refused with one sentence telling you to write one. A script past the 60-second ceiling is refused with one sentence saying how much to cut; past 30 seconds it is not refused (`long_video`). UGC presenter templates (2026-11-20; the Ad templates page's Copy prompt names one, only when the user asks): `template` (or `picks.style_id`, which takes the same ids) set to `ugc-driveway-wide`, `ugc-truck`, `ugc-job-site`, `ugc-kitchen`, `ugc-vancouver` or `ugc-mount-pleasant` returns `{ kind: 'ugc', template: { id, name, kind, framing }, template_draft: { brief, script, framing }, ai_disclosure, next }` (a `script` you pass replaces the template's); `next` walks the saved-presenter path through the tools (fit the brief and script to the business, `create_ugc_presenters` with that brief, pick, the far photo for a far framing, `create_ugc_video { presenter_id }`, `render_video`); the card is one line. UGC b-roll templates (2026-12-03; the same arguments, only when the user asks): `template` (or `picks.style_id`) set to `broll-desk-night`, `broll-kitchen-table`, `broll-suburb-street`, `broll-roof-crew` or `broll-desk-day` (2026-12-05; style `propped`, its sample text a list) returns `{ kind: 'ugc', template: { id, name, kind: 'b-roll' }, template_draft: { recipe: 'b-roll', scene, overlay_text }, ai_disclosure, next }` and makes nothing: the scene is set in the United States (set `scene.country` for another market and change only the details that would not fit the offer or country; keep the rest, and a time-lapse or propped template's `style` and camera), `overlay_text` is only the sample's example (write it with the user for their offer, up to 220 characters, never the sample's words), then `create_ugc_video { recipe: 'b-roll', scene, overlay_text }` and `review_video_stills { run_id }` once; a `script` or `brief` passed with it is not used; the card is one line. 2026-12-06, the same way: `interview-lounge`, `handheld-mic-curtain` or `wide-living-room` returns `template_draft` as `create_ugc_video`'s arguments (`recipe` or `aspect: '16:9'`, a tested `brief`, the sample's `script` or yours); `story-clay` returns `{ kind: 'story', template_draft }`, a sample story for `create_video_storyboard`. Never reuse the sample's words; follow `next`. An unknown id is refused with one sentence listing the valid ones; a slideshow style id works in either argument.

#### `create_ugc_presenters` `{ action?: 'candidates' | 'pick' | 'far' | 'list' | 'archive', brief?, presenter_id?, asset_id?, name?, confirm?, preview? }`

UGC presenter videos, the presenter: a generated, fictional person. `candidates` (default) makes three different people from one brief `{ pronouns: 'she' | 'he' | 'they', person, clothing, place, movement, motion?: 'walking' | 'standing' | 'seated', indoors?, ambience, sounds: string[], light?, country?, look?: 'washed' | 'natural' | 'clean', voice, name? }` (`motion`: `walking` by default; `standing` stays in one place with a small step or two; `seated`, 2026-11-20, sits the whole time (in a parked car, at a table), and in a car `place` names the vehicle ("in the driver's seat of a parked car") so the voice sounds like inside a closed car. `country`: plain words, default the United States; set it when the user names a country or market or the script or business points to one, and write the matching accent into `voice`, American by default. `look`, 2026-11-20: the photo style, kept for the presenter's photos and every clip of every video made with them: `washed` (Old phone: grainy, soft and a little washed out; the default, the look every presenter had before), `natural` (Everyday phone: grainy and soft, with natural colour) or `clean` (New phone: grainy and soft, with bright, rich colour); set another only when the user asks, since the setup card asks; a presenter made before it keeps the Old phone look; the result's `presenter.brief.look` says which) with granvl's presenter photo model (a phone-camera look; not one generate_image offers) at 9:16; above the confirmation threshold it returns `needs_confirmation` with `estimated_credits` for the three (ask once, then `confirm: true`). Returns `{ presenter_id, candidates: [{ asset_id, url }], failed, credits_charged, estimated_credits, presenter, ai_disclosure, next }` plus the photos as image blocks (`preview: false` leaves them out). `presenter_id` instead of a brief: three more of the same brief. `pick { presenter_id, asset_id, name? }` (only one of that presenter's own candidates) saves it for the workspace. `far { presenter_id }` makes the waist-up framing as an edit of the chosen photo (made once; a second call returns it free). `list` returns the saved presenters; `archive { presenter_id }` hides one (videos made with it keep working). There is no input for a photo, URL or file of a person; a real or famous person, a lookalike, or a voice described as someone's is refused with one plain sentence; the voice is words, never a sample. Needs a seat that may spend credits.

#### `create_ugc_video` `{ presenter_id? | brief? | scene?, recipe?: 'photo-first' | 'text-only' | 'b-roll' | 'interview' | 'handheld-mic', overlay_text?, eyeline?: 'camera' | 'interviewer', aspect?: '9:16' | '16:9', framing?: 'close' | 'far', script?, caption_style?, title?, run_id?, estimate_only? }`

UGC presenter videos, the video. Without a `script` (changed 2026-11-27: no longer required by the schema) it makes nothing and returns `{ needs_script: true, message, next }`: write the script with the user first (at least 8 words, no sentence over 38, about 30 seconds once spoken, roughly 90 words; longer up to about 60 needs the user's yes for the length at the pick), then call again. With a `presenter_id` (a saved or picked presenter, only when the user asks for one) it saves a run (`run_kind: 'ugc'`, status `draft`) from the presenter, the framing (`far` needs the far photo first), the script and a caption style (`ugc-bold` default, `ugc-clean`, `ugc-boxed`, `karaoke`, `none`). Spends nothing. Returns the run view plus `{ presenter, split: { words, estimated_seconds, clip_count, clips: [{ n, line, words, seconds }] }, estimated_credits, suggested_max_credits, ai_disclosure, next }`: the script is cut at sentence ends into clips (every clip from the same photo, plain jump cuts); `suggested_max_credits` leaves room for one automatic retry of a clip. `estimate_only: true` returns `{ ok, problem: { code, message } | null, words, estimated_seconds, clip_count, clips, estimated_credits, suggested_max_credits }` without saving (no presenter needed). Refused with one plain sentence: too short, a sentence longer than one clip, over the 60-second limit (it says how much to cut), a first-person result or testimonial, an expert pose. With neither `presenter_id` nor `brief` it is refused: write a brief. `run_id` re-saves a draft that was never started. Then `render_video`.

**Photo-first (2026-11-27, the default):** `brief` instead of `presenter_id` (the fields below, the same as text-only) and no `recipe` (or `recipe: 'photo-first'`). From the brief granvl makes start photos of the presenter, usually three, **Photo A**, **Photo B** and **Photo C** (takes on the same description from one prompt; they may look like different people), the user picks one, and every clip starts from the picked photo as its first frame, with the motion, the performance, the sound and the line from the brief. The prompts are granvl's recipe: those fields plus fixed text (an ordinary phone selfie; the phone, its case and the hand holding it never in the picture; nothing written, no logos; phone-microphone sound and pacing; no music) that is not editable. Full clips ask for at most 12 seconds. The same guardrails as text-only. **Since 2026-11-27 (feat/ugc-simple-flow) the call saves the run and makes the photos at once** (usually three; two where the workspace's regions allow only one of the photo models; as `render_video` would: no question, about `photo_credits`, the pool and `max_credits` checked against the whole video, a background slot or the queue) and returns the look check as `review_video_stills` shows it (status `clips`, `photos.status: 'making'`, `photos.count`) plus `{ split, estimated_credits (the full video after the photos), estimated_total_credits, long_video?, next }`. This call has no card: call `review_video_stills` with the `run_id` once, right after; its card shows the photos as they come in and follows the run to the end, so make no further call for it (one card per run per conversation). A script estimated past 30 seconds carries `long_video: { seconds, clips, credits, usual_seconds: 30, message }` and the pick then needs `confirm_long: true`. `estimate_only` with a `brief` adds `photo_credits` (and the clips' capped seconds). In a workspace where neither photo can be made (its regions), a brief with no `recipe` is saved the text-only way as a draft with a `recipe_note` (tell the user, then `render_video`); `recipe: 'photo-first'` is then refused in plain words.

**Wide (16:9), 2026-11-28 (`aspect`; an argument, no new tool):** `aspect: '9:16'` is the default (vertical: Reels, Stories, TikTok, Shorts) and every run before it. `aspect: '16:9'` makes the same photo-first video wide (landscape, for YouTube, a website, a feed that shows wide video), only when the user asks for one: the same flow, cost and card, with wide photos (a sideways phone selfie, the presenter a little left of centre with the place beside them), wide clips from the picked photo (the backup video model too, where the backup question allows it) and a 1280x720 video with captions sized for the wide frame (lower on the frame, smaller than on a vertical one). The run view, the look check and `list_caption_presets` report `aspect: '16:9'`; the card shows the photos one above the other and plays the video wide. The size is fixed for the run (a change is a new run; a presenter change with `approve_video_stills` keeps it). Wide is made from photos only, so each of these is refused in one plain sentence with the way forward, never made vertical instead: `presenter_id` (a saved presenter's photos are vertical: pass a `brief`, or leave out `aspect`), `recipe: 'text-only'` (leave out `recipe`, or `aspect`), and a workspace that cannot make the photos (no text-only fallback for a wide video; make a vertical one, or allow more regions). `estimate_only` with `aspect: '16:9'` returns the same estimate with `aspect`. `setup_video { kind: 'ugc' }` makes vertical videos: for a wide one call this tool with `aspect: '16:9'`, then `review_video_stills` once (it opens the same card).

**B-roll (2026-11-28; `recipe: 'b-roll'`, `scene`, `overlay_text`; arguments, no new tool):** one 10-second vertical (9:16, 1080x1920) clip of ordinary phone footage of a place, with no presenter, no speech, no voice and no captions, and one block of text over it for the whole video in the TikTok look (TikTok Sans bold, white with a black outline, set 24 characters a line, centred a little above the middle of the frame; changed 2026-12-05: text written as a list, one item per line, keeps its lines as written when every line is up to 24 characters, blank lines dropped, 12 lines at most, and any other text is wrapped at 24 characters a line as before). `scene: { what, details: string[], people, country?, light, top, camera, motion, sounds: string[], style?: 'handheld' | 'timelapse' | 'propped' }` (`what`: what the phone films, a phrase after "a frame from a phone video:"; `details`: one to 12 things in view; `people`: a sentence, incidental people small and from behind or the side with their faces not clear, or "There are no people in view."; `top`: what fills the plain top third, where the text sits; `camera` and `motion`: sentences; `sounds`: one to 8 sounds of the place; `style`: `handheld` by default, `timelapse` a phone propped up and left recording, played fast, `propped` (2026-12-05) a phone propped up and left recording at normal, real-time speed, the camera completely fixed, tested on someone working at a desk in a bright room, seen side-on), `overlay_text`: up to 220 characters. The same flow as photo-first: the call saves the run and makes three photos of the scene at once (Photo A, Photo B and Photo C, from three image models, fewer where the workspace's regions allow fewer; `photo_credits`, made without asking, each charged as it lands), returns the look check `{ run_id, status, run_kind: 'ugc', recipe: 'b-roll', aspect: '9:16', photos, scene, overlay_text, seconds: 10, editable_fields: [], photo_credits, photo_count, remaining_credits, remaining_parts: 'the clip and the render', estimated_credits, estimated_total_credits, suggested_max_credits, fallback, ai_disclosure, next }`; then `review_video_stills` once (the same UGC card, in scene words); the pick (`approve_video_stills { approve: true, pick, confirm: true, max_credits }`) is the one cost question for the clip and the render (no room for a retry is added: a clip that is made is never made again on its own). The clip is made from the picked photo with the place's own sound only (no music: a trending sound is added in TikTok by the advertiser), then rendered with the text. A clip refused or failed is tried again from the same photo, three tries in all, never charged; an outage pauses and resumes as for any UGC run; there is no backup question. Refused in one sentence each with the way forward: `aspect: '16:9'`, `presenter_id`, `brief` or `framing`, a `script`, a `caption_style`, `recipe: 'text-only'` or `'photo-first'` with a scene, a missing `scene` or `overlay_text`, a scene field past its cap, a scene with a real or famous person, people looking at or talking to the camera, selfies or close-ups, or anything readable or branded (words in quotes, a sign that says something, logos, brand names, plates), text with emoji, a word longer than a line, a list of more than 12 lines, or a first-person result or testimonial, and a workspace that cannot make the photos. The scene and the text are fixed once saved (`approve_video_stills` with `brief` or `script` is refused; `approve: false`, then `render_video`, makes new photos of the same scene; a change is a new b-roll video). `render_video { redo_clip: 1 }` on a finished run makes the clip again from the same photo; `caption_preset` and `list_caption_presets` are refused (no captions). The run view reports `ugc.recipe: 'b-roll'`, `ugc.b_roll: { overlay_text, style, seconds }`, `ugc.ai_presenter: false` and its own `disclosure`; the stored creative is marked `ai_generated: true`. `estimate_only` returns `{ recipe: 'b-roll', estimated_seconds: 10, clip_count: 1, photo_credits, photo_count, estimated_credits, estimated_total_credits, suggested_max_credits }`.

**Interview (2026-12-05; `recipe: 'interview'`, `eyeline`; arguments, no new tool, only when the user asks for an interview look):** a made-up, ordinary guest seated in an armchair in a professionally filmed sit-down interview: a locked-off studio camera, a soft background (by default a dim, tasteful lounge with warm bulbs glowing out of focus), a small plain matte black clip-on microphone at the upper chest that is always in view and never touched, a clean, close voice, and boxed captions (`caption_style` defaults to `'ugc-boxed'`, white on a black box, one short line at a time; any UGC caption style may be named). Vertical (9:16) only. `brief: { pronouns, who, person, clothing, voice, set?, eyeline? }` (`who`: age and gender in a few words, "A man in his early fifties"; `person`: how they look, noun phrases that follow "with"; `clothing`: plain words, the microphone clips to the first garment named; `voice`: in words, with the accent; `set`: the room in a short phrase, nothing readable or branded and no real or famous place, left out for the lounge; `eyeline`: `'camera'`, the default, looks into the lens with the body still turned, or `'interviewer'`, just past the lens at someone beside the camera). The top-level `eyeline` sets the same and may not disagree with the brief's. The pose is fixed and not editable: seated back, the body turned about 30 degrees from the camera in a three-quarter view, the hands low. The selfie brief's other fields (`movement`, `motion`, `light`, `background`, `gesture`, `ambience`, `sounds`, `performance`, `country`) are left out, never refused, and `brief_note` says which. The flow, the cost and the card are photo-first's: the call saves the run and makes the photos of the guest at once (usually three, Photo A, Photo B and Photo C; about `photo_credits`, made without asking: tell the user, and that the guest is generated), and returns the look check (`recipe: 'interview'`) plus `{ split, estimated_credits, estimated_total_credits, brief_note?, next }`; then `review_video_stills { run_id }` once. The pick on the card is the one cost question; every clip starts from the picked photo (a video of several clips uses that one photo for each), and the backup question is the same. The guardrails are photo-first's, and the guest is never a professional: a profession or credential word ("licensed", "doctor", "advisor") or its clothes (a lab coat, scrubs, a name badge, a lanyard), or a first-person result, anywhere in the brief is refused in one sentence; the script's own refusals (expert poses, testimonials) apply unchanged. Refused in one sentence each with the way forward: `presenter_id`, `aspect: '16:9'`, `framing: 'far'`, an `eyeline` that disagrees with `brief.eyeline`, a missing `brief`, and a workspace that cannot make the photos (there is no text-only way). `eyeline` or `brief.set` with any other recipe is refused (they belong to an interview). `estimate_only` with `recipe: 'interview'` and a brief returns the photo-first estimate with `recipe: 'interview'`. `setup_video` does not make interview videos: call this tool, then `review_video_stills` once.

**Handheld mic (2026-12-05; `recipe: 'handheld-mic'`; a new argument value, no new tool, only when the user asks for a handheld mic or laid-back mic look):** a made-up, ordinary speaker lounging back in a low chair, completely at ease, one ankle across the other knee, the body turned slightly away from the camera, holding a news reporter's handheld microphone (a slim black handle topped with a chunky off-white foam cube, blank: no logo, letters or markings) loosely at chest height, a few inches below the chin, the other hand resting empty, and talking to the camera in front of a plain black fabric curtain; a close, warm voice from that mic, and karaoke captions (`caption_style` defaults to `'karaoke'`: white words in sentence case with a thin black outline in the lower middle, each word lighting up as it is said; the closest UGC style to plain outlined captions; any UGC caption style may be named). Vertical (9:16) only, one framing (from the knees up). `brief: { pronouns, who, person, clothing, voice, set? }` (`who`, `person`, `clothing` and `voice` as the interview's; `set`: what is behind the chair in a short phrase, nothing readable or branded and no real or famous place, left out for the black curtain). No `eyeline`: the speaker always looks into the camera, and an `eyeline` (top-level or in the brief, any value) is refused in one sentence. They hold the microphone and nothing else: a brief that puts something in their hands (holding, carrying or gripping anything, "in her hand") is refused in one sentence, so the product is never held. The selfie brief's other fields are left out as for the interview (never refused; `brief_note` says which). The flow, the cost and the card are the interview's: the call saves the run and makes the photos of the speaker at once (about `photo_credits`, made without asking: tell the user, and that the speaker is generated), and returns the look check (`recipe: 'handheld-mic'`, `style_label: 'UGC handheld mic'`) plus `{ split, estimated_credits, estimated_total_credits, brief_note?, next }`; then `review_video_stills { run_id }` once. The guardrails are the interview's (never a professional, no first-person result, the script's own refusals). Refused in one sentence each with the way forward: `presenter_id`, `aspect: '16:9'`, `framing: 'far'`, an `eyeline`, a missing `brief`, and a workspace that cannot make the photos (there is no text-only way). `estimate_only` with `recipe: 'handheld-mic'` and a brief returns the photo-first estimate with `recipe: 'handheld-mic'`. `setup_video` does not make handheld mic videos: call this tool, then `review_video_stills` once.

**Text-only (2026-11-26; `recipe: 'text-only'`, only when the user asks for it):** `brief` instead of `presenter_id`: `{ pronouns, who, person, clothing, movement, motion?: 'walking' | 'standing' | 'seated', light, background: string[], gesture, ambience, sounds: string[], voice, country?, performance?: { start?, moments?: [{ words, action }], end? }, name? }` (`who`: age and gender in a few words, "A man of forty-five"; `person`: how they look with three or four ordinary flaws, a list that follows "He has"; `movement`: what they do and where, after "while"; `background`: four or five things, one alive or moving; `gesture`: one small free-hand gesture as a sentence; `performance.moments` tie an action to words of the script and a clip keeps the ones its line says). The prompt is granvl's nine-block recipe: those fields plus fixed text (real skin, an unpolished phone look, phone-microphone sound and pacing, no music, captions or logos, plain unbranded clothing) that is not editable. The same guardrails (no real or famous person, the setting in the presenter's own pronouns, `who` agreeing with them; the script's own refusals). Returns the run view (`ugc.recipe: 'text'`, `ugc.preview: { status: 'none' | 'making' | 'ready' | 'approved', line, url, credits_each, made, credits_spent }`) plus `{ brief, preview_line, preview_credits, split, estimated_credits (the full video after the preview, every clip on the first route), estimated_total_credits, suggested_max_credits, ai_disclosure, next }`. `estimate_only` with a `brief` adds `preview_line` and `preview_credits`. Then `render_video` makes the 4 s preview without asking (`look_check_credits`), the run waits in `review`, `review_video_stills` shows it and `approve_video_stills` approves it (the one cost question) or remakes it with `brief` / `script` changes.

#### `review_video_stills` `{ run_id }` · `approve_video_stills` `{ run_id, approve, pick?: 'A' | 'B' | 'C', backup?, confirm_long?, style_id?, brief?, script?, confirm?, max_credits?, voice_id? }`

**Cartoon story runs (2026-12-06):** paused with every frame drawn; adds `story: true`, `board`, `approve_pays_for: { frames, animation, voice, render }`, `narrator`, `narrator_picked` and `narrator_options`. The card is the storyboard and the narrator pick: a Change per scene (a chat message for `update_video_beat`), the six with samples, and Approve, which sends `voice_id` with the verdict (one call). Without a pick approve returns `needs_narrator`, nothing charged. A look switch (story looks only) redraws the board and asks first.

**UGC photo-first runs (2026-11-27):** the look check is the photos, Photo A, Photo B and Photo C (Photo C added the same day; since 2026-11-28 Photo B and Photo C are two takes from one image model, each from its own seed), lettered by position, so a workspace whose regions allow only one of the two photo models gets two photos from it, Photo A and Photo B; runs stored with two photos, or with a Photo C from the image model used on 2026-11-27, review, pick and render as before. `review_video_stills` returns `{ run_id, status, run_kind: 'ugc', recipe: 'photo-first', photos: { status, count, photos: [{ photo: 'A' | 'B' | 'C', label, url, asset_id, suggested_max_credits }], picked, credits_each, made, credits_spent }, brief, script, clips, editable_fields, credits_charged, photo_credits, photo_count, remaining_credits, remaining_parts, estimated_total_credits, suggested_max_credits, long_video?, backup_question?, fallback, ai_disclosure, note, next }` (fewer photos when one could not be made; a failed photo is never charged; every photo is picked with the same cap). Call it once, after `create_ugc_video` or in a new conversation; never for a run whose card already shows in this conversation (one card per run per conversation). On MCP Apps hosts the card (the same UGC card `setup_video` shows) follows the run while the photos are made, then shows them side by side, each with **Use this photo · ~N credits** (it calls `approve_video_stills { approve: true, pick, confirm: true, max_credits: that photo's cap }` itself, `'C'` included even where the agent's tool list is older) and **New photos · ~P credits** (with nothing typed it makes new photos of the same presenter itself; typed words arrive as a chat message: turn them into only the brief fields they change, and the card shows the new photos itself), then the progress and the finished video. `approve_video_stills { approve: true, pick }` asks once for the full video (`needs_confirmation` with `pick`, `estimated_credits`, `suggested_max_credits`; with one photo `pick` may be left out; with more it is required), then every clip is made from the picked photo in the background. **Longer than 30 seconds (changed 2026-11-27):** when the look check carries `long_video`, the pick needs `confirm_long: true`, the user's yes to that length, beside `confirm` and `max_credits`; without it the call returns `needs_confirmation` with `long_video`, `confirm_long_required: true` and a `message` that starts with the one sentence (the length, the clips, the credits), and nothing is made. `approve: false` with `brief` and / or `script` makes new photos, charged as a set each time (`message`), any number of times; a change the photos would not show (the script, the voice, the sounds, the delivery) is saved with nothing made or charged (`photos_unchanged: true`). `approve: false` alone puts the run back in draft; `render_video` then makes new photos of the same brief. Photos that could not be made (two tries each, never charged): `render_video` tries again, or `approve: false` with a `brief` change. **The backup question (changed 2026-11-27):** a clip the first video model could not make in three tries is never moved to the backup video model on its own. When the backup may make it (the picked photo was made by Photo B's model, which since 2026-11-28 makes Photo C too, read from the model recorded with it and never from its letter; granvl has the backup switched on, and the workspace's regions allow it), the run waits in `review` (nothing held or charged) with `backup_question: { clips: [{ n, line }], credits (what a yes adds), estimated_credits, suggested_max_credits, lower_resolution: true, clips_kept, message }`; the card asks with **Use the backup model · ~N credits** and **Finish without it** (**Stop here** when no clip was made). `approve_video_stills { approve: true, backup: true, confirm: true, max_credits }` makes those clips on the backup route from the same photo, with their own three tries (`needs_confirmation` without `confirm` when it costs more than 20 credits); `{ approve: false, backup: false }` drops them as before and the video is finished from the others (or fails plainly when none was made). `render_video` on a run waiting for the answer is refused with the question; a `backup` answer on a run that is not waiting is refused plainly. Not eligible: no question, the clip is left out as before.

**UGC interview runs (2026-12-05):** review, pick, change and render exactly as photo-first runs, with `recipe: 'interview'`, photos of the guest, and `editable_fields` `who, person, clothing, voice, pronouns, set, eyeline`. `approve_video_stills { approve: false, brief: { … } }` takes only those (the selfie fields are left out); `set: null` goes back to the lounge (an empty string counts as left out, like every optional argument). The pose, the microphone, the camera and the light are the recipe's and not editable.

**UGC handheld mic runs (2026-12-05):** review, pick, change and render exactly as interview runs, with `recipe: 'handheld-mic'`, photos of the speaker, and `editable_fields` `who, person, clothing, voice, pronouns, set` (no `eyeline`: one in a change is refused). `approve_video_stills { approve: false, brief: { … } }` takes only those, as for the interview; `set: null` goes back to the black curtain.

**UGC text-only runs (2026-11-26):** the look check is the 4-second preview. `review_video_stills` returns `{ run_id, status, run_kind: 'ugc', recipe: 'text', preview: { status, line, url, asset_id, credits_each, made, credits_spent }, brief, script, clips, editable_fields, credits_charged, preview_credits, remaining_credits, remaining_parts, estimated_total_credits, suggested_max_credits, fallback, ai_disclosure, note, next }`; on MCP Apps hosts the look-check card plays the preview with its line, the cost, **Approve · ~N credits** (it calls `approve_video_stills` itself, with `confirm: true` and the suggested cap) and a box to type a change, which arrives as a chat message: turn the words into only the brief fields they change. `approve_video_stills { approve: true }` asks once for the full video (`needs_confirmation` with `estimated_credits`, `suggested_max_credits`: room for one clip made again or another way), then the run is made in the background. `approve: false` with `brief` (only the fields to change; lists replace whole, `performance` merges by field) and / or `script` makes a new preview, charged as a preview each time (`message`, `preview_credits`), any number of times; a change the preview would not show (a later sentence of the script) is saved with nothing made or charged (`preview_unchanged: true`). The fixed recipe text is not editable. `approve: false` alone puts the run back in draft. A failed preview (refused or not made twice, never charged): `render_video` tries again, or `approve: false` with a `brief` change.

The look check, and the one cost confirmation of a video run (render_video draws the first stills without asking). **Every run** pauses in status `review` after its first three stills (poll_video_render returns `status: 'review'` and says so; a run with no more than three beats pauses once with all its stills drawn; nothing more is charged while it waits). Call `review_video_stills` to show them: `{ run_id, status, title, style_id, style_label, aspect, stills: [{ beat_id, line, url }], beats_total, credits_charged, remaining_credits, remaining_parts, estimated_total_credits, suggested_max_credits, max_credits?, switch_credits, templates: [{ id, label, summary, sample_url, look_check_credits }] }`, rendered with **Approve · ~N credits** (N = `remaining_credits`: the remaining stills, motion, voice and render) and **Change the look** (each look shows `look_check_credits`, what redrawing its first stills costs; its button reads **Switch · ~N credits**). The button text is the confirmation: where the host lets the card call tools, the card calls `approve_video_stills { approve: true, confirm: true, max_credits: suggested_max_credits }` (or `{ approve: false, style_id, confirm: true }`) itself, shows the run's progress while it is open (redrawing itself when a switched look pauses for review again) and tells you through model context: "Stills approved for run … (about N more credits approved, max_credits M); the video is being made in the background — …" (or "… it is queued behind N other videos and starts on its own …"), "Stills switched to '…' for run … (about N credits to redraw the first stills)", then "Video run … completed: creative …", "… failed: …" or "Video run … is paused, not failed: …" (a rate limit; see render_video). A run that is not in `review` (failed, paused, already approved) shows no Approve: a failed one shows its error and **Retry render**, a paused one its pause and **Try again** (chat messages for render_video). Don't repeat the call; there is no need to poll alongside the card (it is safe: one advance per run runs at a time). Otherwise the verdict arrives as a chat message naming the call to make ("Approve the look for video run … (approve_video_stills approve: true, confirm: true, max_credits: M — about N more credits). The video is then made in the background; no need to keep polling." or "Switch video run … to the \"Clay\" look (approve_video_stills approve: false, style_id clay, confirm: true …)…"); make that call. Semantics: `approve: true` continues — without `confirm: true` it returns `{ needs_confirmation, estimated_credits (the remaining cost), estimated_total_credits, suggested_max_credits, message }` above the 20-credit line; with it the run is handed to the server and the call answers at once: the remaining stills (three at a time), motion, voice and render are made in the background whether or not the chat stays open (status `stills`, `next` says so — tell the user it takes a few minutes and that they can close the chat; don't poll). Up to 3 runs per workspace are made at a time; a 4th answers `status: 'queued'` with `queued_behind` (how many are ahead) and starts on its own when one finishes; `approve: false, style_id` switches the look and redraws only the first stills without asking (bounded like the first look check, ≤ ~30 credits, returned as `look_check_credits`; the card's **Switch · ~N credits** tap is the confirmation; the check pauses again); `approve: false` alone returns the run to draft. `max_credits` sets the whole-run cap here, as on render_video; an approval whose remaining cost no longer fits the cap is refused with the run still in review. (A switched look's redraw is sent to the server too, but it is still the look check: it needs no slot, is never queued, and stops in `review`.)

#### `create_video_storyboard` `{ title, style_id, aspect?, characters?, character_asset_ids?, music_track_id?, music_volume?, beats: [{ id, line, visual, emphasis?, overlay?, pause?, motion?, action? }], cta: { line, button? }, voice?, caption_preset?, motion_model? }`

Saves a storyboard for a "faceless explainer" ad (one AI still per spoken beat, slow push-in, word-timed captions with a highlighted keyword, stat cards, end card). Returns `{ run_id, status: 'draft', beats, estimated_seconds, estimated_credits, suggested_max_credits, look_check, still_prompts: [{ beat_id, prompt, aspect, supplied }], next }`. Quote `estimated_credits` (stills + a 1-credit critic review each, motion clips at the full clip price, voice, render); pass `suggested_max_credits` (ceil(estimate × 1.15)) as `max_credits` on render_video. Nothing is generated. Beats take `still_asset_id` (a workspace image asset) to use a host-rendered still instead of generating one — no image credits; the critic reviews it and reports, never redraws. Rules: 4–24 beats, ≤30 spoken words per beat, <220 words total; `emphasis` phrases must appear in their `line`; `visual` is subject + action + setting only (the style adds the look; no text in images); numbers go in `overlay` so they render sharp. `aspect` ∈ 1:1 (default) | 9:16 | 4:5 — the size picked on the setup card. `pause` (0–2s) adds silence after a line (a voice break tag). `motion: 'animate'` makes that beat a 5s image-to-video clip from its still (video credits; falls back to the still if the provider refuses) — use on 1–3 hero beats. `caption_preset` overrides the style's default treatment; `motion_model` picks the video model for animated beats (default `seedance-2.5`).

**Cartoon story looks (2026-12-05):** 9:16 only (the default); every beat animated unless `motion: 'still'`; `action` is what moves in its 5-second clip (`visual` when left out); a `line` over 13 words is refused naming the beat. Adds `board: [{ scene, beat_id, line, picture, moves }]` and `estimate_split: { frames, animation, voice, render }`: show the board and get a yes before `render_video`. No narrator is asked here (2026-12-06): it is picked on the drawn board; a `voice.voice_id` given must be one of the six.

#### `render_video` `{ run_id, confirm?, max_credits?, caption_preset?, skip_look_check?, redo_clip?, music_track_id?, music_volume?, voice_id?, voice_model? }`

**UGC photo-first runs** (`ugc.recipe: 'photo-first'`, 2026-11-27; interview runs, `ugc.recipe: 'interview'`, and handheld mic runs, `ugc.recipe: 'handheld-mic'`, the same since 2026-12-05): the default start (`setup_video { kind: 'ugc' }`, `create_ugc_video` with a `brief`) already makes the photos; on a draft, or after photos that failed, this call makes them without asking (`look_check_credits`, `estimated_remaining_credits`, `suggested_max_credits`; the pool must cover the whole video), made in the background; the run then waits in `review` (calling this on it says to pick a photo first). After `approve_video_stills` with the pick, every clip starts from the picked photo. A clip that fails for a reason counted against it (refused, failed, a line turned down) is made again from the same photo on the first model, at most three failed tries, never charged; it never moves to the backup video model on its own: where that is allowed the run asks first (`ugc.backup_question`, see `approve_video_stills`), and this call is refused until the user answers. An outage still pauses as below. **UGC text-only runs** (`ugc.recipe: 'text'`, 2026-11-26): the first call makes the 4-second preview without asking (`look_check_credits`, `estimated_remaining_credits`, `suggested_max_credits`; the pool must cover the whole video), made in the background; the run then waits in `review` (calling this on it says to approve it first). After `approve_video_stills` the server takes a still of the preview (every clip's first frame, so it is the same person), then makes the clips. A clip that fails for a reason counted against it (refused, failed, a line turned down) is made again another way: from the text alone, then (where granvl has it on) another way that keeps the person by passing the preview along; at most three failed tries, never charged; an outage still pauses as below. A clip made a way that may show a different person is named in `ugc.different_person`. **UGC runs** from a picked presenter (`run_kind: 'ugc'`): no look check. The first call returns `needs_confirmation` with the whole cost (`estimated_credits`, `clips`, `estimated_seconds`, `suggested_max_credits`, `ai_disclosure`); with `confirm: true` the server makes it in the background (`clips` → `captions` → `rendering`; up to 3 per workspace, then `queued`). Each clip is checked against its line; one refused, missing a sentence, or with a number or the last line said differently is made again once automatically, and a clip that still does not work is left out (`ugc.dropped` says which, plainly; failed generations are never charged; a retry that would cross `max_credits` is skipped). On a finished UGC run `redo_clip: n` makes clip n again (asks for that clip's cost and the render) and `caption_preset` with a UGC style re-renders from the same clips (the render only). Calling it on a failed UGC run tries again, keeping the clips that worked. When the video service itself fails (an outage, not this clip), the clip keeps its retry and the run is **paused, not failed**: `paused: { message, retry: 'soon', outage: true }`, every clip made kept, nothing charged for the failed attempts; it tries again on its own on a growing wait (2, 5, 10, then every 15 minutes, for up to about 90 minutes) and `render_video` on it tries again now. Past that it fails with an error that names the service: tell the user to try again later, never to make a new presenter. A bare failure while the service is making other clips (2026-11-22: this run made one in the same pass, or any UGC clip on the platform in the last ten minutes) is that line being turned down, not an outage: it is tried again about a minute and a half later, three times in all (never using the clip's one retry, never charged), then left out with "Clip n: The video service would not make this line after three tries, although it was making other videos…" in `ugc.dropped` and `ugc.declined: true`; a run left with no clips fails with that sentence as its error. The run is never paused for it. Offer to try again first (calling this on the failed run, or `redo_clip` on a finished one), then a reworded line in a new run with the same presenter; don't say the service is down. With no evidence either way it is still an outage. Slideshow runs:

Generates the run: stills (image credits, one per beat, plus the critic), motion clips, the voiceover with word timestamps (voice credits), then the render (render credits). It pauses for the look check after the first stills; the cost is confirmed once, at approve_video_stills. So with the look check on (every run, unless `skip_look_check`), this call never returns `needs_confirmation`: it draws the first three stills without asking (bounded: 3 × the dearest image model plus the critic, about 30 credits with gpt-image-2) and returns the run view in `review` with `look_check_credits` (mention it if useful; no need to ask), `estimated_remaining_credits`, `estimated_total_credits` and `suggested_max_credits`. `skip_look_check: true` (only for a re-render of a look the user already approved; update_video_beat and same-look variants keep the approval themselves) confirms everything that is left in one step instead: above the 20-credit line it returns `{ needs_confirmation, run_id, estimated_credits, estimated_total_credits, suggested_max_credits, look_check, message }` — ask, then call again with `confirm: true` and `max_credits: suggested_max_credits`. The balance must cover the whole run before the first still is drawn. Every still passes a vision critic (text, deformed anatomy, missing subject, wrong character) and is redrawn up to twice with the critique folded into the prompt. `max_credits` is a hard cap on the whole run: pass `suggested_max_credits`, not the bare estimate; a run whose whole estimate is over it is refused up front, and a step that would cross it fails the run with finished work kept (raise it and call again to resume; it also updates while the run waits in review). Re-calling a `failed` run resumes with the finished stills. **Background runs (2026-11-06):** once the look is approved the run belongs to the server — the remaining stills (three at a time), motion, voice and render are made by server-side steps whether or not the chat stays open, so with an approved look (`skip_look_check`, a beat edit, a same-look variant) this call answers at once with `status: 'stills'` and a `next` that says so: tell the user it takes a few minutes and that they can close the chat; don't poll. Up to 3 videos per workspace are made at a time; a 4th answers `status: 'queued'` with `queued_behind` and starts on its own (render_video on a queued run just reports its place). The spend guard's burst and daily-count limits are checked here and at approve_video_stills, once each for the whole remaining estimate, not on every still and voice line. A run that still hits a rate limit mid-way (the daily credit ceiling, a provider's 429) is **paused, not failed**: its status stays, the view carries `paused: { message, retry: 'soon' | 'later' }` and `next` says what happens — `render_video` resumes it at once (it takes a background slot again, or queues when the workspace is full), with every finished still and voice clip kept and not charged again. A `retry: 'soon'` pause also resumes on its own once two minutes have passed; a daily one (`'later'`) waits for render_video. A run that needed more server steps than expected (a safety cap) is paused the same way with "needed more background steps than expected" — render_video continues it. Tell the user it is paused; don't start a new run. Every charged step writes a row to the activity log ("Video run "…": 3 stills drawn, 3/9 done (18 credits incl. 3 critic)", "…: motion clip for beat b5 (128 credits)", "…: narration, 9 lines (19 credits)", "…: rendered, 38s (29 credits; 102 in all)", "…: look check approved (~84 credits to go)").

**Cartoon story runs (2026-12-05):** the look check is every frame and asks first (`needs_confirmation` with `look_check_credits`); the run then waits in `review` with no clip, voice line or render charged. The frames need no narrator (2026-12-06); `voice_id` here saves a pick (`skip_look_check` on an unpicked story returns `needs_narrator`). **Music and voice after the fact (slideshow runs):** `music_track_id` (or `'none'`) / `music_volume` re-render the same run for the render only; `voice_id` / `voice_model` add the voice lines (a story: its six narrators); stills and clips are kept. The result has `reused` and `charged_for`; on a run in `review` the change is saved for after the approval.

#### `poll_video_render` `{ run_id }`

A UGC run (`run_kind: 'ugc'`) is always the server's, so this is always a read: statuses `clips` and `captions` before `rendering`, and a `ugc` block `{ clips_total, clips_started, clips_done, clips_retried, clips_dropped, dropped?, declined?, clip_list? (finished), caption_style, photos? (photo-first), long_video? (photo-first before the pick, over 30 s), backup_question? (photo-first, waiting in `review` for the answer: ask in its `message`'s words, then `approve_video_stills` with `backup`; the card asks with both answers too), ai_presenter, disclosure }`; it plays on the creative card like any finished run. A photo-first run that is not finished shows on the creative card as the one UGC card (changed 2026-11-27): the photos and their **Use this photo** buttons, the progress, the backup question, never a button sending the user to another card. **One card per run per conversation:** never call this for a UGC run whose card already shows in this conversation (`setup_video`, `review_video_stills` or an earlier call opened it; that card follows the run and tells you each step in model context); in a new conversation one call opens its card. Every status tool opens a card (`poll_video_render`, `review_video_stills`, `list_video_runs`: the card belongs to the tool, so no argument stops it). `paused.outage: true` means the video service is down: the run finishes on its own when it is back (see render_video), and the card reads "Waiting for the video service". `ugc.declined: true` (2026-11-22) means the service would not make a line after three tries while it was working: the card reads "This line was not made" with **Try again** and **Reword the line**; offer to try again first, then a reworded line in a new run. Slideshow runs: before the look check each call performs the next slice (the first three stills): poll every ~20s; on `review` stop polling and call `review_video_stills` (the rest of the cost is confirmed there). **After the approval the server drives the run and this call is a read** (2026-11-06): it returns the run's progress and never does the work (it may only re-send a lost server step), so there is no need to keep polling — call it when the user comes back or asks. Returns `{ run_id, status: 'draft' | 'stills' | 'review' | 'queued' | 'motion' | 'voice' | 'rendering' | 'completed' | 'failed', title, style, aspect, beats, stills_done, stills_redrawn, motion_done, motion_fallback, voice_ready, look_check: 'required' | 'approved', estimated_seconds, credits_charged, max_credits?, output_url?, creative_id?, output_seconds?, error?, paused?, queued_behind?, next }`. `queued`: the workspace already has 3 videos in the making; `queued_behind` says how many are ahead, and it starts on its own. With `paused` the run hit a rate limit and is not failed: follow `next` (a short limit resumes on its own after two minutes; render_video resumes it now). A paused or queued run needs no polling at all, and each call renders another card. On `completed` the mp4 is in the creative bucket as `creative_id` — attach it with `attach_creatives_to_campaign` or `add_creatives_to_testing_flow`. The view also carries `style_label` (the look's name) and `motion_beats` (how many beats animate). One advance runs per run at a time (a Redis lock): a call that finds the run busy — the video card or the look-check card polling it — returns its current state without doing work, so overlapping polls never draw or charge a still twice. On MCP Apps hosts the result renders on the creative card (`ui://granvl/creative-review`, `source: 'storyboard'`): stills / motion / narration counts while it works, checking `poll_video_render` itself every 20s before the approval and every 30s after it (where it says the video is being made in the background and the chat can be closed), slower the longer it runs, never while it cannot be seen, and an older card for the same run stops once a newer one checks it; "Queued" with how many are ahead on a queued run; “Waiting for the look check” on `review` (no polling); the error and **Retry render** on `failed`; “Paused”, the pause and **Try again** on a paused run (polling once a minute while the pause is short, every few minutes while the video service is down); on `completed` a player sized to the aspect with **Download**, **Use as ad creative**, **Make a variant** (create_video_variant) and **Change a beat** (update_video_beat), the last three as chat messages. Don't paste the mp4 URL in chat as a markdown image or link — say it's ready and name the creative id (the `next` hint says so).

#### `list_voices` `{ provider?, gender?, accent? }`

Narrator voices. `provider: 'elevenlabs'` (default) returns a curated eight — four male, four female — plus the workspace's own, for `voice.model` `eleven-v4`; `provider: 'fishaudio'` returns public Fish Audio voices for `fish-drama-3` (directable, preview) / `fish-s2.1-pro`. Each voice carries `provider` and the `model` to pass with it. Bracketed cues inside a beat's `line` ("[warmly]", "[sighs]", "[break]") direct the read on v4 and Fish and are never captioned. Shape: `{ voices: [{ voice_id, name, gender, accent, age, use_case, description, preview_url, source: 'default' | 'workspace' }], default_voice_id }`. Renders as a picker with play buttons on MCP Apps hosts; the user's tap arrives as a chat message naming the voice_id. Pass it as `voice.voice_id` on `create_video_storyboard` or `voice_id` on `create_video_variant`, and save the pick to granvl.md. Not for a cartoon story: its six are picked on its board.

#### `list_music_tracks` `{ mood? }`

Background beds: `{ tracks: [{ id, title, mood, summary, bpm, seconds, preview_url }], mood, note }` — always the whole library; `mood` only preselects the picker's chip. Previews are 20-second excerpts streamed from granvl; the full track is only ever mixed into a rendered video and is never downloadable. Pass the id as `music_track_id` (optional `music_volume` 0.05–0.4, default 0.18); the bed ducks under every voice clip and fades out on the end card.

#### `list_caption_presets` `{ run_id?, sample_line?, style_id? }`

The five caption styles: `{ presets: [{ id, label, summary, mode: 'chunk' | 'karaoke' | 'word', max_words, font, size, color, highlight, transform, stroke, position }], sample: { line, emphasis, still_url, aspect, style_id, style_label, palette }, current, run_id }`. With a UGC run's `run_id` it returns the UGC styles instead (`ugc-bold`, `ugc-clean`, `ugc-boxed`, `karaoke`, `none`; `run_kind: 'ugc'`), previewed over the presenter's photo; pass the pick as `caption_preset` on `render_video`. Renders as a picker that animates every style over the sample line (with `run_id`: that video's first line and still) so the user watches each one before choosing; the tap arrives as a chat message naming the `caption_preset` id. Pass it as `caption_preset` on `render_video` (works on a draft or a finished run — a finished one goes back to draft and re-renders with every still and voice clip reused, render credits only), or on `create_video_storyboard` / `create_video_variant`. Call it after the storyboard is saved, before `render_video`, unless the user already named a style.

#### `update_video_beat` `{ run_id, beat_id, line?, visual?, emphasis?, overlay?, pause?, motion?, action?, still_asset_id? }`

Edits one beat of a run that is not generating and puts the run back in `draft`. Only what changed is redone on the next `render_video`: a new `visual` redraws that still (and its motion clip), a new `line` re-voices that beat, the rest only re-renders. Returns the run view plus `{ beat_id, will_redraw_still, will_revoice, estimated_credits, suggested_max_credits }` (the cap counts what the run already charged). A run whose look the user approved keeps the approval, so the re-render has no look-check pause. The previous mp4 stays in the creative bucket. A cartoon story in `review` (2026-12-05) stays there: a new `visual` redraws only that frame (`look_check_credits`), a new `line` or `action` costs nothing yet.

#### `create_video_variant` `{ run_id, title?, style_id?, caption_preset?, cta?, voice_id?, music_track_id?, music_volume?, beats?: [{ id, …beat fields }] }`

A sibling run from an existing one. Beats are matched by id and merged; everything left out is inherited. Any beat whose still / voice / motion comes out identical (same model, prompt, references, line, voice) is reused from the source run — or any other run in the workspace — by content hash and never charged again. Returns the new draft run view plus `{ source_run_id, reusable_stills, reusable_voices, reusable_clips? (cartoon story), estimated_credits, suggested_max_credits }`. Same style as an approved source: `look_check: 'approved'`, no pause; a new `style_id` gets its own look check. On a cartoon story `voice_id` is one of the six. Three hooks on one body: three variants each changing beat `b1`, then `add_creatives_to_testing_flow` with the three `creative_id`s.

#### `list_video_runs` `{ limit?, status? }`

Recent runs in the workspace (slideshow and UGC: `run_kind: 'ugc'` with a `ugc` block of clip counts), newest first, same shape as the poll view: `{ runs, next }`. `status: 'active'` lists only the runs being made or queued (oldest first — the order the queue starts them in); any single status (`queued`, `completed`, …) filters to it. Queued rows carry `queued_behind`. Approved runs are made in the background, up to 3 per workspace at a time. On MCP Apps hosts the card lists them (title, look, length, status — a queued one says Queued) and plays a finished one in the player; the list itself never polls.

#### `delete_video_run` `{ run_id, confirm? }`

Delete a run that never finished (draft, failed, queued — it leaves the queue — or stills drawn but never rendered), or stop a paused one (a rate limit, the video service down, the steps pause): it is stopped and deleted, nothing more is charged, and the presenter, clips, stills and voice already made stay in the library. Two-step: without `confirm: true` it reports exactly what `confirm: true` will do for the run as it stands: `{ deleted: false, run_id, status, would: 'delete' | 'stop' | 'wait' | 'refuse', message }`. `wait`: a paused run still finishing a clip, a motion clip or its render at the provider; try again in a minute. `refuse`: a run being made right now (let it finish), or a completed run (its video is a creative in the library; remove it from the creative bucket instead). Confirmed: `{ deleted: true, stopped?: true, run_id, status, message }`. On MCP Apps hosts the paused run's card has a Stop button that does this after a second tap.

#### `research_competitor_ads` `{ brand? | domain? | query?, live_only?, platform?, format?, limit?, previews?, estimate_only? }`

National, US-oriented: English-language ads, relevance-ranked then longest-running; no country or city filter (search the service, never the place); advertisers outside North America dropped by landing domain or locale path (`/en/gb/`, `/en-au/`; a Canadian page is kept); duplicates collapsed (one creative's placements, one advertiser's repeated headline, the same copy under several advertisers — the survivor lists them in `advertisers`). A social short link or unfilled template falls back to a full page URL in the ad's copy for `landing_page`. Charged per result, never per call: only ads new to the workspace (or collected live) are billed, at their share of the pull; ads already saved are free (`list_competitor_ads`). Call with `estimate_only: true` first — returns `{ estimate_only, mode, target, estimated_credits, max_credits, charge_rule, balance_credits, coverage, next }` and runs nothing; `estimated_credits` is "up to N" (every result new). Then returns `{ target, mode, brand, advertiser_matched? (brand/domain only), coverage, collected_live, total, duplicates_collapsed, non_us_dropped, links_unusable, saved_new, saved_already, ads: [{ saved_id, id, brand, headline, body, cta, format, platforms, days_running, started, live, landing_page, thumbnail, media, niches, advertisers? }], landing_pages, credits_charged, why, billed_results, max_credits, cost_credits, balance_credits, provider_log?, next }` plus thumbnail image blocks (max 10). `credits_charged` is the actual charge (0 when every result was already saved; `why` says so, e.g. "all 10 were already saved in this workspace"). Every ad is saved to the workspace (Research → Ads); a re-pull refreshes the row instead of duplicating it. Follow with `save_competitor_insights`.

#### `save_competitor_insights` `{ ads: [{ id, offer?, hook?, angle?, notes? }] }`

`id` is an ad's `saved_id`. Offer and hook are YOUR wording (≤ 300 chars each), never the competitor's copy; `angle` is one of pain-point | aspiration | urgency | value | social-proof | curiosity | authority | comparison. Returns `{ saved, unknown_ids, next }`. Free.

#### `list_competitor_ads` `{ competitor?, platform?, format?, live_only?, starred?, missing_insights?, limit? }`

Returns `{ total, ads: [{ id, competitor, domain, headline, body, cta, format, platforms, days_running, live, landing_page, thumbnail, offer, hook, angle, notes, starred, teardown, pulls, last_seen }], next? }`, longest-running first, scoped to the active brand. Free — check before spending credits on a re-pull.

#### `research_landing_page` `{ url, screenshot?, ad_id?, estimate_only? }`

Returns `{ teardown: { url, final_url, title, meta_description, headline, subheadlines, ctas, form_fields, prices, trust_signals, offer_lines, word_count, rendered_with }, attached_to_saved_ads, has_screenshot, credits_charged, balance_credits, next }` plus a screenshot image block. The teardown is kept on the saved ad given by `ad_id`, else on every saved ad that sends to this page. Priced by the reader that reads the page: 1 credit with web extraction or a plain fetch, 4 with a browser render (a screenshot asks for the browser). `estimate_only: true` returns `{ estimated_credits, read_by, credits_by_reader, min_credits?, max_credits?, credits_range?, balance_credits, next }` — `estimated_credits` is the reader that will run; the range is where a fallback down the chain can land.

#### `start_offer_research` `{ offer?, topic?, mode?, country, city?, vertical?, landing_page_url?, competitor_domains?, questions?, estimate_only? }`

One of `topic` (the niche: "residential roofing") or `offer` (the advertiser's own offer) is required; `mode` is `deep` (default, Parallel ultra) or `standard` (cheaper, shallower). With `estimate_only: true` it ALWAYS prices, and runs and charges nothing — call this first: `{ estimate_only: true, started: false, mode, engine, engine_label?, topic, breakout, estimated_credits, estimated_credits_breakdown, pricing, estimated_minutes, balance_credits, enough_credits, auto_start, auto_start_under_credits, existing?: { document_id, url, created_at, title, mode }, next }`. `auto_start: true` (under 250 credits with enough balance) means start it without asking; `false` means quote the user and wait for a yes. `existing` is a report for the same niche and market under 30 days old, priced beside it (never with `if_exists: 'new'`, never for a breakout): offer it before quoting a new run. A start that runs returns `{ job_id, started: true, status: 'pending', mode, engine, topic, breakout, estimated_credits, estimated_credits_breakdown, price_credits, estimated_minutes, quick_read: { answer, citations } | null, balance_credits, ads_pull, next }`. `started: false` means nothing ran: `status: 'price_changed'` (the price moved past your `quoted_credits`; its own `auto_start` says whether to pass the new one right away and mention it, or quote it and wait for a yes) or `status: 'existing'` (below).

#### `start_niche_research` `{ topic, mode?, country, city?, vertical?, competitor_domains?, questions?, estimate_only? }`

The same run for a niche with no specific offer; identical returns.

Both start tools also take `if_exists` (`'ask'` default | `'new'`): a start (not an estimate) with a report for the same niche and market under 30 days old returns `{ status: 'existing', started: false, existing: { document_id, document_url, title, snapshot_date, mode, sources, quotes, angles[], breakouts: [{ document_id, title }] }, next }` and runs nothing; an `estimate_only` call still prices, with that report beside the price as `existing`. `'new'` runs (and estimates) without offering it.

#### `start_breakout_research` `{ parent_document_id, focus?: 'offer' | 'angle', offer?, angle?, mode?, questions?, estimate_only? }`

A focused child report of an existing report: `focus: 'offer'` with the offer text, or `focus: 'angle'` with one of the parent's angle titles (an unknown title errors and lists them). Inherits the parent's niche, market, keyword table and ad captures (no pulls, so cheaper), defaults to `mode: 'standard'`, files under the parent (`report.header.focus`, `parentDocumentId`). Returns like start_offer_research plus `breakout: { kind, label, parent_document_id }`.

#### `poll_offer_research` `{ job_id }`

Returns `{ job_id, status: 'pending' | 'completed' | 'failed', mode, report?, markdown?, document_id?, document_url?, evidence?: [{ id, title, kind, source_url, supports[] }], evidence_filed?, evidence_sources?, evidence_dropped?, evidence_dropped_reason?, citations_read?, provider_log?, credits_charged?, balance_credits?, error?, elapsed_minutes?, expected_minutes?, check_again_in_seconds?, next? }` (the last four while pending). `evidence` is the rows filed in Research → Evidence for this report (deduped, at most 120) and `evidence_filed` is always its length; `evidence_dropped` counts the candidates not filed, with why in `evidence_dropped_reason` (absent when none); `citations_read` is the deep run's citation rows they were drawn from. `provider_log` is `{ calls, errors, empty, skipped, breaker_skips, status_polls, log_omitted, internal_credits, charged_credits, internal_cost, unavailable?: [{ source, reason, since, next_probe_at?, note }], log: [{ provider, op, section, status, empty, charged, charged_credits, ms, internal_credits, error, http_status, detail, fallback }] }`: `calls` excludes status polls and skips (`calls + skipped = log.length + log_omitted`); `internal_credits` is what the calls cost granvl, never billed — inside a run `charged` is always false and `charged_credits` 0, the run's price is its only charge; `http_status` and `detail` (the provider's own message) explain a failed or skipped call, and `unavailable` names a source that was down or out of quota, its `note` saying how long it has been open and when it next probes ("…; open 18 h (since …), next probe in 27 min" — say so plainly; it is not a timeout). On completion the twelve-section report is already filed as a research document (`document_url`) with its evidence linked; `report` is the structured report (sections `executiveSummary`, `marketSnapshot`, `keywordOpportunity`, `competitors`, `paidAds`, `customerVoice`, `buyerJourney`, `objections`, `messagingAngles`, `compliance`, `gapsAndNextSteps`, `sources`; citations are `refs` into `sources.sources`) and `markdown` its readable projection. `report.paidAds.ads` lists the named competitors' own ads first (pulled by domain once the deep run named them; each card carries `competitorPass: true`, and `fallbacks_used` shows the section as a second pass), then the niche ads. Sections the run could not establish (no keyword data, no ads) say so (`available: false`) rather than guessing.

#### `save_research_evidence` `{ document_id?, items: [{ quote, source_url, platform?, finding?, context?, kind? }] }`

Returns `{ filed, already_had, evidence_ids, document_id }`. One evidence row per item, verbatim quote as body, finding + context as takeaways; idempotent on quote + URL. Free.

#### `deepen_offer_research` `{ job_id? | document_id? | offer, market?, sections?, max_credits? }`

`sections` may mix quote sections (`voice_of_customer`, `objections`, `competitors` — Sonar Pro pinned to Reddit / Trustpilot / Yelp / YouTube, ~2 credits each, only quotes not already in the report come back) and report sections (`more_competitors`, `more_objections`, `compliance` — one Sonar query each; `keywords`, `ads` — re-run granvl's own pulls; `ads` also asks for the report's named competitors' own ads by domain). Returns `{ offer, market, sections: [{ section, heading, added[], markdown, queries }], report_sections?: [{ section, added, notAdded, credits, note }], total_added, queries_run, skipped_for_budget, credits_charged, balance_credits, report_updated, added_to_report, kept_as_evidence_only, document_id, next }`. For a research report every addition lands in the report itself (versioned; a section past its cap keeps the extras as linked evidence and says so); for a foundation document append each quote section's `markdown` under its `heading` with update_research_section.

#### `campaign_preflight` `{ platform: google | meta | microsoft, landing_page_url, daily_budget_usd, campaign_name?, keywords?, negatives?, bid_strategy?, conversion_tracking_confirmed?, request_category_dismissal? }`

Returns `{ platform, campaign_name, daily_budget_usd, estimated_monthly_usd, cap_usd, cap_source, bid_strategy, landing_page, checks: [{ id, label, status: pass | warn | fail, detail }], overall: ready | ready_with_warnings | blocked, next }`. Read-only, free; loads the lander once. Renders as a checklist widget in MCP Apps hosts with a “Build it paused” button. `request_category_dismissal`: SKILL.md "Restricted ad categories".

#### `research_keywords` `{ seeds?, country, city?, language?, landing_page_url?, competitor_domains?, limit?, offset?, estimate_only? }`

Returns `{ market, seeds, keywords: [{ keyword, searchVolume, cpc, competition, competitionIndex, lowTopOfPageBid, highTopOfPageBid, concepts? }], returned, offset, total_rows, with_search_volume, with_cpc, data_source, currency: 'USD', note, credits_charged, balance_credits, next }` — top 300 by volume (CPC-bearing first) unless `limit` / `offset`; rows with no volume omitted. `estimate_only: true` returns `{ estimated_credits, tasks, balance_credits }` and runs nothing. Costs a few credits.

#### `classify_keywords` `{ keywords, vertical?, brand_terms?, competitor_terms? }`

Returns `{ high, mid, low, competitor: [{ keyword, intent, reasons }], standard_negatives, message }`. Free, in-process.

#### `build_keyword_plan` `{ offer, keywords: [{ keyword, search_volume?, cpc?, low_top_of_page_bid?, high_top_of_page_bid?, competition? }], market?, vertical?, brand_terms?, competitor_terms?, save_document? }`

Same `plan` shape as plan_search_campaign, plus `research_document_id` when saved and `next`. Free. Plan shape: `themes: [{ name, service, system, keywords: [{ keyword, intent, matchType, searchVolume, cpc, … }], totalVolume, startingCpcUsd, avgCpcUsd, highTopOfPageUsd }]`, `negatives`, `dropped`, `competitorTerms`, `competitorTermsNotFound`, `structure`, `currency: 'USD'`, `cpcNote`. A theme is one service intent on one system (AC Repair, Furnace Installation…) with every spelling inside; past 8 themes the small ones fold into 'Other buying intent'. startingCpcUsd is the median LOW top-of-page bid (bottom of page one), under avgCpcUsd by design — raise toward highTopOfPageUsd when impression share is low.

#### `plan_search_campaign` `{ offer, country, city?, vertical?, language?, landing_page_url?, competitor_domains?, seeds?, brand_terms?, competitor_terms?, save_document?, estimate_only? }`

Returns `{ plan: { structure: 'stag' | 'campaign_per_theme', structureReason, themes: [{ name, totalVolume, startingCpcUsd, keywords: [{ keyword, matchType: 'EXACT' | 'PHRASE', searchVolume, cpc, intent, reasons }] }], negatives, dropped, competitorTerms, totals }, research_document_id, market, seeds, credits_charged, balance_credits, next }`. Costs a few credits; no confirmation.

#### `triage_search_terms` `{ account_id, campaign_id?, days?, vertical?, brand_terms?, competitor_terms? }`

Returns `{ keep, review, negatives_suggested: [{ searchTerm, costUsd, clicks, conversions, intent, reasons, suggested_match, why }], new_theme_candidates, message }`. Read-only.

#### `list_creative_formats` `{ category?, tone?, awareness?, previews?, limit? }`

**STATIC IMAGE ad formats only** — never present them as video templates (videos: `setup_video` / `list_video_styles`). Returns `{ total, formats: [{ slug, name, category, tones, awareness, default_aspect, summary, has_preview, preview_index }], note, next }` plus preview image blocks in `preview_index` order; `next` repeats the image-only routing, says how to handle the card's batch message and says the gallery card shows the previews (never embed their URLs as markdown images in chat). On the card the user can select up to 10 formats (the bar shows "N selected · ~… credits": `credits_per_image` in the card's data, one default-model 1K image) and tap **Generate N images**: one chat message, `Generate one image for each of these formats: <name> (<slug>), … — concept: "<text>"` (no concept clause when they left it empty — ask for one). Render one image per format — one concept, then `get_creative_format` → `compose_creative_brief` → `generate_image` for each — and summarise the set in one message; never ask to confirm each one. Free.

> **MCP Apps:** hosts that declare the `io.modelcontextprotocol/ui` extension (Claude, ChatGPT) render these tools as widgets from `structuredContent`, with inline image blocks omitted for them: `list_creative_formats` (gallery; select several and Generate N images, or Use this format for one), `generate_image` / `upload_image` / `generate_video` / `poll_video_generation` and `poll_video_render` / `list_video_runs` (the creative card — it polls a pending clip or a working run itself, then shows the image or a player), `setup_video` (template picker), `review_video_stills` (look check), `list_voices` / `list_music_tracks` / `list_caption_presets` (pickers), `create_variant` / `duplicate_variant` / `bulk_create_variants` / `get_variant` / `set_weights` (landing-page preview with weight sliders), `plan_search_campaign` / `build_keyword_plan` (keyword plan with switches), `research_competitor_ads` / `list_competitor_ads` (ad cards), `campaign_preflight` (checklist). Taps arrive as chat messages, except where the host lets a card call tools: the image card's Three variations / Try again (`generate_image` with the same model, brief and size, plus the user's note) and Approve (no tool — a note only), and the look check's Approve / Switch (`approve_video_stills`; the button names the cost, so the tap is the confirmation) run from the card and report through model context ("Image approved: …", "Generated 3 variations of …: …", "Regenerated … with note '…': …", "Stills approved for run … (about N more credits approved, max_credits M)", "Stills switched to '…' for run …", "Video run … completed: creative …"). The media is on the card: never repeat an image, preview or mp4 URL in chat. Other hosts get the text and image blocks.

#### `get_creative_format` `{ format }`

Returns `{ slug, name, category, brief, render_notes, tones, awareness, default_aspect, preview_url, next }` plus one preview image block. A static image format; `next` carries the same image-only routing and the no-markdown-image line. Free.

#### `compose_creative_brief` `{ format, offer, angle?, headline?, supporting_text?, audience?, facts?, brand_name?, brand_colors?, brand_voice?, aspect_ratio? , funnel_id?, domain_id?, use_product_images? }`

With product images on the brand kit (`funnel_id` → the funnel's domain kit, `domain_id`, or the active brand's), the prompt gains a PRODUCT section that makes the attached reference the truth for colour, label and shape, and the result carries `reference_asset_ids` — pass them to `generate_image`. Never describe the product's colour or label in `offer` / `angle` when a reference exists; the model follows words over photos.

Returns `{ prompt, aspect_ratio, format, on_image_text, render_here, render_elsewhere }`. Free, in-process.

#### `research_web` `{ query, model?, depth?, domains? }`

Search-grounded answer with citations. Returns `{ answer, citations: [{ url, title? }], model, region, credits_charged, balance_credits, redactions }`. `depth` ∈ low | medium | high. Default model `sonar-pro`.

#### `get_credits` `{}`

The AI pool is the one pool: generate_image / generate_video / the research tools draw from it too.

Credit balances in one read: `sms` (balance / used / granted — one credit per verified code), `validation.email` / `validation.phone` (monthly allowances: included, granted, used, remaining), `ai` (allowance, spent, remaining credits, `resetsAt`, `ok`). `pooledFromAgency: true` means a client workspace drawing on its agency's pool. Top-ups: dashboard → Settings → Billing.

#### `get_skill` `{ skill_id?, since_version?, include?, file? }`

The skill, in three sizes: default (`include: 'index'`) returns `SKILL.md` plus an `index` of `{ path, bytes }`; `file: '<path>'` returns one resource; `include: 'all'` returns every file body (for installing under your `installPaths` entry). `since_version` → `upToDate: true` with no bodies when nothing changed. Read-only; default `skill_id: 'granvl-app'`. Every answer also carries `toolsVersion`, a hash of the live tool set (tool names, argument schemas, annotations: it moves when a deploy adds a tool or changes its arguments). A tool documented here that your client does not list: see "Tool list size" below.

**Tool list size.** `tools/list` is tiered: the core tools always; the ad-platform build and live-read tools once the workspace has an ad account connected (or the MCP URL carries `?tools=all`); staff helpers for staff only. A missing tool is never a reason to stop: first the user refreshes the tool list and starts a new chat (signing in again or restarting Codex does not refresh it), then, for an ad-platform tool, checks an ad account is connected. Each client's step: SKILL.md, "Your tool list is tiered". A tool you were not shown runs by name only where the client allows it.

**Lookups.** The main reads (`get_funnel`, `get_funnel_summary`, `get_funnel_stats`, `get_form_destinations`, `get_domain`, `get_brand_kit`, `get_domain_dns_records`) accept an id **or** an exact name (funnels) / hostname (domains); an ambiguous name comes back as an error listing the ids. Writes take ids only.

#### `get_activity_log` `{ limit? }`

Recent MCP tool calls. Useful for picking up where a previous Claude session left off.

#### `get_form_submissions_count` `{ funnel_id, range? }`

Count only (zero-PII guarantee). For destinations configured via `set_form_destination`, submissions go directly to the vendor and don't appear here — that's expected.

---

## Data model constraints

The pieces you interact with are Funnel → Page → Variant (with VariantVersion history and AnalyticsEvents), plus account-level Domains, per-funnel FormDestinations, and one LeadQualification / SessionJourney row per (session, funnel). Constraints that change how you call tools:

- **`Domain.domain`** is unique platform-wide. First user to claim wins. Verification (TXT + routing) is required before traffic flows.
- **`Page.slug`** is unique within its funnel only.
- **`AnalyticsEvent.variantId`** is required (never null) — every event ties to which variant served it.
- **`VariantVersion.htmlContent`** snapshots are immutable. Editing a variant always writes a new row, never overwrites.
- **`LeadQualification(sessionId, funnelId)`** is a unique pair. Webhook re-POSTs upsert, so replays are safe.
- **`SessionJourney(sessionId, funnelId)`** unique. Closed sessions (last event > 30 min ago) are frozen.

### Variant metadata

Every `create_variant` / `update_variant` should include:

| Field           | Vocabulary                                                                              |
| --------------- | --------------------------------------------------------------------------------------- |
| `headline_type` | `question`, `benefit`, `curiosity`, `urgency`, `social-proof`, `pain-point`             |
| `cta_type`      | `get-started`, `learn-more`, `get-quote`, `sign-up`, `buy-now`, `book-call`, `download` |
| `angle`         | `pain-point`, `aspiration`, `urgency`, `value`, `fomo`, `authority`, `savings`          |
| `page_style`    | `minimal`, `detailed`, `video`, `testimonial-heavy`, `comparison`, `quiz`               |

Use the same vocabulary across a single user's variants — analytics breakdowns group by exact string match. Document new values back to the user.

---

## Page type semantics

| Type        | What fires                                                                                                                                                                                                                                                                                                                                                                     | Best for                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `LANDING`   | Form-submit listener fires `CONVERSION + action=form_submit` on the source variant at submit time. Internal nav to next page fires `CLICK_THROUGH` (intra-funnel, NOT a conversion).                                                                                                                                                                                           | Main entry pages                                                                           |
| `QUIZ`      | Same as LANDING — form-submit listener fires `CONVERSION + action=form_submit` at the moment the form is submitted.                                                                                                                                                                                                                                                            | Multi-step assessments                                                                     |
| `THANK_YOU` | If the visitor arrives via the `_cv` redirect chain AND no client-side fire from the same visitor on the same funnel landed in the last 24h, fires `CONVERSION + action=form_submit + trigger=ty_page_fallback` on the SOURCE variant (deduped fallback). Next steps (booking, call, link, download) count as its next-step rate; no `data-pages-convert` here.                | Post-conversion confirmation + secondary CTAs (book a call, download)                      |
| `FORM`      | Same as QUIZ — multi-step variant of "form-handler" pages                                                                                                                                                                                                                                                                                                                      | Multi-step forms (financial application, quiz with branching)                              |
| `MAGNET`    | Nothing — MAGNET pages never count as a funnel step or a conversion, never get a form (validator warns `magnet_has_form`), and don't change click-through derivation.                                                                                                                                                                                                          | Post-conversion lead-magnet content (guide, checklist, video page) linked from the TY page |

**Critical: pages do NOT auto-convert on view.** Conversion attribution is `_cv`-driven (see [Runtime page-serving](#runtime-page-serving-behavior)). Old documentation that says "QUIZ/THANK_YOU auto-convert on view" is wrong — the source variant gets the conversion when the visitor arrives at the destination.

### Default 2-page funnel pattern

```
LANDING (form, _next → THANK_YOU)  →  THANK_YOU
        \____ CONVERSION fires here on visitor arrival ____/
```

The form on LANDING has `<input type="hidden" name="_next" value="{{THANK_YOU_URL}}">`. The serve route substitutes the actual thank-you URL at render time AND threads `_cv=<landingVariantId>` through the redirect so the LANDING source variant gets credit.

---

## Runtime page-serving behavior

When a visitor hits `/some-slug` on a custom domain pointed at Granvl:

1. **Variant routing.** Server picks one variant based on weights. A `pages_variant_<pageId>` cookie pins the choice for ~30 days (sticky).
2. **`_cv` attribution (deduped fallback).** If the URL has `?_cv=<sourceVariantId>` AND the destination is a THANK_YOU page, the source variant gets a `CONVERSION + conversionAction=form_submit + metadata.trigger=ty_page_fallback` event — but only if no client-side fire from the same visitor on the same funnel landed within 24h (24h dedup). For non-TY destinations, fires `CLICK_THROUGH` (intra-funnel navigation, NOT a conversion). Cross-funnel `_cv` is dropped.
3. **Visitor + session identity.** Two cookies set on every render: `gv_visitor` (60-day sliding, persistent identity) and `gv_session` (30-min sliding, per-visit). Cookie-blocked visitors fall back to a privacy-preserving, day-bounded fingerprint ID.
4. **Form rewrite + fan-out.** Depends on the funnel's `FormDestination` rows (a funnel can have several):
   - **None configured**: every `<form>` has its `action` and `method` stripped, replaced with `action="/api/form-submit" method="POST"`. Hidden inputs injected: `variantId`, `sessionId`. On LANDING/FORM pages, `_next={{THANK_YOU_URL}}` is auto-injected on the first form when missing. **The fallback endpoint does NOT persist field values — leads are LOST unless a destination is configured.**
   - **Native-POST destination** (Webhook / Formspree / Zapier / GHL Workflow Webhook): the `<form>` action is set to the vendor URL, static/cookie/page hidden fields baked in, `granville_lead_id` / `granville_variant_id` / `granville_funnel_id` stamped onto the form at submit (the lead's unique id, the A/B variant, the funnel) so the vendor can tell which variant produced each lead and echo `lead_id` back via the qualify webhook. Browser submits natively.
   - **Adapter destination** (HubSpot v3 JSON / ActiveCampaign JSONP / LeadProsper `direct_post`): Granvl bakes a small client-side adapter that intercepts submit, builds the vendor's payload shape, and posts directly from the visitor's browser. LeadProsper specifically uses a `mode:'no-cors'` keepalive POST (its `direct_post` returns JSON and isn't CORS-enabled), remapping inputs to the saved LeadProsper field names + attaching `lp_campaign_id`/`lp_supplier_id`/`lp_key`. The visible `<form>` stays normal.
   - **Multiple destinations**: the rendered form is wired to the first; a client-side **keepalive fan-out** mirrors each submission to the remaining destinations. Every destination receives the lead browser-side; Granvl is never in their data path.
   - **Phone formatting**: the phone field's value is reformatted to `Funnel.integrationPhoneFormat` (E.164 / 10-digit / `(650) 327-1100` / `650-327-1100`) before submit, for all destinations.
5. **Internal-link `_cv` injection.** All same-domain `<a href>` get `_cv=<variantId>` appended automatically — no need to write it yourself.
6. **Template substitution.** `{{THANK_YOU_URL}}` → the funnel's TY URL on the same domain.
7. **Tracking script.** A bootstrap `<script>` is injected before `</body>`. Exposes `window.pagesTrack(eventType, metadata?)`. Posts events to `/api/f` (a first-party path, so tracking is not lost to ad blockers). Captures scroll milestones (25/50/75/100%), Web Vitals (LCP/FCP/CLS/INP), bounce flag, server-side VIEW on first paint, **client-side form-submit listener** (fires `CONVERSION + action=form_submit` via `sendBeacon` at submit, before navigation), **outbound-click listener** (`CONVERSION + action=click_through` for `data-pages-convert` external links). The same-origin POST path is reachable from custom domains.
8. **GTM injection** (optional). If the domain has `googleTagManagerId` set, the GTM container is injected after `<head>`.
9. **CSP**: served landing pages do NOT carry the dashboard's strict nonce policy. By default a served page gets no CSP header; when the domain opts into a CSP allowlist, the generated policy's `script-src` includes inline-script exceptions + script-evaluation exceptions (customer pixels paste inline scripts; GTM and the Tailwind play CDN eval) — the host allowlist is what does the constraining.

**What this means for you**: don't write any of the above yourself: don't set form `action`/`method`, don't write the tracking script, don't add Tailwind tracking pixels, don't load GTM yourself, don't manually thread `_cv` on internal links.

---

## Form submission pipeline

**Zero-PII by design.** There is nowhere on Granvl's side that could ever hold form-submitted PII. Form CONTENT is never persisted on Granvl servers, regardless of which submission path is used.

`POST /api/form-submit` (the auto-rewritten form action when no external destination is configured) receives form-encoded data. Path:

1. Body capped at 1 MB (oversized → 413).
2. Rate-limited per `(ip, variantId)` — sub-buckets per variant.
3. **Honeypot check**: if any of `_gotcha`, `website`, `url`, `homepage`, `phone_number_2` is non-empty, server fakes success but does nothing.
4. Schema validation: max 50 fields, each value ≤ 10 KB.
5. Variant lookup → must exist and be `ACTIVE`. Inactive → `submitted: false`.
6. **Resolve identity** from `gv_visitor` / `gv_session` cookies (with cookie-blocked fingerprint fallback).
7. **Qualification eval**: if `Funnel.qualificationRule` is set, evaluate it against the submission data **in memory**, then upsert a `LeadQualification(source: RULE)` row with the qualified yes/no result. Non-fatal — failures here never block the submission.
8. **Persist a `FormSubmission` row** containing `visitorId / sessionId / variantId / funnelId / userAgent / referer / ipHash` — but NOT the field values. Audit-trail row only.
9. **Fire a `CONVERSION` event**: `type=CONVERSION + conversionAction=form_submit + metadata.trigger=server_form_submit`. This is the analytics signal that pairs with the FormSubmission audit row.
10. **Optional redirect** to `_next` URL if it matches the funnel's verified domain or `NEXT_PUBLIC_APP_URL`. URLs pointing elsewhere are silently dropped (event still fired; redirect suppressed). The `_cv` query param is auto-threaded.
11. Otherwise return `{ submitted: true }` JSON.

**Important consequence**: a funnel without a configured external form destination will fire conversion events correctly but the lead's contact info goes nowhere. Always recommend `set_form_destination` before the funnel goes live.

For vendor-destination forms (HubSpot/GHL/etc.), the visitor's browser POSTs directly to the vendor — Granvl is never in the data path. Every payload carries `granville_lead_id` (unique per submission — the same id the Lead capture tab shows), `granville_variant_id` and `granville_funnel_id`, so the vendor's automation knows which variant produced the lead and can echo `lead_id` back to `/api/qualify/{token}` when the lead converts downstream. The CONVERSION event fires client-side at submit time via the inlined `sendBeacon` listener, before navigation, so the analytics signal lands even though Granvl sees zero form content.

**HubSpot special case.** HubSpot's v3 integration endpoint requires a JSON body, not form-encoded — so for `provider: 'HUBSPOT'` we bake a small adapter into the served page that intercepts the form's `submit`, builds the `{ fields, context }` shape, threads `hubspotutk` from cookies + `pageUri`/`pageName` from `location` + `document.title`, and `fetch()`s HubSpot directly. You still author a BARE `<form>` (no `action`, no `method`) — the bake wires the adapter and the HubSpot endpoint; the adapter does the transformation client-side. On HubSpot rejection (typically a field-name mismatch — variant's `<input name>` doesn't match a HubSpot form's internal field name) the visitor sees the inline error and an audit row `form_destination.vendor_rejected` is written via `/api/audit/form-destination-failure` so the funnel owner can debug. The `CONVERSION` event fires regardless — intent ≠ vendor uptime.

**LeadProsper special case.** LeadProsper's `direct_post` endpoint returns JSON and isn't CORS-enabled, so it can't be the native form `action` (a native POST would navigate the visitor to raw JSON, and the response is unreadable cross-origin). For `provider: 'LEADPROSPER'` we bake an adapter that, on submit, remaps the visitor's inputs to the campaign's LeadProsper field names (the field map saved at setup), attaches the static `lp_campaign_id`/`lp_supplier_id`/`lp_key` creds, and fires a `mode:'no-cors'` keepalive POST to `direct_post`, then redirects to `_next`. Because the response is opaque we can't read LeadProsper's `ACCEPTED`/`DUPLICATED`/`ERROR` verdict client-side — the lead is still delivered and the `CONVERSION` event still fires (same posture as every vendor: intent ≠ vendor uptime). Setup lives in the dashboard (connect dev API key → pick campaign + supplier → map fields); the supplier `hash` is resolved into `lp_key` server-side. **Field names are case-sensitive; `FirstName` + `LastName` are required.** Phone is auto-formatted to `Funnel.integrationPhoneFormat` (LeadProsper rejects E.164 — default to a US format like `(650) 327-1100`).

---

## Conversion-tracking matrix

All conversions are `type=CONVERSION` rows with `conversionAction` set to `form_submit`, `click_through`, or `embedded_widget`. The `metadata.trigger` is forensic provenance only — never query on it.

| Visitor flow                                                                                            | Page type pattern                          | What fires (action / trigger)                                                                                                                                                                                                                       | What you write in HTML                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lead-gen form → thank-you                                                                               | LANDING + THANK_YOU                        | `CONVERSION + action=form_submit` on LANDING source variant. Fires client-side at submit (`trigger=client_listener`); TY-page chain re-fires (`trigger=ty_page_fallback`) and gets deduped against the listener fire                                | Form on LANDING with no action/method, hidden `_next={{THANK_YOU_URL}}`                                                                                                                                                                                                                        |
| Quiz funnel                                                                                             | LANDING + QUIZ + THANK_YOU                 | `CLICK_THROUGH` on LANDING when visitor goes to QUIZ (intra-funnel nav, NOT a conversion); `CONVERSION + action=form_submit` on QUIZ when the form is submitted                                                                                     | Form on QUIZ with `_next={{THANK_YOU_URL}}`                                                                                                                                                                                                                                                    |
| Multi-step form                                                                                         | LANDING + FORM + THANK_YOU                 | `CLICK_THROUGH` on each upstream nav; `CONVERSION + action=form_submit` on the page hosting the final form when submitted                                                                                                                           | Each form's `_next` points at the next step's URL                                                                                                                                                                                                                                              |
| Click-out to external                                                                                   | LANDING only                               | `CONVERSION + action=click_through + trigger=outbound_click` on the page where the click happened                                                                                                                                                   | `<a href="..." data-pages-convert>...</a>`                                                                                                                                                                                                                                                     |
| Single-page click-through funnel                                                                        | LANDING only (with `isClickThrough: true`) | The outbound click IS the conversion (`action=click_through`)                                                                                                                                                                                       | All external `<a>` are auto-tagged `data-pages-convert`. **Create with `create_funnel({ funnel_type: "click_through" })`** — that single arg sets `isClickThrough: true` AND skips the auto-generated thank-you page. Don't use `funnel_type: "standard"` then delete the thank-you afterward. |
| Booking inside an embedded widget (Calendly / Cal.com / HubSpot / Acuity / SavvyCal / TidyCal / custom) | Any page hosting the embed                 | `CONVERSION + action=embedded_widget + metadata.provider=<provider>` on the hosting page's variant, via the auto-injected postMessage listener. Fires when the variant has `embedded_widget` set, or embeds a GoHighLevel, Calendly or Cal.com calendar. Dedupes independently of the other actions.  | Embed the widget normally in the HTML; provide `embedded_widget` (+ `embedded_widget_config` for `custom`) on `create_variant` / `update_variant` — see PAGE-BUILDING §2c                                                                                                                      |
| Custom event (video, scroll)                                                                            | Any                                        | `window.pagesTrack('CUSTOM', { metadata })`                                                                                                                                                                                                         | Inline script                                                                                                                                                                                                                                                                                  |

Optional metadata on `data-pages-convert`:

```html
<a href="https://calendly.com/..." data-pages-convert data-pages-meta='{"plan":"pro","value":299}'
  >Book a call</a
>
```

---

## Lead qualification

Two paths populate `LeadQualification` rows. Whichever fires last wins.

**Re-submits and dedup (quality promotion).** Conversions dedup to one per visitor + funnel + action per 24h. If a visitor re-submits within that window with a BETTER qualification outcome (unqualified or unrated → qualified), the platform upgrades the original conversion's quality in place: no second conversion row, no ad-platform re-fire. Dashboards and stats reflect the corrected quality automatically. A later WORSE answer never downgrades a qualified conversion.

### Rule-based (synchronous, internal)

User defines `Funnel.qualificationRule` — JSON evaluated against form-submit data **in memory at submit time** (form values travel in the request body, the rule runs, the qualified yes/no result writes a `LeadQualification(source: RULE)` row, then the field values are discarded — zero-PII rule). Same eval runs server-side for `/api/form-submit` fallback submissions and client-side in the browser for external-CRM forms (where the values never leave the visitor's device).

The rule is a tree of groups. Each group has a combinator (`type: 'all'` = AND, `type: 'any'` = OR) plus `conditions` and/or `children` (other groups). A flat rule is the degenerate single-group case; nest for HubSpot-style mixed logic. Bounded at 5 levels deep.

```json
// Flat
{
  "type": "all",
  "conditions": [
    { "field": "role", "op": "equals", "value": "CEO" },
    { "field": "employees", "op": "gte", "value": 100 }
  ]
}

// Nested — (CEO AND big company) OR (SaaS AND budget)
{
  "type": "any",
  "children": [
    { "type": "all", "conditions": [
        { "field": "role", "op": "equals", "value": "CEO" },
        { "field": "employees", "op": "gte", "value": 100 } ]},
    { "type": "all", "conditions": [
        { "field": "industry", "op": "equals", "value": "SaaS" },
        { "field": "budget", "op": "gte", "value": 10000 } ]}
  ]
}
```

Operators: `equals`, `not_equals`, `contains`, `gte`, `lte`, `gt`, `lt`, `is_truthy`, `is_falsy`, `in`, `not_in`. Field names support dot notation (e.g. `address.country`).

### Webhook-back (asynchronous, external)

Every form submission carries `granville_lead_id` (plus `granville_variant_id` / `granville_funnel_id`). The user wires their CRM (or any deal-close automation) to POST back with `lead_id` (or the older `session_id`):

```
POST <the webhook URL from get_qualify_webhook_url>
Content-Type: application/json

{
  "lead_id": "8c1e…",            // granville_lead_id from the payload (or "session_id": "ses_abc123")
  "stage": "Appointment Booked",  // the CRM's OWN pipeline stage name, sent on every pipeline move
  "qualified": true,              // optional once `stage` is sent
  "value": 12000,
  "reason": "Closed-Won — Q4 enterprise plan"
}
```

`get_qualify_webhook_url({ domain_id })` returns the DOMAIN's own postback URL (one per client CRM, scoped to that domain's funnels, rotateable from Settings → Domains → Manage → CRM Quality); without `domain_id` it returns the workspace fallback URL for funnels with no domain — bound to this workspace and returned ONCE, on the call that creates it (later calls give `url: null`; the user rotates it from the dashboard). Never construct this URL by hand.

**GoHighLevel:** its standard Webhook action is read as sent; walk the user through `gohighlevel.steps`. The stage comes from the pipeline, a Won / Lost opportunity or the appointment status. Leads match by lead ID only (never email or phone), so leads sent before the field was mapped can't be matched. Test: `send_test_lead`, move that contact a stage, read `last_update`.

**Stages (post-submit outcomes).** Two quality signals live on a lead and the dashboard keeps them apart: **fit** (the `qualified` boolean — rule at submit, CRM, or manual) and **outcome** (the furthest CRM stage reached). The CRM sends its own pipeline stage NAME in `stage`; granvl maps it per **domain** to one of ten canonical stages — progress, in order: `CONTACTED → CONVERSATION → BOOKED → NO_SHOW → HELD → QUOTED → WON`; end states: `BAD_CONTACT`, `NOT_FIT`, `LOST`. Common names ("Appt Set", "Showed", "Closed Won", "No Show") map automatically; anything else lands **unmapped** and does not count until mapped — read the map with `get_domain → crm_stages` (unmapped = `stage: null, ignored: false`) and fix it with `set_domain_crm_stages(domain_id, entries: [{ raw_name, stage | ignored }])`, which also re-counts past leads. Stages only move forward (a later "Contacted" after "Booked" is kept in history but does not regress the lead; Won reopens a Lost deal). Conversation and beyond imply `qualified: true`; Bad contact / Not a fit imply `false`. A boolean-only post keeps working and never invents a stage.

### Stats integration

`get_funnel_stats` and `get_variant_stats` include `qualifiedConversions` + `qualifiedConvRatePct` per variant. The funnel's `statsDisplayMode` (`TOTAL | QUALIFIED | BOTH`) tells you which flavor the dashboard renders.

Each variant also carries `stages: { crmReported, fit, reached: { BOOKED, HELD, WON, LOST, … } }` (reached-or-beyond counts, exact for end states) and the funnel carries `stages: { hasCrmData, stagesSeen, leadingMetric, leadingMetricIsAuto, availableLeadingMetrics, totals }`. `leadingMetric` is what the funnel page calls "leading" — `CONVERSION` by default, `FIT` once a rule exists, `BOOKED` once CRM stages arrive, `WON` once a Won arrives, unless one was chosen explicitly (`update_funnel({ leading_metric })`, `null` = back to automatic). Per-lead outcomes: `list_session_journeys({ stage: 'BOOKED' | 'any' | 'none' })` — rows carry `stage`, `stageLabel`, `rawStage`, `stageAt`, `dealValue`, `outcomeReason`.

**When deciding winners**: compare variants on the funnel's `leadingMetric` and say which one you used — booked ÷ visitors beats fit ÷ visitors beats raw conversion rate, and never mix two in one sentence. Fit and outcome can disagree per variant: a high fit rate with a low booked rate means the **rule** is wrong, not the variant — point the user at the qualification rule. Unreported leads are not lost; `crmReported` is the coverage denominator.

---

## Variant version history

Every change to `Variant.htmlContent` writes a new `VariantVersion` row. The current `Variant.htmlContent` always equals the most-recent version. Each version captures:

- `htmlContent` — snapshot
- `source` — `AI_GENERATED | AI_EDITED | HUMAN_EDITED | IMPORTED | BACKFILL`
- `generationPrompt`, `generationModel`, `generationContext` — provenance shown in the version timeline
- `changeSummary` — one-liner of what changed
- `authorUserId`, `createdAt`

### Workflow when editing variants

```
User: "change the headline on Hero v3 to 'Free 30-day trial'"

1.  get_variant_html(variant_id)        ← read current state — DON'T regenerate
2.  Make the targeted change in your context
3.  update_variant({
      variant_id,
      html_content: <edited HTML>,
      change_summary: "Replaced headline with '30-day trial' offer"
    })
```

The new version row gets `source: AI_EDITED`. The `change_summary` shows up in the version timeline UI.

### Retrospective HTML lookup

`get_variant_html_at_time({ variant_id, timestamp })` returns the version that was live at `timestamp`. Use when investigating a specific session: "the visitor that converted on Tuesday — what HTML did they actually see?" Joins via the `SessionJourney.startedAt`.

---

## Session journeys + audience cohorts

An hourly background job materializes one `SessionJourney` row per `(sessionId, funnelId)`. Open sessions (last event < 30 min ago) get rebuilt; closed sessions freeze and never rewrite. The denormalized `funnelType` reflects the funnel's structure when _this_ visit happened.

Each row has the shape described under `list_session_journeys`. Read with `list_session_journeys`.

### Audience cohorts

`audienceCohort` is a derived label: `{device}_{trafficSource}` — e.g. `mobile_paid_meta`, `desktop_organic_search`, `tablet_direct`, `desktop_email`. Bots / AI agents / unknown devices return `null` (excluded from cohort comparisons).

### Cohort comparison

`get_cohort_comparison({ funnel_id })` pivots journeys into a cohort × variant grid. **Use this when validating a winner**: if Hero v3 beats Hero v1 in totals but loses to it on `mobile_paid_meta`, that's a Simpson's-paradox flip — DO NOT promote until cohort-level data resolves.

---

## Analytics — what's captured

Every `AnalyticsEvent` includes:

- **Identity** (privacy-safe): hashed IP (HMAC-SHA256), session ID, returning-visitor flag.
- **Page context**: full URL, path, title, scroll depth, time on page.
- **Device** (parsed from UA): mobile/tablet/desktop, browser name+version, OS name+version.
- **Traffic classification**: `human` / `ai_agent` / `crawler` / `social_preview` / `tool` (38-rule classifier).
- **Web Vitals**: LCP, FCP, CLS, INP (sent on unload).
- **Geo** (derived from request headers): country, region, city, timezone.
- **Referrer**: full URL, parsed domain, classification.
- **Attribution** (canonical UTMs): source, medium, campaign, content, term, ad-group, ad-id, campaign-id, placement, network. Auto-normalized from ~60 alias keys.
- **Click IDs**: gclid, fbclid, ttclid, msclkid, li_fat_id, gbraid/wbraid, twclid, rdt_cid, epik.
- **Raw query params**: captured in full for forensic re-derivation.
- **`schemaVersion`**: bumped when fields are added so future trainers can filter.
- **Conversion fields** (when `type=CONVERSION`): `conversionAction` (`'form_submit' | 'click_through' | 'embedded_widget'`) is the load-bearing attribute — query/group/dedup on this. `conversionQuality` (`'qualified' | 'unqualified' | null`) is populated by the qualification gate. `metadata.trigger` is forensic provenance only (`'client_listener' | 'ty_page_fallback' | 'outbound_click' | 'server_form_submit'`) and not load-bearing.
- **`CLICK_THROUGH` event type** (separate from `CONVERSION + action=click_through`): intra-funnel page navigation only — the visitor moved between pages of the funnel via an internal link. NOT a user-facing conversion.
- **`PHONE_TAP` event type**: a `tel:` tap, once per page load; with `phone_tap_converts` also `CONVERSION + action=click_through + trigger=phone_tap` (not from the injected legal footer). `metadata` is `{ element, section }` (header, nav, main, section, aside, footer, legal_footer), never the number.

Raw events stay the single source of truth. Aggregations live in `SessionJourney` (per-session denormalized) — there is no separate per-day rollup table.

---

## HTML templates

### Landing page (form-driven)

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Save 40% on Insurance — Get a Quote</title>
    <script src="https://cdn.tailwindcss.com"></script>
  </head>
  <body class="bg-white text-zinc-900 antialiased">
    <header class="mx-auto max-w-xl px-6 pt-6"><!-- logo / nav — outside <main> --></header>
    <main class="mx-auto max-w-xl px-6 py-16 text-center">
      <h1 class="text-4xl font-semibold tracking-tight md:text-5xl">
        Save 40% on insurance — without the calls.
      </h1>
      <p class="mt-4 text-lg text-zinc-600">Free quote in 60 seconds. No obligation.</p>
      <form class="mx-auto mt-10 flex max-w-sm flex-col gap-3">
        <input
          type="text"
          name="first_name"
          placeholder="First name"
          required
          class="rounded-lg border border-zinc-200 px-4 py-3"
        />
        <input
          type="text"
          name="last_name"
          placeholder="Last name"
          required
          class="rounded-lg border border-zinc-200 px-4 py-3"
        />
        <input
          type="email"
          name="email"
          placeholder="you@example.com"
          required
          aria-describedby="email-error"
          class="rounded-lg border border-zinc-200 px-4 py-3"
        />
        <span id="email-error" class="gv-error" role="alert" hidden></span>
        <!-- Consent — Pattern A (real legal URLs from get_funnel → legal;
             skip the checkbox entirely while they're null) -->
        <label class="gv-consent text-left text-sm text-zinc-600">
          <input type="checkbox" name="consent_privacy" required />
          <span>
            I agree to the
            <a href="{privacyPolicyUrl}" target="_blank" rel="noopener">Privacy Policy</a>
            and
            <a href="{termsOfServiceUrl}" target="_blank" rel="noopener">Terms</a>.
          </span>
        </label>
        <!-- Control fields (_next, _gotcha) — DIRECT children of <form> -->
        <input type="hidden" name="_next" value="{{THANK_YOU_URL}}" />
        <input
          type="text"
          name="_gotcha"
          style="position:absolute;left:-9999px"
          tabindex="-1"
          autocomplete="off"
        />
        <button
          type="submit"
          class="mt-2 rounded-lg bg-zinc-900 px-6 py-3 font-semibold text-white"
        >
          Get my free quote
        </button>
      </form>
      <!-- Plus the inline-validation snippet (see "Form-validation snippets"
           below) so required-field errors render inline, not as browser
           tooltips. -->
    </main>
    <footer class="mx-auto max-w-xl px-6 pb-6 text-center text-xs text-zinc-500">
      <!-- legal footer (privacy + terms) — outside <main>; see PAGE-BUILDING §5 -->
    </footer>
  </body>
</html>
```

### Thank-you page (with an optional next step)

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>You're set — we'll be in touch</title>
    <script src="https://cdn.tailwindcss.com"></script>
  </head>
  <body class="bg-zinc-50 text-zinc-900 antialiased">
    <main class="mx-auto max-w-md px-6 py-24 text-center">
      <h1 class="text-3xl font-semibold tracking-tight">You're all set!</h1>
      <p class="mt-3 text-zinc-600">Check your email — your quote arrives within 5 minutes.</p>
      <a
        href="https://calendly.com/your-handle/15min"
        class="mt-8 inline-block rounded-lg bg-zinc-900 px-6 py-3 font-semibold text-white"
      >
        Book a 15-min call →
      </a>
    </main>
  </body>
</html>
```

The click counts toward the page's next-step rate (PAGE-BUILDING §8). Keep it a plain link: `data-pages-convert` here would count the same lead as a second conversion.

### Quiz page

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Find your fit — 30-second quiz</title>
    <script src="https://cdn.tailwindcss.com"></script>
  </head>
  <body class="bg-white text-zinc-900 antialiased">
    <main class="mx-auto max-w-lg px-6 py-12">
      <p class="text-sm font-medium text-zinc-500">Question 1 of 5</p>
      <h1 class="mt-2 text-2xl font-semibold">How many homes do you manage?</h1>
      <form class="mt-6 grid gap-2">
        <label class="rounded-lg border px-4 py-3">
          <input type="radio" name="size" value="1-3" class="mr-3" />1–3 properties
        </label>
        <label class="rounded-lg border px-4 py-3">
          <input type="radio" name="size" value="4-10" class="mr-3" />4–10 properties
        </label>
        <label class="rounded-lg border px-4 py-3">
          <input type="radio" name="size" value="10+" class="mr-3" />10+ properties
        </label>
        <input type="hidden" name="_next" value="{{THANK_YOU_URL}}" />
        <button
          type="submit"
          class="mt-4 rounded-lg bg-zinc-900 px-6 py-3 font-semibold text-white"
        >
          Continue →
        </button>
      </form>
    </main>
  </body>
</html>
```

### Click-out CTA (no form)

```html
<a
  href="https://calendly.com/your-handle/15min"
  data-pages-convert
  data-pages-meta='{"source":"strategy-cta"}'
  class="inline-block rounded-lg bg-zinc-900 px-6 py-3 font-semibold text-white"
>
  Find a time →
</a>
```

For this pattern, set `Funnel.conversionType` to `SCHEDULE` (via `update_funnel`) so server-side conversions tag correctly for ad platforms.

---

## Form-validation snippets

Copy-paste these into variants instead of hand-rolling. Skill §1b covers when to use each.

### Consent checkbox — privacy + terms (Pattern A)

Include when the form captures contact info AND the workspace's legal URLs exist — pull `privacyPolicyUrl` / `termsOfServiceUrl` from `get_funnel` → `legal`. URLs still null (first build / preview)? Skip the checkbox rather than linking placeholders; add it when the URLs land, before paid traffic.

```html
<label class="gv-consent">
  <input type="checkbox" name="consent_privacy" required />
  <span>
    I agree to the
    <a href="{privacyPolicyUrl}" target="_blank" rel="noopener">Privacy Policy</a>
    and
    <a href="{termsOfServiceUrl}" target="_blank" rel="noopener">Terms</a>.
  </span>
</label>
```

### Consent checkbox — TCPA SMS opt-in (Pattern B)

ONLY when phone is captured AND the customer plans to send marketing texts. Otherwise omit entirely — don't make it "optional".

```html
<label class="gv-consent">
  <input type="checkbox" name="consent_sms" required />
  <span>
    By providing my phone number I agree to receive marketing text messages from {businessLegalName}
    at the number provided. Message and data rates may apply. Reply STOP to opt out.
  </span>
</label>
```

### Inline validation — replaces the browser default tooltip

Drop this script and the `<span class="gv-error">` pattern on every field. Errors render inline next to the input (matching the variant's design) and clear when the user starts typing.

```html
<div class="gv-field">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required aria-describedby="email-error" />
  <span id="email-error" class="gv-error" role="alert" hidden></span>
</div>

<!-- ...repeat per field, each with a matching id="X-error" span... -->

<script>
  // Inline validation — replaces the browser's default tooltip with an
  // inline error next to the field. Hooks into every required input on
  // the page; no per-field wiring needed.
  document
    .querySelectorAll('input[required], select[required], textarea[required]')
    .forEach((el) => {
      el.addEventListener('invalid', (e) => {
        e.preventDefault()
        const errorEl = document.getElementById(el.getAttribute('aria-describedby') ?? '')
        if (errorEl) {
          errorEl.textContent = el.validationMessage
          errorEl.hidden = false
        }
      })
      el.addEventListener('input', () => {
        const errorEl = document.getElementById(el.getAttribute('aria-describedby') ?? '')
        if (errorEl) errorEl.hidden = true
      })
    })
</script>
```

**CSS hook**: style `.gv-error` to match the variant (typical: small red text, `margin-top: 4px`). Style `.gv-field` for spacing. Style `.gv-consent` for the checkbox+label layout.

### Self-check checklist

- [ ] Submit empty → does NOT submit, errors render inline (not as browser tooltips)
- [ ] Consent unchecked → does NOT submit
- [ ] Tab through every required field → visible focus state
- [ ] Privacy / terms links → real URLs, open in new tab
- [ ] Every input has a `name` attribute
- [ ] DevTools Network → submission produces a 200 on `/api/f`

---

## Common pitfalls

### "My form's not submitting"

- Check the `<form>` has no `action` attribute. The auto-rewriter only handles standard tag shapes — leave `action`/`method` off entirely.
- Inactive variants reject submissions silently. Publish the funnel (`publish_funnel`) — publishing is what flips variants ACTIVE.

### "My thank-you page isn't being redirected to"

- Use `{{THANK_YOU_URL}}` template token, not a hardcoded URL. The form-submit endpoint validates `_next` against the funnel's verified domain — bad URLs are silently dropped.

### "Conversions aren't tracking"

- Pages don't auto-convert on view. The `_cv` attribution model needs:
  - Form submit: `_next={{THANK_YOU_URL}}` on the form.
  - Outbound click: `data-pages-convert` on the link.
  - Internal link between funnel pages: nothing — the serve route auto-threads `_cv`.
- The `data-pages-convert` attribute is case-sensitive in HTML (`data-Pages-Convert` won't work).

### "I edited the variant but the version timeline shows nothing"

- `update_variant` only writes a new `VariantVersion` row when `html_content` differs from the current value. If you re-saved identical HTML, no version is recorded.
- Provide `change_summary` to label the version (what changed and why, in one line).

### "Qualified rate is 0% but rule should match"

- Qualification rule eval is non-fatal — silent failures don't block submissions but also don't write rows. Check the rule with `get_qualification_rule(funnel_id)` and verify field names match the form's actual field names (case-sensitive).

### "Tailwind classes aren't applying"

- `<script src="https://cdn.tailwindcss.com"></script>` must be in `<head>`.
- The CDN build compiles classes in the browser at runtime; the landing-page CSP permits that.

### "Variant weights aren't taking effect"

- `pages_variant_<pageId>` cookie pins the visitor to their variant for ~30 days. Test in incognito.
- Variant must be `ACTIVE`. `DRAFT` and `PAUSED` get 0 traffic regardless of weight — `publish_funnel` is what activates; weight=0 is what pauses.

### "Pages cache for 60s"

- Edge cache + 5-min stale-while-revalidate. Wait, or test from a fresh URL with a cache-buster query param.

### "Forms work in preview but not on the live domain"

- Preview URLs bypass full validation. Live domain needs: variant `ACTIVE`, funnel has a verified `Domain` connected.

---

## Error catalog

When MCP tools fail, surface the error verbatim — the user often needs the literal validation message.

| Error message | Meaning | Fix |
| --- | --- | --- |
| `Funnel not found` | Wrong ID, or funnel belongs to another user | `list_funnels` |
| `Page not found` | Page ID invalid OR not in the user's workspace | `get_funnel` for the right page_id |
| `Variant not found` | Variant ID invalid OR not in the user's workspace | `get_funnel` |
| `Domain "X" is already registered` | Someone (or you, in another account) registered it first | Different hostname |
| `Slug "X" already exists in this funnel` | Page slug collision within a single funnel | Different slug |
| `The URL "/X" is already used by another funnel ("Y") on this domain` | Page slugs — the root `/` included — must be unique across all **live** funnels on the same domain (only a published, unarchived page claims its slug — unpublishing or archiving releases the URL). This is NOT a "one funnel per domain" rule — many funnels can share a domain, they just can't share slugs. Raised at the moment of the change (`create_page`, `update_page`, attaching a domain via `update_funnel`), not at publish. Also `Cannot connect this domain: "/X" (used by "Y") is already live on it` when attaching a domain. | Pick a different slug, move the conflicting page to a sub-path, or archive/unpublish the funnel holding the slug |
| `Weights must sum to 100 (got N)` | `set_weights` math is wrong | Adjust weights |
| `Must specify weights for all N variants` | Partial weights update | Provide every variant's weight |
| `Variant X does not belong to this page` | Mixed page IDs in `set_weights` | Re-fetch with `get_funnel` |
| `confirmation_required: true` (not an error) | First half of the two-step contract for deletes / publish / unpublish — nothing changed | Show `summary`; after the user's yes, repeat with `confirmation_token` |
| `token_rejected` | Token expired (10 min), edited, or issued for different arguments / tool / workspace | Re-confirm the fresh `summary` with the user and use the new token |
| `Invalid rule shape: <reason>. Expected { type: 'all'\|'any', conditions: [{...}] }` | `set_qualification_rule` rule didn't parse — the reason names the exact path (e.g. `children[1].conditions[0].op="startsWith"`) | See [Lead qualification](#lead-qualification) for flat + nested shapes |
| `Invalid ts format — expected ISO 8601` | `get_variant_html_at_time` got bad timestamp | Use ISO format e.g. `2026-05-04T11:55:00Z` |
| `Invalid token` (qualify webhook) | Wrong `userToken` in the URL | Call `get_qualify_webhook_url` for the current URL |
| `Internal server error` | Caught at the top-level handler | Retry once; if persistent, ask user to check `/dashboard/mcp` |
| `authorization required` / "granvl tools are unavailable" at client startup | The client's stored sign-in for granvl is stale or predates the current auth setup. Not a granvl outage. | Tell the user to sign in to granvl again from their client's MCP / connector settings, then start a new thread. |
| Client reports the granvl server timed out at startup | A cold start plus the full tool list can exceed a tight client startup budget. | Retry; if the client exposes a startup-timeout setting, the user can raise it there. |

---

## Glossary

| Term                          | Meaning                                                                                                                                                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Sticky variant assignment** | `pages_variant_<pageId>` cookie pins the visitor to their variant for ~30 days. Prevents flicker.                                                                                                                        |
| **Preview token**             | 128-bit random token per variant; serves the variant's HTML without auth, for QA. In `previewUrl`.                                                                                                                       |
| **`{{THANK_YOU_URL}}`**       | Server-side template token. Substituted with the funnel's TY URL on the active domain.                                                                                                                                   |
| **`_cv` query param**         | Conversion-source-variant. Auto-threaded through internal links + form-submit redirects. The mechanism conversions attribute by.                                                                                         |
| **Honeypot**                  | Hidden form field bots fill but humans don't. Granvl checks `_gotcha`, `website`, `url`, `homepage`, `phone_number_2`.                                                                                                   |
| **Click ID**                  | Platform-specific ID added to ad URLs by the ad network (gclid, fbclid, etc.). Used for server-side attribution + CAPI matching. Every lead carries the visit's click ids as fields, plus `fbc` (Meta's `fb.1.<unix-ms>.<fbclid>` as first captured, the original click time for offline conversion uploads). |
| **`granville_lead_id`**       | Stamped on every vendor-destination submission with `granville_variant_id` / `granville_funnel_id`: the lead's unique id (same as the Lead capture tab), the variant, the funnel. Echo `lead_id` to the qualify webhook. |
| **`ip_address`**              | The visitor's IP, stamped on every vendor-destination submission (fetched from `/api/ip` on the funnel's domain). Map it to LeadProsper's `ip_address` or any CRM field; never stored by granvl.                         |
| **Audience cohort**           | Derived label `{device}_{trafficSource}` — e.g. `mobile_paid_meta`, `desktop_organic_search`. Bots/agents are excluded (return `null`).                                                                                  |
| **AiActivity**                | The user-facing log of every successful MCP tool call. Surfaces in `/dashboard` "Claude Activity" panel.                                                                                                                 |
