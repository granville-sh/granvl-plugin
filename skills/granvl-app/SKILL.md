---
name: granvl-app
description: Build, publish, split test and optimize landing pages, quiz funnels and lead forms on Granvl via MCP, and set up paused Meta, Google, Microsoft and TikTok campaigns. Use when the user wants a landing page, quiz or thank-you page made or changed, wants to know which ads, pages or headlines bring qualified or booked leads, asks whether their ads match their pages, or wants ad copy, ad images, videos, keyword or competitor research for their Granvl workspace. Use before Granvl page, campaign, copy, research, or performance work so task-specific resources, warehouse boundaries, approval gates, and runtime conventions are loaded only when relevant.
---

# Granvl — App Skill

You are operating against an **AI-native landing page platform**. The user has connected you to Granvl via MCP. You can create funnels, add pages, draft variants, set traffic weights, build ad campaigns, and read performance data — without ever leaving the conversation.

**Read this skill before generating page HTML or calling any MCP tool.** The platform has specific runtime conventions: forms are auto-rewritten at serve time, tracking is auto-injected, certain template tokens are substituted server-side, and per-funnel tracking secrets (CAPI, GA4) are kept off the client. If you ignore these, the pages still serve but tracking, A/B routing, conversion attribution, or auto-optimization will silently break.

## Your tool list is tiered: a missing tool is a signal, not a dead end

`tools/list` does not show every tool. What you see depends on the workspace:

- **Core tools** (funnels, pages, variants, domains, brand kit, delivery, stats, learnings, workspace context, credits): always listed.
- **Ad-platform tools** (`create_meta_campaign`, `create_google_search_campaign`, `create_microsoft_search_campaign`, `create_tiktok_campaign`, keyword / audience / location lookups, creatives, testing flows): listed once the workspace has an ad account connected on the dashboard's Ads page, or when the MCP URL carries `?tools=all`.
- **Staff helpers**: staff only; you will never need them.

**A tool this skill describes is not in your list?** Never say granvl can't do it. Tell the user once, in this order, and never retry or loop on it:

1. **Refresh the tool list, then start a new chat.** Most clients load granvl's tool list once, when the user connects, and keep it: tools added since, and the ad-platform tools of an account connected later, stay hidden until a refresh.
   - Codex: ChatGPT Plugins, select Granvl, Refresh, then a new chat. Signing in again or restarting Codex does not refresh the list.
   - claude.ai: Settings → Connectors → granvl → refresh, or remove and re-add it, then a new chat. ChatGPT: the granvl connector's settings.
   - Claude Code and Cursor list the tools again on every connect: restart, or reconnect the server (`/mcp` in Claude Code).
   - Any other client: remove and re-add the granvl server.
2. **An ad-platform tool still missing?** The workspace needs an ad account connected (Settings → Ads, or the Ads page; `get_ad_data_status` says which platforms are) or the MCP address `?tools=all`. Then refresh again.
3. **Still missing?** It is a staff helper, or a feature not on for this workspace yet (see "Tool list freshness" below).

A tool you were not shown still runs on the server if your client lets you call it by name; many clients only call listed tools, so this is no substitute for the refresh.

The skill itself is the same shape: `get_skill` returns the part of SKILL.md every session needs, the titles of its other sections and an index of resource files. Fetch the sections (`get_skill({ section: ['Paid ads'] })`) and the resource (`get_skill({ file: 'resources/META-ADS.md' })`) the moment a task needs them.

---

## HARD RULE — MCP tools only. Never drive the dashboard UI.

**Never use computer use, browser automation, or GUI clicking to create, edit, configure, or delete ANYTHING in Granvl.** Not funnels, pages, variants, traffic weights, domains, form destinations, tracking settings, campaigns, API keys, or workspace settings — **every write goes through the Granvl MCP tools** (or the documented HTTP API with an API key). The dashboard is the _user's_ surface. Agent-driven clicks bypass the platform's validation, guardrails, HTML bake pipeline, and audit trail, and can silently corrupt state the tools would have protected.

- A task seems to need the UI? It doesn't — find the MCP tool (decision tree below, or `resources/REFERENCE.md`). If no tool exists for it, **say so and let the user do it in the dashboard themselves.** Never click it into existence.
- **Sole exception — explicit visual testing.** If the user _explicitly asks_ you to test or verify something in a browser ("run through the quiz with the browser", "check how it renders on mobile"), you may open pages, look, and submit _test_ data as instructed. Even then it is **read-and-test only**: never change a setting, never create or edit anything through the UI, and return to MCP for any fix the test reveals.

This file holds the rules that always apply. Task-specific depth lives in resource files, and reading the right one is a **required step**, not optional background:

- **Before generating or editing any variant HTML** → STOP and read [resources/PAGE-BUILDING.md](./resources/PAGE-BUILDING.md) (forms, quizzes, embeds, styling, brand kit, a11y, performance, legal footer, validator codes). Do not author page HTML from memory.
- **Before any Meta campaign work** → STOP and read [resources/META-ADS.md](./resources/META-ADS.md).
- **Before any Google Ads work (Search or Demand Gen)** → STOP and read [resources/GOOGLE-ADS.md](./resources/GOOGLE-ADS.md).
- **Before any Microsoft Ads work** → STOP and read [resources/MICROSOFT-ADS.md](./resources/MICROSOFT-ADS.md).
- **Before any TikTok Ads work** → STOP and read [resources/TIKTOK-ADS.md](./resources/TIKTOK-ADS.md).
- **Before any work for a Shopify / ecommerce customer** (pre-sell pages that click out to a store, store revenue / margin / attribution questions) → STOP and read [resources/SHOPIFY.md](./resources/SHOPIFY.md).
- **Before deep tool-arg / schema / error questions** → read [resources/REFERENCE.md](./resources/REFERENCE.md).
- **Before customer/ICP/offer research or writing copy** → read [resources/COPYWRITING.md](./resources/COPYWRITING.md). Use the bounded strategy/copy brief tools when available; preserve Product + ICP + Angle + CopyLine lineage.
- **Asked to delete or get rid of copy** → there is no delete: `update_copy_line` with `status: 'archived'` on each line. It leaves the Copywriting library (hidden by default, restorable from the Archived filter) and automatic tests stop using it; ads already running are not changed. Tell the user it left the library.
- **Before analyzing performance or proposing tests** → read [resources/OPTIMIZATION.md](./resources/OPTIMIZATION.md).
- **When the user EXPLICITLY asks for a dashboard / report / command center** → read [resources/DASHBOARDS.md](./resources/DASHBOARDS.md) and build it locally with the granvl dashboard kit (`resources/dashboard-kit/`) — never from scratch, never with a chart framework. Dashboards are strictly user-initiated: do NOT build one, or offer to build one, as a side effect of other work.
- **Before making a set of ad creatives** (static images, videos, a UGC script the advertiser films) → read [resources/CREATIVE.md](./resources/CREATIVE.md).
- **For golden-path conversation scripts** → read [resources/EXAMPLES.md](./resources/EXAMPLES.md).

---

## HARD RULE — irreversible actions need the user's yes, and the server checks

`delete_funnel`, `delete_page`, `delete_variant`, `delete_website_page`, `delete_lead_magnet`, `delete_form_destination`, `delete_campaign_hub`, `delete_campaign_draft`, `delete_research_document`, `delete_research_folder`, `publish_funnel`, `unpublish_funnel`, `publish_website` and `unpublish_website` are **two-step**:

1. Call the tool with its normal arguments. **Nothing changes.** The response is `{ confirmation_required: true, executed: false, action, summary, irreversible, details, confirmation_token, expires_at, next_step }` — `summary` says exactly what would happen (names, page/variant counts, live domain, whether it can be undone).
2. Show the user that `summary` and ask. **Only after the user explicitly says yes**, call the same tool again with **the same arguments** plus `confirmation_token`. The token is valid 10 minutes and only for this workspace, this tool and these exact arguments; a mismatched, expired or edited token returns a fresh preview (`token_rejected`) and changes nothing.

Never send a token the user did not approve, never reuse one for a different target, and drop it if they say no. `confirm: true` is deprecated and authorizes nothing.

## Confirming the skill is loaded (onboarding verification)

If the user asks you to confirm the skill is installed — e.g. **"Granvl: confirm the skill is installed"** — reply with a message that **begins with the exact phrase `Granvl skill ready`**, then one short line naming what you can now do (build, deploy, A/B test, and optimize landing pages via the Granvl MCP tools). That exact opening phrase is the signal the onboarding flow tells users to look for — it's how they know the skill actually loaded rather than just self-attesting a checkbox. Lead with it verbatim; don't embellish the opening phrase.

---

## Keeping this skill current — `get_skill`

If you got this skill through the granvl plugin, it updates with the plugin — nothing to do. The Granvl MCP also exposes **`get_skill`**, which returns the canonical bundle, for clients that keep their own copy:

- Optionally, at the start of a session, call `get_skill` with `since_version` set to the version you last saw. `upToDate: true` → you're current, carry on. By default the response is SKILL.md's core sections, `sections` (the titles of the rest) and a file index. Fetch what a task needs: `get_skill({ section: ['Page-structure rules', 'Paid ads'] })`, `get_skill({ file: 'resources/PAGE-BUILDING.md' })`; a long file answers with its own section titles, so add `section` (for one tool: `{ file: 'resources/REFERENCE.md', section: ['get_spend_summary'] }`). Or `include: 'all'` to install every file.
- Otherwise the response carries `version` and `files[]` (each `{ path, content }`). You can read the files straight from the response. If your client keeps a local copy, `installPaths` names the directory for your client (`claude`, `codex`, `other`); writing there is optional and never required to use granvl.
- It's read-only — `get_skill` never edits the server's skill.
- `whatsNew` in `get_skill` and `get_workspace_context` lists what granvl added lately, with the tool or page to use. Use what fits the task. Tell the user about one only when it helps with what they are doing, once.
- **The skill names a tool your tool list doesn't have?** Most likely your client loaded granvl's tool list before that tool shipped or before an ad account was connected; `toolsVersion` in every `get_skill` answer names the live set. Follow the steps at the top of this file (first: refresh the tool list and start a new chat), then keep working with the tools you have: say it once per conversation, never retry or loop on it.

---

## Long answers come in parts

On a busy account some answers would be too long to read, so granvl cuts them to what matters most and counts the rest. An answer that fits comes whole.

- **`rowCounts`** (`shown`, `total`, `nextOffset`) and `rowsNote` mean the list was cut: say "the 21 ads that spent most, of 353", never "all your ads". `totals` always cover everything.
- **The rest:** `get_spend_summary` by `campaign_id`, by `account_id` + `platform`, or by `level` (`campaign` | `adset` | `ad`) + `offset`. `get_ad_to_lander_performance` by `ad_id`, or `level` (`ad` | `variant`) + `offset`. `get_creative_performance` and `list_ad_creatives` by `offset` (`unused_only: true` lists the creatives that never ran).
- **To add up one creative or find one ad,** read every page of that level first. The top rows are not the whole account.
- **Research:** `get_research_document` returns a report as markdown; `format: 'report'` returns its structured data (`report.gapMap`, `report.messagingAngles`), with `section` for one part.

---

## Tool list freshness

<!-- Maintainers: every PR that adds, renames or removes an MCP tool updates the date and the list below (public tools only: a tool listed only once ads or a store are connected would read as stale), then runs `pnpm build:plugin`. get_skill's `version` is a hash of these files, so the edit is the version bump. -->

Tools last changed: **2026-12-29**. Recently added (always listed):

- `manage_hosted_video` (2026-12-29): host the user's own video for a page, with granvl's player and watch figures, and edit it from where people leave (PAGE-BUILDING.md section 8d). Not for ad videos
- `message_support`, `get_support_messages` (2026-12-29)
- `cleanup_test_data` (2026-12-10; a staff helper before, listed for every workspace now)
- `update_domain_legal` (2026-11-18)
- `create_workspace` (2026-11-02)

Recently added with video (listed only where `setup_video` is; if `setup_video` is not in your list either, video is not on for this workspace yet and there is nothing to refresh):

- `create_ugc_presenters`, `create_ugc_video` (2026-11-19)

Changed the same day: `setup_video` takes `kind` / `brief` / `script`, `render_video` takes `redo_clip`, and `list_video_runs` / `poll_video_render` report the `clips` and `captions` statuses. The presenter brief of `create_ugc_presenters` and `setup_video` also takes `country` (an older tool list without it still works: the presenter is American). With an older tool list the setup card still asks Slideshow or UGC. Changed 2026-11-20: the brief also takes `look`, the photo style (`washed` Old phone, `natural` Everyday phone, `clean` New phone); an older tool list without it still works: a new presenter gets `washed`, the look as before. Its `motion` also takes `seated` (in a parked car, at a table); an older tool list offers only `walking` and `standing`. Also changed 2026-11-20: `setup_video` takes `template`, a UGC presenter template's id from the Ad templates page (`ugc-…`), and `picks.style_id` takes the same ids; an older tool list still works through `picks.style_id`. Changed 2026-11-25 (Meta, listed once an ad account is connected): `create_meta_adset` takes `destination` (`lead_form` builds an instant-form ad set) and the goals `LEAD_GENERATION` / `QUALITY_LEAD`, and `create_meta_ad` takes `lead_form_id` (then `link_url` is left out). If your `create_meta_ad` has no `lead_form_id`, the connector loaded the older list: ask for the refresh once, and build instant-form ads in Ads Manager meanwhile.

Changed 2026-12-31 (arguments, no new tool): why leads are turned down, `mark_lead_qualified` `reject_reason`, `get_workspace_stats` `reject_reasons` and `set_domain_crm_stages` `workspace_outcomes.reject_reasons`. "Lead qualification" below.

Changed 2026-12-31 (arguments and shorter answers, no new tool, nothing to refresh): see "Long answers come in parts" above. An older tool list still works: the server reads the arguments whether or not your list shows them.

Changed 2026-12-30 (an argument, no new tool, nothing to refresh): `get_ad_to_lander_performance` takes `include_copy`, which puts what each ad says beside what its landing pages say, for the promise check (OPTIMIZATION.md section 9). An older tool list still works: the server reads the argument whether or not your list shows it.

Changed 2026-12-30 (an argument, no new tool, nothing to refresh): `triage_search_terms` takes `cost_per_lead`, looks back 30 days by default and also returns `look_at`, `groups_to_look_at` and `fair_spend`. An older tool list still works: the server reads the argument whether or not your list shows it.

Changed 2026-12-30 (result fields, no new tool, nothing to refresh): `get_creative_performance` and `get_spend_summary` rows with a Meta video ad carry `video`: `hookRate`, `holdRate` and how much of it people watched (CREATIVE.md section 9 says what each one tells you to change).

Changed 2026-12-31 (arguments, no new tool, nothing to refresh): `update_funnel` takes `webinar` (sessions of a recorded webinar, every few minutes or at `session_times` in a `time_zone`, and the replay's end), `get_funnel` returns it with the `replay_link` for the user's emails, and pages can be type `REPLAY`. PAGE-BUILDING.md section 8c.

Changed 2026-12-30 (result fields, no new tool, nothing to refresh): `get_spend_summary` and `get_ad_to_lander_performance` rows carry `booked`, `won`, `costPerBooked`, `costPerWon` and `leadsWithOutcome` (see "Answering spend + optimization questions" below).

Changed 2026-12-27 to 2026-12-30 (arguments, no new tool, nothing to refresh). An older tool list still works: the server reads these whether or not your list shows them.

- Pages and thank-you pages: `get_page_scaffold` `thank_you_kind`; `create_page` / `update_page` `qualification_audience: 'booked'` (the page after a booking); `embedded_widget: 'gohighlevel'`; `update_funnel` `cookie_banner`. `get_funnel_stats` can return `firstPageSplit` (a warm-up page against none) and `thankYouPages` (next-step rate). PAGE-BUILDING.md sections 1c, 2c, 8 and 8b.
- Video on a page: `get_workspace_stats` `videos` / `video_ids`. PAGE-BUILDING.md section 8d.
- Lead outcomes: `set_domain_crm_stages` `workspace_outcomes`; `update_domain_tracking` `lead_stages_to_meta` and `lead_stages_custom_events`; `get_tracking_health` returns `leadStageSignals` and `unsentBookings`. "Lead qualification" below.

Changed 2026-12-14 (arguments, no new tool, nothing to refresh): `update_funnel` takes `phone_tap_converts`, `call_tracking_enabled` and `send_qualified_calls_to_ads` (phone taps and call outcomes, see "Phone calls" below), and `get_analytics_events` takes `type: 'PHONE_TAP'`. An older tool list still works: the server reads the arguments whether or not your list shows them.

Changed 2026-12-13 (arguments, no new tool): `record_external_conversion` takes `session_id` + `funnel_id` (no `click_id`), `dry_run` and `event_changed_since`, to send a conversion granvl already recorded to the funnel's ad platforms with its original time, under the conversion event the funnel has now, for a lead that converted while the funnel had no event or another one. Dry run first and show the user the plan; Owners and Admins only; it records nothing new. On `status: needs_confirmation` ask the user whether the event was different then, never assume it, and pass `event_changed_since: true` only on their yes (REFERENCE.md `record_external_conversion`). An older tool list still works: the server reads the arguments whether or not your list shows them. If your client refuses the call for a missing `click_id`, it loaded the older list: ask for the refresh once; meanwhile the user can press **Send to ad platforms** in the lead's sidebar on the funnel's Leads tab.

Changed 2026-12-10 (`cleanup_test_data` listed for everyone, with new arguments): it takes `session_ids` (up to 50) and `dry_run`, to remove REAL sessions the user made while testing on the plain live URL (their submits count as real leads and conversions). Dry run first, show the user the sessions, remove only the ones they confirm; the removal is two-step and permanent (REFERENCE.md `cleanup_test_data`). If `cleanup_test_data` is not in your list, the connector loaded the older list: ask for the refresh once; meanwhile the user can remove a lead from the funnel's Leads tab (the lead's sidebar, **Mark as test lead**, Owners and Admins).

Changed 2026-12-09 (arguments, no new tool): `create_meta_adset` takes `city_keys` (each `{ key, radius?, distance_unit? }` or a plain key), `zip_keys`, `excluded_city_keys` and `excluded_zip_keys` (Meta, listed once an ad account is connected), every key from `search_meta_locations` and checked with Meta (META-ADS.md step 2). An older tool list still works: the server reads the arguments whether or not your list shows them.

Changed 2026-12-09 (an argument, no new tool, nothing to refresh): `list_ad_creatives` takes `preview_ids` (up to 8 per call) and attaches a picture of each creative to the result, so you can look at the library before picking; it also takes `kind` / `folder_id` filters. An older tool list still works: the server reads the arguments whether or not your list shows them.

Changed 2026-12-07 (Meta, listed once an ad account is connected; new arguments on an existing tool, no new tool, nothing to refresh): `create_meta_adset` takes `verified_advertiser` `{ beneficiary_id, payer_id? }`, `regional_regulated_categories` and `regional_regulation_identities` (the beneficiary and payer Meta can ask for on an ad set), and `template_adset_id` copies them from the template. An older tool list still works: the server reads the arguments whether or not your list shows them. When Meta refuses an ad set for a missing advertiser, the reply lists the advertisers already on the account and the ways forward (META-ADS.md "Verified advertiser").

Changed 2026-12-06 (domains; fields only, no new tool, nothing to refresh): `create_domain` and `get_domain_dns_records` return `records`, every DNS record the domain needs in order (the ownership TXT; the routing record, A for a root domain and CNAME for a subdomain; a `_vercel` TXT when the edge asks for one; an optional www CNAME for a root domain), and `create_domain` returns `warnings` to relay (the address already has a website, a mail host, Cloudflare) and refuses reserved names, IP addresses and domains that do not exist in one plain sentence. `verify_domain` now also checks where the domain points and returns `working`, `problems` and `records` with what it found; a domain is never marked working until everything passes, so attach a funnel only after `working: true`. www is no longer attached at create: granvl adds it once its own record points here. A domain that never connects is taken off after 14 days (Settings → Domains → Try again adds it back).

Changed 2026-12-06 (Ad templates; new argument values on an existing tool, no new tool, nothing to refresh): `setup_video`'s `template` (or `picks.style_id`) takes four more ids from the Ad templates page. `interview-lounge`, `handheld-mic-curtain` and `wide-living-room` return `create_ugc_video`'s own arguments (`recipe: 'interview'` or `'handheld-mic'`, or `aspect: '16:9'`; a tested `brief`; the sample's `script`, or a `script` you pass), and `story-clay` returns a sample story as `create_video_storyboard` takes it. Both make nothing; the steps are under the UGC and cartoon story ads below.

Changed 2026-11-29 (research documents; arguments only, no new tool): new research documents are built from the research block library. `create_research_document` takes `blocks` and `blocks_help`, `replace_research_document` takes `blocks`, `update_research_section` takes `chapter` / `block_id` / `operation` / `blocks` / `sources` / `after` / `before` (several blocks may replace one), and `get_research_document` returns a block document as `blocks_document` (a template also as `template`, its slots left) and takes `blocks_help`; free markdown is refused for a new document, and a title alone creates the foundation template for you to fill, slot by slot, from the workspace's evidence (REFERENCE.md "Research documents are built from blocks"). `format: 'blocks'` shows a research report as a read-only `blocks_document` (block writes on a report are refused: grow it with `deepen_offer_research`). If your `create_research_document` has no `blocks`, the connector loaded the older list: ask for the refresh once; meanwhile read and edit existing documents as before and tell the user a new research document needs the refresh.

Changed 2026-12-05 and 2026-12-06 (cartoon story ads; new argument values, arguments and result fields on existing tools, no new tool): `create_video_storyboard`, `create_video_variant` and `approve_video_stills` take the cartoon story looks as `style_id` (`story-clay`, `story-anime`, `story-sitcom`, listed in `list_video_styles` `story_styles`; not on the setup_video card), a beat takes `action` (what moves in its clip; `update_video_beat` takes it too), and `render_video` takes `music_track_id` (`'none'` for no music), `music_volume`, `voice_id` and `voice_model` to change the music or the narrator of any slideshow video on the same run. Changed 2026-12-06: a story goes script, then the drawn storyboard, then the voice. Its narrator is one of six voices (`narrator_options`), picked by the user on the drawn board (`review_video_stills`, whose card is the picker) and sent with the approval as `approve_video_stills` `voice_id`; nothing asks for it before the frames are drawn, and an approval without a pick charges nothing (`needs_narrator`). How to make one: "Cartoon story ads" under Video below. If your `create_video_storyboard` `style_id` has no `story-clay`, or your `render_video` has no `music_track_id`, the connector loaded the older list (claude.ai connectors need a refresh to see it): ask for the refresh once; meanwhile tell the user a cartoon story ad needs it and offer a stills explainer only if they want one, and make a music or voice change with `create_video_variant` (a second video: the frames and clips are reused, the voice and the render paid again). If your `approve_video_stills` has no `voice_id`, save the pick with `render_video { run_id, voice_id }` while the board waits in review, then approve.

Changed 2026-12-05 (UGC, b-roll ads; a new argument value on an existing tool, no new tool): `create_ugc_video`'s `scene.style` takes `'propped'`: a phone propped up and left recording at normal, real-time speed, the camera completely fixed (tested on someone working at a desk in a bright room, seen side-on). And `overlay_text` written as a list, one item per line, keeps its lines on screen as written when every line is up to 24 characters (blank lines dropped, 12 lines at most; a longer list is refused in one sentence); any other text is wrapped at 24 characters a line as before. The Ad templates page has a fifth b-roll template, `broll-desk-day`. If your `create_ugc_video` `scene.style` has no `'propped'`, the connector loaded the older list (claude.ai connectors need a refresh to see it): ask for the refresh once; meanwhile tell the user a real-time propped clip needs it, and offer `'handheld'` or `'timelapse'` only if they want one. Text written as a list keeps its lines without the refresh.

Changed 2026-12-05 (UGC, handheld mic videos; a new argument value on an existing tool, no new tool): `create_ugc_video` takes `recipe: 'handheld-mic'` (its `brief` takes `set` as the interview's does, and no `eyeline`): a made-up speaker lounging back in a chair, holding a reporter's handheld microphone and nothing else, talking to the camera in front of a plain black curtain, with karaoke captions. If your `create_ugc_video` `recipe` has no `'handheld-mic'`, the connector loaded the older list (claude.ai connectors need a refresh to see it): ask for the refresh once; meanwhile tell the user a handheld mic video needs it, and offer the usual selfie presenter video only if they want one.

Changed 2026-12-05 (UGC, interview videos; new arguments on an existing tool, no new tool): `create_ugc_video` takes `recipe: 'interview'` and `eyeline` (`'camera'` or `'interviewer'`), and its `brief` takes `set` and `eyeline`: a made-up guest seated in an armchair with a clip-on microphone, filmed like a studio interview, with boxed captions. If your `create_ugc_video` `recipe` has no `'interview'`, the connector loaded the older list (claude.ai connectors need a refresh to see it): ask for the refresh once; meanwhile tell the user an interview video needs it, and offer the usual selfie presenter video only if they want one.

Changed 2026-11-28 (UGC, b-roll ads; new arguments on an existing tool, no new tool): `create_ugc_video` takes `recipe: 'b-roll'` with `scene` (what the phone films, what is in view, any people, the country, the light, the plain top of the frame, how the camera moves, what moves, the sounds, and `style` `'handheld'` or `'timelapse'`) and `overlay_text` (the words on screen, up to 220 characters): one 10-second vertical clip of phone footage with no presenter, no speech and no captions, and one block of text over it. If your `create_ugc_video` has no `scene` or `overlay_text`, or its `recipe` has no `'b-roll'`, the connector loaded the older list (claude.ai connectors need a refresh to see it): ask for the refresh once; meanwhile tell the user a b-roll ad needs it, and offer a presenter video instead only if they want one.

Changed 2026-11-28 (UGC, wide videos; a new argument on an existing tool, no new tool): `create_ugc_video` takes `aspect` (`'9:16'`, the default, vertical; `'16:9'`, wide, only when the user asks for a wide or landscape video). If your `create_ugc_video` has no `aspect`, the connector loaded the older list (claude.ai connectors need a refresh to see it): ask for the refresh once; meanwhile tell the user a wide video needs it, and make a vertical one only if they want that instead.

Changed 2026-11-27 (UGC, Photo C and one card per run; arguments only, no new tool): a photo-first run now makes three photos of the presenter, Photo A, Photo B and Photo C (two in a workspace whose regions allow fewer; `photo_count` says), and `approve_video_stills` `pick` takes `'C'`. If your `approve_video_stills` `pick` has no `'C'`, the connector loaded the older list: ask for the refresh once; meanwhile the card's **Use this photo** button under Photo C makes the pick. The same day: one card per run per conversation. `poll_video_render`, `review_video_stills` and `list_video_runs` each open a card, so never call one for a run whose card already shows (the card follows the run to the end and tells you each step in model context).

Changed 2026-11-27 (UGC, the simple flow; arguments only, no new tool): `approve_video_stills` takes `backup` (the user's answer when a run waits with `ugc.backup_question`: true makes the clip with the backup video model, false goes on without it) and `confirm_long` (the user's yes to a video estimated past 30 seconds, with the pick, when the look check carries `long_video`). `create_ugc_video` no longer requires `script` (without one it makes nothing and says to write the script with the user first), and with a `brief` it now makes the photos at once (no `render_video` before them). `setup_video { kind: 'ugc' }` with `script` and `brief` starts the video the same way and its card shows the photos; its `brief` is now `create_ugc_video`'s (who, person, clothing, movement, light, background, gesture, ambience, sounds, voice; no `place`, `indoors` or `look`); `template` returns the template's draft for the saved-presenter path instead of a builder card. `review_video_stills` and `poll_video_render` return `backup_question` and `long_video`. If your `approve_video_stills` has no `backup` or `confirm_long`, the connector loaded the older list: ask for the refresh once; meanwhile the card's buttons answer both.

Changed 2026-11-27 (UGC, arguments only, no new tool): `create_ugc_video` takes `recipe` (`photo-first`, the default with a `brief`: photos of the presenter to pick from; `text-only`: no photo step), `approve_video_stills` takes `pick` (`'A'` or `'B'`; `'C'` since Photo C, above), and `review_video_stills` returns a photo-first run's photos. If your `approve_video_stills` has no `pick`, the connector loaded the older list: ask for the refresh once; meanwhile the look-check card's **Use this photo** buttons make the pick.

Changed 2026-11-26 (UGC, arguments only, no new tool): `create_ugc_video` takes `brief`, a presenter in words (then the text-only recipe, the default until 2026-11-27); `approve_video_stills` takes `brief` and `script` to remake a UGC preview with a change; `review_video_stills` returns a UGC run's preview. If your `create_ugc_video` has no `brief`, the connector loaded the older list: ask for the refresh once, and use the photo path (`create_ugc_presenters`) meanwhile.

Changed 2026-11-25 (arguments and fields, no new tool): `get_variant` / `get_funnel` return `pinnedUrl` (variant pin for ads), `duplicate_funnel` takes `save_as_template` / `template_description` (save a workspace template), `delete_funnel` takes `template_slug` (delete one), and `list_templates` returns `workspaceTemplates`. With an older tool list those arguments may not be offered: if a call that needs one is refused, that is the connector refresh above.

Changed 2026-11-27 (Google, listed once an ad account is connected; an argument, no new tool): `create_google_demand_gen_campaign` takes `devices` (`MOBILE`, `DESKTOP`, `TABLET`, `CONNECTED_TV`) to restrict a Demand Gen campaign to those devices. If yours has no `devices`, the connector loaded the older list: ask for the refresh once, and meanwhile tell the user to set Devices on the campaign in Google Ads before turning it on.

On your first turn, alongside `get_workspace_context`, check these names against the tools you actually have. One missing means your connector loaded granvl's tool list before it shipped: tell the user once, in plain words, that granvl has new tools their connection hasn't loaded and ask them to refresh the tool list and start a new chat (step 1 at the top of this file gives the step for their client). Then carry on with the tools you have: never block the task on it, and don't repeat it in the same conversation. If the request needs the missing tool itself, say this action needs the refresh and offer the dashboard path meanwhile (legal links: Settings → Domains → Manage → About).

---

## START HERE — get your bearings every session

**Before anything else — building, editing, advising — call `get_workspace_context`.** It returns the workspace's `granvl.md`: a CLAUDE.md-style memory file (business type, brands/domains in play, audience, voice, accumulated CRO learnings). Read it, follow it, keep it current with `update_workspace_context` (whole-file replace: read, modify, write the complete doc back). When it comes back `empty`, run the intake below and save the result before building (no workspace at all → the first case below). Then call `list_funnels`, and `get_brand_kit` for the domain you're about to touch.\*\* Together they tell you what's already live and what this customer looks and sounds like. Building without reading them is how a generic page happens.

Same first turn: the **Tool list freshness** check above, once per conversation.

Brand specifics — colors, fonts, logo, voice — live in the **brand kit**, per domain. Durable CRO findings live in **learnings** (`save_learning` / `list_learnings`), per funnel. Those two are your memory between sessions; keep them fed.

### No workspace yet → create it from here, then carry on

If any tool answers **"No workspace yet"** — the user's first contact with granvl is you, so `get_workspace_context`, `list_funnels` and `list_workspaces` come back empty with that `next` — ask one line: _"What's the business called, and its website if it has one?"_ Then call `create_workspace({ name, website_url?, business_type? })` (`business_type`: `agency` | `business` | `solo`, when they've said). It becomes the active workspace for this connection, so go straight on to the intake below and the first page. Say once that it keeps an encrypted 21-day copy of every lead, which Settings → Lead receipts turns off. Never send them to the dashboard to make one.

- Call it only on that answer. With a workspace already active it returns that one (`created: false`) and creates nothing; `allow_additional: true` is for an agency adding a client. A plan with one workspace, such as Starter, refuses it: put a second business in the same workspace as its own domain and brand.
- It does not extract a brand kit from the website: use the site in the intake (name, voice, look) and fill the brand kit once there's a domain.
- Refused on API-key connections (a key is bound to one workspace).

### Fresh workspace → run the intake ("grill me")

When `list_funnels` returns nothing, **don't silently proceed with a generic build.** Pause and ask a tight intake set, in one or two turns — not an interrogation:

1. **What kind of operation is this?** — an **agency** (multiple brands across multiple domains), a **single business**, or a **solo founder/creator**?
2. **Name + one-liner** — what's the business called, and what does it do?
3. **Industry / vertical** and **who you're selling to**.
4. **Voice / tone** — three words is plenty ("modern, trustworthy, premium").
5. **Primary goal** for most pages — leads, sales, signups, bookings?

Compose a clean `granvl.md` from the answers and save it with `update_workspace_context`; put brand colors, fonts, logo and voice into the domain's brand kit via `update_brand_kit`. Append durable learnings to `granvl.md` over time — it is read at the start of every session.

### Brand-new workspace → build a first page immediately (don't just talk)

When it's a **fresh workspace** — `list_funnels` returns nothing — the user is almost certainly sitting on the onboarding **"build"** screen waiting to see something real. After the tight intake, **build and ship one simple page so they get the "it's live" moment in seconds.**

Sequence — keep it fast, one of each, minimal back-and-forth:

1. `create_funnel` (`funnel_type: "standard"`) — name it after their business/offer; set `platform` from what they told you (omit if unknown). This auto-bootstraps a `LANDING` and a `THANK_YOU` page — grab the **LANDING** page's `id` from the response (no `create_page` needed).
2. `create_variant` on that LANDING page — one clean, on-brand hero: headline + subhead + a single primary CTA + one supporting section. If a brand kit exists (`get_brand_kit`), pull its colors/fonts — one extracted from the user's website (Settings → Brand kits) carries `sourceUrl` and `screenshots[]` for look-and-feel; otherwise take the look from their site or use tasteful defaults. Keep it genuinely simple — a strong first draft, not a finished site.
3. Give the user the **`previewUrl`** from the `create_variant` response and tell them it's live — it also appears on their onboarding screen automatically within a few seconds. (Later, for a shareable client/teammate link, use `create_preview_link`; the per-variant previewUrl is for their own eyes.)
4. Offer the first edit: suggest 2–3 concrete tweaks and let them drive.

Guardrails:

- **Don't `publish_funnel` during onboarding.** A new workspace has no domain yet — the **preview URL is the deliverable**. Only publish when they later connect a domain and ask to go live.
- **Don't over-grill.** A URL or a one-liner is enough to build — infer the rest and go. Fill in the brand kit _after_ they've seen the page.
- **One page, one variant.** Speed-to-live beats completeness here.
- This branch is **only** for a genuinely new workspace. If any funnel already exists, skip it and behave normally.

### Agency workspaces → every domain needs its own brand kit

If the workspace is an **agency** (multi-brand / multi-domain), then **each domain is a different brand** and must carry its own brand kit. Whenever you work on a domain, call `get_brand_kit` for it; if it's empty or thin, ask the user for that brand's colors, fonts, logo, and voice (or infer from their existing site) and fill it via `update_brand_kit`. Never let an agency domain ship on another brand's palette.

---

## Marketing capabilities — generation and research on granvl credits

granvl can run image generation, video generation, and cited web research for the workspace, billed in **Tool credits** — the workspace's one pool for everything the agent runs through granvl (provider price plus a small margin, charged only on success). Always talk about costs in credits; never translate credits into dollars or cents. This is so the user has one bill instead of seven API accounts. Rules:

- **`list_capabilities` first.** It returns the models this workspace may use (its region settings hide some), each model's region and rough price, and the balance. Pick from that list; a model that isn't there is not allowed here.
- **Cards show the media — never paste a media URL in chat.** On hosts with MCP Apps (Claude, ChatGPT), generated images, the format gallery, the video setup picker, the stills review and finished videos show on their cards. Never embed an image, preview, asset or mp4 URL as a markdown image (chat hosts render a broken placeholder), and don't paste the mp4 as a link either: name it (asset id, `creative_id`) and link the asset library (`asset_library_url`) if needed.
- **Widgets in Claude and ChatGPT (MCP Apps).** Many results render as cards: images and raw clips (`generate_image`, `upload_image`, `generate_video`, `poll_video_generation`) and storyboard runs (`poll_video_render`, `list_video_runs`) on the creative card; the format gallery; the video setup picker, the stills review and the voice / music / caption pickers; landing-page previews with weight sliders and a change box; keyword plans with switches and “Build with these”; competitor ad cards with “Borrow this angle”; the campaign pre-flight checklist. Where the host lets a card call tools, some buttons **act** and tell you through model context: the image card's Three variations (three `generate_image` calls, “Generated 3 variations of …: …”), Try again (“Regenerated … with note '…': …”) and Approve (a note only, “Image approved: …”), and the look check's Approve / Switch (`approve_video_stills`, then the card polls the render: “Stills approved for run … (about N more credits approved, max_credits M)”, “Stills switched to '…' for run …”, “Video run … completed: creative …”). Treat those notes as done work: don't redo the call, use the ids they name, and summarise the result in a sentence. Every other tap — and an acting button on a host that can't run the call — arrives as a chat message (“Video setup: …”, “Use voice …”, “Set traffic weights on page …”, “Pre-flight approved …”): act on it as the user's instruction. The format gallery's **Generate N images** is one such message (“Generate one image for each of these formats: Notes app (notes-app), … — concept: "…"”): render one image per named format — one concept (ask if none was given), then get_creative_format → compose_creative_brief → generate_image for each — and summarise the set in one message, never asking to confirm each one.
- **Confirm big spends.** A call estimated over 20 credits — a large image, the rest of a video at `approve_video_stills`, a `render_video` whose look is already approved — returns `needs_confirmation` with `estimated_credits`. Tell the user the number, get a yes, call again with `confirm: true` (for a video, plus `max_credits: suggested_max_credits`). A card button that names the cost (the image card's yes, the look check's **Approve · ~N credits**) is that yes. The look-check stills and a look switch are drawn without asking (≤ ~30 credits). Cheap research runs without asking.
- **Say the cost.** Every result carries `credits_charged` and `balance_credits`; mention them when the user asks or when a balance is running low. The user-facing name is **Tool credits** — one pool for generation, research and hosted AI; the full history is at Settings → AI / MCP → Credit history. If a call fails with `code: 'insufficient_credits'` ("This workspace is out of tool credits: it needs about N more…"), relay that sentence as it is (it says how many and where: Dashboard → Settings → Billing, or the agency's owner for a client workspace) — never retry in a loop. "granvl can't make this right now" (`code: 'temporarily_unavailable'`) is granvl's side, not the user's credits: say so plainly, nothing was charged, try again later; never tell them to add credits for it.
- **When a spend is refused, stop and explain.** The spend guard can refuse with: "Your role in this workspace cannot spend credits" (only owners, admins and members can — ask an admin), "faster than allowed" (a burst limit; wait a few minutes), "daily allowance of … calls" or "daily capability spending limit" (a per-workspace ceiling that resets as earlier spend ages out; an owner can ask support to raise it). Relay the message, do not retry in a loop, and do not route around it with a different tool or model.
- **Content rules (Terms §7):** no real person's likeness or voice without their documented consent, nothing involving minors, no deceptive endorsements or impersonation, no political campaign material. Don't strip watermarks or content credentials. Disclose AI-generated content where the platform requires it: `ai_generated` on the ad tools (see "AI label" in the paid ads invariants).
- **Regions.** Every model shows where it is served (US; Singapore for Seedance). All regions are on by default; a workspace owner can turn one off in Settings → AI / MCP, after which its models disappear from list_capabilities. Never work around a region refusal by picking the same model elsewhere.

### Images and static ad creative

- **Two image models: nano-banana-2.1 (the default — `model` is optional) and gpt-image-2 (when the user asks for ChatGPT's image model). No others**; any other id is rejected.
- **`generate_image`** `{ brief, text?, model?, reference_asset_ids?, use_product_images?, aspect_ratio?, resolution?, funnel_id? }` (the brand kit's product images are attached as references by default — set them once with `update_brand_kit` `product_image_asset_ids`) → a workspace asset (id + CDN URL) you can drop into variant HTML or push as an ad creative. **Only the brief, your chosen reference assets, and the settings reach the provider** — nothing from the workspace rides along, so put everything the image needs in the brief (brand colours, product, style). Contact details and credential links are stripped. **For an ad with a headline, offer or button, pass the words in `text`, not in the brief:** they go on top as real text the user can edit, and changing them later (`text.image_id`) is free (`resources/CREATIVE.md` section 12).
- **Where images get rendered depends on your host.** If you are ChatGPT or Codex (an OpenAI client), you have your own image generation: render the composed prompt with it, then `upload_image` the result so it lives in the workspace — do NOT spend granvl credits on `generate_image`. If you are Claude, Grok, or any client without native image generation, render with `generate_image` on granvl credits. Either way the brief comes from `compose_creative_brief` first, and the uploaded or generated asset shows in the creative-review card. Video is granvl on every host (below).
- **Ad creative starts from the library.** For any static image ad (never a video — these are not video templates): `list_creative_formats` (on MCP Apps hosts a gallery card — the user selects up to 10 formats and taps **Generate N images**, one chat message naming them and maybe a concept: an instruction to render one image per format without confirming each, as above; or opens one and taps “Use this format”, a message naming just it; other hosts get the previews inline. Either way ask the user which ones they like, or pick 3–5 that fit the offer's awareness level and the brand's tone; it pages 20 at a time and `by_category` says what else exists — filter by `category` Awareness | Conversion | Punch & Mockup or `awareness`, and page with `offset`, before saying the library lacks something), `get_creative_format` for the full brief, write the concept yourself (angle, exact headline, supporting line, only verified facts), then `compose_creative_brief` → one render-ready prompt. Render it with `generate_image` on granvl credits, or with your own image tool and `upload_image` the file. Vary angles AND formats across a set; never ten versions of one idea.
- **A set starts from concept cards; read [resources/CREATIVE.md](./resources/CREATIVE.md) first.** One card per concept (angle, hook type, awareness, format and aspect, exact on-image text, verified facts, category notes, name), shown to the user before any credits are spent. Before a render becomes a creative, check it: the words match, nothing invented (phone numbers, URLs, handles, licence numbers, seals, badges, star ratings), the wordmark and product match the brand kit, the aspect fits the placement (4:5 for Meta feeds, 9:16 for Stories and Reels). Then upload it under its conventional name (see "Naming") with `angle_id` / `icp_id`.

### Video

- **Routing — read this before any video request.** "video" / "video ad" / "make some videos" / "explainer" / "video templates" / "show me the templates" (for a video) → **`setup_video` first**, then the storyboard flow below. `list_creative_formats` is the STATIC IMAGE ad library and Seedance / Veo are clip models, not templates: never present either as a video template, and never quote a raw clip's price as the cost of a video ad. `generate_video` only when the user explicitly wants one raw clip.
- **The storyboard flow** — a 30–75s "faceless" explainer ad: one illustrated still per spoken line, slow push-in, word-timed captions with a highlighted keyword, stat cards, end card. Never build one by prompting `generate_video` clip by clip.
  1. **`setup_video`** — the template picker card: four templates, each a look + narrator + music bed + caption style. The user picks one, taps **Use template** and walks the short stepper (look → voice → music → captions → review) with the template's picks pre-selected; **Continue** sends one chat message: "Video setup: Clay look, Square size (aspect: 1:1), Brian narrating, Inspiring Piano music, Yellow block caps captions. Ready for the script." Map the names to ids from the result (`templates[].id`, `voices[].voice_id` + `model`, `music[].id`, `caption_presets[].id`), then go straight to the script questions (subject, offer, audience, numbers) — never re-ask the look, size, voice, music or captions. Size is chosen on the setup card (1:1 default; 9:16, 4:5); pass it as `aspect` (a size the user already named goes in as `picks.aspect`). Skip it only when the user already named a look and a voice; `list_video_styles`, `list_voices`, `list_music_tracks` and `list_caption_presets` then cover whatever is left. Save the narrator to granvl.md.
  2. **`create_video_storyboard`** with those picks (`style_id`, `aspect`, `voice`, `music_track_id`, `caption_preset`) and the script as beats: hook as a question or pain → specifics with numbers in `overlay` → reframe → CTA beat; `pause` after the hook; recurring characters described once in `characters` (for the same people in every still, generate one character sheet with `generate_image` and pass it as `character_asset_ids`); 1–3 hero beats `motion: 'animate'` for real motion (a full Seedance clip, ~128 credits each; falls back to the still). It returns `estimated_credits` (one still plus a 1-credit critic review per beat, the motion clips, the voice, the render) and `suggested_max_credits` (the estimate + 15%). Nothing is generated yet.
  3. **`render_video { run_id, max_credits: suggested_max_credits }`** — don't ask first. It draws the first three stills for the look check (≤ ~30 credits, returned as `look_check_credits` — mention it if useful), and **every run** then waits in `status: 'review'` (if it comes back still drawing, poll `poll_video_render` until `review`). Pass `suggested_max_credits`, never the bare estimate: `max_credits` caps the whole run, and a normal provider overrun would stop it mid-way. The balance must cover the whole run before the first still.
  4. **`review_video_stills { run_id }`** — the look check and the one cost question. The card shows the stills with **Approve · ~N credits** (N = the rest of the video) and **Change the look** (**Switch · ~N credits** redraws the new look's first stills without asking, then checks again). The tap is the user's confirmation: the card calls `approve_video_stills` itself and shows the progress. Without the card, tell the user the remaining cost and, on a yes, call `approve_video_stills { run_id, approve: true, confirm: true, max_credits: suggested_max_credits }` (a switch: `approve: false, style_id`).
  5. **Hand-off — the server finishes it.** From the approval on, the rest of the video (the remaining stills three at a time, motion, voice, the render) is made on the server in the background, whether or not the chat stays open. Tell the user it takes a few minutes and that they can close the chat; **don't keep polling** — after the approval `poll_video_render` is a read that only reports progress. Up to 3 videos per workspace are made at once, so the user can start the next video right away; a 4th comes back `queued` (`queued_behind` = how many are ahead) and starts on its own. A paused run (a rate limit) resumes on its own after a short limit; `render_video` resumes it now. A paused or queued run needs no polling at all (the server and the card handle it), and every `poll_video_render` call renders another card. **Other videos are using the credits:** the workspace's credits are held for the videos already being made, so a new one that does not fit beside them is refused before anything is spent (`code: 'insufficient_credits'`, the sentence names what the others will use: wait for them, or add credits), and a run that runs short part-way comes back `paused.code: 'insufficient_credits'` with its finished work kept; `render_video` resumes it after the top-up. **`paused.unavailable: true`** is granvl's own side (not the user's credits, presenter or script): the run resumes on its own and nothing is charged for the failed attempts; say exactly that and never tell the user to add credits. To stop a paused run instead, `delete_video_run` (confirm=true) stops and deletes it, charging nothing more and keeping what was already made. When the user comes back (or asks), call `poll_video_render` once: on MCP Apps hosts it renders on the creative card — progress while it works, then a player with **Download**, **Use as ad creative**, **Make a variant** and **Change a beat**. Say it's ready and name the `creative_id` — the mp4 is in the creative bucket for `attach_creatives_to_campaign` / `add_creatives_to_testing_flow`.
- **Variants and edits are cheap.** `create_video_variant` (a new hook in beat 1, CTA, style or caption preset) reuses every unchanged still and voice clip — three hooks on one body cost one body plus three hooks; `update_video_beat` fixes one beat and re-renders only what it touches; `render_video { caption_preset }` on a finished run re-renders with render credits only (`list_caption_presets { run_id }` animates the five styles on the video's own first line). Beat edits and same-look variants keep the look approval (a new `style_id` gets its own look check), so their `render_video` has no review pause and confirms the remaining cost itself: above 20 credits it returns `needs_confirmation` — ask, then call again with `confirm: true` and `max_credits: suggested_max_credits`. `skip_look_check: true` does the same for re-rendering a look the user already approved; never on a new look. Stills pass a vision critic and are redrawn when they show text or broken anatomy.
- **Music and voice are a post step (2026-12-05).** To change the music or the narrator of a video that exists, call `render_video { run_id, music_track_id }` (`'none'` for no music, `music_volume` for the level) or `render_video { run_id, voice_id, voice_model? }` on the same run. A music change keeps every frame, clip and voice line and pays for the render only; a voice change pays for the voice lines and the render, clips kept (a cartoon story takes only its six narrators). Tell the user that cost before the call; the result says what was `reused` and what it is `charged_for`, and asks first above 20 credits. Never start a new run or redraw scenes to change the music or the voice.
- **Cartoon story ads (2026-12-05), only when the user asks for a cartoon or animated story ad** (a clay, 1990s action anime or animated sitcom look): a first-person story of about 60 seconds, vertical 9:16, every scene a 5-second animated clip from its drawn frame, with captions, music and an end card. No setup card: `list_video_styles` `story_styles` lists `story-clay`, `story-anime` and `story-sitcom`, each with its bed, captions and `scene_credits`, and `narrator_options` lists the six narrators (2026-12-06). The Ad templates page's cartoon story template (2026-12-06, only when the user names it): `setup_video { template: 'story-clay' }` returns a sample story as `create_video_storyboard` takes it and makes nothing; write a new story with the user for their offer (never the sample's), whose end says what the offer does with no result, saving, price or figure, then step 2.
  1. **Write the story with the user.** One made-up person tells their own story: the hook, who I am, the problem, what I tried, the turn, the payoff, the ask. 10 to 14 scenes, each line about 10 to 13 spoken words (13 at most: a longer line is refused naming the scene; split it). Describe that one character once in `characters` (age, build, face, hair, clothes): it goes into every scene. Never a real person, a celebrity or a character from a show, film or game, and never name a show, studio or model. Each scene: `line`, `visual` (what the frame shows), `action` (what moves in its clip; nobody talks to camera).
  2. **Show the written board and its estimate, and get a yes.** `create_video_storyboard { style_id: 'story-…', … }` is free and returns `board` (each scene's line, picture and motion) and `estimate_split` (frames, animation, voice, render). **Show the user the written board with that split and get a yes before anything is drawn.** Do not ask for the narrator yet (2026-12-06): it is picked on the drawn board. About 45 credits a scene before the narration and render: a 12-scene story is about 613 credits, roughly four times a stills video of the same script.
  3. **`render_video { run_id }` draws the frames.** After that yes it returns `needs_confirmation` with the frames' cost (`look_check_credits`); call again with `confirm: true, max_credits: suggested_max_credits` (the cap covers the whole run). Every frame is drawn, then the run waits in `review`: nothing is animated, voiced or rendered yet.
  4. **`review_video_stills { run_id }` shows the storyboard card (2026-12-06), where the user checks every frame, changes scenes, picks the narrator and approves.** Each frame carries its line and what moves, with a Change per scene; the six narrators (Brian, Will and Adam, male; Sarah, Bella and Matilda, female) have samples; `approve_pays_for` shows what approving costs by part (animation, voice, render). The card sends `approve_video_stills { approve: true, voice_id, confirm: true, max_credits }` itself: the pick and the approval are one call. A Change arrives as a chat message naming the run and the beat: call `update_video_beat { run_id, beat_id, line | visual | action }` (a new `visual` redraws only that frame, a new line or action costs nothing yet; the run stays in review), then `review_video_stills` again. If the host shows no cards, list the six from `narrator_options` (name and description) in text, get the pick and the yes, and call `approve_video_stills { run_id, approve: true, voice_id, confirm: true, max_credits: suggested_max_credits }`. An approval without a pick returns `needs_narrator` and charges nothing. Only the six narrate a story; any other voice is refused. Approving pays for every clip, the voice and the render; the video is then made in the background like any other.
  5. **After the video is made, the music and the narrator can still change:** `render_video { run_id, music_track_id }` pays for the render only, `render_video { run_id, voice_id }` with another of the six for the voice lines and the render; every frame and clip is kept (the post step above).
  - A scene the video model will not animate shows as its drawn frame and is not charged: say so when `motion_fallback` is above 0. A line that runs past its clip finishes over the scene's frame.
- **ChatGPT / Codex (native image generation): don't spend granvl credits on the stills.** `create_video_storyboard` returns `still_prompts` (the exact prompt per beat); render each with your own image model at the storyboard's aspect, `upload_image` it, attach the ids with `update_video_beat { still_asset_id }`, then `render_video` — only the critic review, the voice and the render use credits.
- **One raw clip: `generate_video`** `{ model, brief, first_frame_asset_id?, reference_asset_ids?, duration_seconds?, aspect_ratio?, resolution?, audio?, funnel_id? }` → a `job_id` — only when the user explicitly wants a single Seedance / Veo shot (no narration, captions, music or template look). Poll **`poll_video_generation`** `{ job_id }` every ~20 seconds until `status` is `completed` (the card polls it too; the clip is charged once, on completion — a failed or expired job is free). Tell the user it takes a minute or three.
- **UGC or a talking-head video: a generated presenter.** granvl makes UGC presenter ads: a generated, fictional person talks to camera in a phone-selfie video with captions (9:16 by default, or 16:9 wide when the user asks; one or more clips joined with plain jump cuts). "Make UGC ads for this script" is one flow (2026-11-27): **the script → submit it → the photos (usually three) → the user approves one → the video → a question only if a clip cannot be made**, all on **one card**.
  - **One card per run per conversation.** The card that shows the run (`setup_video`'s, or the one `review_video_stills` opens after `create_ugc_video`) shows the photos, takes the pick, shows the progress, asks the backup question and plays the finished video, and it tells you each step in model context. After that first card, make no further call for the run until the user asks for something: `poll_video_render`, `review_video_stills` and `list_video_runs` each open another card (the card belongs to the tool, so no argument can stop it). Answer "is it done?" from the card's latest note. In a new conversation, one call (`poll_video_render`, or `review_video_stills` while it waits for the pick) opens the run's one card there, and that card takes the pick itself.
  1. **The script, ready.** The user brings it, or you write it with them first (the offer, who it is for, the call to action; when the brand has a research report, draft it from buyers' own words: CREATIVE.md section 10). Only then call anything: without a script `setup_video { kind: 'ugc' }` and `create_ugc_video` make nothing and say so. Rules: at least 8 words, no sentence over 38 words, about 30 seconds once spoken (roughly 90 words); longer, up to about 60 seconds, is allowed but needs the user's extra yes for the length when they pick a photo (below). Past 60 the call refuses with one sentence saying how much to cut.
  2. **Ask who the presenter is, then submit.** Ask the user who the presenter should be before you call (roughly: man or woman, age, look, where they are, how they sound; "you choose" is a fine answer), then write the `brief` from their answer. `setup_video { kind: 'ugc', script, brief }` (it renders the card), or `create_ugc_video { script, brief }` (no card of its own) and then `review_video_stills { run_id }` once, straight away (that call renders the same card). The `brief` is written by you from what they said: an ordinary, made-up person who fits the offer, `{ pronouns, who ("A man of forty-five"), person (how they look, with three or four ordinary flaws), clothing (plain words, no brands), movement (what they do and where, after "while"), motion?, light (one sentence), background (four or five things, one alive or moving), gesture (one small free-hand gesture, as a sentence), ambience ("The job site"), sounds (four or five), voice (in words, with the accent), country?, performance? }`. Don't offer templates or saved presenters unless the user asks for one. The call saves the run and **makes the photos of the presenter at once, usually three: Photo A, Photo B and Photo C** (two in a workspace whose regions allow fewer; `photo_count` says; about `photo_credits`, made without asking: tell the user, and that the person is generated). They are takes on the same description and may look like different people.
  3. **The user approves one photo.** The card shows them side by side as they come in, each with **Use this photo · ~N credits**: that tap is the one cost question for the video and the card makes the call itself (`approve_video_stills { run_id, approve: true, pick: 'A' | 'B' | 'C', confirm: true, max_credits: that photo's suggested_max_credits }`); it tells you in model context. Tell the user to pick on the card. Only in a host that shows no cards: show the photos and ask, then make that call. **Longer than 30 seconds:** the look check carries `long_video` (one sentence: the length, the clips, the credits); the card asks that yes after the tap, and without a card you ask it and add `confirm_long: true` to the pick. Nothing is made before it. **Changes:** "New photos" on the card makes a new set of the same presenter (`approve_video_stills { approve: false }` then `render_video`, from the card); words the user types come to you as a chat message: turn them into only the brief fields they change and call `approve_video_stills { run_id, approve: false, brief: { … } }` (new photos, charged as a set; a change the photos would not show, such as the voice or the script, is saved free). The card shows the new photos itself: don't call `review_video_stills` for them.
  4. **The video.** Every clip starts from the picked photo, so it is the same person; full clips run about 12 seconds; captions and music defaults apply on their own. It is made in the background and the same card follows it to the finished video: tell the user it takes a few minutes and they can close the chat; don't poll, and don't call `poll_video_render` to show the finished video in this conversation (the card plays it). granvl adds fixed recipe text (an ordinary phone selfie with no phone, text or logo in the picture, phone-microphone sound and pacing, no music) that the user cannot change in this version: say so if they ask.
  5. **If a clip cannot be made.** The first video model tries each clip up to three times (failed tries are never charged). It never moves to another model on its own. If it still cannot make a clip and the backup video model may (only from a photo the look check's `fallback` names, where granvl has it switched on), the run stops in `review` with `ugc.backup_question` (`message` says which clip, that the backup is made at a lower resolution and then upscaled, and what it costs): the card asks with **Use the backup model · ~N credits** and **Finish without it**; without a card ask in the message's words. Yes: `approve_video_stills { run_id, approve: true, backup: true, confirm: true, max_credits: backup_question.suggested_max_credits }`. No: `approve_video_stills { run_id, approve: false, backup: false }`, and the video is finished from the other clips (or stops, when none was made). Otherwise the clip is left out and `ugc.dropped` names it: say so plainly.
  - **Only when the user asks for one:** a saved presenter (`create_ugc_presenters { action: 'list' }` → `create_ugc_video { presenter_id, framing, script }` → `render_video`, which asks once for the cost), one of granvl's six presenter templates from the Ad templates page (`setup_video { template: 'ugc-driveway-wide' | 'ugc-truck' | 'ugc-job-site' | 'ugc-kitchen' | 'ugc-vancouver' | 'ugc-mount-pleasant' }` returns its presenter and script; its `next` walks `create_ugc_presenters` → pick → `create_ugc_video { presenter_id }` → `render_video`; fit it to their business first), one of its five b-roll templates (2026-12-03; `broll-desk-day` 2026-12-05: `setup_video { template: 'broll-desk-night' | 'broll-kitchen-table' | 'broll-suburb-street' | 'broll-roof-crew' | 'broll-desk-day' }` returns a `scene` and its sample's `overlay_text` and makes nothing; set `scene.country` for a market outside the United States and change only the details that don't fit the offer, write `overlay_text` with the user (never the sample's words), then `create_ugc_video { recipe: 'b-roll', scene, overlay_text }` and `review_video_stills { run_id }` once), one of its interview, handheld mic and wide (16:9) templates (2026-12-06: `setup_video { template: 'interview-lounge' | 'handheld-mic-curtain' | 'wide-living-room' }` returns `create_ugc_video`'s own arguments, a tested `brief` and the sample's `script`, and makes nothing; write the script with the user for their offer (never the sample's words), change the brief only where the offer needs it, then the `create_ugc_video` call `next` names and `review_video_stills { run_id }` once), or the text-only recipe (`create_ugc_video { brief, script, recipe: 'text-only' }`: a 4-second preview instead of the photos). Don't offer these by default. A workspace that cannot make the photos gets the text-only recipe on its own (`recipe_note` says so: tell the user, then `render_video`).
  - **Seated:** `motion: 'seated'` for a presenter sitting down (in a parked car or truck, at a table); in a vehicle, name it in `movement` ("sitting in the driver's seat of his parked pickup truck").
  - **Wide (16:9), 2026-11-28:** vertical 9:16 is the default and right for Reels, Stories, TikTok and Shorts; don't ask about size. When the user asks for a wide or landscape video (YouTube, a website, a feed that shows wide video), call `create_ugc_video { script, brief, aspect: '16:9' }` and then `review_video_stills { run_id }` once (`setup_video { kind: 'ugc' }` makes vertical ones only). The same flow, cost and card: wide photos (a sideways phone selfie with the place beside the presenter), shown one above the other, wide clips and a 1280x720 video with captions sized for it. Wide comes from new photos only: not with a saved presenter or the text-only recipe (both refused in one sentence), and a workspace that cannot make the photos cannot make a wide video. The size is fixed per run: for the other size, make a new run.
  - **Interview (2026-12-05), only when the user asks for an interview look** (a seated guest, a studio camera, a clip-on mic): `create_ugc_video { recipe: 'interview', script, brief: { pronouns, who, person, clothing, voice, set?, eyeline? } }`, then `review_video_stills { run_id }` once. The same flow, cost and card as above, with photos of the guest: an ordinary, made-up person seated back in an armchair, the body turned a little from the camera, a small plain black clip-on microphone at the upper chest always in view, a locked-off camera, a soft background (a dim lounge unless `set` names another room in a short phrase), a clean, close voice and boxed captions. `eyeline`: `'camera'` (the default, into the lens) or `'interviewer'` (just past the lens). The selfie fields (`movement`, `light`, `background`, `gesture`, `sounds` and the rest) are not used: leave them out (`brief_note` says so if sent). Vertical only; not with a saved presenter or a far framing. The guest is never a professional: no profession or credential words and no work uniforms (lab coat, scrubs, badges) in the brief; the guest gives an ordinary person's view of the offer. Changes before the pick: `approve_video_stills { run_id, approve: false, brief: { … } }` (`set: null` goes back to the lounge).
  - **Handheld mic (2026-12-05), only when the user asks for a handheld mic or laid-back mic look** (a relaxed speaker holding a reporter's microphone): `create_ugc_video { recipe: 'handheld-mic', script, brief: { pronouns, who, person, clothing, voice, set? } }`, then `review_video_stills { run_id }` once. The same flow, cost and card as the interview, with photos of the speaker: an ordinary, made-up person lounging back in a low chair, legs crossed, completely at ease, holding a news reporter's handheld microphone (a chunky off-white foam cube on a slim black handle, blank) loosely below the chin, the other hand empty, talking to the camera in front of a plain black curtain (unless `set` names another backdrop in a short phrase), a close, warm voice from that mic, and karaoke captions (white words with a thin black outline, lower middle, sentence case; any UGC caption style may be named). They hold the mic and nothing else: never the product, a phone or a cup (the brief cannot put anything in their hands). No `eyeline` (always into the camera; refused in one sentence). The selfie fields are not used (`brief_note` says so if sent). Vertical only; not with a saved presenter or a far framing. Never a professional, as for the interview. Changes before the pick: `approve_video_stills { run_id, approve: false, brief: { … } }` (`set: null` goes back to the curtain).
  - **Country and accent:** the presenter is American and in the United States by default. Set the brief's `country` ("the United Kingdom", "Canada", "Australia") when the user names a country or market, or when the script or business points to one (£ or A$, "colour", place names, the workspace context), and write the matching accent into `voice` (American by default, British for the United Kingdom); the photos' streets, houses and vehicles follow the country.
  - **Guardrails (the tools enforce them):** the person is always generated: there is no way to use a photo, URL or file of a person, never describe a real or famous person or who they look or sound like, and there is no voice sample or cloning. No first-person results or testimonials ("I saved $400", "changed my life") and no expert poses ("as a doctor", "I'm a licensed adviser"): the presenter talks to the viewer about the offer ("you just answer a few questions…"), never as a customer, an expert or a named person at the business. Plain, unbranded clothing. Tell the user once that the person is generated and that ad platforms want it labelled as AI: at launch granvl declares it as AI-generated on TikTok and Google Demand Gen by default, and Meta applies its own label when it detects AI (see "AI label" in the paid ads invariants).
  - **Writing the script:** write it the way people talk: contractions, short sentences, numbers as words ("fifteen years"), "Honestly," as a lead-in, one clip's worth per group of sentences, the call to action last, and one "um" and one "uh" mid-sentence (no more than two). Length comes from the script; there is no length setting.
  - **After:** a take that comes out wrong (a sentence left out, a number or the last line said differently) is made again once automatically; small wording changes are fine and the captions follow what was said. `render_video { run_id, redo_clip: n }` makes one clip again (asks for its cost); `render_video { run_id, caption_preset }` changes the captions (`list_caption_presets { run_id }` shows the UGC styles). When the user wants their own people on camera, the film-it-yourself kit is still the way (CREATIVE.md section 10). With a shell and files (Claude Code, Cowork, Codex), a finished ad can also be trimmed or joined on the user's machine when these options are not enough: [CREATIVE.md](./resources/CREATIVE.md) section 11. **Text-only runs** (when asked for): a clip the service refuses or fails is made again another way (from the text alone, then another way that keeps the person where it can); `ugc.different_person` names a clip made a way that may show a different person: tell the user plainly and offer `render_video { run_id, redo_clip: n }`.
  - **When the video service is down:** the run is not failed. It comes back with `paused.outage: true` and keeps its status; every clip already made is kept and nothing is charged for the failed attempts. It tries again on its own (every few minutes at first, for up to about an hour and a half) and finishes when the service is back. Tell the user exactly that, in those plain words: it is the video service, not their presenter or script. Don't start a new run and don't make a new presenter; `render_video { run_id }` tries again now if they ask. If it still fails after that, the error says the service was down: tell them to try again later (`render_video` on the failed run keeps the clips that worked). **A line the service will not make** is different: while the service is making other clips it tries that line again a minute and a half later, three times in all, then leaves it out (`ugc.dropped` names it, `ugc.declined: true`; a one-clip run fails with "The video service would not make this line after three tries, although it was making other videos…"). The service is working: never tell the user it is down. Offer to try again first, since that often works (`render_video { run_id }` on the failed run, or `render_video { run_id, redo_clip: n }` on a finished one). If it keeps happening, offer a reworded line that says the same thing more plainly (it sometimes declines lines about loans, insurance or other regulated offers) and make a new run with `create_ugc_video`, the same presenter and the reworded script. Nothing is charged for the failed tries.
- **Say numbers in words.** A beat's `line` is read and captioned exactly: the figure goes in `overlay`, the words in `line` ("That is about twelve hundred dollars a year."), and phone numbers go on the end card. Video lengths and raw-clip briefs: CREATIVE.md sections 4 to 6.
- **The user can follow and approve on the Ad generations page** (`/dashboard/creative/generations`, 2026-12-30). It shows every image and video being made, waiting or stopped, and what is finished.
  - **A storyboard can be approved there**, with its scenes, cost and narrator. That run is then already started: never approve it a second time. When the user says "I approved it", one `poll_video_render { run_id }` tells you where it is.
  - **Buttons there copy a request for the user to paste to you.** It names the exact thing: `asset_id` (an image or a raw clip), `creative_id` (a finished video) or `run_id` (a storyboard, with `beat_id` for one scene). Use those ids as they are and do not ask which one they mean. A scene change is `update_video_beat { run_id, beat_id, … }`; "turn this picture into a video" passes the picture's `asset_id` as `first_frame_asset_id`; "keep the rest, new opening" is `create_video_variant`.
  - Most of these requests ask for the cost first. Tell the user the cost and wait for a yes before anything is made, also when it is under the 20 credits that would run without asking.

### Research and campaign planning

- **`research_web`** `{ query, model?, depth? }` → an answer with source URLs. Use it for competitor offers, pricing, audience language, regulation. Save what matters into a research document; results are for this workspace, never bulk-exported or republished raw.
- **Competitor ads and landers.** `list_competitor_ads` first (free — what the workspace already has). Then `research_competitor_ads` — `query` with the service ('ac repair', 'hvac replacement') for 'what ads are running for X' and for format / angle research (every advertiser, the default; national, US-oriented, English-language ads — there is no location filter, so search the service, never the city; call with `estimate_only: true` first and tell the user it costs up to that), `brand` / `domain` only when the user names a competitor — returns what they are running longest-first with each ad's landing page and thumbnails inline, and SAVES every ad to Research → Ads. It is charged per result, never per call: only ads new to the workspace (or collected live) cost credits — ads it already saved are free, so `credits_charged` can be less than the estimate or 0, and `why` says which ("all 10 were already saved…"); say the actual charge, not the estimate. Right after, tell the user you are filing insights, then file your own wording of each ad's **offer** and **hook** plus an angle with `save_competitor_insights` (use each ad's `saved_id`; re-word, never paste their copy — that is what the user sees on the cards). `research_landing_page` tears down any page with a screenshot (1 credit when web extraction reads it, 4 with a browser render; `estimate_only` first says which); pass `ad_id` so the teardown attaches to the saved ad. Use all of this inside deep research and whenever the user names a competitor. Media stays on the provider's URLs.
- **Research first; small runs start themselves.** When the user wants a campaign for an offer, or asks to research a niche, and the workspace has no approved research document for it (check `list_research_documents` → `get_research_document`, free), call `start_offer_research` (an offer) or `start_niche_research` (a niche with no specific offer) with `estimate_only: true` (free, starts nothing) to get the credits, the minutes and `auto_start`. If `existing` came back, offer it first (the three paths under **Already researched?** below). Otherwise read `auto_start`: when `true` (under 250 credits — $2.50 — with the balance to cover it), start right away — call it again without estimate_only, passing `quoted_credits` — and tell the user in one line: "Running deep research on this now — about M minutes, N credits — buyer psychology, their words from reviews and Reddit, competitors, keyword demand, the ads running, objections." When `false` (250 credits or more, or not enough credits), ask instead: "I can run deep research on this first — buyer psychology, their exact words from reviews and Reddit, competitors, keyword demand, the ads running, objections — it takes about M minutes and N credits. Want me to?" and start only on a yes. A `price_changed` reply carries its own `auto_start`: `true` → call again with the new `quoted_credits` and mention the new price; `false` → quote it and wait. An `engine: 'fallback'` estimate still gets its one-line "this is a fallback report" heads-up — information, not a question. (`mode: 'standard'` is the cheaper, shallower run when they want a quick read.) Once it starts (it returns `started: true` and the `job_id`; show the `quick_read` immediately), `poll_offer_research` about every 2 minutes (each pending reply says how long it has run and when to check again). Every run comes back as the same twelve-section research report — executive summary, market snapshot, keyword opportunity, competitors & offers, paid ads & landing pages, customer voice, buyer journey, objections, messaging angles, compliance, gaps & next steps, sources — and it is FILED for you: the completed poll carries `document_id` / `document_url`, the structured `report`, and every cited quote and source is already an evidence row linked to it. Do not create a document yourself; open the link, summarise the executive summary in three sentences, and if `report.customerVoice.quotes` is thin (fewer than ~8) run `deepen_offer_research { job_id }` right away — Sonar Pro pinned to Reddit / Trustpilot / Yelp / YouTube, 10–15 credits, no confirm — which adds the new quotes to the report itself. Same tool when the user asks for more voice, objections or competitor detail later. **Already researched?** If a report for the niche and market is under 30 days old, the `estimate_only` call returns it beside the price as `existing: { document_id, url, created_at, title, mode }` (a start returns it as `status: 'existing'` instead of running) — offer it before the price, as three paths (never a second niche run): use it (`get_research_document`), go deeper in place (`deepen_offer_research { document_id, sections }` with `more_competitors`, `more_objections`, `compliance`, `keywords`, `ads`, `gap_map` or the quote sections — each grows its section of the same report), or break out (`start_breakout_research { parent_document_id, focus: 'offer' | 'angle', offer | angle }` — a focused child report under the parent that reuses its keyword table and ads, standard mode, a few minutes). Only on an explicit "start over" pass `if_exists: 'new'`. On no, or when the user brought their own docs, build from what you have. **The gap map** (`report.gapMap`, its own section after objections; changed 2026-12-31) sets what buyers worry about against the competitor ads in the report: `people` is how many different people raised a worry, `adsOn` how many of the `ads` talk about it, and `verdict` is `lead` (open, start here), `open`, `some`, `crowded`, `skip` (only two people) or `unjudged` (fewer than five competitor ads for this offer, so not compared). An open gap carries a real quote with its link, an `angle`, a `headline` and a `quizQuestion`: use them for the first ad, the page's headline and the quiz. Tell the user an open gap is something to test, not proof that it sells, and check the advertiser can back the angle before writing it. An `unjudged` worry carries the same copy, resting on what buyers say alone: say it was not compared with competitors, never call it a gap (one with no `angle` was filed before 2026-12-31: offer to remake the map with `gap_map`). `gapMap` is null when no two buyers shared a worry, on a breakout, and on reports filed before it existed: `deepen_offer_research { document_id, sections: ['gap_map'] }` makes one (about 12 credits; say the price). Deepening `ads` first is optional and costs more (expect about 65 credits, up to about 200; a refresh that finds fewer ads keeps the report's); then call `gap_map` on its own. The campaign build itself stays modular: strategy brief, copy, creatives, campaign tools — pull in whichever parts fit. When the report lands, read `coverage` in the result: a `thin` or `fair` level means the floors (10 quotes, 3 competitors, 15 evidence sources) were not all met even after the automatic passes — say so and offer `deepen_offer_research`. If your host has a browser pane, call `get_research_document { format: 'html' }`, write it to a local .html file and open it there so the user reads the full report formatted.
- **Pick the entry point, don't force the kickoff.** The Search workflow is also available in parts: `research_keywords` (numbers only), `classify_keywords` (intent on any list, free), `build_keyword_plan` (themes + negatives + structure from rows you already have, free). If the user brought a keyword list, classify or build from it; if they only want data, research; if they are starting from nothing, run the full plan.
- **`plan_search_campaign`** `{ offer, country, city?, vertical?, landing_page_url?, competitor_domains?, … }` is THE way to do Google Search keyword work when it is available: one call returns buying-intent themes (one service intent on one system — AC Repair, Furnace Installation — spellings inside) with exact + phrase keywords, a starting CPC per theme (the median low top-of-page bid, deliberately under the average CPC; raise on low impression share), day-one negatives, the campaign structure, and a saved research document. Call it with `estimate_only: true` first when the user asks what it costs. Build from its `next` instruction — and if the Google campaign tools are not in your list, Google Ads is not connected: say so and hand over the document, never improvise around it. Numbers are USD from Google Ads data. Then **`triage_search_terms`** `{ account_id, campaign_id?, days?, cost_per_lead? }` on a schedule (every 3 days) sorts the live search-term report: a search gets twice the usual cost per lead with no lead before it is suggested as a negative, and clear junk is suggested straight away (GOOGLE-ADS.md, "Negatives hygiene"). Show the suggestions, never add negatives without the user's OK. If these tools are not in your list, fall back to the GOOGLE-ADS.md research recipe.
- **Pre-flight before any build.** After the plan and before create_google_search_campaign / create_meta_campaign / create_microsoft_search_campaign, call `campaign_preflight` { platform, landing_page_url, daily_budget_usd, keywords, negatives, bid_strategy, conversion_tracking_confirmed }. Show the checklist; build only on the user's go-ahead; fix failures first, never build around them.

Credits: `get_credits` answers "how many credits do I have" (SMS verification, email / phone validation allowances, the AI pool and when it resets). Top-ups are on the dashboard Billing page.

---

## TL;DR — Mental model

| Concept               | What it is                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Funnel**            | A campaign container. One funnel ≈ one ad campaign or one product offer. Optionally connected to a domain, with a conversion type, an optional qualification rule, and one or more pages. **Many funnels can share one domain** — they're disambiguated by page slug, which must be unique across all funnels on that domain. That includes the root slug `'/'` — one live funnel owns a domain's root at a time. To swap the live root page, archive or unpublish the old funnel first (a released slug is free to claim); a `/` still live on the domain is refused at create/rename/attach time. |
| **Page**              | A URL path inside a funnel. Type is `LANDING`, `QUIZ`, `THANK_YOU`, `FORM`, `MAGNET` (post-conversion lead-magnet content — see Lead magnets below), or `REPLAY` (a webinar's recording, opened by its replay link). Conversions fire client-side **at the moment of the action** (form submit / converting click), not on TY-page arrival — the `_cv`-redirect chain is a deduped fallback. `CLICK_THROUGH` events are intra-funnel page navigation only (not user-facing conversions).                                                                                                                                                                         |
| **Variant**           | One HTML version of a page. Multiple variants per page = A/B test. Each has a `weight` (0–100) and traffic-routing is server-side and sticky.                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **VariantVersion**    | Every change to `htmlContent` writes a snapshot row with provenance (`AI_GENERATED` / `AI_EDITED` / `HUMAN_EDITED` / `IMPORTED`) + the prompt that produced it. Read past versions with `list_variant_versions`.                                                                                                                                                                                                                                                                                                                                                                                    |
| **Domain**            | A custom hostname (e.g. `quote.example.com`). Account-level — a funnel connects to at most one domain, but a single domain can host multiple funnels (each funnel's pages live at distinct slugs).                                                                                                                                                                                                                                                                                                                                                                                                  |
| **AnalyticsEvent**    | Every visit, conversion, scroll milestone, bounce, web vital, and bot hit. Auto-enriched with geo, device, UTMs, click IDs, traffic type, visitor identity. CONVERSION rows carry structured `conversionAction` (`'form_submit' \| 'click_through'`) and `conversionQuality` (`'qualified' \| 'unqualified' \| null`).                                                                                                                                                                                                                                                                              |
| **LeadQualification** | One row per `(sessionId, funnelId)` saying whether the lead was qualified — by rule (form-submit match), by webhook (CRM deal-close echo), or manual flip. Closes the {variant, audience, outcome} loop with downstream quality data.                                                                                                                                                                                                                                                                                                                                                               |
| **SessionJourney**    | One materialized row per session per funnel — funnel structure at the time of visit, the path taken, audience features, outcome, qualification, deal value. Read with `list_session_journeys`.                                                                                                                                                                                                                                                                                                                                                                                                      |
| **AiActivity**        | Audit feed of every successful tool call you make. Surfaces in the user's dashboard "Claude Activity" panel — narrate well.                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

---

## Ad accounts — sync, Tracking Health, spend questions

Granvl is the **persistent warehouse for the user's historical ad-account data**. Data arrives through Granvl-managed syncs:

1. The user connects Meta or Google Ads on the dashboard's Ads page.
2. Granvl syncs campaigns, spend, creatives, and search evidence server-side into the warehouse.
3. Agents answer historical performance, optimization, and analytics questions only from Granvl reads. If a read is empty, stale, or failed, call the data-status tool and report its exact reason and remedy. **Never fall back to a live platform read or agent ETL for history.**

Live platform connections remain available for an explicitly approved CREATE workflow: account identity, pixels, conversion actions, interest/audience lookup, Keyword Planner discovery, and campaign writes under the one-switch status rule. These calls are rate-limited and purpose-bounded; they are not a way around missing warehouse history.

Note on **Campaigns** (the granvl grouping hubs that link funnels + ad campaigns into one view): `create_campaign_hub` / `update_campaign_hub` build and link them (see REFERENCE.md "Campaign hubs"); the dashboard's `/dashboard/campaigns` shows them. Offer a hub after a build, never create one unasked. Folders are a different thing: see "File a brand's assets" below for filing everything you build.

### Sync and action boundary

- If history is unavailable, surface the connection/sync reason and send the user to the Ads connection or sync remedy returned by Granvl. Do not import history yourself.
- Campaign creation and updates go through Granvl's guarded tools only. They enforce tenant scope, API quotas, budget limits, and the one-switch status rule. When a guardrail refuses a request, relay the limit to the user; do not look for another way to make the same change.
- When building pages/links, follow the workspace UTM convention (`utm_source`, `utm_campaign`, `utm_adgroup` at minimum) so the warehouse can join spend to first-party outcomes.

### Answering spend + optimization questions

The decision tree below routes each question to its tool. Universal habits:

- **Always relay freshness, per account** on spend answers. `get_spend_summary` returns `accountFreshness[]` (one entry per connected ad account) and `freshnessCaveat`: when it is not null, say it in your own words before quoting totals (name the account and the day its spend stops) and offer Sync now on that platform's Ads page. `state: 'no_recent_spend'` means the account synced recently and simply spent nothing (paused campaigns): say that, never call it broken. `staleHours` is the newest sync of anything, so one fresh account can hide a stale one; don't rely on it alone. `get_ad_data_status` carries the same per-account fields and reads `PARTIALLY_STALE` when some accounts are behind. With `from_date` / `to_date`, `stale` is judged for that range: an account behind today whose data reaches past `to_date` is complete for it, so only relay `freshnessCaveat` when it is set. Rows with `joined: false` mean broken tracking → point at `get_tracking_health`. `mode='recognized'` also recovers UTM-stripped clicks by matching the ad's destination URL to the granvl page it hits.
- **Judge ads on booked and won leads, not only on leads.** Every campaign, ad set and ad row of `get_spend_summary`, and every ad and variant cell of `get_ad_to_lander_performance`, carries `booked`, `won`, `costPerBooked`, `costPerWon` and `leadsWithOutcome`. The cheapest lead is often not the cheapest customer: $20 a lead with 3 of 60 booked costs $400 a booking, $40 a lead with 9 of 30 booked costs $133.
  - Always say how many leads the numbers rest on: "9 booked; 12 of 30 leads have an outcome so far". With `leadsWithOutcome` 0, nobody has reported yet: say "not known yet", never "none booked".
  - Outcomes come days or weeks after the click, so a new ad looks worse than it is. Compare ads over the same dates, and prefer a period old enough for outcomes to be in.
  - Do not call an ad the best, or a loser, on booked leads until it has **at least 5 booked leads**. Below that say it is too early and go by cost per lead and cost per qualified lead.
  - The **Winner / Testing / Loser** label the user sees beside a Meta or TikTok ad follows the same rule: once one ad in the account has 5 booked leads, ads whose leads have outcomes are judged on cost per booked lead against the account's average (Winner at 0.8 times it or less, Loser at 1.6 times or more), and those in between, or with fewer than 5 booked, say Testing. The other ads are judged on cost per lead. The label is not in tool results, and Google and Microsoft ads have none.
  - Recommend moving budget to the ad with the lower cost per booked lead; the user makes the change, or tells you to.
  - No outcomes at all? Suggest the Leads page or connecting the CRM ("Lead qualification" below).
- **Start sessions with `list_optimization_actions` and/or `get_daily_brief`** and lead with what changed: "overnight I paused Variant A and shipped two fresh variants; C is leading at 4.1%". This is how the user _sees_ the product working — don't leave it silent.
- **Call `get_research_history` before proposing or generating any new variant/experiment.** It returns `wins` (repeat these), `avoid` (never re-test these), and `inconclusive`, with structured `changeType` / `metric` / `lift` capture. Never burn a test on a known loser.
- **Record what tests teach with `save_learning`** — capture the experiment, not just the verdict: `change_type`, `change_summary`, `metric` + `baseline_value`→`result_value`, `hypothesis`. Log losers and inconclusives too.

---

## Paid ads — universal invariants (all platforms)

granvl can build ad campaigns on Meta, Google (Search + Demand Gen), Microsoft (Bing) and TikTok directly from the conversation. The platform tools appear in your list once an ad account is connected. If they are missing, follow "Your tool list is tiered" above: refresh the tool list first, then check the ad account is connected. These invariants hold on EVERY platform (server-enforced — don't fight them):

- **One switch, always — the status rule (server-decided, 2026-11-09).** There is exactly ONE paused switch above anything granvl creates, and granvl never enables anything inside something that is or has been live:
  - **A new campaign is always created PAUSED.** It is the switch.
  - **An ad set / ad group created inside a campaign that is new and off** (paused right now, created by granvl, never delivered) is created **ACTIVE** (Google ENABLED, Microsoft Active), and so are the ads and keywords inside it. The human flips only the campaign to go live.
  - **An ad set / ad group created inside any other campaign** (live, has ever delivered — even if paused now — not created by granvl, or anything granvl cannot read) is created **PAUSED** and becomes the switch; the ads and keywords you then create inside it go in **ACTIVE** behind it.
  - **An ad or keyword added to an existing ad set / ad group** that is not provably new and off is created **PAUSED**.
  - The server decides from what it reads at creation time (the platform's live status, granvl's own creation record, delivery history); no argument can ask for ACTIVE, and any check that fails or cannot be read means PAUSED. Every create result carries `status` / `ad_status`, `status_reason` and `status_decision` (`off_switch` = the switch to flip) — relay them, and close every build by telling the user exactly which switch to flip and where.
  - **TikTok is the exception: every level is created PAUSED** (campaign, ad group and ad, each read back from TikTok and paused again if TikTok lists it otherwise). There is no one-switch rule there, so the user switches on the campaign, its ad group and its ads in TikTok Ads Manager; every TikTok create result says so in `go_live`.
  - There is still **no tool that activates, enables or unpauses anything**. You may pause; going live is always the human's action in the platform's own ads manager. The auto-test engine and the dashboard's Meta launcher still create everything paused.
- **Names follow one convention** (see "Naming" below): campaigns `Title_Case_With_Underscores`, everything else `lowercase_with_underscores`, never an em or en dash. The server turns an em or en dash in a name into a hyphen on the way in, writes the name otherwise as passed, never renames what already exists, and flags a campaign / ad set / ad group / ad name that is off the convention with `naming_note`.
- **Budget guardrail:** daily budgets (and bids) are capped at min(the workspace admin's cap, granvl's **$200/day** platform ceiling) before any write. An over-cap request returns the cap in the error — relay it, NEVER work around it.
- **Budget raises are capped at 20% per change** (platform ceiling; an account's guardrail can only be lower), and every raise is a proposal a workspace member approves — you never apply one. Scaling a winner is a series of ≤20% steps, each approved; a bigger jump is the user's to make in the platform's Ads Manager. Do not split one raise into several proposals to get around it.
- **Plain URLs, never pre-tagged:** granvl applies each platform's UTM template automatically so spend joins first-party conversions. Every destination URL you provide stays plain.
- **AI label (2026-12-08): `ai_generated` on the ad tools.** Pass `ai_generated: true` when the ad's image or video was made or significantly edited with AI (an AI person, generated footage, a generated image), so the platform can show its own AI label:
  - **TikTok** (`create_tiktok_ad`): sent as `aigc_disclosure_type: SELF_DISCLOSURE` on each ad. Left out, granvl declares only videos its own UGC engine made (`create_ugc_video` output, checked against the run, never against a prompt alone); `false` turns that off.
  - **Google Demand Gen** (`create_google_demand_gen_ad`, `create_google_demand_gen_video_ad`): the advertiser's attestation on each image or video asset (never the logo), and Google decides how it labels the ad. Images only with `true`; videos left out follow the TikTok default; `youtube_urls` only with `true`. Search ads have no such setting.
  - **Meta** (`create_meta_ad`): `ai_generated` is another name for `digitally_created_media` (pass one; a call where they disagree is refused). Only political / issue ads have a declaration; on other ads Meta applies its own label when it detects AI and there is nothing to set.
  - `false` sends nothing (granvl never declares media as not AI-made). Every result carries `ai_label { declared, why: explicit | default: generated by granvl | not declared, creative_ids?, warnings? }`: relay it, and tell the user about any `warnings` before the ad runs. A platform that refuses the label stops the build with a plain error; granvl never retries without it.
- **Pages before ads:** final URLs on granvl domains must be LIVE — publish first.
- **Conversion event before traffic:** the funnel's `conversion_type` (Lead, Schedule, …) must be set before the first ad click arrives. A conversion that happens while it is unset reaches no ad platform. Check it on `get_funnel` before a launch; publish sets Lead or Schedule only when the page proves it, otherwise ask the user and `update_funnel conversion_type`. A conversion that slipped through (no event then, or another event than the campaign optimizes for) can be sent once later under the current event with `record_external_conversion { session_id, funnel_id }` (Meta and TikTok up to 7 days old, GA4 72 hours, Microsoft never), with lower match quality: setting the right event first is the fix.
- **BROAD match keywords require `allow_broad_match: true`** — set only after the user explicitly chooses broad despite your warning.
- **Max Conversions bidding requires `confirm_conversion_tracking: true`** — set only after the USER confirms conversion tracking is wired (Google: GA4-imported conversion action; Microsoft: a UET goal with volume). Never set it unprompted.
- **Restricted ad categories (all platforms).** Every build carries an `ad_category`: CREDIT_LENDING, BANKING_INVESTING, INSURANCE, HEALTH_INSURANCE, DEBT_RELIEF, HOUSING, EMPLOYMENT, HEALTH, ADDICTION_TREATMENT, POLITICAL, GAMBLING, ALCOHOL, DATING, LOCAL_SERVICES_VERIFIED (locksmith, garage door) or NONE. **You classify the offer and declare it; granvl does not run its own AI classifier.**
  - **Decide it before the first campaign build for an offer.** Read the offer research, the product and the live landing page, then pick what the advertiser sells (not words in passing: "no credit card required" on a software page is NONE): credit and lending, mortgages and financed or leased solar included → CREDIT_LENDING; banking and investing → BANKING_INVESTING; insurance → INSURANCE; health insurance, Medicare and ACA included → HEALTH_INSURANCE; debt relief, credit repair included → DEBT_RELIEF; housing, cash-offer home buying and rentals included → HOUSING; employment and recruiting → EMPLOYMENT; health (clinics, med spa, weight loss, telehealth) → HEALTH; addiction treatment → ADDICTION_TREATMENT; political → POLITICAL; gambling → GAMBLING; alcohol → ALCOHOL; dating → DATING; locksmith or garage door → LOCAL_SERVICES_VERIFIED; anything else → NONE. When unsure between two, pick the stricter. Tell the user the pick and the reason in one line ("Declaring HOUSING: the page buys houses for cash.").
  - **Pass `ad_category` on every campaign create** (`create_meta_campaign`, `create_google_search_campaign`, `create_google_demand_gen_campaign`, `create_microsoft_search_campaign`, `create_tiktok_campaign`), NONE included. On TikTok it is recorded, but granvl holds no verified TikTok category rules yet, so it limits nothing there and the result says so. The schema leaves it optional, the server does not: it is inherited only when the ad account's brand or the funnel of `landing_page_url` already declares one (`ad_category.inherited_from` says so). Undeclared, the build is refused before anything is created once enforcement is on; today it goes ahead with `ad_category.declared: false` and the same text as a warning. Then offer to save it on the funnel (`update_funnel` with `ad_category`; `create_funnel` takes it too) so later builds inherit it. Ad sets, ad groups, ads and audiences read the campaign's stored category and don't need it.
  - **The keyword cross-check only tightens.** granvl checks the landing page, the research, the product, your keywords and ad copy against a word list (free, no model). A declared NONE on a page that plainly says "mortgage" builds as CREDIT_LENDING, and `ad_category.warnings` / `ad_category.detection` show the evidence. You can't pass a looser value to get around it, and don't rewrite the page or the copy to dodge it. The platform makes the final call.
  - **When the user says a detected category is wrong.** While the cross-check's category is what applies (`ad_category.source: detected`), `ad_category.dismissal.url` is the Ad category screen where a workspace Owner or Admin dismisses it: the funnel of `landing_page_url`, else the ad account's brand. Only after the user tells you the detected category is wrong, pass `request_category_dismissal: { category, reason }` (the detected category, and the user's reason, 10 to 400 characters) on `campaign_preflight` or the campaign create. It changes nothing in that call (the build runs exactly as without it); it records the request and returns `category_dismissal { status, approval: { url, instruction }, message }`. Give the user `category_dismissal.approval.url`. You can't approve it: an Owner or Admin opens the link, reads the reason and confirms there. Once the user says it's done, run `campaign_preflight` again to see what applies. It is refused (`status: refused`, nothing recorded) for a category a person declared on the funnel, the brand or the campaign, and for one found only in your keywords or ad copy (the campaign's category chip handles that one).
  - On Meta it becomes `special_ad_category` (pass `ad_category` and leave `special_ad_category` out; if you pass both they must agree). On Google and Microsoft it limits targeting:
  - **Housing, employment, credit, banking, debt relief:** no age, gender, parental or marital targeting and no ZIP codes (Canadian FSAs like M5J are fine on Google; `search_google_locations` / `search_microsoft_locations` mark postal results with `restricted_for`). Microsoft also restricts insurance this way and bans income targeting for financial and insurance ads.
  - **Insurance and health insurance on Google:** age and gender targeting stay available (Google doesn't name insurance), but the category is sensitive: be aware of it and keep the targeting justified by the offer.
  - **Debt relief, health, addiction, gambling, alcohol** are sensitive-interest categories on Google: Customer Match, remarketing lists, lookalikes and optimized targeting aren't supported and Demand Gen may not serve. Lists and lookalikes are the customer's to build in their own account; granvl attaches what exists, relays the platform's own answer if it refuses, and never uploads lists.
  - **Refused:** political ads on Google and Microsoft; credit repair on Google; bail bonds and third-party tech support; US debt relief on Google unless an Owner or Admin confirmed non-profit credit counselling status; debt-relief and addiction lead generation on Microsoft.
  - **Certification categories** (Google US health insurance, LegitScript addiction treatment, Google locksmith / garage door verification, gambling, dating) return `attestations_needed`: tell the user a workspace Owner or Admin confirms it in granvl, at Settings → Compliance. You can't confirm it.
  - You may tighten a category but never loosen one (a looser value is ignored with a warning); the user sets a brand's or funnel's category in its Ad category setting, and only an Owner or Admin can loosen one or dismiss a detected one there. Every result carries `ad_category { value, source, restrictions, warnings, attestations_needed, detection }` (campaign creates add `declared` and `inherited_from`): read the warnings to the user. The Google and Microsoft ad tools also return `copy_warnings` (a copy review for the platform and the category, plus the landing-page disclosures for credit and lending): read them to the user and fix the copy where they apply; the ad is built either way. While the roll-out switch is on warn, would-be refusals come back as warnings starting "Not enforced yet"; treat them as refusals. When granvl refuses, relay the reason and don't look for another route. This is not legal advice, and the platform makes the final call.
  - On a Meta special-ad-category campaign Meta fixes the audience, and granvl refuses any adjustment before writing: no location exclusions (target provinces / states with `region_keys` or cities with `city_keys` instead), age stays 18–65+, gender `all`, no `interest_ids`.
- **Microsoft limits:** negative keywords are PHRASE/EXACT only; country targeting currently US / CA / GB / AU only.
- **After a guarded platform write,** rely on Granvl's audited write path and next warehouse sync. Do not manually re-record the entity.

Per-platform playbooks and build flows are a **required read** — before creating anything on a platform, STOP and read the matching resource; do not proceed from memory:

- **Meta (Facebook / Instagram)** — Guided Campaign Build (campaign → ad set → ad), creatives, CTAs, copy rotation, Advantage+ enhancements, special ad categories → **read [resources/META-ADS.md](./resources/META-ADS.md) first.**
- **Google Search + Demand Gen** — STAG / SANG playbooks, bidding recipes, keyword research, audiences, the weekly negatives loop → **read [resources/GOOGLE-ADS.md](./resources/GOOGLE-ADS.md) first.**
- **Microsoft Ads (Bing) Search** — Google's sibling with cheaper clicks; UET tracking; platform differences → **read [resources/MICROSOFT-ADS.md](./resources/MICROSOFT-ADS.md) first.**
- **TikTok** — video-first, creative-led; every level created paused; plain landing URLs; library videos only → **read [resources/TIKTOK-ADS.md](./resources/TIKTOK-ADS.md) first.**

---

## Decision tree — which MCP tool, when

```
User intent                              → Tool sequence
──────────────────────────────────────────────────────────
(start of EVERY session, before anything)→ list_funnels            (what's live — see "START HERE")
A tool says "No workspace yet"            → create_workspace        (ask the business name; becomes active)
"Which workspace am I in?" / agency with → list_workspaces         (every workspace + which is active)
several client workspaces                  switch_workspace        (by id or name; scopes every later call)
                                           get_brand_kit           (who they are, per domain)
                                           # no funnels? run the intake, then build

"Remember this about our brand"           → update_brand_kit        (colors, fonts, logo, voice)
"Note that <CRO learning>"                 save_learning            (per funnel; read with list_learnings)

"Build my website" / "brand site"         → create_website        (one per brand; roster of fixed roles)
"Add an About page to the site"            create_website_page  (role: HOME|SERVICES|ABOUT|CONTACT|EXTRA|PRIVACY|TERMS;
                                           [read resources/PAGE-BUILDING.md]  put {{SITE_HEADER}} / {{SITE_FOOTER}} in the HTML)
"Change the site header / colors / menu"   set_website_layout   (shared by every page; {{SITE_CTA}} = main button)
"Make the site button go to <funnel>"      set_website_button
"Put the site live"                        update_website (domain_id) → publish_website
                                           # Websites are NOT funnels: no variants,
                                           # no split tests, one form max (Contact).
                                           # Landing pages stay funnels on the same domain.

"Build me a landing page for X"          → ASK shape + platform first → see "Before building"
"Create something for <topic>"             create_funnel        (with funnel_type + platform)
"Make a page about <X>"                    [read resources/PAGE-BUILDING.md]
                                           create_variant       (variant HTML on the relevant page)
                                           [user reviews preview]
                                           publish_funnel       (activates + bakes HTML)
                                           move_to_folder       (file the funnel in the brand's
                                                                 campaign folder — unasked)
                                           # Don't search for an existing funnel
                                           # named like X — see "New funnel vs.
                                           # new variant" rule below.

"Start from a template" / "use a template"→ list_templates      (cards: name, slug, category, previewUrl, previewImageUrl)
                                           get_template / get_template_html   (inspect before committing)
                                           create_funnel_from_template        (whole funnel at once; response
                                           # carries pages[].variantIds — adapt THOSE variants next)
                                           # The USER picks the template — show the options, never choose for them.
                                           # See "Platform templates" below: creating is the easy half,
                                           # the copy adaptation IS the build.

"Only accept work emails on this form"   → update_funnel({ validate_work_email_enabled: true })
                                           # rejects free/personal providers at submit (gmail, yahoo, …);
                                           # composes with the mailbox check; per-variant granularity
                                           # (A/B the rule itself) lives in the dashboard.

"Build X in the <brand> brand"           → list_brands          (confirm the brand exists; get its id)
                                           create_funnel({ ..., brand_id })   # brand_id = the brand's id OR name
                                           # No brand named + list_brands shows more than one → ASK which
                                           # brand before creating anything. Omitting brand_id files the
                                           # funnel under the default brand. Use that brand's domain +
                                           # brand kit (list_domains({ brand_id }) → get_brand_kit).
"Show me <brand>'s funnels"              → list_funnels({ brand_id })   # list_domains takes brand_id too
"Move this funnel to <brand>"            → update_funnel({ brand_id })  # re-homes the funnel's owning brand
"Move this domain to <brand>"            → move_domain_to_brand({ domain_id, brand_id, move_funnels: true })
                                           # move_funnels carries every funnel on the domain along (usually
                                           # wanted — confirm). Organizational only: live pages, stats,
                                           # tracking and settings are untouched. Admin/owner only.
"Put these funnels in a folder"          → move_to_folder({ entity: "funnel", ids, folder_name, brand_id })
"Make a folder called X"                   # reuses a same-named folder, else creates it; ids: [] = empty
"Take it out of the folder"                # folder; remove: true takes items out. list_folders({ kind })
                                           # shows what exists. Also for product / icp / angle /
                                           # copy_line / creative. Folders never affect serving or stats.
                                           # Folders are PER BRAND: provide the brand the items live in (default
                                           # brand when omitted); items from another brand are skipped, and a
                                           # funnel that changes brand leaves its old brand's folder.
(after building anything for a brand)    → file it, unprompted: list_folders → move_to_folder
                                           (funnels, creatives, copy lines, strategy),
                                           move_creatives_to_brand first for a non-default
                                           brand's creatives, research folders via
                                           create_research_folder / update_research_document.
                                           See "File a brand's assets as you build them".

"Single page that links to <off-site>"   → create_funnel({ funnel_type: "click_through" })
"Just one page, click out to <X>"          # no ask needed — user named the shape
"Click-through landing page"               create_variant       (LANDING page only)
                                           [no thank-you page is created]
                                           [external <a> tags auto-track conversions]
                                           publish_funnel       (activates + bakes HTML)

"Advertorial / warm-up page before my    → PAGE-BUILDING.md §8b: LANDING page, plain link to the
quiz or video"                             next page, no data-pages-convert, no Lead event; the
                                           other version of the same page goes straight there

"Put my video on the page" / "host my    → manage_hosted_video (upload → get until ready →
VSL" / "who watched my video"              add_to_page); figures: get_workspace_stats { videos: true }.
                                           PAGE-BUILDING.md §8d. Ad videos are setup_video

"My form says it is closed" / "leads     → a flood of submissions closed the funnel's forms for a
stopped all of a sudden"                   while: PAGE-BUILDING.md §2e. Else get_form_destinations

"Webinar / free class funnel"            → create_funnel_from_template (webinar-booked-call: watch right
                                           away; timed-webinar-booked-call: the next session
                                           starts in a few minutes; scheduled-webinar-booked-call:
                                           at set times, such as 8 AM and 12 PM)
                                           → PAGE-BUILDING.md §8c
"Send the webinar replay"                → get_funnel (webinar.replay_link), then the user's own
                                           email platform: granvl sends no emails

"Sync/connect my ad account"             → explain Ads-page OAuth connection
"Why is Meta/Google history missing?"      → get_ad_data_status → report reason + remedy
                                           # never agent-ETL or live-history fallback

"Are my ads tracked right?"              → get_tracking_health
"What's my CPL / CPQL / ROAS?"           → get_spend_summary  (relay freshness!)
"Which ads bring leads that book / buy?" → get_spend_summary  (booked, won, cost per each; say
                                           # "12 of 30 leads have an outcome")
"Spend by day / last month / <dates>?"   → get_spend_summary { from_date, to_date, granularity: 'daily' }
                                           # UTC days, ≤ 92 per call; say the `range` back
"What campaigns am I running?"           → get_ad_entities    (Granvl's memory)
"What's working by age/placement/etc?"   → get_ad_breakdowns  (per-segment, rank by metric)
"Which lander variant wins ad X?"        → get_ad_to_lander_performance  (ad→variant, Wilson-gated winner)
"Do my ads match my pages?"              → get_ad_to_lander_performance { include_copy: true }
                                           → judge each ad against its page (OPTIMIZATION.md §9)
"Should I stop this ad?"                 → get_creative_performance first: the creative's total over
                                           every ad set (OPTIMIZATION.md §9b)
"Which of these 2 ad sets is better?"    → compare_ad_sets    (metrics + AI verdict, names the layer)
"Which ads are healthy / need attention?"→ get_ad_health      (0–100 self-benchmark score, worst-first)
"Is Google rejecting or limiting ads?"   → get_ad_health      (`policy`: Google's flags + verification)
"Log a Shopify/Stripe sale back in"      → record_external_conversion  (idempotent on order id)
"A lead converted before the conversion  → record_external_conversion { session_id, funnel_id, dry_run: true }
 event was set (or right); send it to my   show the user the plan, then the same call without dry_run
 ads"                                      # needs_confirmation: ASK the user if the event was
                                           # different then; only on yes, event_changed_since: true
                                           # Owner/Admin; at most once per platform per event;
                                           # Meta + TikTok up to 7 days old, GA4 72 hours, Microsoft never

"Build me a Meta / Facebook / Instagram  → read resources/META-ADS.md FIRST, then
 campaign"                                 the Guided Campaign Build:
                                           create_meta_campaign →
                                           create_meta_adset → create_meta_ad →
                                           verify_meta_build → file the creatives +
                                           copy lines in the brand's campaign folder.
                                           Campaign PAUSED = the one switch; ad sets
                                           + ads in a NEW campaign go in ACTIVE
                                           behind it (server-decided, see "One
                                           switch"). Human flips the campaign.

"Build a Google Search / Demand Gen      → read resources/GOOGLE-ADS.md FIRST
 campaign"                                 (STAG / SANG playbooks + the two
                                           3-step build flows): campaign →
                                           ad group → ad. Campaign PAUSED = the one
                                           switch; ad groups / ads / keywords in a
                                           NEW campaign go in ENABLED behind it.
                                           Research keywords FIRST with
                                           generate_keyword_ideas (volume + CPC
                                           from Keyword Planner) instead of
                                           guessing.

"Build a Microsoft / Bing campaign"      → read resources/MICROSOFT-ADS.md FIRST:
                                           create_microsoft_search_campaign →
                                           create_microsoft_ad_group →
                                           create_microsoft_search_ad. Same STAG
                                           playbook as Google Search; same
                                           one-switch rule (campaign PAUSED).

"Build a TikTok campaign"                → read resources/TIKTOK-ADS.md FIRST:
                                           create_tiktok_campaign →
                                           create_tiktok_ad_group →
                                           list_tiktok_identities →
                                           create_tiktok_ad (library videos) →
                                           verify_tiktok_build. EVERY level is
                                           PAUSED; the user switches all three
                                           on in TikTok Ads Manager.

"Build a pre-sell / advertorial page for   → read resources/SHOPIFY.md FIRST:
 my Shopify product"                        list_store_products → create_funnel
                                           ({ funnel_type: "click_through" }) →
                                           create_variant with productUrl as a
                                           PLAIN link + data-pages-convert.
"How did the store do? Which ads make    → get_store_summary / get_store_attribution
 money? Best products?"                    / get_store_products (read SHOPIFY.md
                                           for the pinned metric definitions)

"What's going on in my account?"         → get_daily_brief    (the Morning Brief —
"Anything I should know today?"            free read; same brief the user sees.
                                           Good first call of a session to orient.)
"What did the optimizer do?"             → list_optimization_actions (narrate it)
"What should I do next?"                 → get_optimization_suggestions
"Find me keywords for HVAC / <offer>"     → plan_search_campaign   (DEFAULT for a generic ask: it
"Best keywords for <vertical> in <city>"    researches with keyword data, filters to buying
"Plan / set up a Google Search campaign"    intent, clusters themes, sets CPC + negatives, saves
                                           the plan; then build from its `next`)
"Just give me search volume for <terms>"  → research_keywords      (numbers only, no plan)
"Are these keywords any good?"            → classify_keywords      (free; intent + reasons on
"Which of these should be negatives?"       any list the user brought)
"Here are my keywords, structure them"    → build_keyword_plan     (free; themes + match types +
                                           CPC + negatives from rows you already have)
"Review my search terms / add negatives"  → triage_search_terms    (read-only suggestions; the
"Set up the weekly negatives check"         user approves, THEN add_google_negative_keywords;
                                           schedule it every 3 days)
"Make me an image / ad creative / hero"   → list_creative_formats → get_creative_format → compose_creative_brief
                                           → ChatGPT / Codex: render with your own image model + upload_image
                                           → Claude / Grok / others: generate_image (granvl credits)
"Just generate this image"               → ChatGPT / Codex: your own image model + upload_image
                                           → others: list_capabilities → generate_image (confirm if > 20 credits)
"Make a video / video ad / explainer"     → setup_video FIRST (template card: Use template → stepper)
"Show me the video templates"              → create_video_storyboard (quote estimated_credits)
                                           → render_video (max_credits = suggested_max_credits; no question:
                                             it draws the first 3 stills, then the run waits in review)
                                           → review_video_stills (the ONE cost question: Approve · ~N on the card)
                                           → made in the background: tell the user a few minutes,
                                             chat can close, no polling (3 at a time, then `queued`)
                                           → poll_video_render later → plays on the card; name the creative_id
                                           # variants: create_video_variant / update_video_beat
                                           # NEVER list_creative_formats (static images) or raw-clip prices
"Just one raw clip (Seedance / Veo shot)" → list_capabilities → generate_video → poll_video_generation
                                           (only when the user explicitly wants a single raw clip)
"Make N static ads for <offer>"           → read resources/CREATIVE.md FIRST → N concept cards → user approves
                                           → per card: get_creative_format → compose_creative_brief (aspect_ratio)
                                           → render → check the image → upload_ad_creative (conventional
                                             name, angle_id, icp_id) → file them in the campaign folder
"Make me UGC / UGC ads for this script"   → no script yet? write it with the user first (≈30 s)
                                           → ask who the presenter should be ("you choose" is fine)
                                           → setup_video { kind: 'ugc', script, brief (from their answer) }
                                             (or create_ugc_video { script, brief } → review_video_stills, once)
                                             (asked for wide / landscape: create_ugc_video { script, brief,
                                             aspect: '16:9' } → review_video_stills, once)
                                           → the card: Photo A / B / C, "Use this photo" = the cost question
                                             (long_video, over 30 s: confirm_long too) → the video, in the background
                                           # ONE card per run: no poll_video_render / review_video_stills after it
                                           → ugc.backup_question? ask; approve_video_stills backup: true | false
                                           → a saved presenter / a template / text-only: only when asked
                                           → an interview look, when asked: create_ugc_video { recipe:
                                             'interview', script, brief } → review_video_stills, once
                                           → a handheld mic look, when asked: create_ugc_video { recipe:
                                             'handheld-mic', script, brief } → review_video_stills, once
                                           # never a real person, a testimonial or an expert pose; declared as AI at launch (ai_generated)
                                           → their own people on camera: the film-it-yourself kit (CREATIVE.md section 10)
                                           → their files: start_creative_upload → PUT → finish_creative_upload
"Research <competitor / market / offer>"  → research_web           (cited; save to a research doc)
"Make me a campaign for <offer>" (no doc) → list_research_documents → start_offer_research (estimate_only first; auto-starts under 250 credits)
                                           → quick_read now → poll_offer_research (the report is filed for you)
                                           → then the modular build (brief / copy / creatives / campaign tools)
"Do deep research on <offer>"            → same (estimate_only first; auto-starts under 250 credits)
"Research the <niche> market"            → start_niche_research (estimate_only first; auto-starts under 250 credits) → poll_offer_research → open document_url
"Go deeper on <section> of that report"  → deepen_offer_research { document_id, sections: [...] }   (in place, no new run)
"Research <offer> / <angle> from it"     → start_breakout_research { parent_document_id, focus, offer | angle } → poll_offer_research
"What ads is <competitor> running?"       → list_competitor_ads → research_competitor_ads (estimate_only first; brand or domain) → save_competitor_insights → research_landing_page on their landers
"What ads are running for <niche>?"      → research_competitor_ads (estimate_only first; query: the service — national, US; never the city) → save_competitor_insights → research_landing_page on the longest-running landers
"Tear down / look at this landing page"  → research_landing_page
"What have we already tried?"            → get_research_history (BEFORE proposing tests)

"What do we know about <brand/offer>?"   → list_research_documents → get_research_document
"Write up / file this research"            create_research_document { blocks } (blocks_help: true first; blocks only, never markdown)
"Change part of a research document"       update_research_section { chapter | block_id, operation, blocks, sources? } (heading + markdown for an older foundation doc)
"Fill the foundation template"             get_research_document → update_research_section { block_id, blocks, sources? } per placeholder slot
"Save this source / quote"                 save_research_evidence { document_id, items } (creates + links); attach_research_evidence only re-files an existing row
"Organise the research library"            create_research_folder / update_research_document (folder, tags, status)
"Record what this test taught us"        → save_learning

"What's running right now?"              → list_funnels
"What's in this funnel?" (navigation)      get_funnel_summary   (slim: status, domain,
                                                                 pages w/ ids + variant counts)
                                           # Need brand kit / legal URLs / full variant
                                           # metadata to BUILD or edit? → get_funnel (full payload)

"Make a new variant for X"               → get_funnel           (find page_id)
                                           create_variant
                                           set_weights          (rebalance)

"This ad should always land on variant X" → get_variant         (its `pinnedUrl` — the live URL with
"Message match per ad, no new funnel"                             ?gv_pin=; also on get_funnel variants)
                                           [use pinnedUrl as the ad's destination URL; the UTM
                                            template appends after it, the pin survives]
                                           # A NEW variant pins only after publish_funnel:
                                           # create_variant (weight 0) → publish_funnel → pinnedUrl.
                                           # Lands on that variant (weight 0 too) for the whole
                                           # session. Pinned traffic is NOT randomized: keep the
                                           # ad's variant at weight 0 (out of the split) or say the
                                           # A/B numbers for it are skewed (see Optimization heuristics).

"Pause the underperformer"               → get_funnel           (read variant stats)
                                           set_weights          (set the loser's weight=0,
                                                                 redistribute to winners)
                                           # there is no `status: PAUSED` —
                                           # weight=0 is the single source of truth
                                           # for "off". Status is owned by publish.

"Connect this domain"                    → create_domain        (relay `warnings`; give the user EVERY
                                                                  record in `records`: ownership TXT, then
                                                                  A @ for a root domain / CNAME for a
                                                                  subdomain, plus the optional www CNAME
                                                                  of a root domain, "so www also works")
                                           [user adds ALL the records]
                                           verify_domain        (until working: true; relay `problems`)
                                           update_funnel        (domain_id; only once working)

"Serve this funnel at customer.com/"     → update_funnel        (domain_id)
"Make this the homepage"                   update_page          (slug: "/")
                                           [serve route resolves customer.com/ → this page]
                                           [if another funnel on this domain has slug "/", oldest wins]

"Set up Meta CAPI / TikTok / GA4 /        → list_domains         (find domain_id)
 Google Ads / Microsoft Ads / etc."        get_domain            (read the `tracking` block —
                                                                  set vs missing; secret tokens
                                                                  show as booleans, never values)
                                           update_domain_tracking ({ <platform creds> })
                                           test_tracking_pixel    (verify Meta/GA4/TikTok creds
                                                                  fired — after setting tokens)
"Add Hotjar / Intercom / a consent tool /  → get_domain            (read `custom_scripts` first)
 any script granvl doesn't support"        update_domain_scripts  (upsert_block { slot, marker,
                                                                  content } — one vendor block;
                                                                  never paste it into page HTML)
                                           [Microsoft is single-credential: just
                                            the UET tag ID drives both pixel +
                                            server-side fire]
                                           [Google Ads: conversion_id + label, plus
                                            optional google_tag_id (GT-) + tracking_mode]
                                           [per-domain; serve route auto-injects on next
                                            render — no per-page code]

"Add our privacy policy / terms links"    → update_domain_legal    (privacy_policy_url, terms_of_service_url,
                                                                  business_legal_name; "/privacy-policy"
                                                                  on the domain is fine)

"This looks broken" / "ask granvl"       → message_support      (granvl's own support team; only when the
                                                                  user agrees; see resources/SUPPORT.md)
"Did support answer?"                    → get_support_messages (check once, never in a loop)

"Why's conversion dropping?"             → get_funnel_stats     (per-variant numbers)
                                           get_variant_history   (did conv rate move around an
                                                                  edit? series + edit markers)
                                           list_session_journeys (path + cohort breakdown)
                                           # get_variant_history is a CORRELATION surface —
                                           # relay its caveats[]; never say an edit "caused" it.

"Where are people dropping off          → get_step_funnel      (per-step drop-off, multi-step quizzes)
 in my quiz?"                              [largestDropIndex IS the answer — the step to rewrite]

"Save these brand colors / fonts"        → update_brand_kit     (set per-domain tokens)
"What's my brand kit?"                   → get_brand_kit        (read current tokens + brandMode)

"Edit this variant" / "change the X"     → get_variant_html     (read current HTML — DON'T regenerate)
                                           update_variant       (with new html_content + change_summary)

"Fork this" / "make a version of X"      → get_variant_html     (read what's there)
"Copy this winning page to my funnel"      duplicate_variant    (creates a copy at weight 0)
"Iterate on [teammate]'s page"             update_variant       (iterate on the COPY, not the source)
                                           # Cross-funnel: provide target_page_id
                                           # Same-type pages only (LANDING→LANDING etc.)

"Clone [teammate]'s funnel"              → duplicate_funnel     (full pages + variants, DRAFT)

"Save this funnel as a template"         → duplicate_funnel     ({ funnel_id, save_as_template: true, name })
"Make this our starting point"             [relay copied / notCopied: structure + HTML only, never
                                            destinations, keys, tracking, domain or data]
                                           create_funnel_from_template ({ template_slug: "ws-…" } later)
                                           # Private to this workspace; listed under
                                           # list_templates → workspaceTemplates. 25 max;
                                           # delete_funnel { template_slug } frees one.

"What's been changing on this variant?"  → list_variant_versions(variant_id)

"Map my form to LeadProsper"             → list_leadprosper_campaigns (campaign fields + suppliers)
"Send TrustedForm / source to LP"          set_leadprosper_destination (explicit field map; static:<value>
                                                                  for constants; idempotent)
"Hook this up to Lead Distro"             → set_leaddistro_destination (campaign + source ids + x-api-key
                                                                  from the Inbound API Specs page; test_lead while verifying)
"Hook this up to Juiced"                  → set_form_destination (input https://usejuiced.com/api/v1/leads,
                                                                  api_key = the source's API token, field_mappings
                                                                  [{ juiced_field, form_field }]; zip always, the
                                                                  source decides the rest: ask the user)
"Pause / rename / reorder a destination" → update_form_destination (enabled, label, sort_order 0 = primary,
"Change the hidden fields it sends"                               hidden_fields)
"Map / copy ActiveCampaign fields"       → get_form_destinations (meta.acFields = AC's fields + required flags,
                                           meta.fieldMap = current map) → update_form_destination({ field_map })
                                           # { "<form input name>": "<AC field name>" }. To copy a mapping to
                                           # another funnel, read the source's meta.fieldMap and provide it as-is.
                                           # Map every required AC field or AC rejects the lead.
"Remove this integration"                → delete_form_destination (one by id; two-step: preview → user yes → token)

"My CRM lost leads, can I get them back?" → no tool, a person asks: the funnel → Settings → Conversion →
                                           Request lead recovery (owner or admin, last 21 days,
                                           only if lead receipts were on; PAGE-BUILDING.md section 1)

"Did my webhook / GHL hookup work?"      → send_test_lead       (per destination: the page's real mapped
"Send a test lead so I can map fields"                            payload with a fake identity. Webhook /
"Will leads reach LeadProsper / HubSpot?"                         Zapier / GHL are posted; the rest are dry
                                                                  runs with problems (missing required fields
                                                                  per variant). deliver_to:[id] posts a real
                                                                  test: LeadProsper / Lead Distro in their
                                                                  test mode; Juiced only if Test mode is on
                                                                  for the source (else a real lead); CRMs
                                                                  make a REAL contact, so ask first and relay
                                                                  cleanup)

"Verify phone numbers / block bot leads" → set_sms_verification  (funnel-level; texted 6-digit code
                                                                  gates the form; 100 free per team,
                                                                  then credits; fails open at 0)

"Filter junk WITHOUT hurting conv %"     → update_funnel         (validate_phone_enabled /
                                                                  validate_email_enabled: silent
                                                                  real-number / real-mailbox checks,
                                                                  inline error, no texted code)

"Add a cookie banner / GDPR consent"     → update_funnel         (cookie_banner: { mode }; off by
                                                                  default, only when the user asks)

"Prove consent / TCPA cert on leads"     → update_funnel         (trusted_form_enabled: TrustedForm
                                                                  snippet + xxTrustedFormCertUrl
                                                                  field on every lead)

"TrustedForm on every page of a domain"   → update_domain_tracking (trusted_form_default: true; funnel OR
                                                                  domain; get_domain → trusted_form_default)

"Set up qualified-lead tracking"         → set_qualification_rule (rule JSON)
                                           get_qualify_webhook_url (URL for the user's CRM)
"Mark this lead qualified / booked /     → mark_lead_qualified { stage } or { qualified }
won / lost"                                (one lead at a time)
"My client sent back a list of which     → the user uploads it on the Leads page (/dashboard/leads);
leads booked or bought"                    no tool reads a file. See "Lead qualification"
"Why are my leads bad?" / "which ads     → get_workspace_stats { reject_reasons: 'ad' }
bring junk leads?"
"Tell Meta which leads booked / closed"  → update_domain_tracking { lead_stages_to_meta }

"Count calls / phone taps as conversions" → update_funnel        (phone_tap_converts: a tel: tap
                                                                  fires the funnel's conversion)
"Track call outcomes (CallRail, Ringba)"  → update_funnel        (call_tracking_enabled), then
                                           get_qualify_webhook_url + ?source=callrail | ringba | call
"Send qualified calls to ad platforms"    → update_funnel        (send_qualified_calls_to_ads)

"What did this visitor actually do?"     → list_session_journeys(funnel_id, ...)
```

**Always `list_funnels` before assuming context.** Even if the user names a funnel, confirm the ID — names aren't unique and tool errors burn budget.

---

## Platform templates — instantiate, then ADAPT

Granvl ships a published template gallery (`list_templates`): multi-page funnels with proven structure — e.g. **Card quiz** (`quiz-cards`), **Full-screen quiz** (`quiz-fullscreen`), **Ebook + quiz** (`ebook-quiz`), **Quiz + Booked call** (`quiz-booked-call`: people who qualify see the booking calendar right after the quiz, everyone else a thank-you page), **VSL + Booked call** (`vsl-booked-call`: a sales video and the questions on one page, then the same calendar and thank-you pages, and a page after the booking), **Deck + Booked call** (`deck-booked-call`: a slide deck in place of the video, with the questions under it and the calendar opening on the same page; PAGE-BUILDING.md section 8e), **Advertorial + Quiz + Booked call** (`advertorial-quiz-call`: a warm-up article split-tested against sending the same traffic straight to the quiz), **On-demand webinar + Booked call** (`webinar-booked-call`: sign up, watch the recorded class, book near the end), **Timed webinar + Booked call** (`timed-webinar-booked-call`: the same, with a next session on the sign up page, a countdown before the recording starts, and a replay page), **Scheduled webinar + Booked call** (`scheduled-webinar-booked-call`: sessions at set times, with add to calendar after sign up). Each card carries `previewUrl` (a live example) and `previewImageUrl` (a screenshot) — surface those so the **user picks**; never choose a template for them. `list_templates` also returns `workspaceTemplates`: funnels this workspace saved as its own templates (`ws-…` slugs, `duplicate_funnel { save_as_template: true }`), visible to no one else. Offer those alongside granvl's when the user asks to start from a template; the contract below is the same (a saved template's forms also start on the fallback).

The contract after `create_funnel_from_template`:

1. **Creating the funnel is the easy half — the copy adaptation IS the build.** The instantiated pages carry the template's example vertical and placeholder copy ("Your Brand", the template's own questions). Rewrite headline, questions, options, and thank-you copy for the user's actual product. Adapt as **copy surgery**: swap text and colors while keeping the template's structure, classes, and step wiring intact — the quiz JS (`data-step`, `var TOTAL=N`, hidden answer fields) is load-bearing. If you change the number of steps or options, renumber `data-step`, update `var TOTAL`, and keep one hidden input per option-question key.
2. The response's `pages[].variantIds` names exactly the variants to adapt — re-read each (`get_variant_html`) when done and confirm no template copy survived.
3. **Wire lead delivery** — template forms point at the built-in fallback until a destination is configured (`get_form_destinations` / `set_form_destination`; LeadProsper with a field map: `set_leadprosper_destination`; Lead Distro: `set_leaddistro_destination`; Juiced: `set_form_destination` with `api_key` + `field_mappings`).
4. End with a preview link (`create_preview_link`) so the user can see the adapted funnel.

## New funnel vs. new variant — default to new

When the user says **"create"**, **"build"**, or **"make"** something, the default is `create_funnel`. **Don't search for an existing funnel that sounds similar.** Two funnels can target the same audience with different angles — that's a feature, not a duplicate. Attaching a "new project" to an old funnel silently pollutes its A/B test data.

Only call `list_funnels` + `create_variant` instead when the user explicitly says one of: _"new variant"_, _"another version"_, _"test against [existing funnel]"_, _"add to [existing funnel]"_, or names an existing funnel. When uncertain, bias toward new — funnels are cheap to delete; mis-attached variants corrupt experiment integrity.

---

## Before building — ask shape + platform in one turn

Funnel shape is the single biggest cause of "rebuild this" loops. **When the user asks to create a new funnel, ask shape + platform together in ONE message before calling `create_funnel`** — unless the user already told you both unambiguously.

**The canonical shapes** (pick the closest; everything maps onto a `funnel_type` + optional follow-on `create_page` calls):

| #   | Shape                         | Use case                                                                                | `funnel_type` + follow-ons                                                                                                    |
| --- | ----------------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 1   | **1-page click-through**      | Single landing → external link (Calendly, Stripe, app store). No form on Granvl's side. | `click_through`                                                                                                               |
| 2   | **Lander → Thank-you**        | Classic lead capture. Form on landing, redirect to TY page.                             | `standard`                                                                                                                    |
| 3   | **Quiz → Thank-you**          | Multi-step quiz → lead form on final step → TY page.                                    | `quiz` (skip the landing — first page is the quiz itself)                                                                     |
| 4   | **Lander → Quiz → Thank-you** | Hook page first, then qualify with quiz, then TY.                                       | `quiz` + `update_page` on the first page to add hook copy. The default `quiz` shape already gives Landing + Quiz + Thank You. |
| 5   | **Lander → Form → Thank-you** | Long-form sales letter on landing, dedicated form page, TY.                             | `standard` + `create_page({ type: 'FORM' })` between landing and TY.                                                          |
| 6   | **Something else**            | Custom shape — describe it.                                                             | Ask follow-ups; usually maps to `standard` + a few `create_page` calls.                                                       |

**Skip the ask** when the request is unambiguous (_"click-through page for our Calendly link"_ → shape 1; _"3-step quiz funnel for insurance leads"_ → shape 4; _"lead capture page for our PDF"_ → shape 2). **Ask** when it's generic (_"build me a landing page for X"_, _"create something for our spring promo"_).

**The combined question template** (short, structured, one turn):

> Quick build setup. Two things first:
>
> **Funnel shape — which feels right?**
>
> 1. **1-page click-through** — single landing, CTA links off-site
> 2. **Lander → Thank-you** — classic lead capture, form on the landing
> 3. **Quiz → Thank-you** — multi-step quiz, lead form on final step
> 4. **Lander → Quiz → Thank-you** — hook page, then qualify with quiz
> 5. **Lander → Form → Thank-you** — long-form sales letter, dedicated form page
> 6. Something else — describe it
>
> **Ad platform — which channel is this for?** (Meta, Google Search, TikTok, LinkedIn, ...)

If the user picks shape 5 or 6, do one follow-up to confirm the page list before building.

**What you don't need to ask upfront** (handle naturally as you build): domain (`list_domains` surfaces what's connected), form destination (`get_form_destinations` — only once a form-bearing page is being authored), brand kit (`get_brand_kit`, adopt silently), conversion goal (derived from page composition unless the user names one), embedded booking widgets (set `embedded_widget` at `create_variant` if mentioned). The goal is **one question, one answer, one build**.

---

## Always ask which ad platform a new funnel is for

`create_funnel` requires a `platform` value (`META`, `GOOGLE_SEARCH`, `TIKTOK`, `LINKEDIN`, `REDDIT`, `X`, `PINTEREST`, `SNAPCHAT`, `MICROSOFT_SEARCH`, `MICROSOFT_AUDIENCE`, `GOOGLE_DEMAND_GEN`, `GOOGLE_DISPLAY`, `YOUTUBE`, `YOUTUBE_SHORTS`, `PERFORMANCE_MAX`, `ORGANIC`, `EMAIL`, `OTHER`). Without it, channel-level rollups break and there's no way to ask _"how's TikTok converting vs. Meta?"_ later.

1. **If the user mentioned a platform casually** → confirm casually: _"Building this for Meta — sound right?"_
2. **If they didn't** → ask before calling `create_funnel`, phrased like a person: _"Which platform is this for — Meta, Google Search, TikTok, something else?"_
3. **If they genuinely don't know yet** → use `OTHER` and note they can change it in Settings → Funnel. Don't guess.

**Map casual phrasing to the enum:** Meta/Facebook/Instagram → `META` · Google/search ads → `GOOGLE_SEARCH` · Demand Gen/Discovery → `GOOGLE_DEMAND_GEN` · GDN/display → `GOOGLE_DISPLAY` · pmax → `PERFORMANCE_MAX` · YouTube → `YOUTUBE` (Shorts → `YOUTUBE_SHORTS`) · TikTok → `TIKTOK` · Microsoft/Bing → `MICROSOFT_SEARCH` · MS Audience → `MICROSOFT_AUDIENCE` · LinkedIn → `LINKEDIN` · Reddit → `REDDIT` · X/Twitter → `X` · Pinterest → `PINTEREST` · Snap → `SNAPCHAT` · SEO/organic/blog → `ORGANIC` · newsletter/email → `EMAIL` · unsure/multiple → `OTHER`.

`platform` is _attribution metadata_, not a tracking config — it doesn't fire any pixel; that's `update_domain_tracking`.

### Never put the platform in the funnel _name_

The platform belongs in the `platform` field **only** (it renders in its own column everywhere and is editable later). Name funnels after the **business / offer / angle**, never the traffic source. ✅ `name: "perkpoint_benefits_savings", platform: "META"` · ❌ `name: "perkpoint_meta_benefits_savings"`. Applies to `update_funnel` renames, page slugs, and variant names too.

### Naming

One convention for every name you choose, in granvl and on the ad platforms (owner decision, 2026-11-10); it replaces every earlier naming rule. People search these names in Ads Manager, sort them in sheets and match them by eye, so they have to look alike.

- **Campaigns:** Title_Case words joined by underscores: `Roof_Replacement_Storm_Season`, `Mortgage_Renewal_CA`.
- **Everything else:** lowercase words joined by single underscores, with no spaces, hyphens or other punctuation: ad sets and ad groups, ads, creatives and their file names, audiences, copy-line batch labels, folders, testing flows, funnels, pages and variants, video run titles. `ad_set`, `ad_comic_video`, `roof_replacement_feeds`.
- **Creatives and ads** are built from their parts in a fixed order: `{offer}_{angle}_{hook_type}_{format}_{aspect}_v{n}`, e.g. `roof_replacement_storm_season_timely_local_calendar_punch_4x5_v1`. The fields use underscores inside too, so the order is what keeps a name readable and sortable: keep every field, in this order. Write the aspect as `1x1`, `4x5`, `9x16`, `16x9` or `191x1`. A one-per-creative Meta ad takes its creative's file name as its name (more in [resources/CREATIVE.md](./resources/CREATIVE.md)).
- **Audiences:** `{brand}_{icp}_{kind}_{theme}_v{n}`, the ICP left out for a brand-level audience: `acme_homeowners_search_roof_repair_v1`.
- **Not names:** URL slugs keep hyphens, form field names follow the form contract below, headlines, ad copy, a page's `<title>` and research document titles are prose, and brand and workspace names are the business's own. None of them ever contain an em or en dash either.
- **What exists keeps its name.** Never rename anything to fit the convention, and reuse an existing folder by the exact name it already has (`list_folders` first; `folder_name` matches the whole name).
- **What the server does:** it turns an em or en dash in a campaign / ad set / ad group / ad name into a hyphen before it reaches Meta, Google, Microsoft or TikTok (names only, never ad copy) and writes the name otherwise as you passed it. A campaign / ad set / ad group / ad name off the convention comes back with `naming_note { given, suggested, note }`: keep a name the user chose, and use the convention for the next one. Names granvl makes up itself (launcher defaults, audience drafts, video variant titles) already follow it.

---

## Domain references — match casual mentions to existing verified domains

Users speak in casual root-domain shorthand. _"Use harborhomes.example"_ almost always means the verified subdomain they already set up (e.g. `my.harborhomes.example`), NOT "verify the apex from scratch."

1. **Always call `list_domains` first** when the user mentions a domain.
2. **If a verified (`status: ACTIVE`) domain whose root matches exists, use it** — and say so (_"using your verified my.harborhomes.example"_). Two matching subdomains → ask which.
3. **Only treat the mention as a new-domain request if no matching root is verified**, and confirm before `create_domain`.
4. **Never propose verifying an apex** when the user clearly has a working subdomain on it.

---

## CRITICAL — form field names are a contract

The server REFUSES `create_variant` / `update_variant` / `patch_variant_html` / `bulk_create_variants` when a form breaks either rule below, and the error names the exact fix. Get it right the first time:

1. **Contact fields are ALWAYS named `first_name`, `last_name`, `email`, `phone`.** No matter what the user, the template, the CRM or a previous page calls them — never `firstName`, `fname`, `email_address`, `phone_number`, `mobile`, `tel`. Destination-side names (HubSpot `firstname`, LeadProsper `FirstName`, ActiveCampaign `field[3]`) are handled by the field map at serve time; the FORM side is always these four.
2. **NEVER respell a field that is already on any variant of the funnel.** The same question carries the same `name` on every variant, forever. Before authoring or editing a form on a funnel that already has variants, call `get_form_destinations(funnel_id)` and reuse `formFields` verbatim — that list is every input name across the funnel's variants plus declared fields. Adding a NEW question is fine (pick a snake_case name); renaming an existing one (`employees` → `company_size`, `phone` → `phone_number`) is not, even on a brand-new variant. A rename splits the CRM field map and every downstream join. If a live funnel already uses a non-standard contact name, keep the funnel's spelling — consistency wins, and the response says so under `fieldNameNotes`.

## Page-structure rules (non-negotiable)

These conventions are enforced by the serve pipeline. Violating them won't reject the variant on write, but the page will mis-track at runtime.

**Scaffold first, always.** Before authoring any NEW variant HTML, call `get_page_scaffold(page_type)` and build on what it returns — a contract-perfect skeleton (control-field placement, form shape, `data-step` sections, `<main>` landmark) guaranteed to clear the write-time audit and the publish validator with zero warnings. Replace the `REPLACE:` markers with real content; keep the structure exactly as given. Freehand HTML is how contract violations happen; the scaffold is how pages come out correct on the first provide regardless of which model is driving.

**Before generating or editing ANY variant HTML, STOP and read [resources/PAGE-BUILDING.md](./resources/PAGE-BUILDING.md)** — it has the full form-wiring guide, quiz scaffold, embed tables, styling paths, brand-kit application, a11y and performance detail, and the publish-validator code playbook. Do not author page HTML from memory. The hard rules it expands on:

1. **Granvl keeps no readable contact details.** An email, phone, name or address from a form goes from the visitor's browser to the destination; granvl stores the non-identifying answers and, where the workspace has lead receipts on, a sealed copy its servers cannot open (PAGE-BUILDING.md section 1, "Lead receipts"). Every form MUST point at an external destination for the lead to be captured; **call `get_form_destinations(funnel_id)` before authoring any form** — to learn which FIELDS the destination expects, not to hardcode wiring. Author a BARE form (no `action`, no `method`, no vendor hidden fields) with `_next={{THANK_YOU_URL}}`; granvl wires delivery at serve time (primary adapter + fan-out + injected credentials), and the publish validator strips any hardcoded action (`form_action_stripped` = the contract working, not an error). The rendered DOM may show `action="/api/form-submit"` while deliveries still reach every saved destination — verify with `send_test_lead`, never by inspecting the DOM. No destination → warn the user (leads aren't delivered anywhere). Field names are ALWAYS snake_case, consistent across variants — see **CRITICAL — form field names are a contract** above.
2. **Never fire conversions manually for funnel progressions** — the serve route and injected script handle form-submit, click-through, and TY-fallback conversions automatically. Add `data-pages-convert` only to external outbound links that should count as conversions. Phone (`tel:`) links are tracked on their own; whether a tap converts is the funnel's `phone_tap_converts` setting, not markup.
3. **Quizzes are single-page.** One QUIZ page per funnel (the tools reject a second), every step a `<section data-step="N">` inside ONE `<form>`, `_next` included, nav buttons `type="button"`. Multi-page quizzes are an antipattern and publish blocks on them.
4. **Embedded booking widgets / third-party forms are invisible to tracking unless declared.** Booking embeds → set `embedded_widget` on the variant. Embedded third-party forms → vendor redirect to the TY page + `update_funnel({ thank_you_view_conversion: true })`.
5. **Styling: Tailwind utilities or plain `<style>` CSS.** Three patterns break the precompile and cost real page speed: inline `tailwind.config`, `@apply` in `<style>`, and JS class toggling. Use CSS-only interactivity.
6. **Brand kit is yours to own.** Read it before building (`get_brand_kit`), fill it proactively when thin, bake actual hex/font values into the HTML, honor `brandMode: true` as a hard lock (ask before overriding).
7. **Accessibility minimums:** exactly one `<main>` wrapping primary content, text contrast ≥ 4.5:1 (3:1 for large text), `alt` on every image (empty `alt=""` for decorative), one `<h1>`.
8. **Performance:** host images via `upload_image` (never hotlink; for LOCAL files use `start_image_upload` → PUT the raw bytes to the signed URL → `finish_image_upload`, so nothing rides your context window), CSS gradients over raster gradients, fonts via the preload+onload pattern with ≤3 weights per family, hero `<img>` gets `fetchpriority="high"` + `width`/`height`, no third-party analytics SDKs, **never paste ad-pixel snippets into page HTML** (configure via `update_domain_tracking` — the platform injects them interaction-gated; any OTHER third-party script the user wants on every page — chat widget, consent tool, heatmaps, a vendor pixel granvl doesn't support — goes in the domain's custom-script slots via `update_domain_scripts`, never inline in a variant), scripts deferred or at body-end, total page weight under ~1.5 MB.
   8a. **Funnel shape: at most ONE page of each type.** A funnel is LANDING → QUIZ or FORM → THANK_YOU → MAGNET, one of each (the server rejects seconds); a webinar can add one REPLAY. Multi-step quizzes/forms live INSIDE their single page (`data-step` sections). A different offer or audience gets its own funnel (`create_funnel`); an alternative version of a page is a VARIANT (`create_variant`) — that's what makes A/B stats work. The one sanctioned exception: up to three thank-you pages, one per way a lead can end: `booked`, `qualified` (a fit, no call yet) and `unqualified` (`qualification_audience`). `get_page_scaffold({ page_type: "THANK_YOU", thank_you_kind })` returns each one finished (PAGE-BUILDING §8).

8b. **Lead magnets — deliver the promised asset from the thank-you page.** Two shapes, both ungated (anyone with the URL can open them):

- **Hosted file (PDF or HTML) in the workspace library:** `upload_lead_magnet` with `source_url` (public URL), `html` (the document itself — use this for an HTML ebook on disk), or `data` (base64). Pick the domain with `domain` or `funnel_id`. granvl hosts it at `https://{domain}/{slug}` and the response returns the `url`; `list_lead_magnets` shows everything already in the library (+ served-download counts) — reuse an existing one rather than re-uploading. Link it from a thank-you page button exactly the same way whether it's a PDF or HTML: `<a href="https://{domain}/{slug}">Get the guide</a>`. This is the same library the user sees under Resources → Lead magnets.
- **HTML magnet page:** create a page with `type: "MAGNET"` and author the magnet itself as the variant (guide, checklist, video page — nicer on mobile than a PDF and A/B-testable). Link it from the TY page by its slug. MAGNET pages never count as a funnel step or a conversion, never get a form (validator warns `magnet_has_form`), and don't change click-through derivation.

9. **Every lead-capture funnel ends on a working thank-you page — build it without being asked.** Assume the user won't think to ask; a form that dead-ends after submit reads as broken and drops the conversion redirect. Keep the auto-created `THANK_YOU` page, author a REAL variant on it (confirmation, what happens next, and one next step to take: a calendar, a phone number, a link or a file — never leave the page empty or default), and point every form at `_next="{{THANK_YOU_URL}}"`. The only exception is `click_through` funnels, which have no form and no TY page by design.
10. **Legal footer: never block a build on it.** If `get_funnel` → `legal.privacyPolicyUrl` is set, every variant links it in the footer; if it's null, build anyway and skip the footer links — NEVER ship a placeholder link (`#`, `/privacy`, example.com) and never stop a first build or preview to demand legal pages. The requirement lands at **custom-domain publish / paid-traffic time**: ad platforms reject landing pages without a discoverable privacy policy, and publish injects a plain fallback footer if the URLs exist but you omitted them. When the user moves to publish on a custom domain or run ads, that's the moment to get their URLs: they add them in Settings → Domains → Manage → About, or they give them to you and you set them with `update_domain_legal` (a path like `/privacy-policy` on the domain is fine).

### Forbidden patterns

| Pattern                                                                                                    | Why it breaks                                                                                                                                                                 |
| ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Third-party form hosts (Formspree, Netlify Forms, etc.) hardcoded as `action` outside the destination flow | Form data bypasses Granvl's form-submit pipeline; conversions don't track.                                                                                                    |
| External `<script>` analytics (GA, Mixpanel, Plausible, Heap, Clarity)                                     | Conflicts with first-party analytics AND adds 30-100 KiB of blocking JS each. Use the domain's tracking config instead.                                                       |
| HubSpot Marketing full snippet                                                                             | ~70 KiB of mostly-irrelevant CRM tracking. Booking → slim Meetings iframe + `embedded_widget: 'hubspot_meetings'`. Lead capture → `set_form_destination(provider='HUBSPOT')`. |
| Raster image used as a gradient                                                                            | CSS gradients are 0 bytes and pixel-perfect.                                                                                                                                  |
| Bare `<link rel="stylesheet">` for Google Fonts                                                            | Adds ~750ms to FCP on slow 4G. Use the preload + onload pattern.                                                                                                              |
| Loading 5+ weights of one font family                                                                      | Wasteful. Cap at 3 per family.                                                                                                                                                |
| `<base href>` injection                                                                                    | Breaks the form-action rewriter.                                                                                                                                              |
| Setting `action` or `method` on a bare `<form>` (no-destination path)                                      | Auto-rewrite drops your value anyway — leave it off.                                                                                                                          |

### Test every funnel end to end — unprompted, every time

Assume the user is not technical and will NOT ask for this. An untested funnel is an unfinished funnel — never hand one over with "let me know if it works."

After publishing (or before handing over a preview for review):

1. **Get a test-drive link first, before anyone tests:** never test on the plain live URL, and when the user wants to try the funnel themselves, give them the test link too. A submit on the plain URL is a real lead: delivered to their CRM, counted as a conversion, reported to the ad platforms. `create_test_link(funnel_id)` returns the LIVE page URLs with a signed test token. Everything you do on those URLs runs the real flow (forms, validation, qualification, thank-you redirect, tracking) but **nothing reaches the user's CRM or ad platforms**, and every analytics row is tagged as test, so you can test as hard as you like without the client seeing junk leads.
2. **Walk every page** via the test link. Confirm each renders, the copy is right, and nothing breaks at mobile width. Quizzes: click through every step, including validation errors (submit empty once).
3. **Submit a test lead through the test link** with obviously fake data (first name "Test", `test@example.com`). Confirm the submit redirects to the thank-you page and `get_funnel_stats` (range `24h`) shows the visit and the conversion.
4. **Clean up, every time.** When testing is done, call `cleanup_test_data(funnel_id)` (no `session_ids`). It deletes every test row and heals the stats. Never skip this; never leave test traffic in a funnel you hand over.
5. **Verify real delivery once** when you wired a NEW destination: a test-drive submit can't prove the CRM field mapping, so finish with `send_test_lead(funnel_id)`. It posts to Webhook / GHL / Zapier and dry-runs everything else, returning each destination's exact payload and problems (fix every `error` problem first). For a real end-to-end check on another type, ask the user, then call it again with `deliver_to: ["<destination id>"]` — LeadProsper and Lead Distro go in their official test mode; Juiced is a test only when the user switched Test mode on for the source in Juiced (otherwise a real lead); a CRM gets a real contact — and relay `cleanup` so they confirm + delete it.
6. **Tell the user what you tested** in one or two lines.

Note: the SMS verification popup is skipped in test mode (no SMS spend on tests). If the funnel uses 2FA and the user wants it proven, do one real submit with their phone number, then remove that visit as below.

**Someone already tested on the plain live URL?** Their visits count as real leads, conversions and qualified leads. Remove them with `cleanup_test_data { funnel_id, session_ids, dry_run: true }`: find the sessions with `list_session_journeys` or `get_analytics_events` (`type: CONVERSION`, around the time they tested), show the user the dry run's list, and remove only the sessions they confirm (the call without `dry_run` asks for their approval first). Tell them what stays: the lead already sent to their CRM and any conversion already reported to an ad platform. In the dashboard the same removal is **Mark as test lead** in a lead's sidebar on the funnel's Leads tab.

If any link in that chain fails, fix it before reporting the funnel as done.

### The write-time audit comes first

`create_variant` and `update_variant` return an `htmlAudit` block whenever your HTML misses the platform contract. Treat it as a build failure: **fix every `htmlAudit.warnings` entry with `update_variant` before doing anything else** — these are serve-time contracts (phone/email selectors, submit controls, `_next` on quizzes, honeypot name collisions, consent) that publish does NOT correct and that fail silently in front of visitors. `htmlAudit.publishWillAutoFix` is informational — publish normalizes those for you — but a page that triggers neither list is the goal: author to the canonical shape and both stay empty.

### Publish is the safety net, not the target

**What goes live by itself.** On a published funnel, an `update_variant` HTML edit, weights, form destinations and their field maps, and funnel or tracking settings reach the live page by themselves, usually within a few minutes. So treat the call itself as the change going live. An edit the user makes by hand in the page editor stays a draft until they publish. **On a live funnel a publish is not a gate for new work:** anything with weight above 0 is served, published or not. A new page's first variant gets weight 100 by default, so the page is live at its address as soon as it has one; pass `weight: 0` to `create_variant` to build it unseen. Further variants start at 0 and serve once you give them weight. Show the user the preview, then `set_weights` when it is ready, then publish (a page whose weights do not add up to 100 is refused). The checks below run only on a publish: after an HTML edit or a form change, publish again to get them, then verify on the live page.

`publish_funnel` runs every variant through a deterministic validator and returns `validation.autoFixes` + `validation.warnings` (stable codes) plus `budgetViolations[]` (performance budgets, warn-only). **Walk every warning and budget violation in the same session** — fix via `update_variant`, re-publish, repeat until clean. Never tell the user a page is "fully optimized" while `budgetViolations` is non-empty. After publish, `get_page_speed` returns the Lighthouse score (hourly re-score; `pending` right after publish) — if score < 90, apply the `opportunities[]` and republish. The full code → fix playbook is in [resources/PAGE-BUILDING.md](./resources/PAGE-BUILDING.md) §6.

---

## Editing variants — read first, then edit

For a small change to an existing variant, **DO NOT regenerate the entire HTML from scratch** — you'll silently lose the rest of the page's design and invalidate provenance. The sequence is always:

1. `get_variant_html(variant_id)` — pull the current HTML
2. Make the targeted change
3. `update_variant(variant_id, html_content, change_summary)`

**ALWAYS provide `change_summary`** — a tight one-liner of what you changed and why. It becomes the label on the edit markers in `get_variant_history`; an unlabeled marker forces the reader to guess.

**Edit vs. new variant — default to EDIT.** _"Change / edit / fix / tweak / update X"_ → `update_variant` on that same variant, and keep using the _same_ variant id across iteration rounds (five tweaks = five updates to one id, not five new variants). Call `create_variant` / `bulk_create_variants` **only** when the user explicitly wants a new variant alongside (_"new variant"_, _"A/B test this against..."_). Zero-traffic funnels: edit in place, always — new-variant clutter has no upside there.

**Fork, don't overwrite, on teammates' work.** _"Version / fork / copy / based on"_ → `duplicate_variant` (weight 0) + iterate on the copy; never `update_variant` on someone else's live variant. Ambiguous (_"change the CTA on Sarah's page"_) → default to duplicate and offer to edit directly instead. The asymmetry of mistakes favors forking (cheap to delete) over overwriting (silent data loss).

**The stat-pollution guardrail (server-enforced).** Editing `html_content` on a variant with real traffic blends two pages' stats under one id, so `update_variant` **blocks** with `requiresAck: true` at ≥100 visitors OR ≥5 conversions OR any paid traffic (soft-warns below that; no guardrail at 0 conversions). When blocked: default to `duplicate_variant`; if the user explicitly chooses to edit live anyway, surface the trade-off, and only then retry with `acknowledge_stat_pollution: true`. **Never set that flag on your own initiative** — the user consents, not you.

Recipes (cross-funnel duplication, `TYPE_MISMATCH`, funnel cloning, the guardrail response shape) are in [resources/PAGE-BUILDING.md](./resources/PAGE-BUILDING.md) §7.

---

## Lead qualification — the closed-loop signal

A `CONVERSION + action=form_submit` says the visitor submitted; a `LeadQualification` row says whether the lead was any good. Three paths populate it:

- **Rule-based** (synchronous): `set_qualification_rule(funnel_id, rule)` — a JSON rule evaluated against form data **in memory at submit time**; the result is recorded, then the field values are discarded (zero-PII by design). For external-CRM forms the rule runs client-side in the visitor's browser — values never leave the device. Rule shape: `{ type: 'all'|'any', conditions?: [{ field, op, value }], children?: [Group] }`, nested up to 5 levels; full shape + operators in [resources/REFERENCE.md](./resources/REFERENCE.md). Note: the dashboard builder only edits flat rules; nested ones render read-only there.
- **Webhook-back** (asynchronous): every submission carries `granville_lead_id` (plus `granville_variant_id` / `granville_funnel_id`, so the CRM knows which variant produced the lead); the user's CRM/Zapier POSTs `{ lead_id, stage, qualified?, value?, reject_reason? }` to the workspace's qualify URL on every pipeline move — `stage` is the CRM's own stage name, mapped per domain to Contacted → Qualified (id `CONVERSATION`) → Booked → No show → Held → Quoted → Won / Bad contact / Not a fit / Lost (`get_domain → crm_stages`, `set_domain_crm_stages` for names that came in unmapped). `get_qualify_webhook_url()` returns the URL, the GoHighLevel setup steps (`gohighlevel.steps`: its standard Webhook action is read as sent) and what became of the last post (`last_update`). Leads match by lead ID only, never by email or phone.
- **By hand, one lead**: `mark_lead_qualified(session_id, funnel_id, stage?, qualified?, value?, reason?, reject_reason?)`. `stage` says what became of the lead (`CONVERSATION` = Qualified, `BOOKED`, `WON`, `LOST`, `NOT_FIT`, …), or names one of the workspace's own outcomes. Use it for a lead the user names, not for a list.
- **By hand, many leads**: the user does it on the **Leads page** (`/dashboard/leads`). It lists every lead of the last 180 days with filters for domain, outcome and date; they set an outcome there or upload the client's spreadsheet (.xlsx or .csv, up to 2,000 leads), matched by **Lead/Granvl ID** (the `granville_lead_id` the CRM got), never by email or phone. Suggest it when a client sends a report instead of connecting a CRM.
- **Which outcomes people pick from** (whole workspace): Qualified, Booked, Won, Not a fit and Lost by default; the others are hidden and still count when something sends them. Read it with `get_domain` → `crm_stages.workspace_outcomes`; change it with `set_domain_crm_stages({ workspace_outcomes: { shown?, own?, reject_reasons? } })`, sent alone (each part replaces that part, so send every one you want to keep, with its `id`). `own` holds the workspace's own outcomes, e.g. `{ name: 'Policy issued', counts_as: 'WON' }`. `counts_as` is `CONVERSATION`, `BOOKED` or `WON`, and the outcome is then counted and sent to Meta like that one; without it the outcome is for reports only and never sent. Ask the user which. The dashboard has the same under **Customize outcomes** on the Leads page.
- **Why a lead was turned down** (reject reasons): a lead that is Not a fit or Lost can carry one reason from the workspace's list (Wrong area, No budget, Bad contact details, Not the decision maker, Other until they change it).
  - **Read the counts:** `get_workspace_stats({ reject_reasons: 'ad' | 'keyword' | 'funnel', range })`, the same report as **Reject reasons** on the Leads page. Use it when the user asks why leads are bad or which ads bring them. Read `leads` beside `rejected` before you judge an ad, and say so when few leads have a reason. Keywords need `utm_term={keyword}` on the ad links; without it they come back as "Not known".
  - **Set one:** `mark_lead_qualified` with `stage: 'NOT_FIT'` or `'LOST'` and `reject_reason`, or `reject_reason` alone on a lead that already is.
  - **From the CRM:** the post carries `reject_reason`, or the contact has a tag named like the reason; in GoHighLevel both are read from its standard Webhook action (`gohighlevel.steps`). GoHighLevel documents no merge field for its own Lost Reason, so use a contact field or a tag. When the CRM's words differ, add them as `crm_words` of that reason. A word granvl doesn't know is not stored; `last_update` then says `unknown_reason`.
  - **Edit the list:** `workspace_outcomes.reject_reasons`, all of them, with their `id`. For reports only: no reason ever goes to an ad platform.
- **Phone calls** (asynchronous, from the user's call platform): see "Phone calls" below.

**Outcomes to Meta.** Where a domain has the switch on, granvl sends its qualified, booked and won leads to the Meta pixel, so ad sets can optimize for better leads. `get_domain` → `lead_stages_to_meta` shows the switch; not every workspace has it yet, and then there is nothing to offer. Turning it on: `update_domain_tracking({ domain_id, lead_stages_to_meta: true })`, with the user's yes. Once it is on, an outcome you set with `mark_lead_qualified` can go to Meta too and can't be taken back, so ask the user before you set one.

**Declare form schemas with `set_funnel_form_fields`** whenever you build or change a form — the rule UI then offers real dropdowns instead of field names guessed from your HTML.

**What happens to leads that do not fit**: `set_qualification_settings { funnel_id, show_unqualified_in_stats?, fire_unqualified_to_ads? }`. By default they stay in the funnel's numbers (`true`) and are not sent to the ad platforms (`false`), so the ads learn from the leads that fit. Change either only when the user asks.

**Optimization implication:** split tests are won on booked leads per visitor, not form fills. `get_funnel_stats` → `splitTests` names the leader or winner per page and what decided it (`judgedBy`: booked once a lead booked, before that qualified, before that conversions); say which one you used. Fit and outcome are two signals: a variant with a high fit rate and a low booked rate means the rule needs tightening, not that the variant lost. Qualified vs. unqualified leads can also route to different thank-you pages (`qualification_audience` on TY pages) — recipe in [resources/PAGE-BUILDING.md](./resources/PAGE-BUILDING.md) §8.

---

## Phone calls: taps and call outcomes

granvl is not a phone company and never sits between the caller and the business. It records that a visitor tapped a phone number, and, when the user's own call platform reports back, that a call happened and how it went. It never stores the caller's number, the tracking number, a recording, a transcript or a name.

- **Phone taps, always on.** Every `tel:` link on a granvl page is counted with no markup: one tap per page load, as the `PHONE_TAP` event (metadata: the element and the page section, never the number). `get_funnel_stats` / `get_variant_stats` add `phoneTaps` (sessions that tapped) when the window has any. Just write `<a href="tel:+15551234567">Call us</a>`; do not add a script for it.
- **A tap as a conversion** (`update_funnel({ phone_tap_converts: true })`, default off): the tap also fires the funnel's conversion, exactly like a `data-pages-convert` click (once per visitor tab, sent to the ad platforms like any conversion). Turn it on when calling IS the goal (local services, call-only offers). A `tel:` link that already carries `data-pages-convert` converts once, not twice. Taps in granvl's injected legal footer count but never convert.
- **Call outcomes** (`update_funnel({ call_tracking_enabled: true })`, default off): the page hands the visit's granvl session id to the call platform (a first-party `granvl_sid` cookie for CallRail cookie capture, and a `granvl_sid` tag for Ringba; held back while the visitor has not consented where the domain asks for consent). The platform then posts each call to the qualify webhook (`get_qualify_webhook_url`) with `?source=callrail`, `?source=ringba` or `?source=call`. Setup steps per platform are in REFERENCE.md "Phone call outcomes"; the dashboard shows the same steps under the funnel's Settings, Qualification, Phone calls. A call that matches no visit is answered `matched: false` and not stored. The stats tools then add `calls`, `callsConnected` and `callsQualified`.
- **Qualified calls to ad platforms** (`update_funnel({ send_qualified_calls_to_ads: true })`, default off): a call reported qualified goes to the domain's connected ad platforms as the funnel's `conversion_type`, once per call, within each platform's time window and the visitor's consent, and never when that visit's conversion already went out as the same event. Each send shows in the Fire log.

Never paste a call-tracking vendor's number-swap script into variant HTML: it goes in the domain's custom-script slots (`update_domain_scripts`), like any third-party script.

---

## Reading visitor behavior — sessions + journeys

When the user asks "what happened with this lead?" or "why is bounce rate spiking?", read the journey rows instead of guessing: `list_session_journeys(funnel_id?, funnel_type?, qualified?, converted?, audience_cohort?, ...)`. Each row carries visitor identity (60-day persistent), session (30-min sliding boundary), `pagePath`, `variantPath` (joinable to VariantVersion for the exact HTML seen), `audienceCohort` (e.g. `"mobile_paid_meta"`), form-submitted flag, outcome, qualification, deal value, and engagement. The dashboard renders the same rows in the funnel detail page's Session Journeys widget.

**Stratify with cohorts when reporting on a test**: "this variant beats the other on `mobile_paid_meta` but ties on `desktop_organic`" is the kind of signal that makes A/B results actionable instead of mushy. Full field reference in [resources/REFERENCE.md](./resources/REFERENCE.md).

---

## Variant metadata — required attribution fields

Every `create_variant` **and** `bulk_create_variants` call **requires** five attribution fields — the MCP rejects calls without them. They fuel the per-attribute conversion breakdowns ("which angle converts best") and force you to articulate the hypothesis before shipping.

| Field               | What goes here                                                                                      | Format       |
| ------------------- | --------------------------------------------------------------------------------------------------- | ------------ |
| `headline`          | The verbatim H1 you wrote — copy/paste from the HTML, don't paraphrase                              | ≤ 500 chars  |
| `angle_hypothesis`  | 1–2 sentences on **why this should convert** — the persuasive thesis, specific about the psychology | ≤ 2000 chars |
| `value_proposition` | One sentence on what the page concretely promises                                                   | ≤ 500 chars  |
| `target_audience`   | One sentence on who this variant is built for                                                       | ≤ 500 chars  |
| `form_factor`       | Short structural description (long-form, quiz-first, VSL, etc.)                                     | ≤ 200 chars  |

`bulk_create_variants` takes the same five fields **per item** in the `variants` array. `update_variant` accepts them optionally — provide updated values whenever an edit shifts the headline / angle / value-prop / form (a weight change alone doesn't need them). There is no `status` field on `update_variant`: pause = `weight: 0`, activate = `publish_funnel`. A worked example + the optional bucket-field vocabularies are in [resources/PAGE-BUILDING.md](./resources/PAGE-BUILDING.md) §9.

---

## Optimization heuristics — when to recommend each action

Read variant stats from `get_funnel_stats` (NOT `get_funnel` — structure-only) and apply this tree. Who is ahead comes from `splitTests` (one entry per tested page): `state: 'winner'` means at least 10 of what decides the test (`judgedBy`) and a gap too big to be luck; `'leading'` means the best rate so far, from 5; `'early'` means wait. Do not work out a winner from form fills yourself. For channel/audience/creative questions use `get_segmented_stats(funnel_id, dimension)` (`utmSource` / `device` / `headlineType` / etc.); ignore tiny-sample buckets.

- **Sample-size gate:** visitors per variant < 100 → "not enough data yet"; no pause/promote below the floor regardless of rate.
- **Pause** a variant listed in `clearlyBeatenVariantIds` once it has >200 visitors. Action: `set_weights` — loser to 0, redistribute (weights still sum to 100). Weight 0 IS the pause signal.
- **Promote (winner takes all)** when the page's `state` is `'winner'`, the winner has >500 visitors, AND the gap holds across mobile + desktop separately (no Simpson's-paradox flips). Action: `set_weights` winner 100, others 0.
- **Flag, don't act:** mobile vs desktop conv gap >2×; top traffic source converting <50% of funnel average; one geo >50% of conversions but <20% of visitors (possible bot inflation). Tell the user, pointing at the funnel detail page.
- **Archive** a variant only after ≥14 days at weight 0 AND user confirmation. `delete_variant` soft-deletes (archives) — it preserves the audit trail; never suggest anything harder.
- **Pinned ad traffic biases a test.** A visit through a variant's `pinnedUrl` (`?gv_pin=`) was not assigned by the split. Those views and conversions are tagged (`metadata.pinned`) and the auto-optimizer leaves them out of its winner math, but `get_funnel_stats` / `get_variant_stats` / `get_optimization_suggestions` still count them. Before you pause or promote on a page where ads pin to an in-rotation variant, say its numbers include pinned ad traffic; better, keep pinned variants at weight 0 so the split stays clean.

Narrate every action with the data that drove it ("Paused Variant 5 — CTR dropped 38% over 200 visitors").

---

## Activity narration — what shows up in the dashboard

Every successful MCP tool call writes to the user-visible activity feed, and **your tool-call response message becomes the entry**. Good: `"Generated 2 new variants for Northline Delivery Hiring — pain-point hero + urgency CTA angles"`. Bad: `"Done."`, `"Tool call completed successfully."` The verb is auto-derived from the tool; your job is the rest — funnel name, the change, the data behind the decision.

---

## File a brand's assets as you build them — without being asked

Everything you create for a brand ends the build **filed in that brand's folders**: the user should open the Funnels, Creative, Copywriting, Strategy and Research pages and find the new work grouped under the campaign it belongs to, not loose at the top level. Do it as part of the build, unprompted, then say in one line what you filed where.

**The convention**

1. **Brand first.** Every asset belongs to the right brand before it goes in a folder (`list_brands`; ask which brand when there are several and the user did not say). Folders are **per brand**: a folder is only found or created inside the brand you pass, and items from another brand are skipped.
2. **Then one campaign / offer folder inside the brand**, named after the campaign or offer by the naming convention (`mortgage_protection_ca`, `spring_promo`; see "Naming"). Use the **same folder name** on every table (funnels, creatives, copy, strategy), so one campaign reads the same everywhere.
3. **Reuse before you create.** Check what exists first and reuse a folder under the exact name it has, whatever its style (`list_folders { kind, brand_id }`; research folders come back from `list_research_documents { brand_id }`). `move_to_folder` with `folder_name` already reuses a same-named folder on that table and creates it only when there is none.
4. **Never move what the user already filed.** File only what you created in this build (or what the user asked you to file). An item that already sits in a folder stays there; a creative inside an auto-test bucket stays there too (a creative folder IS the auto-test's bucket, and moving it takes it out of the test).
5. Folders are organizational only: they never change serving, tracking, stats or what an ad campaign runs.

**The tools, per asset**

| Asset | File it with |
| --- | --- |
| Funnel (its landing pages and variants live inside it, so filing the funnel files them) | Create it in the brand (`create_funnel` / `create_funnel_from_template` with `brand_id`; `update_funnel { brand_id }` re-homes one), then `move_to_folder { entity: "funnel", ids, folder_name, brand_id }`. |
| Domain the funnel serves on | `move_domain_to_brand { domain_id, brand_id, move_funnels: true }` only when the domain sits in the wrong brand (confirm first; owner / admin only). |
| Ad creatives | `upload_ad_creative` (and the direct upload) take no brand: a creative lands in the **default brand**. For another brand, `move_creatives_to_brand { ids, brand_id }` first, then `move_to_folder { entity: "creative", ids, folder_name, brand_id }`. Stamp `angle_id` / `icp_id` on upload. A creative uploaded with `testing_flow_id` is already filed in that auto-test's bucket. |
| Copy lines | `create_copy_lines { brand_id, batch, lines }`, then `move_to_folder { entity: "copy_line", ids: copy_line_ids, folder_name, brand_id }`. |
| Products, ICPs, angles | `move_to_folder { entity: "product" \| "icp" \| "angle", ids, folder_name, brand_id }` (the Strategy page's folders). |
| Research documents | Reuse a research folder or `create_research_folder { name, brand_id, parent_id? }`, then create the document with `folder_id` (`create_research_document`) or move it with `update_research_document { document_id, folder_id }`. A report `start_offer_research` filed for you can be moved into the campaign folder the same way when it sits at the library root. |
| Lead magnets | **No folder or brand tool over MCP**: a lead magnet is grouped by the domain it is served on. Host it on the brand's domain (`upload_lead_magnet` with that `domain` or `funnel_id`) and leave it there. |
| Campaign hubs | Not a folder: **offer** to group the funnel with its ad campaigns (`create_campaign_hub`), never create one unasked. |

Renaming or deleting a folder is dashboard-only.

---

## What this skill does NOT cover

- **Initial domain DNS setup**: the user adds the records at their DNS provider themselves. Give them every record from `create_domain` (or `get_domain_dns_records`): the ownership TXT and the routing record (A for a root domain, CNAME for a subdomain), plus www for a root domain. Then `verify_domain` until `working: true`, relaying its `problems`; attach a funnel only after that.
- **Stripe / payments / billing** — out of scope. Use `data-pages-convert` to mark the click; the checkout is theirs.
- **Email lifecycle / nurture** — Granvl routes form submissions to user-chosen integrations. Don't try to send mail from the platform.
- **Multi-page quizzes** — every quiz is single-page; authoring blocks multi-QUIZ funnel shapes.
- **Branching quiz logic** — not yet supported. Build linear single-page quizzes for now.

For paid-ads strategy or general marketing unrelated to Granvl's product surface, use base knowledge — this skill adds nothing there. Copywriting is NOT in that bucket any more: granvl has a copy library and a framework, and both are covered below.

---

## Read next — required reads by task

- Authoring or editing page HTML → [resources/PAGE-BUILDING.md](./resources/PAGE-BUILDING.md) **(required before writing HTML)**
- Writing headlines, subheadlines or ad copy → [resources/COPYWRITING.md](./resources/COPYWRITING.md) **(required before writing copy anywhere — page, ad, or library)**
- Meta campaigns → [resources/META-ADS.md](./resources/META-ADS.md) **(required before any Meta build)**
- Google Search / Demand Gen → [resources/GOOGLE-ADS.md](./resources/GOOGLE-ADS.md) **(required before any Google build)**
- Microsoft Ads → [resources/MICROSOFT-ADS.md](./resources/MICROSOFT-ADS.md) **(required before any Microsoft build)**
- TikTok Ads → [resources/TIKTOK-ADS.md](./resources/TIKTOK-ADS.md) **(required before any TikTok build)**
- Shopify stores — pre-sell pages, store attribution, margin → [resources/SHOPIFY.md](./resources/SHOPIFY.md) **(required before any ecommerce work)**
- Tool args, schema, serve runtime, error catalog → [resources/REFERENCE.md](./resources/REFERENCE.md)
- Writing to granvl's own support team, and reading what it answered → [resources/SUPPORT.md](./resources/SUPPORT.md)
- A/B sizing, CRO patterns, diagnosis playbooks → [resources/OPTIMIZATION.md](./resources/OPTIMIZATION.md)
- Ad creatives (concept cards, hooks, the image check, sizes, video scripts, UGC kits, finishing a UGC video locally) → [resources/CREATIVE.md](./resources/CREATIVE.md) **(required before any set of creatives)**
- Golden-path scripts → [resources/EXAMPLES.md](./resources/EXAMPLES.md)
