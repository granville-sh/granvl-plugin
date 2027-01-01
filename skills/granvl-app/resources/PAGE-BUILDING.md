# Granvl — Page Building

The full authoring guide for variant HTML: form wiring, quizzes, embeds, styling, brand kit, accessibility, performance, the legal footer, and the publish-time validator. Read [../SKILL.md](../SKILL.md) first for the hard rules; this file is the how-to behind them.

> **Two things the user will never ask for but always needs:** (1) every lead-capture funnel ends on a real thank-you page — author a proper TY variant and point forms at `_next="{{THANK_YOU_URL}}"`; (2) test the funnel end to end before calling it done (walk each page, one live test submit, confirm the TY redirect + delivery + `get_funnel_stats`). Both are hard rules in SKILL.md.

> **File what you build, unasked.** When the funnel is built (and published, if this build publishes), put it in its brand's campaign folder: create it with `brand_id`, then `move_to_folder { entity: "funnel", ids: [funnel_id], folder_name: "<offer>_<market>", brand_id }` (reuses a same-named folder, creates it only when there is none; never move a funnel the user already filed). Its pages and variants live inside it, so they are filed with it. Details per asset in SKILL.md "File a brand's assets as you build them".

> **Start from a template when one fits.** Before building a funnel from scratch, call `list_templates` — granvl ships conversion-tested starting points (quiz flows, landers). `create_funnel_from_template` clones one into the workspace; then adapt copy/brand/images with `update_variant` and rewire the forms per this guide. Bespoke builds are for when no template matches.

---

## 1. Forms — contact details go to the destination, not to granvl

**Granvl never holds contact details it can read.** An email, phone, name or address goes from the visitor's browser straight to the destination. What granvl stores is the lead's non-identifying answers (a quiz choice, a coverage amount) for 180 days, and for the email and phone a one-way code used to spot duplicates.

**Lead receipts (the one full copy, sealed).** Where a workspace has them on, the visitor's browser also encrypts a copy of the whole submission before it is sent, and granvl keeps that sealed copy for 21 days. granvl's servers cannot open it; the key is held offline. It is a safety net for leads a CRM lost, not a place to read leads. When a user asks what granvl keeps, say this, never "granvl has no copy at all".

- **On or off:** Settings → Lead receipts shows it, with the storage region (Canada or the United States). Only an owner or admin can change it. Turning it on takes effect on each funnel's next publish; turning it off stops new copies at once.
- **Getting leads back:** an owner or admin opens the funnel → Settings → Conversion → **Request lead recovery**, picks dates within the last 21 days and gives a reason. granvl support opens the copies and sends the leads back securely.
- **You cannot do either:** there is no tool for it, on purpose, and support does not act on an email or a `message_support` message alone. Point the user to the button, soon: a copy is gone after 21 days. Leads sent while receipts were off cannot be recovered.
- Fix the delivery too: `get_form_destinations`, then `send_test_lead`.

**Implication:** every form on a Granvl-served page MUST point at an external destination (Formspree, GHL, HubSpot, ActiveCampaign, Supabase, Klaviyo for ecommerce newsletter / waitlist sign-ups, etc.) for the lead to actually be captured. The `/api/form-submit` fallback exists but only fires the analytics event + handles the `_next` redirect — it does not persist field values. A funnel without a configured form destination will see zero leads in the user's CRM.

**Before generating any variant that contains a form, call `get_form_destinations(funnel_id)`.** It tells you whether the user has connected a third-party destination, and exactly how to wire the form so submissions go directly to that destination — Granvl is never in the data path.

The tool returns `{ destinations: [...], guidance }`. **A funnel can fan out to MULTIPLE destinations** — wire the form to `destinations[0]` and Granvl's serve-time keepalive fan-out mirrors each submission to the rest, browser-side (Granvl is never in the data path for any of them). The MCP `set_form_destination` tool is non-destructive: it updates the same-provider destination in place or adds a new one alongside the others (never removing other providers unless `replace_all: true` is set explicitly); the user can also manage destinations in the dashboard funnel **Integrations** tab. The array is one of two shapes:

### A) `destinations: []` — no integration configured

**Warn the user.** Without a destination, the form will fire conversion events but the lead's contact info is lost (form posts to `/api/form-submit`, which discards field values after evaluating the qualification rule in memory). Strongly recommend they call `set_form_destination` before the funnel goes live.

If they want to proceed anyway (e.g. just testing), write a **bare form** (no `action`, no `method`); the serve route rewrites it to point at the fallback endpoint:

```html
<form>
  <input type="email" name="email" required />
  <input type="text" name="first_name" />
  <input type="hidden" name="_next" value="{{THANK_YOU_URL}}" />
  <button type="submit">Get my quote</button>
</form>
```

- **Do NOT hardcode** `action="https://formspree.io/..."` or any third-party host in this case.
- **Use the `{{THANK_YOU_URL}}` template token** in `_next` — the serve route substitutes the funnel's thank-you URL at render time.
- The `_next` URL is validated against the funnel's verified domain.
- **Honeypot — the whole policy, stated once:** authoring one is OPTIONAL. Publish injects an off-screen `_gotcha` input automatically when it's missing, on every form, whatever the destination — no provider needs special-casing. If you do author it, make it a hidden `<input name="_gotcha">` placed as a **DIRECT child of `<form>`** (nested in a wrapper div, publish can't see it and injects a duplicate), styled `position:absolute;left:-9999px`. The server rejects any submission where a honeypot field (`_gotcha`, `website`, `url`, `homepage`, `phone_number_2`) is filled — which also means you must **never name a real field** `website`, `url`, `homepage`, or `phone_number_2` (use e.g. `company_website`).
- **`submitted_at` is added for you.** At submit, publish stamps a hidden `submitted_at` input with the moment the form was sent, so every destination (native POST, fan-out mirrors, the broker, the CRM adapters) receives it. The format (ISO 8601 UTC by default; local ISO, `YYYY-MM-DD HH:mm:ss` UTC, US local, Unix seconds, or off) is a funnel setting under Conversion, next to the phone format. Don't author your own `submitted_at` field; map it at the destination if the CRM needs a named property (LeadProsper field maps must include it explicitly). Same for TrustedForm: when it is on, the snippet appends `xxTrustedFormCertUrl` (plus `xxTrustedFormToken`, which carries the same cert URL, and `xxTrustedFormPingUrl`) to the form at capture time — map `xxTrustedFormCertUrl` onto the buyer's cert-URL field in the LeadProsper map; the dashboard lists it and auto-matches the usual LP names. A submit that lands before the cert exists is held up to 2 s for it (never longer — a lead is never dropped over a cert), and every lead row records whether a cert was attached: the Lead capture tab flags **No TrustedForm cert** on leads whose browser blocked the script, and the workspace banner warns when a funnel's share of those passes one in ten.
- **Field-name conventions — ALWAYS snake_case, lowercase, underscore-separated:** `first_name`, `last_name`, `email`, `phone`, `mortgage_balance`, `zip_code`. NEVER `firstName`, `MortgageBalance`, `First Name`, or `Province`. **CRITICAL (server-enforced): the four contact fields are always exactly `first_name` / `last_name` / `email` / `phone`, and a name already used on any variant of the funnel is never respelled — read `get_form_destinations(funnel_id).formFields` first and reuse those names verbatim; the write is refused otherwise.** Use the SAME snake*case name across **every variant** of a funnel — inconsistent casing creates duplicate columns in form handlers (e.g. Formspree) and breaks integration field maps (e.g. LeadProsper, whose mapping keys are snake_case, so a `Province` input never matches the `province` mapping and the lead arrives empty). These names also feed the qualification-rule UI's field-name autocomplete (it parses your variant HTML; submissions aren't stored). The platform force-normalizes field names to snake_case at submit time as a safety net, but author them correctly — don't rely on the guard. Names beginning with `*` (`\_next`, `\_subject`, `\_gotcha`) are control fields and provide through untouched.

### B) `destinations: [...]` — integration(s) connected

**Author a BARE form here too** — no `action`, no `method`, no vendor hidden fields, no fan-out code. Granvl wires everything at serve time: `destinations[0]` gets the primary submit adapter, every other destination is mirrored browser-side (keepalive fan-out), and credentials/hidden fields are injected by the bake. What you control is the **field set and field names** (use `fieldShape` / the LeadProsper field map to know what the destination expects), the `_next={{THANK_YOU_URL}}` input, and the visual design.

**Do not hardcode the destination's `action`/`method`** — the publish validator strips them (`form_action_stripped` / `form_method_stripped`; that's the contract being enforced, not an error), and the serve route overwrites the action anyway. The live DOM may show `action="/api/form-submit"` while submissions still reach every saved destination through the runtime — **verify delivery with `send_test_lead` or the destination's own inbox, never by inspecting the DOM** (alpha QA-005/006: an agent read the DOM, concluded the destination was disconnected, and made edits the next publish reverted).

**Hidden fields** (`destinations[0].hiddenFields`) — reference only; the bake injects these. Shapes you may see: `source: "static"` (literal value, e.g. `lp_key`), `source: "cookie"` (read at submit time), `source: "page"` (URL/title at submit time). You never author them.

**Submit strategies:**

```
submitStrategy === "post"        — native browser submit. You still author a
                                    BARE form; the serve route wires the action.
                                    Used by Webhook, Formspree, Zapier, GHL
                                    (Workflow Webhook).

submitStrategy === "jsonp"       — granvl bakes the JSONP adapter at serve
                                    time: it intercepts submit, serializes the
                                    form data to URL query params, injects
                                    <script src="{action}?{params}&jsonp=true">,
                                    and defines the `window._show_thank_you` /
                                    `window._show_error` globals AC's eval'd
                                    response calls. Used by ActiveCampaign
                                    (their proc.php's CORS is unreliable; JSONP
                                    works around it). You author a BARE form
                                    only — no interception script, no stubs.

submitStrategy === "json-v3"     — Granvl bakes the adapter at
                                    serve time. Generate an ORDINARY bare
                                    <form> (no action/method) with
                                    standard <input name="..."> fields whose
                                    names match the HubSpot form's field
                                    internal names (firstname, lastname,
                                    email, phone, company, custom property
                                    names). The runtime adapter intercepts
                                    submit, reads cookies + page properties
                                    per the destination's hiddenFields
                                    config, builds the v3 JSON payload
                                      { fields: [{name, value}, ...],
                                        context: {pageUri, pageName, hutk?} }
                                    and POSTs to HubSpot directly from the
                                    visitor's browser. You don't write the
                                    fetch() handler — just the form.

submitStrategy === "leadprosper" — LeadProsper ping-post. Granvl bakes the
                                    adapter at serve time (like json-v3).
                                    Generate an ORDINARY <form> with normal
                                    <input name="..."> fields; the runtime
                                    adapter remaps them to LeadProsper's field
                                    names (per the saved field map), attaches
                                    lp_campaign_id / lp_supplier_id / lp_key
                                    from hiddenFields, and fires a
                                    mode:'no-cors' keepalive POST to
                                    direct_post, then redirects to _next.
                                    direct_post returns JSON + isn't CORS-
                                    enabled, so it CAN'T be the native form
                                    action. You don't write the handler — just
                                    the form, with the right field NAMES.

submitStrategy === "leaddistro"   — Lead Distro AI (leaddistro.ai) ping-post.
                                    Same shape as leadprosper: write an
                                    ORDINARY <form>; the baked adapter remaps
                                    fields (per the saved map, else pass-
                                    through by name), attaches flo_campaign_id
                                    / flo_supplier_id, and fires a CORS
                                    keepalive POST to /api/v1/ingest with the
                                    x-api-key header (a native form POST can't
                                    send headers → 401), then redirects to
                                    _next. The verdict (ACCEPTED / UNMATCHED /
                                    DUPLICATE) is readable and lands in the
                                    lead table. Field names are snake_case:
                                    first_name, last_name, phone, email, state,
                                    zip_code + the campaign's custom fields.
submitStrategy === "juiced"       — Juiced (usejuiced.com) ping-post. Same
                                    shape as leaddistro: write an ORDINARY
                                    <form>; the baked adapter remaps fields
                                    to the source's field titles (per the
                                    saved map, else pass-through by name),
                                    posts FLAT JSON with the source's API
                                    token as Authorization: Bearer (CORS
                                    keepalive; a native form POST can't send
                                    it), adds transaction_id, then redirects
                                    to _next. A network failure (no answer
                                    at all) is retried once with the same
                                    body; the transaction_id keeps Juiced
                                    from creating a second lead. The verdict
                                    (accepted / rejected / duplicate) lands
                                    in the lead table. zip is required.
submitStrategy === "klaviyo"      — Klaviyo list subscription (ecommerce
                                    newsletter / waitlist / quiz email capture).
                                    Write an ORDINARY <form>; the baked adapter
                                    builds Klaviyo's JSON:API client-subscription
                                    body (email / phone / first_name / last_name
                                    onto the profile, every other input as a
                                    profile property, the list from the saved
                                    list_id) and POSTs it browser → Klaviyo with
                                    the public key in the query (CORS; 202 =
                                    delivered), then redirects to _next. Email
                                    consent is SUBSCRIBED on submit; SMS only
                                    when a `sms_consent` checkbox is checked.
```

**Provider-specific addenda:**

- **`provider === "FORMSPREE"`** — nothing special to author. The honeypot policy in §1 covers Formspree too: publish injects `_gotcha` automatically, and Formspree silently rejects submissions where it's non-empty.

- **`provider === "HUBSPOT"`** — `fieldShape` is `null` because HubSpot stores field config inside their form editor, not the embed. Default to standard contact internal names: `email`, `firstname`, `lastname`, `phone`, `company`. If the user mentions custom HubSpot properties, ask them for the internal name (visible in HubSpot's form-field settings). **Field name mismatches** are the #1 source of HubSpot rejections — if `<input name="full_name">` is in the variant but the HubSpot form expects `firstname` + `lastname`, every submission gets a 400 with `INVALID_HUBSPOT_FORM_FIELD`. The visitor sees the error inline; the audit log records the rejection. When in doubt, ask the user to confirm field names against their HubSpot form before publishing. **You DO NOT write the JSON-fetch handler or the form action** — Granvl's serve pipeline bakes the adapter and wires the HubSpot endpoint automatically; you just write a normal bare `<form>` with matching `name` attrs.

  **Preferred path: OAuth auto-create.** If the workspace has connected HubSpot in Settings → Integrations, steer the user to the funnel's Settings → Integrations → HubSpot → **"Create my HubSpot form"** instead of pasting an embed. Granvl reads the funnel's form fields, reuses matching contact properties in their portal (granvl's `first_name`/`last_name`/`phone` conventions map onto HubSpot's standard `firstname`/`lastname`/`phone` automatically), creates any missing custom properties, and creates a HubSpot form that mirrors the funnel exactly — the field-name mismatch failure mode can't happen because both sides are authored to match. Keep writing variant inputs with granvl's normal snake_case names; the serve-time adapter renames them for HubSpot. The paste-an-embed flow above remains the fallback for portals that don't want to grant OAuth or want to reuse an existing HubSpot form (its workflows, notifications, etc.).

  **After connecting a HubSpot form destination, tell the user to visit `/dashboard/integrations/hubspot`** to complete the remaining setup steps. The page surfaces a guided 4-step widget covering: ① install the tracking pixel on their domain (sets the `hubspotutk` cookie + auto-registers the domain so submissions don't land in HubSpot's spam bucket), ② register the domain in HubSpot's analytics settings, ③ create custom contact properties for any quiz fields that don't map to standard HubSpot properties (`reason_for_loan`, `home_type`, etc. — without matching properties, those values land on the submission record but are dropped from the contact). The dashboard widget pre-fills the tracking-pixel snippet using the connected portal ID; the customer just clicks one button to install it. **Real failure mode if these steps are skipped: HubSpot puts every submission in the Spam Submissions bucket as "Unregistered Site Domain" and the customer thinks the integration is broken.** Always mention the guided widget when setting up HubSpot — don't assume the customer will find it.

- **`provider === "GOHIGHLEVEL"` AND `action === ""`** — the user pasted the iframe embed but hasn't given you the Workflow Webhook URL yet. Fall back to the bare-form pattern (option A) until they call `set_form_destination` again with the Workflow Webhook URL — direct submission to GHL's native form endpoint isn't viable (reCAPTCHA-locked).

  **Once a GHL Workflow Webhook (or generic Webhook / Zapier) destination is saved, offer `send_test_lead(funnel_id)`.** GHL's inbound-webhook trigger sits in a "waiting for a sample request" state until a payload arrives, and its field mapper only offers fields it has seen — the test lead carries the union of form fields across every variant (obviously fake values) **plus every attribution field live leads carry** — `utm_source` … `utm_ad_id`, `utm_term`, `utm_content`, `utm_placement`, `site_source_name`, the click ids (`gclid`, `gbraid`, `wbraid`, `fbclid`, `fbc`, `msclkid`, `ttclid`), `ip_address` — with routable sample values (`utm_source = granvl-test`), so the user can map AND write routing rules on UTMs before any real traffic exists. Live leads always carry that same standard UTM set (empty when the visit had none) plus any custom `utm_*` the ad URL carried, so a rule built on the test lead keeps working; a click id is sent when the visit has one. `fbc` is Meta's full click id (`fb.1.<unix-ms>.<fbclid>`) as first captured, so it keeps the original click time: map it for Meta offline conversion uploads. Relay the returned field list and point them at the trigger's mapping screen.

  **Any other destination: run `send_test_lead(funnel_id)` too, as a dry run.** Every non-webhook destination comes back with the exact payload the page would post (built by the page's own submit code, so field maps, aliases, fallbacks and the phone format are already applied) and `problems` — a required vendor field no input fills, per variant (`missing_required_some_variants` names the variants), inputs the map drops, a test mode left on. Fix every `error` problem in the form or the map before launch. Only post a real test there when the user agrees: `deliver_to: ["<destination id>"]` sends LeadProsper `lp_action=test` (ingestion check only, no campaign logic) / Lead Distro `test_lead=true` (Test Mode buyers only, $0); Juiced has no request flag (Test mode is a switch on the source in Juiced), so it is posted with zip `00001` and is only a test when the user switched Test mode on first, otherwise a real lead that may be sold; HubSpot / ActiveCampaign / Klaviyo / Formspree / Supabase get a real contact or record — relay `cleanup` so the user deletes it.

- **`provider === "LEADPROSPER"`** — LeadProsper (lead-distribution / ping-post) is normally set up in the **dashboard**: the user connects a LeadProsper dev API key once (funnel → Integrations tab), then picks a **campaign → supplier** and maps form fields to LeadProsper field names. You usually don't set this up — but `set_form_destination` **does** accept a LeadProsper **"Get API Specs"** curl/JSON sample (it carries `lp_campaign_id` + `lp_supplier_id` + `lp_key`). If only the API key is captured, the tool returns `meta.requiresSetup: true` + `meta.missing[]`; ask the user to paste that API-specs sample to finish. Once connected, just write a normal `<form>` — the `leadprosper` adapter (above) does the rest. **When LeadProsper was connected through `set_form_destination` there is no field map**: every input is posted under its own name, so the input names in the HTML must be LeadProsper's exact field names (a dashboard-built map is the only way to post under different names). Two hard rules: **field names are case-sensitive** (`FirstName`, `LastName`, `Email`, `Phone`, …) and **`FirstName` + `LastName` are REQUIRED as separate inputs** (never a single `name`). Check the campaign spec for the exact required field set before generating the form; a missing/misnamed field is silently rejected by LeadProsper. After publishing, `send_test_lead(funnel_id)` dry-runs the LeadProsper payload and checks it against the campaign's required fields variant by variant.

- **`provider === "LEADDISTRO"`** — Lead Distro AI (lead distribution / ping-post). Setup needs three values from the source's **Inbound API Specs** page in Lead Distro: `flo_campaign_id`, `flo_supplier_id`, `x-api-key`. Either paste that page's curl sample (or its URL plus the key) into `set_form_destination`, or call `set_leaddistro_destination` with the three values (+ an optional field map and `test_lead: true` while verifying). If anything is missing the response says `meta.requiresSetup` + `meta.missing[]` — ask the user for it. Then write a normal `<form>` with Lead Distro's **snake_case** field names (`first_name`, `last_name`, `phone`, `email`; optional `state` as a 2-letter code, `zip_code`; custom fields as named in the campaign). **`first_name` + `last_name` are required** — a lone `name` input is split at submit, but separate inputs are safer. Phone is best sent as 10 digits (`DIGITS10` in the Integrations tab).

- **`provider === "JUICED"`** — Juiced (usejuiced.com, lead distribution / ping-post). Setup needs the source's **API token** (Juiced → the source → Authentication). Either the user connects it in the funnel's Integrations tab (token + field map), or call `set_form_destination` with `input: "https://usejuiced.com/api/v1/leads"` (or the source's curl example, which carries the `Authorization: Bearer` token), `api_key: "<token>"` when the paste has none, and `field_mappings: [{ juiced_field, form_field, fallback_form_field? }]`. Without a token the response says `meta.requiresSetup` + `meta.missing: ["api_key"]` — ask the user for it. **Field names are the field titles the user configured on the Juiced source** (case-sensitive; typical `first_name`, `last_name`, `email`, `phone`, `address_1`, `city`, `state`, `zip`), so map them or name the inputs exactly. **`zip` is always required; the source decides the rest** (Juiced → the source → Fields, the Post column), which granvl cannot read: ask the user which fields the source requires and map them (`unmappedRequired` covers `zip` only). A dry run cannot check them; a test post (`send_test_lead` with `deliver_to`, Test mode on) reports every one that is missing. TrustedForm: map the source's cert field (e.g. `trusted_form_cert_url`) to `xxTrustedFormCertUrl`. A lone `name` input is split into `first_name` / `last_name` when the map asks for both. The token is never shown back (`get_form_destinations` masks it). **Test mode is a switch on the source in Juiced**, not a request flag: verify with it on, then switch it off before launch.

**State / province dropdowns — the funnel decides what is sent (don't hand-roll it).** Author `<select name="state">` with the full names as labels (`<option>Alabama</option>`) and no values. The funnel's **Integrations tab** carries a **State format** setting that Granvl applies at serve time for every destination: two-letter code (`AL`, the default — LeadProsper and most CRMs reject the spelled-out name), full name, or as authored. A `value` you set yourself that is neither the label nor a postal code is kept. If a destination wants the other form, tell the user to switch the setting rather than editing HTML.

**Phone formatting — all destinations (don't hand-roll it).** The funnel's **Integrations tab** carries one phone-format setting (E.164 / E.164 without the `+` / 10-digit / `(650) 327-1100` / `650-327-1100` / more) that Granvl applies to the phone field at serve time for *every* destination. Just collect `<input type="tel" name="phone">` — the bake reformats the value before submit. Don't normalize phone numbers in your own form JS. If a destination rejects the phone format (e.g. LeadProsper rejects E.164 `+1…` and wants US-formatted), tell the user to switch this setting rather than editing HTML.

**Serve-contract selectors — the bake keys its injections off these exact shapes; a miss fails silently:**

- **Phone** = `<input type="tel" name="phone">` — always `phone` (the server refuses `phone_number` / `mobile` on new funnels). Any other phone-ish name/type skips the phone mask, integration formatting, and silent validation.
- **Email** = `<input type="email" name="email">`. Anything else skips silent email validation.
- **Submit control must be real**: `<button type="submit">` (or a button with no `type`) or `<input type="submit">`. A styled `<div>` or `type="button"` can't be re-triggered by platform scripts (OTP gate, destination adapters).
- **Never name a real field** `website`, `url`, `homepage`, or `phone_number_2` — those are honeypot names and any submission where they're filled is silently rejected.

**Wiring lands at publish.** The bake is where actions, adapters, fan-out, and injected fields are applied — form, destination, and field changes reach the live site only after a re-`publish_funnel`.

**Don't fight the tool — read the destination, generate accordingly.** If you're unsure, call `get_form_destinations` again and re-read the guidance string in the response.

## 1b. Required form fields, consent checkboxes, and validation UX

Forms that look right but don't enforce required fields are one of the highest-frequency agent-built bugs. The browser will happily submit a form where the "I agree" checkbox is decorative. Ad platforms reject accounts whose landing pages don't capture explicit consent. TCPA exposes the customer to legal risk if their SMS opt-in checkbox isn't actually required. This section is the canonical reference — copy-paste the snippets from [REFERENCE.md](./REFERENCE.md) rather than hand-rolling.

### Default to required for these fields

| Field                                      | Required?                                          | Why                                                                                                                                                  |
| ------------------------------------------ | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `email`                                    | Always                                             | Primary lead identifier; without it the destination has nothing to ingest.                                                                           |
| `phone`                                    | When captured                                      | Required when the form collects phone OR when SMS OTP is enabled.                                                                                    |
| `name` / `first_name` / `full_name`        | Usually                                            | Skip only on anonymous lead forms (rare; flag to user before omitting).                                                                              |
| Quiz question inputs that gate progression | Always                                             | Without an answer the funnel can't decide qualification.                                                                                             |
| Privacy/terms consent checkbox             | When contact info is captured AND legal URLs exist | Ad-platform compliance + GDPR. Pattern A below. No legal URLs yet (first build / preview)? Skip it — add it once the URLs land, before paid traffic. |

**Skip required for these:**

- "How did you hear about us?" / referral fields
- Optional message / notes
- **Marketing email opt-in checkbox** — must be optional AND unchecked by default. Pre-checked opt-ins are deceptive, rejected by Meta/Google ad reviewers, and a GDPR violation in the EU.

### Consent checkbox patterns

**Pattern A — Privacy & terms (include when capturing contact info and the legal URLs exist):**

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

Use the workspace's actual `privacyPolicyUrl` / `termsOfServiceUrl` from `get_funnel` → `legal`. **Never** use `#`, `/privacy`, or `https://example.com/privacy` placeholders.

**Pattern B — TCPA-compliant SMS opt-in (only when phone is captured AND the customer plans to send marketing texts):**

```html
<label class="gv-consent">
  <input type="checkbox" name="consent_sms" required />
  <span>
    By providing my phone number I agree to receive marketing text messages from {businessLegalName}
    at the number provided. Message and data rates may apply. Reply STOP to opt out.
  </span>
</label>
```

If the customer isn't sending marketing texts, **omit this** rather than making it optional. Collecting an explicit opt-in implies you'll use it; an unused opt-in is a bad signal to auditors.

### Validation UX — don't use the browser default

The native `required` attribute triggers the browser's default tooltip ("Please fill out this field"), which looks bad and breaks the variant's design. Use the inline-error pattern in [REFERENCE.md](./REFERENCE.md) — it intercepts the `invalid` event, renders the error inline next to the field, and clears it on input. The full snippet is one copy-paste block; bake it into every form.

**Never set `novalidate` on a `<form>`.** It turns every `required` attribute decorative — the browser submits empty fields and partial leads ship to every destination (observed live: empty phone numbers billed at LeadProsper). The platform injects its own inline-error UX; there is no reason to suppress native validation.

### Common bugs (don't do these)

- ❌ `<input type="checkbox" required>` with no `name` attribute → required but never submitted. **Always include `name`.**
- ❌ Label not wrapping the input → screen readers + click-to-toggle broken. Use `<label><input>...</label>` (wrap) OR `<label for="id">...</label>` + `<input id="id">` (associate).
- ❌ `<a href="#privacy">` for the privacy link → goes nowhere. Use the workspace's actual `privacyPolicyUrl`.
- ❌ Marketing opt-in checkbox pre-checked → rejected by ad platforms + GDPR violation in EU.
- ❌ "Required" asterisk in the label but no `required` attribute on the input → cosmetic only, not enforced. Always pair the asterisk with the attribute.
- ❌ Using a `<div>` instead of `<form>` → no `submit` event, conversion tracking doesn't fire.
- ❌ `novalidate` on the `<form>` → `required` becomes decorative, partial leads ship. Never set it.
- ❌ Submit button outside the `<form>` element → click doesn't submit.

### Self-check before declaring a variant done

- [ ] Submit the form with every required field empty → confirms it does NOT submit and errors render inline (not browser default).
- [ ] Consent checkbox is unchecked → form does NOT submit.
- [ ] Tab through the form → every required field has a visible focus state.
- [ ] All `<a>` links inside the form (privacy, terms) open in a new tab and point at real URLs (not `#`).
- [ ] Every input has a `name` attribute.
- [ ] Submit successfully → confirms the form-submit event fires (DevTools Network → `/api/f` shows a 200).

### Server-side safety net

If the funnel has a `qualificationRule` and the submission omits a field the rule references, the fallback endpoint logs a compliance warning in the workspace audit log with the field name (never the value — zero-PII). The submission still goes through (we don't want to break customer flows on edge cases), but the audit row tells the operator the variant has a required-field bug to fix.

## 1c. Cookie banner

Never hand-build one in the page HTML: `update_funnel` with `cookie_banner: { mode?, position?, policy_url?, text?, notice_text? }`. **Off by default**; change it only when the user asks. Only the keys you pass change, live pages switch within minutes, and `get_funnel` returns the current setting. Tell the user what a mode does before you pick it; it is their choice and not legal advice.

| `mode` | EU / EEA, UK, Switzerland, Quebec | Everyone else |
| --- | --- | --- |
| `off` (default) | nothing | nothing |
| `by_location` | asked first; no answer = no ad tracking | a notice with an opt-out; tracking runs until they use it (health offers are asked first) |
| `ask_everyone` | asked first | asked first |
| `ask_regions_only` | asked first | nothing |

The lead always reaches the form destinations, whatever the visitor answers.

## 2. Conversion tracking — automated by the serve route

You do **not** need to fire conversions manually for funnel progressions. The serve route + inlined client-side script handle them automatically.

**Conversion data model:** every conversion is one event shape:

```
type: CONVERSION
conversionAction: 'form_submit' | 'click_through'
conversionQuality: 'qualified' | 'unqualified' | null   ← populated by the qualification gate
metadata.trigger: forensic provenance — 'client_listener' | 'ty_page_fallback' | 'outbound_click' | 'server_form_submit'
```

The action attribute is the load-bearing field. The trigger is just provenance — don't query on it.

**What fires automatically:**

| Visitor action                                                                             | What fires (and on whose variant)                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Submits any form (any destination, including external CRMs)                                | `CONVERSION + action=form_submit` on the **source variant**. Fired client-side by the inlined submit listener at the moment of submit, before browser navigation. Survives navigation via `sendBeacon`.                                                             |
| Submits form → arrives on Granvl TY page (the `_cv` redirect chain still works)            | `CONVERSION + action=form_submit + trigger=ty_page_fallback` on the **source variant**. Deduped against any earlier client-side fire by the same visitor on the same funnel within 24h — only one row lands. Belt-and-suspenders for funnels where the chain works. |
| Clicks internal link from LANDING → QUIZ                                                   | `CLICK_THROUGH` event (separate event type for intra-funnel navigation — NOT a conversion). The serve-side script auto-rewrites internal links to carry `_cv`.                                                                                                      |
| Clicks `data-pages-convert` outbound link from any page                                    | `CONVERSION + action=click_through` on the **page where the click happened**. Not for THANK_YOU pages: plain links there count toward the next-step rate (§8).                                                                                                    |
| Books a meeting inside an embedded Calendly/Cal.com/GoHighLevel/HubSpot/Acuity/SavvyCal/TidyCal iframe | `CONVERSION + action=embedded_widget + metadata.provider=<provider>` on the **page hosting the embed**. Fires when the variant has `embedded_widget` set, or embeds a GoHighLevel, Calendly or Cal.com calendar — see §2c below.                                                                                      |
| Taps a phone number (`<a href="tel:...">`)                                                 | `PHONE_TAP` on the **page where the tap happened**, once per page load (the number is never sent). With the funnel's `phone_tap_converts` on, also `CONVERSION + action=click_through + trigger=phone_tap`, once per visitor tab.                                   |

**Dedup is action-keyed**: a visitor doing both a form-submit and a click-through on the same funnel within 24h counts as two distinct conversions, not one. `embedded_widget` is its own action and dedupes independently.

The injected `window.pagesTrack` is available for custom interactions (video-watched, scroll-50%) — `window.pagesTrack('CONVERSION', { metadata })`. Don't load any third-party tracker. GTM and Meta CAPI flow through the user's configured `Domain` settings server-side.

**When to add `data-pages-convert` manually:**

- External outbound links that should count as conversions (Calendly, Stripe, app-store)

**When NOT to add it:**

- Any link on a THANK_YOU page: the lead was already counted. The click adds a second conversion in granvl (not sent to the ad platforms again once the form's was). Plain links there count toward the next-step rate (§8)
- Internal links between funnel pages (the serve route auto-attributes via `_cv`)
- Form submit buttons (form-submit listener handles attribution)
- Anchor links that scroll within the same page
- Phone links (`tel:`): they are tracked on their own. Whether a tap converts is the funnel's setting (`update_funnel({ phone_tap_converts: true })`), so the same page behaves right whichever way the user wants it. Write the number as a plain link: `<a href="tel:+15551234567">(555) 123-4567</a>`. For call tracking with a number pool, the vendor's number-swap script goes in the domain's custom-script slots (`update_domain_scripts`), never in the variant HTML.

## 2b. Multi-step quizzes — single page

For a quiz / multi-step funnel on **one HTML page**, Granvl auto-tracks per-question drop-off for you — **you write zero tracking JS and you maintain no "current step" state.** You only tell Granvl where one question ends and the next begins.

**The whole contract:** wrap each question (and the intro / "Get started" screen, if any) in its own element carrying `data-step="N"` — 1-indexed, in order (an intro can be `data-step="0"`). Optionally:

- `data-step-name="..."` — chart label (e.g. `"Budget"`). If omitted, Granvl falls back to the section's first heading text.
- `data-step-kind="..."` — one of `"question" | "form" | "intro" | "review"`.

That's it — no `data-current-step`, no `data-step-total`, no event-firing JS. Granvl's injected observer watches for an **answer inside a `data-step` element** — a click on a button/option **or** a `change`/`input` on a field — and fires the step events for you:

- `STEP_VIEW` when the visitor first answers a question (so step 1 = "answered Q1", and answering the intro = "clicked start").
- `STEP_COMPLETE` for the previous question (with `timeOnStep` in ms) as they advance.
- A final `STEP_COMPLETE` with `metadata.abandoned: true` on `beforeunload` if they bail mid-quiz — that's where the drop-off chart shows the funnel hemorrhaging.

Because it keys on _answers_, it works the same whether your quiz shows one question at a time or all at once, and whether questions are answered by **buttons** (button-advance quizzes) or **inputs** (selects, radios, text). How you hide inactive steps is irrelevant to tracking.

> **Forms** (a plain multi-field form, no `data-step` sections) need **nothing at all** — Granvl auto-tracks field-by-field engagement (which field they reached, where they stalled), skipping hidden + tracking fields (`utm_*`, `gclid`, …).
>
> **Legacy:** if you instead put `data-current-step="N"` on a wrapper and update it as the visitor advances, Granvl uses an older explicit observer keyed on that attribute. Still supported, but you don't need it — prefer plain `data-step`.

**Form wiring still applies — the whole quiz IS a form.** Single-page quizzes wrap every step in one `<form>` element. That means §1's form-wiring rules apply _to the quiz itself_: the form needs an `_next` redirect, follows the destination-or-bare-form pattern, and gets its `action` + `method` rewritten by the serve route. Skipping `_next` is the #1 cause of "the quiz reloaded back to step 1 after submit" reports — the form posts successfully but the response page has no redirect, the browser does its default thing, and the page re-renders at step 1.

**Common pitfalls (read before scaffolding):**

1. **Forgot `_next` →** quiz appears to restart at step 1 after submit. Always include `<input type="hidden" name="_next" value="{{THANK_YOU_URL}}">` inside the form. The serve route substitutes the literal token.
2. **Forgot `type="button"` on Next buttons →** buttons inside `<form>` default to `type="submit"`. Clicking "Next" on step 1 submits the whole quiz immediately. Every navigation button MUST be `type="button"`; only the final "Submit" button can be `type="submit"` (or default).
3. **Wrapped the JS submit handler with `e.preventDefault()` + nothing else →** the form never actually submits. Don't do this; let the form submit natively. The serve route handles attribution + the destination handles the redirect.
4. **Steps outside the form →** if `<section data-step="3">` is OUTSIDE the `<form>`, that step's inputs never make it into the submission. Every step `<section>` must be a child of the `<form>`.
5. **Enter key submitting the quiz early →** pressing Enter in a single-line `<input>` fires the browser's _implicit_ form submit — historically this jumped the quiz forward or submitted the contact step before it was filled. **The platform now auto-guards this at serve time**: Enter advances to the next _visible_ field, and on the last visible field clicks the step's primary button. So **you don't write an Enter handler.** Two structural things keep the guard correct: hide non-current steps with `display:none` (their fields are then skipped — see the scaffold), and keep Next as `type="button"` (pitfall #2) so the button it clicks is "Next," not a stray submit. If you _do_ add your own Enter handling, call `e.preventDefault()` in it and the platform guard stands down (it only acts when nothing else handled the key).

**Minimal scaffold (bare-form path — `destination === null`):**

```html
<form id="quiz">
  <!-- _next is critical. Without it the post-submit redirect doesn't
       fire and the page appears to "reload back to step 1". The
       {{THANK_YOU_URL}} token gets substituted by the serve route. -->
  <input type="hidden" name="_next" value="{{THANK_YOU_URL}}" />

  <section data-step="1" data-step-name="Budget" data-step-kind="question">
    <label
      >What's your budget?
      <select name="budget">
        <option value="under_5k">Under $5K</option>
        <option value="5k_25k">$5K–$25K</option>
      </select>
    </label>
    <!-- type="button" is REQUIRED — without it, this button defaults
         to type="submit" and clicking Next submits the form early. -->
    <button type="button" onclick="advanceTo(2)">Next</button>
  </section>

  <section data-step="2" data-step-name="Timeline" data-step-kind="question" hidden>
    <label
      >When are you starting?
      <select name="timeline">
        <option value="now">Right away</option>
        <option value="3_months">Next 3 months</option>
      </select>
    </label>
    <button type="button" onclick="advanceTo(3)">Next</button>
  </section>

  <section data-step="3" data-step-name="Contact" data-step-kind="form" hidden>
    <input type="email" name="email" required />
    <label class="gv-consent">
      <input type="checkbox" name="consent_privacy" required />
      <span
        >I agree to the
        <a href="{privacyPolicyUrl}" target="_blank" rel="noopener">Privacy Policy</a>.</span
      >
    </label>
    <!-- Final step: type="submit" (or omit, since this is the only
         submit-defaulting button in the form). DO NOT add onsubmit
         handlers that call e.preventDefault — let the form submit
         natively. -->
    <button type="submit">Get my plan</button>
  </section>

  <script>
    // Your JS only controls which section is visible. You do NOT fire any
    // tracking events or set data-current-step — Granvl detects the answer
    // inside each data-step section and fires the step events for you.
    function advanceTo(n) {
      document.querySelectorAll('#quiz [data-step]').forEach(function (s) {
        s.hidden = String(s.dataset.step) !== String(n)
      })
    }
  </script>
</form>
```

That's the whole contract. The auto-injected script handles all step-event firing — your `advanceTo` only manages section visibility. The serve route rewrites the form's `action` to `/api/form-submit` (or to the configured destination if one exists) and injects hidden `variantId` / `sessionId` fields. The redirect to `{{THANK_YOU_URL}}` fires on successful submit.

**With a configured destination (`destination !== null`):** exactly the same bare form — no `action`, no `method`, no vendor hidden fields. §1 option B applies to the quiz form unchanged: granvl bakes the destination's adapter, fan-out, and hidden fields at serve time; you control the field names (matching what the destination expects) and the `_next={{THANK_YOU_URL}}` input. The `data-step` grouping attributes are independent of destination wiring — they always work the same.

**Privacy.** Step events capture _that_ the visitor reached/left a step and how long they spent, never _what they answered_. Same zero-PII guarantee as the rest of Granvl.

**❌ DO NOT split a quiz across multiple Granvl pages.** A funnel can have at most ONE `Page.type === 'QUIZ'`. The MCP `create_page` and `update_page` calls REJECT any operation that would result in 2+ QUIZ pages in a funnel, and publish blocks until the shape is fixed. Multi-page quizzes (LANDING → QUIZ → QUIZ → QUIZ → THANK_YOU) are an antipattern: page navigation between steps hemorrhages visitors, prevents inline validation, and produces worse conversion math than a single-page quiz. **Every multi-step quiz lives on ONE QUIZ page with `<section data-step>` swaps** — that's the contract.

A legitimate adjacent pattern: LANDING with a "Take the quiz" CTA → QUIZ page (single-page multi-step inside) → THANK_YOU. That's three pages but only ONE QUIZ. Fine.

## 2c. Embedded booking widgets (Calendly / Cal.com / GoHighLevel / HubSpot / Acuity / SavvyCal / TidyCal)

When the user wants to embed a third-party scheduling tool in a variant (_"add my Calendly here"_, _"drop in a Cal.com embed"_, _"embed our HubSpot meeting link"_, etc.), the booking happens **inside the iframe** and Granvl's normal conversion paths see nothing. The funnel reports 0% conversion while the customer's calendar fills up.

**Fix: set `embedded_widget` on the variant** when calling `create_variant` / `update_variant` / `bulk_create_variants`. Granvl then auto-injects a postMessage listener scoped to the widget's origin and fires `CONVERSION + action=embedded_widget` on a successful booking.

Supported values:

| Trigger phrase from the user                                    | `embedded_widget` value             |
| --------------------------------------------------------------- | ----------------------------------- |
| "Calendly", "embed my calendar from Calendly"                   | `calendly`                          |
| "Cal.com", "cal.com booking link"                               | `cal_com`                           |
| "HubSpot meetings", "HubSpot calendar embed"                    | `hubspot_meetings`                  |
| "Acuity", "Acuity scheduling"                                   | `acuity`                            |
| "SavvyCal"                                                      | `savvycal`                          |
| "TidyCal"                                                       | `tidycal`                           |
| "GoHighLevel", "GHL calendar", "LeadConnector", a `/widget/booking/…` address on any domain | `gohighlevel` |
| Anything else — different provider, internal booking tool, etc. | `custom` + `embedded_widget_config` |

GoHighLevel, Calendly and Cal.com calendars are also detected from the embed code when `embedded_widget` is empty, so their bookings count either way. Set the value anyway: a detected booking is **not sent to ad platforms** unless the funnel's conversion type is Schedule (publish warns `booking_not_sent`). When you swap a page's calendar for another vendor's, change the value too; a page that still names the old one counts bookings on both. A link, button or redirect to a calendar is not an embed and is not detected. For a GoHighLevel calendar on an agency's own domain, keep the full `https://link.agency.com/widget/booking/…` address in the HTML (the listener trusts the domain it reads there).

For `custom`, also provide `embedded_widget_config`:

```ts
{
  embedded_widget: 'custom',
  embedded_widget_config: {
    originPattern: 'https://booking.acme.com',
    matcherJs: "return data && data.type === 'acme.booked';"
  }
}
```

**The HTML still embeds the widget normally** (iframe, script tag, whatever the provider documents). Granvl doesn't touch the embed code — it just adds the listener separately. So:

```html
<!-- Inside the variant HTML -->
<div
  class="calendly-inline-widget"
  data-url="https://calendly.com/acme/intro"
  style="min-width:320px;height:700px;"
></div>
<script src="https://assets.calendly.com/assets/external/widget.js" async></script>
```

…paired with `embedded_widget: 'calendly'` in the MCP call. Granvl's injected listener does the rest.

**When NOT to set it:**

- The CTA is a link to a hosted Calendly page (the user clicks and gets navigated OFF the variant). Use `data-pages-convert` on that link instead — it's an outbound click, not an embed.
- The "embed" is actually a redirect-mode booking flow (visitor leaves the variant during booking). Use a Granvl TY page + the `_cv` chain instead.

## 2d. Embedded third-party FORMS (Typeform / LeadConnector / Jotform / Google Forms)

Same iframe blind spot as 2c, but for **lead-capture forms** instead of booking widgets. The form lives in a cross-origin iframe, so Granvl's `submit` listener never sees the submission and the vendor's post-submit redirect can't carry the `_cv` marker. By default the funnel reports 0 conversions even though leads are coming in.

**Fix (two steps):**

1. In the **vendor's** settings, set the form's _on-submit redirect_ to the funnel's thank-you page URL (the `{{THANK_YOU_URL}}` value, or the page's published URL). Redirecting the top window OR within the iframe both work — as long as it lands on the Granvl TY page so our tracker beacons a VIEW.
2. Call `update_funnel` with `thank_you_view_conversion: true`. Granvl then counts the visitor's arrival on the TY page as a `CONVERSION` (action `form_submit`), attributed to the embed-hosting page. Same 24h dedup as native submits — never double-counts.

```html
<!-- Inside the LANDING variant HTML — embed the form normally -->
<iframe
  src="https://form.typeform.com/to/XXXXXX"
  style="width:100%;height:600px;border:0;"
  title="Apply"
></iframe>
```

…paired with `update_funnel({ funnel_id, thank_you_view_conversion: true })` and the vendor's redirect pointed at the TY page.

**When NOT to set it:**

- The form is a **native** `<form>` Granvl generated (§1) — already tracked at submit; leave the flag off.
- The embed shows an **inline** "thanks" with no navigation to a Granvl TY page — there's no arrival to count. Either switch the vendor to redirect-to-TY, or (for booking-style widgets) use the `embedded_widget` postMessage path in §2c.

**Privacy:** the listener captures only the success signal + provider name. Booking details (invitee name, email, time, etc.) never leave the visitor's browser — same zero-PII guarantee as the rest of the system.

## 2e. When a flood of submissions closes a funnel's forms

Since 2026-12-30 granvl stops a flood, which is nearly always bots. When far more people submit one funnel within seconds or minutes than a real busy hour brings, every form of that funnel closes for 15 minutes, or for an hour from the second time in a day. Forms that granvl does not see (a vendor's calendar or form in an iframe) are not stopped.

- **What the visitor reads:** "This form is closed for a few minutes and was not sent. Please try again a little later." What they typed stays, and nothing goes to the CRM or the ad platforms.
- **It opens by itself.** The funnel's page in the dashboard says so, with **Reopen forms** for when the submissions are real. That opens them at once and switches the stop off for that funnel for a day. No tool does it, so tell the user where the button is, and that anyone who may publish can press it.
- **Do not rebuild the form or change its destination** because of it: nothing on the page is broken.
- **A big moment is planned** (a TV spot, a mail to a large list): offer to write to granvl support before it (`message_support`), so real people are not stopped.
- Test links and `send_test_lead` never count towards it.

## 2f. Address suggestions on a form

`update_funnel { address_autocomplete_enabled: true }` suggests addresses while the visitor types and fills in the street, city, state and zip fields. It needs the workspace's own Google Maps key, which the user connects once under Settings → Integrations → Google Maps (no tool for the key). `address_countries: "us,ca"` limits the suggestions. `address_selection_required: true` makes the visitor pick a suggestion: every lead then has a full address, but somebody whose address Google does not know cannot go on, so say that before turning it on.

---

## 3. Styling — two clean paths, both precompiled at save

Granvl precompiles Tailwind at variant save time to strip the play-CDN's ~525 KiB of unused JS + ~105 KiB of unused CSS, eliminate the FOUC (flash of unstyled content), and give visitors a styled first paint. To stay in the precompile-friendly path, agent-authored variants use **either** Tailwind utility classes **or** plain CSS in `<style>` blocks. Mix freely.

**Path 1 — Tailwind utility classes in HTML.** Include the play-CDN script for local previews; the serve route strips it after compile.

```html
<script src="https://cdn.tailwindcss.com"></script>
<!-- ...content with class="bg-blue-500 hover:bg-blue-600 md:flex" etc. -->
```

All standard modifiers compile: `hover:`, `focus:`, `peer-`, `group-`, `md:`, `lg:`, `dark:`. Arbitrary values compile: `bg-[#1d1d1d]`, `grid-cols-[1fr_2fr]`, `font-['Inter']`. **Pasted code from v0.dev / shadcn / tutorials is welcome** — it'll compile.

**Path 2 — Plain CSS in `<style>` blocks.** Write whatever CSS you want, reference via class name:

```html
<style>
  .cta-btn {
    background: #1d3557;
    padding: 12px 24px;
    border-radius: 6px;
    color: white;
  }
</style>
<button class="cta-btn">Get Started</button>
```

**Three patterns block precompile and force a fallback to the play-CDN** (variant still works but loses the perf win):

1. `<script>tailwind.config = {...}</script>` — inline Tailwind configs. **Don't use these.** For custom brand colors, use Tailwind arbitrary values (`bg-[#1d1d1d]`) — the actual hex baked into the class.
2. `@apply` directives in inline `<style>` blocks — `<style>.btn { @apply bg-blue-500; }</style>`. **Don't use `@apply`.** Either write the utility classes inline OR write the equivalent plain CSS without `@apply`.
3. JavaScript class manipulation — `el.classList.add('hidden')`. **Don't toggle Tailwind classes via JS.** Use CSS-only interactivity instead: Tailwind's `peer-checked:`, `group-hover:`, `:has()`, or native `<details>`/`<dialog>` elements.

If any of those three patterns lands in a saved variant, the `create_variant` / `update_variant` response will include `compileStatus: 'fallback_<reason>'` and `compileWarning: '<explanation>'`. The variant card on the canvas shows a small `⚠ slow` badge. Fix the disallowed pattern and resave to get the perf back.

## 3b. Brand kit — the brand the customer builds with

A **brand kit** is a workspace-level _brand_ — name, colors, fonts, radius, **logo**, **voice/tone**, and tagline — attached to one or more domains. It's **reference data only**: Granvl injects nothing at serve time. You read the kit, then bake the actual hex codes, font links, radius, logo, and tone directly into the variant HTML at generate time. A saved variant is fully self-contained — what you save is exactly what renders.

**YOU OWN BRAND CONSISTENCY — BE PROACTIVE.** Granvl is agent-operated; filling out and maintaining the brand kit is _your_ job, not a thing to wait for the user to ask about. The moment you start working on a domain:

1. Call `get_brand_kit(domain_id)` (or read `brand` from `get_funnel`).
2. **Check for an auto-extracted kit first.** During onboarding Granvl can scrape the user's website into a kit — if `sourceUrl` is set, the palette, logo, and fonts came from their real site. Trust it as the starting point (confirm, don't re-interview), and use `screenshots[]` — hosted captures of that site — as your look-and-feel reference when generating pages. A kit created seconds ago may still be a stub while extraction finishes; re-read it before declaring it empty.
3. **If it's genuinely empty or thin, build it out before generating pages.** Ask the user for their brand (or offer to pull it from their existing website / a brand doc / their logo), then SAVE it with `update_brand_kit` — colors, fonts, radius, `logo_url`, and especially `voice`. A good brand kit is the single biggest lever on output quality — the same campaign looks weak without brand assets and shippable with them. (Users can also view and edit kits themselves in **Settings → Brand Kits** — point them there if they want to tweak colors or the logo by hand.)
4. Once saved, every page you generate is automatically on-brand — and so is your _copy_, because you write in the kit's `voice`.

**Logo:** upload it with the `upload_image` tool first (gets a hosted Granvl URL), then provide that URL as `update_brand_kit(logo_url: ...)`. Use the logo in the variant header/footer.

**Reading the kit.** Call `get_brand_kit(domain_id)` (or read `brand` from `get_funnel`):

```
{
  brandKitId: "<id>",
  brandKitName: "Acme",
  tokens: {
    colors: { primary: "#1d3557", accent: "#e63946", bg: "#ffffff", text: "#1d1d1d" },
    fonts: { heading: "Playfair Display", body: "Inter" },
    radius: "medium"
  },
  brandMode: false,
  logoUrl: "https://.../logo.webp",              // Granvl-hosted; use in header/footer
  voice: "Confident, punchy, no jargon.",        // write ALL copy in this tone
  tagline: "Insure smarter, not harder.",
  domainId: "<id>",
  sourceUrl: "https://acme.com",                 // set when the kit was auto-extracted from a site
  screenshots: ["https://.../hero.webp"]         // hosted captures of that site — your look-and-feel reference
}
```

`radius` values map to: `sharp` → `0`, `medium` → `8px`, `pill` → `999px`.

**Applying the kit when generating HTML.** Use the actual values, not CSS variables:

```html
<!-- Colors: bake the hex -->
<button class="rounded-lg bg-[#1d3557] px-6 py-3 text-white hover:bg-[#16263f]">Get Started</button>

<!-- Fonts — STRONG DEFAULT: the system stack, no webfont at all.
     `system-ui, -apple-system, sans-serif` is zero bytes, renders
     instantly, and looks native-polished on every device (SF / Segoe /
     Roboto). Nobody bounces over body-text typography. Load a webfont
     ONLY when the brand kit names one, and then for HEADINGS ONLY —
     one family, two weights max; body stays on the system stack.
     Never load Inter: it's designed to look like a system font, so
     the download buys nothing — just use system-ui.

     When you do load a webfont, use the non-blocking preload + onload
     swap below (never a bare <link rel="stylesheet">). Granvl also
     auto-rewrites bare font stylesheets to this pattern at serve time,
     so a miss isn't fatal — but author it right. -->
<head>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    rel="preload"
    as="style"
    href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@400;600;700&display=swap"
    onload="this.onload=null;this.rel='stylesheet'"
  />
  <noscript>
    <link
      rel="stylesheet"
      href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@400;600;700&display=swap"
    />
  </noscript>
  <style>
    /* Body on the system stack; the brand webfont only where it earns
       its bytes. */
    body {
      font-family:
        system-ui,
        -apple-system,
        sans-serif;
    }
    h1,
    h2,
    h3 {
      font-family: 'Playfair Display', Georgia, serif;
    }
  </style>
</head>
```

**Font loading rules — every variant:**

- Use the preload + onload pattern shown above. A blocking `<link rel="stylesheet">` adds ~750ms to FCP on slow 4G — never acceptable.
- **Max 3 weights per family.** Typical choice: `400, 600, 700`. Loading 5+ weights (e.g. `400;500;600;700;800`) bloats the font CSS and the woff2 binaries it pulls in, with no visible benefit — designers can't tell `500` from `600` in body copy.
- Only include the `<link>` for fonts actually USED in the variant. Don't preload the brand kit's `heading` font if the variant only uses `body`.
- Always provide `display=swap` so text stays readable while the font loads.
- **Defense in depth:** the serve route also auto-rewrites a bare `<link rel="stylesheet" href="...fonts.googleapis.com...">` to the preload+onload pattern at render time. If you ship the bare form by mistake the system catches it — but author it correctly anyway so the source HTML matches what visitors see, and so the skill rules stay enforceable at review time.

**Two modes, very different behavior:**

**Flexible mode (`brand.brandMode === false`, default):**

- Use the brand kit as a strong default for brand-related styling — colors, fonts, radius.
- If the user gives an explicit override ("make the CTA red", "use Roboto for headlines"), follow the override.
- The brand kit is a default, not a hard rule.

**Brand Mode (`brand.brandMode === true`):**

- The user has locked the brand. **Every variant MUST use the brand palette and fonts.**
- If the user asks for a color or font that conflicts with brand mode, surface this:
  > _"Brand Mode is on for this brand — I have to use your brand colors / fonts. Want me to turn Brand Mode off first? You can also toggle it in dashboard → Brand Kits."_
- Only call `update_brand_kit(domain_id, brand_mode: false)` on explicit confirmation.

**When the brand kit changes.** Since the values are baked into variants, an update to the brand kit doesn't auto-propagate. If the customer changes a color or font, offer to re-skin existing variants:

> _"You updated the brand kit. Want me to re-generate the existing variants to use the new palette?"_

**Writing the brand kit.** Save brand info as you learn it — proactively, not only when handed a spec. `update_brand_kit` takes `domain_id` plus any of `tokens`, `name`, `logo_url`, `voice`, `tagline`, `brand_mode` (provide only what you're changing):

```
update_brand_kit({
  domain_id: "<id>",
  name: "Acme",
  tokens: {
    colors: { primary: "#1d3557", accent: "#e63946", bg: "#ffffff", text: "#1d1d1d" },
    fonts: { heading: "Playfair Display", body: "Inter" },
    radius: "medium"
  },
  logo_url: "<url returned by upload_image>",
  voice: "Confident, punchy, no jargon; speaks to busy founders.",
  tagline: "Insure smarter, not harder."
})
```

Pasted code (v0.dev / shadcn) with off-brand colors should be edited to the brand palette BEFORE save:

```html
<!-- Before paste (generic blue) -->
<button class="bg-blue-500 hover:bg-blue-600">CTA</button>

<!-- After (brand primary baked in) -->
<button class="bg-[#1d3557] hover:bg-[#16263f]">CTA</button>
```

## 4. HTML scaffolding — minimum viable

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>{{ page title }}</title>
    <script src="https://cdn.tailwindcss.com"></script>
  </head>
  <body class="bg-white text-zinc-900 antialiased">
    <header><!-- nav, logo --></header>
    <main>
      <!-- hero, form, content sections — primary content -->
    </main>
    <footer><!-- legal footer with privacy + terms links — see §5 --></footer>
  </body>
</html>
```

The serve route injects the tracking script before `</body>` and (if configured) GTM after `<head>`. Don't write either yourself.

**Hero image — set `fetchpriority="high"`:** when the variant has a hero image (an `<img>` above the fold, typically the first one in the document), set `fetchpriority="high"` on it. The serve route's image optimizer also auto-detects the first `<img>` and exempts it from lazy-loading + adds `fetchpriority="high"` if you forget — but setting it explicitly is the right contract:

```html
<img src="/hero.jpg" alt="..." fetchpriority="high" width="800" height="450" />
```

Why: the hero is almost always the LCP element. Without `fetchpriority="high"` (and without auto-exempting it from lazy), the browser deprioritizes the fetch and Lighthouse can fail to even measure LCP. This single attribute is the cheapest 1-2s LCP win available.

## 4b. Accessibility basics — non-negotiable

Real Lighthouse on production pages caught two gaps that block easy wins: missing `<main>` landmark and low-contrast text. Both are agent-shape problems, not platform problems — fixable here.

Why it matters beyond a Lighthouse score:

- **Meta auto-flags low-contrast landing pages** during ad review — can disapprove the ad or flag the ad account
- **Apple Reader mode + screen readers** rely on `<main>` to identify primary content; without it they grab the whole document including chrome
- **SEO** uses semantic landmarks as hints for "what is this page actually about"

**Required:**

1. **Wrap primary content in `<main>`.** Exactly one `<main>` per page, wrapping hero / form / content. Headers, navigation, and footers live outside it. (See the scaffold example above.)

2. **Text contrast ≥ 4.5:1 for body text, ≥ 3:1 for large text (18pt+).** Common failures:
   - `text-zinc-300` on `bg-white` — too light, 2.4:1
   - `text-blue-200` on `bg-blue-100` — fails
   - Light text on light gradients — fails

   When in doubt, default to **`text-zinc-900` on light backgrounds** and **`text-zinc-50` on dark backgrounds** — both clear WCAG AA on their corresponding `bg-white` / `bg-zinc-900`. When applying brand-kit text/bg colors, the customer picked them so trust them, but spot-check the resulting contrast on dark-on-dark or light-on-light combinations.

3. **Image `alt` attributes — always present.** Decorative images get `alt=""` (empty string is explicitly correct). Content images get descriptive alt text. **Missing `alt` is wrong**; empty `alt=""` for decoration is right.

4. **Exactly one `<h1>` per page** — almost always the hero headline. This is a hard rule (same as in SKILL.md's accessibility minimums), not a nice-to-have: zero or multiple `<h1>`s hurt SEO + a11y, and skipping straight to `<h2>` does too.

**Recommended:**

- Form labels — every `<input>` should have either a `<label for="…">` or `aria-label`. Most agent-generated forms get this right via `<label>`; worth calling out for forms inline with `<input>` elements lacking a wrapping label.
- `lang="en"` on `<html>` — the publish-validator's `lang_attr_added` auto-fix catches missing ones, but include it explicitly. (Use a different language code if the customer's market isn't English.)

## 4c. Performance budget — hard rules

PageSpeed Insights on mobile slow-4G is the bar these pages get graded against by Meta + Google for ad-account Quality Score. A score below 80 raises CPMs measurably and risks ad-account flags. Hit these budgets every time.

**Image handling — Granvl auto-compresses for you (first-party pipeline):**

Every `<img src>` AND every CSS `background-image: url(...)` (in inline `style` attributes OR `<style>` blocks) is automatically rewritten at bake time to route through **Granvl's own first-party image optimizer** — same-domain delivery (no third-party proxy hop), AVIF/WebP negotiation at quality 75, width capped at 800px (`<img>`) or 1200px (background), CDN-cached on the customer's domain. A 2 MB JPEG source serves as ~100 KB AVIF/WebP. **You don't need to estimate output sizes.**

**The allowlist nuance (this is why `upload_image` matters):** only images hosted on Granvl's CDN (via `upload_image` or the save-time auto-rehost) and a short list of known asset hosts are rewritten into the optimizer. An image hotlinked from an arbitrary external host **is served unoptimized** — full original bytes, third-party hop, no format conversion. Hosted images are the only path guaranteed fast.

What this means for you:

- **Embed images at any source size — the optimizer handles the rest** (as long as they're Granvl-hosted). Don't waste back-and-forth asking the user for compressed versions. Upload, paste the returned URL, move on.
- **CSS gradients > raster gradients — always.** `bg-gradient-to-br from-indigo-600 to-purple-700` is 0 bytes and looks identical on every screen. A "gradient.png" image, even after compression, costs bytes for no visible benefit. NEVER use an image for a gradient.
- **`<img>` over `background-image:` for content images** — `<img>` gets responsive sizing + lazy-loading for free, and screen readers see the `alt`. Reserve `background-image:` for full-bleed decorative hero photos (still auto-compressed).
- **Set `width` and `height` on `<img>`** (or `aspect-ratio` via CSS) to prevent layout shift.
- Hero `<img>` gets `fetchpriority="high"` (see §4). Below-the-fold `<img>` gets `loading="lazy"` auto-injected.

**Prefer `upload_image` — host images on Granvl, don't hotlink:**

The best path for ANY image is the `upload_image` MCP tool. It returns a permanent Granvl CDN URL that you paste into the HTML. Why this beats hotlinking an external URL: external hosts rot (404 later), rate-limit, can hijack the referrer, and leak the visitor's IP to a third party. Granvl re-encodes to WebP, strips EXIF/location metadata, resizes oversized images down, and serves from our own CDN.

- **Provide the image one of two ways — exactly one:**
  - `source_url` — a public http(s) URL (an image you found, a generation-API result URL, a stock photo URL). Granvl fetches it server-side.
  - `data` — base64 of a **local file** the user gave you / you read off disk (≤3 MB original; the `data:image/...;base64,` prefix is optional). This is how local files get onto Granvl — there is no separate CLI.
- **Reuse the returned URL across edits.** The `url` is stable. Paste it once and keep using the same string on every later `update_variant`. Do **not** re-upload an image you already uploaded — only call `upload_image` again when the image itself actually changes. (Re-uploading the identical image is deduped and returns the same URL with `dedup: true`, but skipping the redundant call is faster.)
- **Tell the user what you hosted.** When you upload, mention it ("I hosted 3 images on Granvl and used those URLs"). The response includes the workspace's storage usage vs quota — if a call returns a quota error, tell the user to delete unused images or raise the cap.
- **Backstop:** if you forget and paste a raw external `<img src>` URL, `create_variant`/`update_variant`/`bulk_create_variants` will re-host it automatically at save time and report `imagesRehosted` (plus `imageIngestWarnings` for any it couldn't fetch). Don't rely on this — call `upload_image` up front so you control the URLs.

**What the optimizer does NOT cover:**

- SVGs — go through unchanged (already small).
- Relative URLs and data: URIs — left alone.
- Total file count — embedding 30 images is still 30 network requests even if each is small. Keep total assets to a reasonable count.
- **Images on non-allowlisted external hosts** — served untouched (no compression, no format conversion). The save-time auto-rehost usually moves these onto Granvl's CDN first (re-entering the optimized path), but don't rely on it — `upload_image` up front.

**Page-weight sanity cap:**

After compression, the total page weight should land under **1.5 MB** including all images, scripts, fonts, and the variant HTML itself. The optimizer handles most of it; if you find yourself loading 20+ images, audit whether you actually need all of them.

**Script / embed budget:**

- **No client-side analytics SDKs beyond what Granvl injects.** GA / Mixpanel / Plausible / Heap / Clarity / etc. — all conflict with our first-party analytics and add 30-100 KiB of blocking JS each.
- **Never paste ad-pixel snippets into variant HTML — Granvl's injection is strictly better.** Pixels configured via `update_domain_tracking` (GTM, gtag/GA4, Meta, TikTok, Microsoft UET) are auto-injected with **deferred loading that never costs an event**: on landing / quiz / form pages they load on the visitor's first scroll/tap/keypress or 0.5s after the page is ready and visible, whichever comes first — off the first paint, but early enough that a quick bounce still gets its PageView and click cookie. On THANK_YOU pages, and any page arriving with a conversion to report, they load IMMEDIATELY, because a confirmation page is where people leave without touching anything. A hand-pasted snippet adds a second, eager copy that blocks the main thread and double-fires events. Timing matters for conversions: Meta and TikTok also receive them server-side, but **Google Ads conversions on a gtag setup are sent only from the browser**, so never add anything that delays or duplicates the Google tag on a thank-you page.
- **No CRM "marketing infrastructure" embeds.** HubSpot Marketing's full snippet (the one that drags in `common.js`, `banner.js`, `whisper-core.js`) adds ~70 KiB of mostly-irrelevant tracking. If the user mentions HubSpot, only embed what's actually needed:
  - For a booking widget: use the lightest possible Meetings iframe AND set `embedded_widget: 'hubspot_meetings'` on the variant (§2c). Do NOT paste the full HubSpot Marketing snippet.
  - For lead capture: use `set_form_destination(provider='HUBSPOT')` with the form's posting URL — server-side, no client JS.
- **No render-blocking external CSS** other than the deferred Google Fonts pattern in §3b. Tailwind's CDN script counts as JS, not CSS, and is exempt because it's required for compile.
- If a variant absolutely needs a third-party widget (chat, calculator, etc.), it should be:
  - Loaded inside `requestIdleCallback` so it doesn't block first paint, OR
  - Behind a click-to-load button so it never fires until the user explicitly opts in

**Critical-path rules:**

- Inline above-the-fold styles in a `<style>` block in `<head>` when the variant is unusually heavy (long marketing page). Tailwind's CDN typically handles this for short pages.
- Every `<script>` not in `<head>` should be at end of body, OR have `defer` / `async`.
- Avoid the `<script>` tag in `<head>` without `defer` / `async` — it blocks HTML parsing.

**Self-check before publish:**

After generating a variant, run this mental check:

- [ ] No `background-image: url(...)` used for a gradient (use CSS `bg-gradient-to-*` instead)?
- [ ] Fonts use the preload pattern from §3b, with ≤3 weights per family?
- [ ] No third-party analytics SDKs beyond what's in the brand kit / domain tracking config?
- [ ] No HubSpot Marketing full snippet / Heap / Clarity / Mixpanel pasted into the HTML?
- [ ] All scripts deferred or at body-end?

If any answer is no, fix before calling `publish_funnel`. PSI < 80 is a real conversion drag (5-15% bounce-rate penalty on slow mobile) and an ad-account risk.

## 5. Legal footer (privacy + terms) — publish-time, never build-time

When the workspace has legal URLs set, every variant includes a footer linking the privacy policy. Ad platforms (Meta, Google Ads, TikTok) reject ad accounts whose landing pages don't link a discoverable privacy policy from the page itself — so this matters the moment the funnel goes live on a custom domain with paid traffic.

**But missing legal URLs never block a build.** First builds, granvl preview links, and iteration all proceed without them — do not stop, warn, or scan for legal pages while the user is just building. Raise it exactly once, when they're heading toward a custom-domain publish or an ad campaign.

**Pull the URLs from `get_funnel`.** The response contains a `legal` object:

```json
{
  "legal": {
    "privacyPolicyUrl": "https://example.com/privacy",
    "termsOfServiceUrl": "https://example.com/terms",
    "businessLegalName": "Acme Inc."
  }
}
```

- `privacyPolicyUrl` set → link it in the footer. Null → **build anyway, skip the footer links**, and NEVER substitute a placeholder URL (`#`, `/privacy`, `https://example.com/privacy`). When the user wants to publish on a custom domain or run ads, say: _"Before this goes live on your domain, add your Privacy Policy URL in Settings → Domains → [domain] → Legal & compliance. Ad platforms reject landing pages that don't link one."_
- `termsOfServiceUrl` is recommended; render the link only if set.
- `businessLegalName` drives the `© {year} {name}` line; render the line only if set.

**Default footer snippet** (adapt the styling to the page):

```html
<footer class="mt-16 border-t border-zinc-200 py-6 text-center text-xs text-zinc-500">
  <p>
    © 2026 {businessLegalName} ·
    <a href="{privacyPolicyUrl}" class="underline hover:text-zinc-900">Privacy Policy</a>
    · <a href="{termsOfServiceUrl}" class="underline hover:text-zinc-900">Terms</a>
  </p>
</footer>
```

**Server-side fallback**: if you forget the footer, the serve route auto-injects a default one before the page is rendered (using the same domain-level URLs). That's the safety net — but it's a plain default style that won't match the page. **Always include your own.**

## 6. Publish-time validator (the safety net)

> **The write-time audit comes first.** `create_variant` / `update_variant` already return an `htmlAudit` block previewing these fixes plus serve-contract warnings publish never corrects — fix those at write time (see SKILL.md "The write-time audit comes first") so publish has nothing left to say.

When you call `publish_funnel`, every variant runs through a deterministic HTML validator. The tool returns a `validation` object with `autoFixes` (things the platform fixed for you) and `warnings` (things the platform flagged but didn't auto-fix). **Each item has a stable `code` you can match against the playbook below to know exactly what to do.**

If `warnings` is empty, the funnel is live and you're done — tell the user the URL. If there are warnings, walk through them one at a time using the playbook, fix via `update_variant` (replace `html_content` with the corrected HTML), and re-call `publish_funnel`.

**Auto-fix codes (informational — already applied to saved HTML):**

| Code                        | What the validator did                                                 | Why it matters                                                                   |
| --------------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `form_action_stripped`      | Removed `action="..."` from `<form>`                                   | Serve route auto-routes to `/api/form-submit`; an existing action would conflict |
| `form_method_stripped`      | Removed `method="..."` from `<form>`                                   | Same                                                                             |
| `formspree_url_stripped`    | Replaced a third-party form host (formspree, getform, etc.)            | Form data must flow through Granvl to track conversions                          |
| `next_field_injected`       | Added `<input name="_next" value="{{THANK_YOU_URL}}">` on LANDING/FORM | Without it the visitor doesn't redirect to thank-you (no auto-conversion)        |
| `hardcoded_ty_url_replaced` | Swapped a `https://...` `_next` value for `{{THANK_YOU_URL}}`          | Template token is portable across domain changes                                 |
| `honeypot_field_injected`   | Added off-screen `name="_gotcha"` input                                | Spam-bot tripwire                                                                |
| `charset_meta_injected`     | Added `<meta charset="UTF-8">`                                         | Required for non-ASCII text                                                      |
| `viewport_meta_injected`    | Added `<meta name="viewport">`                                         | Required for mobile rendering                                                    |
| `lang_attr_added`           | Added `lang="en"` to `<html>`                                          | Screen reader / SEO compliance                                                   |
| `base_tag_stripped`         | Removed `<base>`                                                       | Breaks the form-action rewriter                                                  |

**Funnel-level fix (`validation.funnelFixes[]`, informational):** `conversion_type_defaulted` means the funnel had no conversion type and publish set one before the bake: **Lead** when it collects leads (a `<form>`, or a lead form built from inputs that the page submits with its own `fetch()`; a QUIZ / FORM page with no submission on it, a click-through page, or a vendor form in an iframe, whose submit granvl cannot see, is never filled in), **Schedule** when it converts through an embedded booking widget (Calendly, Cal.com, HubSpot Meetings, Acuity, SavvyCal, TidyCal, GoHighLevel). Tell the user which event their ad platforms will now receive; if it is the wrong one, change it with `update_funnel conversion_type`.

**Warning codes (action required — fix before re-publishing if possible):**

| Code                      | What to do                                                                                                                                                                                                                                                                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `no_conversion_path`      | LANDING page has no `<form>`, no `data-pages-convert` element, no booking calendar and no link to a quiz or form page of the funnel. A page people book on needs its calendar embed pasted in, nothing else. A warm-up page (§8b) needs a plain link to the next page and nothing else. Otherwise add a form (with `_next={{THANK_YOU_URL}}`), or `data-pages-convert` on the CTA that leaves the site, then `update_variant` + re-`publish_funnel`.                                                                                                            |
| `form_no_destination`     | The funnel has a `<form>` but no form destination: submissions still fire the conversion, the lead-capture row and the sealed receipt (when the workspace has receipts on), but the contact details go to no CRM. Add one with `set_form_destination` (or the Integrations tab) before sending traffic. Not blocking.                              |
| `conversion_type_missing` | The funnel converts (thank-you page arrivals, `data-pages-convert` or click-through outbound clicks, a custom embedded widget) but has no conversion type, so those conversions count in granvl and are **never sent to Meta, Google, TikTok or Microsoft**. Publish does not guess here: a click-out can be a checkout, a booking or a signup. Ask the user what a conversion is, then `update_funnel conversion_type` (`LEAD` lead or quiz form, `SCHEDULE` booking, `INITIATE_CHECKOUT` / `PURCHASE` checkout, `SIGN_UP` signup, `CONTACT`, `SUBSCRIBE`, `SUBMIT_APPLICATION`). Live pages switch within a few minutes, no re-publish needed. Raised on each variant that carries the conversion path. Not blocking. |
| `booking_not_sent` | The page embeds a GoHighLevel, Calendly or Cal.com calendar, `embedded_widget` is not set on the variant, and the funnel's conversion type is not Schedule. Its bookings count in granvl but are **not sent to ad platforms**. Tell the user and ask whether the booking is the goal: if it is, `update_funnel conversion_type: SCHEDULE`. Setting `embedded_widget` instead sends each booking as the current type, a second conversion when the funnel also has a form. Not blocking. |
| `thank_you_has_form`      | A `<form>` is on a THANK_YOU page. Move it to the LANDING/FORM/QUIZ page — the conversion fires automatically when the visitor lands here from a form-submit redirect, so a form here is misplaced. `update_variant` to remove the form (or change the page type if intent is different).                                    |
| `oversized_image`         | `<img>` is missing `width` and `height`. Add explicit dimensions to prevent CLS. `update_variant` to add the attributes.                                                                                                                                                                                                     |
| `untrusted_script_src`    | An external `<script src="...">` points at a host outside the allowlist (Tailwind CDN, Cloudflare Turnstile). Browsers may block it under our CSP. Either remove the script entirely (configure tracking via Domain settings instead — GTM, Meta CAPI, GA4 all flow server-side) or substitute one of the allow-listed CDNs. |
| `inline_analytics_script` | Inline GA / GTM / Meta-Pixel / Plausible snippet detected. Remove it — Granvl's first-party analytics + Domain-level CAPI/GTM injection do this server-side, no client-side script needed. `update_variant` to delete the inline `<script>` block.                                                                           |
| `missing_title`           | `<title>` is missing or set to "Untitled". Set a descriptive page title; SEO + tab labels need it. `update_variant` to update the `<title>` tag.                                                                                                                                                                             |
| `no_main_landmark`        | No `<main>` element wrapping primary content. Required for screen-reader / Apple Reader / SEO. `update_variant` to wrap the hero + form + content sections in `<main>`. Header / footer / nav stay outside. See §4b.                                                                                                         |

**This is the contract.** Don't try to "test the validator" — write HTML the right way the first time.

## 6b. Performance budgets at publish (the speed loop)

`publish_funnel` also checks every BAKED page against performance budgets and returns `budgetViolations[]` (warn-only — the funnel still goes live). Each entry has a `code`, the numbers, the offending `url` where relevant, and a ready-to-apply `fix`. **Treat a non-empty list as your next task in the same session: apply each fix, `update_variant`, re-publish, confirm the list comes back empty.** Fast pages lower the user's CPC (Google Ads Quality Score includes landing-page experience) — this is money, not cosmetics.

| Code                       | Budget                 | The usual fix                                                                                                                   |
| -------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `html_too_large`           | 150 KB of your HTML    | Trim sections, move giant inline SVG/data-URIs to uploaded assets                                                               |
| `image_too_large`          | 300 KB per image       | Compress/resize (WebP/AVIF at rendered dimensions), `upload_image`, re-reference                                                |
| `render_blocking_external` | 0 in `<head>`          | Add `async`/`defer`; if it's `cdn.tailwindcss.com`, your Tailwind precompile fell back — fix the disallowed pattern and re-save |
| `inline_script_too_large`  | 80 KB total            | Prefer CSS-only interactivity; delete dead JS                                                                                   |

Never tell the user a page is "fully optimized" while `budgetViolations` is non-empty.

**The score:** after publish, an hourly job Lighthouse-scores each live page (PageSpeed Insights, mobile). Read with `get_page_speed { funnel_id }` — score 0-100 + LCP/CLS/TBT + ranked `opportunities[]` with estimated ms savings. Right after publishing the status is `pending` (<=1h). **If score < 90: apply the opportunities, `update_variant`, republish — it re-scores automatically.** When reporting performance to the user, lead with the score and what you already fixed.

**What the platform does automatically (don't re-solve these, and cite them confidently when the user asks "is my page fast?"):** published pages are pre-compressed at publish time (brotli-11, ~4× smaller on the wire), served from the CDN edge with zero database on the hot path, images route through the first-party optimizer (§4c), fonts load non-blocking, the funnel's likely next page is speculatively prerendered, and all domain-configured ad pixels are interaction-gated (they execute after first touch, outside page load). A variant that follows this skill's budgets should score 90+ out of the box with pixels configured.

**Interpreting TBT in speed reports:** platform-injected pixels can no longer contribute to Total Blocking Time. If `get_page_speed` shows meaningful TBT, the cause is the variant's OWN inline JS or a third-party script pasted into the HTML — fix by trimming variant JS / removing the pasted SDK (§4c), not by touching tracking config.

**Verifying a publish on the live URL:** the CDN serves the previous bake for up to ~1 minute after publish. If you fetch the live page right after publishing and see old content, that's propagation, not a failed publish — wait a minute before concluding anything.

---

## 7. Editing + duplication recipes

### Iterating on a teammate's variant — fork, don't overwrite

1. `list_funnels` to find the named funnel (the teammate's).
2. `get_funnel` to identify the right variant (by page + name).
3. `get_variant_html(variant_id)` to read what's there.
4. `duplicate_variant({ variant_id, weight: 0 })` — copy lives on the same page by default, paused (weight 0) so it doesn't immediately compete for traffic.
5. `update_variant(new_variant_id, html_content, change_summary, ...)` with the iterated HTML + a fresh `angle_hypothesis` explaining what differs from the source.
6. Tell the user: _"Built a draft at {previewUrl}, paused. Want me to bump weight when you're ready?"_

**Cross-funnel duplication** — _"take this winning variant and try it on my new funnel"_:

```
duplicate_variant({
  variant_id: "<source>",
  target_page_id: "<new funnel's same-type page>",
  weight: 0
})
```

The target page MUST be the same type as the source's page (LANDING→LANDING, QUIZ→QUIZ, etc.). Different types reject with `TYPE_MISMATCH` — call `get_funnel` on the target funnel first to find a matching page.

**Cross-funnel funnel duplication** — _"clone Sarah's whole insurance funnel for our new vertical"_:

```
duplicate_funnel({ funnel_id, name: "spring_promo_pivoted_from_insurance" })
```

Copies every page + every variant **and the whole funnel setup**: destinations with their field maps and fallbacks, declared form fields, the qualification rule, phone / state formats, address autocomplete, validation and TrustedForm toggles, cookie banner, stats settings. Status: DRAFT. Source's domain reference is preserved — you'll need to rename slugs OR archive the source before publishing the duplicate, or the publish-time slug-conflict check rejects.

**Do not rebuild delivery on a duplicate.** Everything is already wired; `get_form_destinations(funnel_id)` shows it. Never call `set_form_destination` / `set_funnel_form_fields` on a fresh duplicate "to be safe" — that is how maps drift.

**Duplicate first, land it, then change the form.** When the user wants a copy WITH different questions: (1) `duplicate_funnel`, (2) confirm it landed and read `get_form_destinations(new_funnel_id).formFields`, (3) only then edit the variant — keeping every existing field name exactly, adding the new question with a snake_case name, (4) add the mapping for the new field with `update_form_destination` (or tell the user to map it in Integrations) before publishing. A write that adds a field the destination map does not deliver is refused with the unmapped names; pass `allow_new_fields: true` only when the CRM genuinely should not receive it yet.

**Ownership rule:** the duplicate is owned by the user who triggered the duplication, not the original creator. The activity log preserves the lineage for trust + analytics.

### The stat-pollution guardrail — the mechanics

Editing a live variant's `html_content` **in place** blends old-copy and new-copy performance under one variant id — the conversion rate the dashboard shows becomes a meaningless average of two different pages, and the A/B test is silently corrupted. So the rule inverts once a variant has real traffic: **default to duplicate-and-iterate, not edit.**

`update_variant` enforces this server-side. When you change `html_content` on a variant with meaningful traffic since its last stats reset, the call is **blocked** and returns:

```jsonc
{
  "requiresAck": true,
  "guardrail": {
    "level": "block",
    "visitors": 312,
    "conversions": 18,
    "paidTraffic": true,
    "acknowledged": false,
  },
  "message": "This variant has meaningful live traffic …",
  "suggestedAction": "duplicate_variant",
}
```

Tiers (counted since the variant's last stats reset):

- **0 conversions** → no guardrail. Editing is safe — there's no conversion stat to corrupt (covers brand-new variants AND high-traffic-but-zero-conversion losers).
- **A few conversions, low volume, no paid spend** → soft `warn`. The edit proceeds, but the response carries a `guardrail` block — surface it to the user.
- **≥100 visitors OR ≥5 conversions OR any paid-ad traffic** → hard `block` (`requiresAck`). The edit does **not** apply.

**What to do when you get `requiresAck`:**

1. **Default to `duplicate_variant`** + `update_variant` on the new copy. That preserves the live variant's history and starts the iteration on a clean slate.
2. If the user _explicitly_ wants to edit the live one anyway, surface the trade-off first, e.g.: _"Variant A has 312 visitors and 18 conversions (including paid traffic) since its last reset. Editing it will blend the new copy into those stats. Want me to (a) duplicate it and edit the copy, or (b) edit the live one anyway?"_
3. **Only after the user picks (b)**, retry `update_variant` with `acknowledge_stat_pollution: true`. **Never set that flag on your own initiative** — the _user_ consents, not you. (The escape hatch if they edit anyway: a stats reset via the dashboard gives a clean slate from the edit point forward.)

Every acknowledged edit (and every soft-warn edit that proceeds) is recorded in the workspace audit log with the visitor/conversion counts at edit time — so there's a trail of who took responsibility for the pollution.

---

## 8. Qualification-routed thank-you pages

When a funnel has a qualification rule, you can route qualified vs. unqualified leads to different thank-you pages — qualified gets the high-intent CTA ("book your call now"), unqualified gets a softer touchpoint (downsell, nurture content, polite "we'll follow up"). This protects high-value calendar links from low-intent leads and lets you tailor the post-submit experience to the lead's actual value.

**Fastest start:** the `quiz-booked-call` template is this whole funnel (quiz, calendar page for qualified leads, thank-you page for everyone else, page after a booking) with a starting rule already set. `create_funnel_from_template`, then keep the quiz's field names and option values and the rule in step, paste the client's inline calendar embed into the qualified page, and set `embedded_widget` on that variant. Keep `conversion_type` on `LEAD` for any funnel with a form before the calendar: the submit is the Lead. On `SCHEDULE`, every submit reaches the ad platforms as a booking, and the real booking adds nothing.

**With a sales video first:** the `vsl-booked-call` template. One `FORM` page (`/watch`) holds the video, its button and the same questions, then come the calendar page, the thank-you page for everyone else, and a page after the booking (`booked`). Host the user's video on granvl and `add_to_page` it (section 8d), or put their embed in the page's `data-video-slot`; the notes there show how. Keep the video outside every `data-step` section (a press on play would count as an answer) and leave the button visible from the start. Its rule, field names and calendar work as above.

**Recipe:**

```
# Funnel already has a qualification rule. Add a second TY page for unqualified leads:
create_page({
  funnel_id,
  name: "thank_you_qualified",
  slug: "thanks",
  type: "THANK_YOU",
  qualification_audience: "qualified"
})
create_page({
  funnel_id,
  name: "thank_you_unqualified",
  slug: "thanks-unqualified",
  type: "THANK_YOU",
  qualification_audience: "unqualified"
})
# Generate the variants for each as usual via create_variant.
```

**Routing happens automatically, with every form destination** (HubSpot, LeadProsper, Lead Distro, Juiced, Formspree, ActiveCampaign, webhooks, the built-in fallback) and in previews. When a lead submits, the platform evaluates the rule in the browser and points the form's `_next` at the matching audience-specific TY. The form must carry `_next` = `{{THANK_YOU_URL}}`; a page that submits with its own `fetch()` and then navigates itself is not routed. Order of precedence:

1. TY page tagged with the matching audience → redirect there
2. TY page with no audience tag (= "all") → fall back here
3. No matching TY at all → honor the form's `_next` (existing behavior)

A tagged page with no variant in rotation is skipped, so a half-built page never receives a lead.

**Constraints:**

- `qualification_audience` is **only valid on `type: "THANK_YOU"` pages**. Setting it on LANDING / QUIZ / FORM errors.
- At most **one TY per audience per funnel** — if you try to create a second `qualified` TY, the API rejects. Update the existing one instead with `update_page`.
- Webhook-back qualification flips (CRM tells us a "qualified" lead is actually unqualified hours later) **don't retroactively re-route** — the user already saw the qualified TY. The qualification record updates, but no redirect happens.

Set on a funnel without a qualification rule? The `qualified` / `unqualified` tag is dead config — without a rule, every submit is `qualified=null` and falls through to the "all" TY (or, when every TY is tagged, the first one created). Don't set these two until the rule exists. (`booked` needs no rule.)

### The three thank-you pages

A lead ends one of three ways, and each gets its own page. `get_page_scaffold({ page_type: "THANK_YOU", thank_you_kind })` returns each one finished; replace the `REPLACE:` markers and create the page with the audience it names.

| `thank_you_kind`       | `qualification_audience` | The page's one job                                                                    |
| ---------------------- | ------------------------ | ------------------------------------------------------------------------------------- |
| `booked`               | `booked`                 | Get them to show up: a short video, the invite to accept, answers before the call     |
| `qualified_not_booked` | `qualified`              | Get the call booked: calendar first, a phone number as the second way                 |
| `not_a_fit`            | `unqualified`            | Close politely: a guide or a referral. Never the calendar                             |

- **Booked page.** When a visitor books in an embedded calendar (`embedded_widget`) on another page of the funnel, granvl counts the booking and moves them to the page tagged `booked` about 1.5 seconds later. Nothing to wire, no rule needed, and a form submit never lands there. No booked page, or no variant in rotation on it: they stay on the calendar's own confirmation. Do not also set a redirect in the calendar's settings.
- **A finished booked page:** `get_template_html({ slug: "quiz-booked-call", page_slug: "booked" })`, the page every booked call template uses. Top to bottom: a video ("Watch this before your call"), the time with an Add to my calendar button, the invite to accept, six short answers, real customer reviews. Every video spot takes a plain link (YouTube, Vimeo, Wistia, Loom or an `.mp4`) and plays on the page. For a spot without a video follow the notes in the HTML, so no "goes here" text is left on a live page.
- **The booked time** shows only when the calendar tells the page. Cal.com does, and the templates' calendar pages pass it on inside the visitor's browser. Calendly and GoHighLevel do not: the page then points at the invite and hides the calendar button. Never guess a time.
- **Every thank-you page needs a next step.** A calendar, a `tel:` link, a link or a file. `create_variant` / `update_variant` warn when it has none.
- **Next-step rate** is the number to improve on a thank-you page: the share of its visitors who booked in an embedded calendar, tapped a phone number, clicked a link or downloaded a file. `get_funnel_stats` returns it per page in `thankYouPages[]` (`{ pageId, name, audience, visitors, nextSteps, nextStepRatePct, booked, call, link, download }`) and per thank-you variant as `nextStep`. One visitor can take several steps, so the four counts can add up to more than `nextSteps`; footer links are left out.
- **Do not put `data-pages-convert` on these links.** The lead was already counted; the rate counts plain links on its own.
- **Video.** The templates carry one hidden `data-video-slot` section, where a video goes. `add_to_page` fills it with a video hosted on granvl (section 8d), or put the user's embed in it; without a video leave it hidden.

---

## 8b. Warm-up pages (advertorials) in front of a quiz or a video

An advertorial is an article-style page that warms people up before the quiz or the video. It has no form and is **never a conversion**: its number is the click-through to the next page, and how good the leads are that come from it.

**Fastest start:** `create_funnel_from_template({ template_slug: "advertorial-quiz-call" })`. The first page has two versions at 50 / 50: the article, and the quiz itself for the people who go straight there. After them come the quiz page, the calendar page for qualified leads, the thank-you page for the rest and the page after a booking.

**Rules:**

- **Link with a plain `<a href="/quiz">`** (the next page's slug). granvl counts the click-through and carries the UTMs and click ids along. No `data-pages-convert`, no pixel event of your own.
- **No Lead event for the article.** granvl leaves the conversion event of a funnel without a form empty; do not fill it in. In a funnel with a quiz, `LEAD` is sent when the quiz is submitted, not on the click.
- **Keep the "Advertisement" label** and the line at the end that says who wrote it. Write only what the client can stand behind: no made-up reporter, publication, quotes or results.
- **Test it as two versions of the same `LANDING` page**, never as two funnels: the same URL, the same ads, one split. The version without the article is a copy of the quiz page. A change to the quiz goes into both copies.
- **In front of a video:** start from `vsl-booked-call`. Its video page is a `FORM` page, so the funnel's one `LANDING` page is free for the article:
  1. `create_page({ funnel_id, name: "Start (article or video)", slug: "start", type: "LANDING" })`.
  2. Version A, weight 50: the article, `get_template_html({ slug: "advertorial-quiz-call" })` rewritten for the offer. Point every `/quiz` link at `/watch` and make the buttons say what comes next ("Watch the video").
  3. Version B, weight 50: a copy of the `/watch` page. A change to the video page goes into both copies.
  4. Send the ads to `/start`.

**Reading the test.** `get_funnel_stats` returns `firstPageSplit` for a first page with two or more versions: per version `visitors`, `clickThrus`, `leads`, `qualified`, `booked`, their rates and `bookedPer100Visitors`, each visitor counted for the version they saw first. `qualified` is null without a qualification rule or a marked lead, `clickThrus` is null for a version with its own form. When `mixed` is true the versions ask for different steps, so **never rank them by `clickThrus` or `conversions`**: compare `bookedPer100Visitors`, then the qualified and lead rates. granvl names no winner for a mixed first page by itself. The dashboard shows the same on the funnel's Analytics tab ("First page comparison").

---

## 8c. Webinars with a recording

People sign up, watch a recorded class right away, and book a call near the end. The sign up is the lead; the booking is what the funnel is judged by.

**Fastest start:** `create_funnel_from_template({ template_slug: "webinar-booked-call" })`: the sign up page (a place for a short invite video above the headline, and one form: name, a budget dropdown, email, phone), a watch page with the calendar for people who qualify, a watch page without it for the rest, and the page after a booking. A starting qualification rule on the dropdown is set.

**Rules:**

- **Say it is recorded.** Never a "live" label, a number of seats or attendees, a fake chat, or a start time or countdown you wrote yourself. The only times allowed are granvl's own sessions (below), because they are real. Say "next session".
- **Ask what qualifies people in the sign up form.** Changed the dropdown? Update the rule with `set_qualification_rule`. The rule is checked on the form that is submitted. A second form after the video would score everyone who signed up without those answers as not a fit, and their Lead would not be sent.
- **Two watch pages, the same video on both.** Keep the calendar and any booking link off the `unqualified` one.
- **The sign up page's video is a short invite, not the class.** Without one, delete its `data-video-slot` section before publishing, or visitors see the placeholder text. Hosted on granvl, keep its `button_at` at null on this page: the form's button is the page's button, and it would wait with the video.
- **Reminders come from the CRM.** granvl keeps no contact details, so it sends no emails or texts. The form fills the hidden `webinar_link` with the address of the person's own watch page: map it to a CRM field and put it in the reminder.
- **`conversion_type` stays `LEAD`.** No `data-pages-convert` on the watch pages; set `embedded_widget` on the `watch` variant so bookings are counted.
- **A booking page of its own** instead of the calendar under the video, when the user asks for one: `create_page({ funnel_id, name: "Book a call", slug: "book", type: "FORM" })`, then `create_variant` on it with the HTML from `get_template_html({ slug: "quiz-booked-call", page_slug: "book" })`, the calendar and `embedded_widget` on that page, and on `watch` a plain `<a class="btn" href="/book">Pick a time</a>` where the calendar was. Keep `type: "FORM"`: a second `qualified` thank-you page could take the sign ups away from the video.

**Sessions that start in a few minutes.** `create_funnel_from_template({ template_slug: "timed-webinar-booked-call" })`, or on any webinar funnel `update_funnel({ funnel_id, webinar: { session_every_minutes: 15 } })`. A session starts every 5, 10, 15, 30 or 60 minutes by the clock, at the same moment for everyone.

- **Sign up page:** granvl fills in and shows this line. Keep the attributes and `hidden`:

  ```html
  <p data-gv-next-session hidden>Next session starts in <b data-gv-countdown></b> at <span data-gv-session-time></span></p>
  ```

- **Watch page:** the video in `data-video-slot="webinar"` gets a countdown over it and starts by itself, once. Someone who comes back after it started never waits again; someone who missed it gets the next session. It needs a video hosted on granvl (section 8d): another player shows the countdown and then waits for a press.
- Many browsers, iPhones above all, block sound until the visitor taps. The recording then starts without sound, with captions, and one tap starts it over with sound. Tell the user when they test it.
- Pass only what changes; `null` turns a setting off; live pages switch within minutes. The reply lists `problems` when a page lacks its part. A preview shows it all, so check there.

**Sessions at set times.** `create_funnel_from_template({ template_slug: "scheduled-webinar-booked-call" })` (starts at 8 AM and 12 PM), or on any webinar funnel `update_funnel({ funnel_id, webinar: { session_times: ["08:00", "12:00"], time_zone: "America/New_York" } })`. Every day, up to 12 times, 24 hour clock. Without `time_zone` it is the workspace's. A funnel has one kind of session: setting these turns `session_every_minutes` off, and the other way round.

- **The watch page plays only while a session runs.** Before it: a countdown. Whoever comes late joins at the moment the session is at. After it: the countdown to the next one, so set up the replay page for people who missed it. Visitors read the times in their own time zone.
- **Sign up page:** the same line as above, with the day, and one more that takes its place in the first 10 minutes of a session, when signing up still lets people join it:

  ```html
  <p data-gv-next-session hidden>Next session starts in <b data-gv-countdown></b> at <span data-gv-session-time></span> <span data-gv-session-day></span></p>
  <p data-gv-session-on hidden>A session started at <span data-gv-session-time></span>. Sign up and join it now.</p>
  ```

- **Add to calendar**, on the watch page (it is the page after sign up). granvl shows the block before a session and fills in the links; the event is named after the page's `<h1>`, links back to the page and reminds them 10 minutes before:

  ```html
  <section data-gv-add-to-calendar hidden>Your session starts <span data-gv-session-day></span> at <span data-gv-session-time></span>.
    <a data-gv-calendar="google">Google</a> <a data-gv-calendar="file">Apple or Outlook</a></section>
  ```

- **Send the replay link after the session**, not in the first email: it opens the recording right away.

**The replay page.** `create_page({ funnel_id, name: "Replay", slug: "replay", type: "REPLAY" })`, then a variant from `get_page_scaffold({ page_type: "REPLAY" })` and the same video with `add_to_page`.

- **The link:** `get_funnel` returns `webinar.replay_link`; the dashboard has it under the funnel's Settings, Webinar. granvl sends no emails: put it in the email on the user's own platform. It never changes.
- **Each lead's own link:** add `<input type="hidden" name="replay_link">` to the sign up form and map it to a CRM field. granvl fills it in with the link plus that person's session, so the hours count from there.
- Without the link people go to the sign up page. `webinar: { replay_hours: 48 }` (1 to 2160, `null` = no end) closes it that long after their session; the sign up page can then say so in an element with `data-gv-replay-closed hidden`.
- The check runs in the browser. It keeps people on the right path; it does not protect a secret recording.
- No calendar on it unless everyone may book: leads the rule turned down can have the link too.

**Show the calendar at a moment of the video.** `data-gv-show-at` on any element keeps its contents back until the video gets there: a time (`"18:30"`, `"1:02:00"`) or a share (`"75%"`).

```html
<section data-gv-show-at="18:30">…heading, calendar embed, scripts…</section>
```

- It works with a video hosted on granvl (section 8d). With any other player, or no video, the contents are on the page from the start.
- They also appear when the video ends, does not load or may not play, and at once for someone who already got that far, so nobody is stuck without the calendar.
- Not for a form: an element with a `<form>` in it is never kept back.
- Links and buttons in it are tracked like any other. A script that works on something in it goes inside the element too.
- Set it to when the class first offers the call, and tell people above it that a calendar opens there.
- A hosted video of 10 minutes or more goes on where the person stopped, in the same browser.

---

## 8d. Video hosted on granvl

`manage_hosted_video` hosts a user's own video for a page, plays it in granvl's player and measures it: who watched how far, what they did next, and what each lead watched. Prefer it to an embed when the user has the file. It is not for ad videos (`upload_ad_creative`) or for making a video (`setup_video`).

**Recipe:**

1. `upload` with `filename` + `size_bytes`, then one PUT of the file to the `upload_url`. Or `file_url`, a public link straight to the file, or `creative_id`, a video in the workspace's library. You can't send files? Ask the user to upload it on the dashboard's **Videos** screen.
2. `get` until `status` is `ready`. Captions are written by themselves from the sound; so are chapters, where the workspace accepted the AI terms. Check both: names of people and products are what goes wrong.
3. `add_to_page` with the `page_id`. It fills the template's video slot. **Never write the player's HTML yourself**, and tell the user it goes live at once on a published page.

**Good to know:**

- **The page's button at a moment of the video:** `player.button_at` (seconds). Viewers then get no timeline and no chapters. `get` says per page which button waits; to pick another, put `data-gv-button` on that element.
- **Buttons, links and forms inside the video:** `prompts`. A form there goes to the funnel's own destinations and counts as its lead.
- **An email when somebody watches enough:** `alert_percent`. **A moving thumbnail:** `moving_thumbnail`.
- **The video in an email** (a webinar reminder, a follow-up): on the dashboard's Videos screen, open the video and pick **Use in an email**. It gives a picture with a play button that links to the page, where the video starts without sound. The video has to be on a published page. No tool makes it: tell the user where it is.
- **Plays in the user's own Google Analytics or Tag Manager:** sent by default where the page has one; `player.google_analytics: false` stops it.
- **Two videos against each other:** `add_to_page` with `variant_ids`, one video per version.
- **Reading it:** `get_workspace_stats` with `videos: true` (all videos) or `video_ids` (full reports, up to 5); `list_session_journeys` says what each visit watched. The lead's `video_watched_percent` also goes to the form's destinations (map it where the destination has a field map) and can be used in the qualification rule.
- **Limits, for the whole account (an agency and its clients together):** 5 videos, 4 hours in all, 14,000 watched minutes a month; on a trial 3 videos and 3,000 minutes. Every plan but the Website plan has it. Past the minutes the video leaves the page until the 1st of the next month and the page keeps working. There is nothing to pay for more: a refusal says which limit it was, so relay it.
- **"Video hosting is not on for this workspace":** use an embed instead.

**Making a video better from its figures** (2026-12-30). For "how is my video doing?", and for editing it when you have the user's file:

1. **Read.** `get_workspace_stats { video_ids, range }`. `whatToFixFirst` comes first: when few press play, the thumbnail or the place on the page is the problem, not the edit. Then `biggestDropOffs` (from, to, share that leaves, what is `said` there), `mostRewatched` and `stillWatching`, one line per 1% of the video with its time. Under 30 plays, say it is too early and change nothing.
2. **Find the reason.** `manage_hosted_video { action: "get", captions_language: "en" }` returns the whole script with times. People leave because of what came just before, so read that too. A slow opening, a repeat, a long aside, or the offer coming too late are the usual ones.
3. **Propose, then wait for a yes.** Name the moment, the figure, the words and the change. A new file goes live at once on every page the video is on.
4. **Edit the user's own file** with what their machine has (`ffmpeg` cuts and joins). Keep the original, write a new file, and check the joins. The times above are those of the file now on granvl: if theirs has another length, match it by the words. granvl does not hand the file back, so without it give the user the list of cuts.
5. **Put it up.** `upload` with the same `video_id` replaces the file. Or test it: `upload` it as a second video and `add_to_page` each to its own version with `variant_ids`. The test is the fairer answer, because both get the same traffic; it takes one more of the account's videos.
6. **Move what is set by time** after a cut: `player.button_at`, `prompts`, and chapters or captions the user wrote. Automatic captions and chapters are made again by themselves.
7. **Read again** after 30 plays or more. After a replacement the figures are the new file's only, and `earlierFiles` has the old one's. Compare percentages, not totals, and say when the traffic changed too. One change at a time, or nobody knows which one worked.

---

## 8e. Slide decks, and a calendar that opens on the page

A deck page is a slide deck people read at their own pace, with the questions right under it. It does the job of a sales video for people who would rather read.

**Fastest start:** `create_funnel_from_template({ template_slug: "deck-booked-call" })`. One `FORM` page (`/deck`) holds the headline, the deck, the questions and the calendar; then a thank-you page for people who do not qualify and the page after a booking. Rewrite every slide for the client.

**The deck:**

- **Order on the page:** headline, deck, questions, calendar. No button between the deck and the questions.
- **20 to 50 slides, one idea each.** Slides 1 to 5 carry the whole pitch in short, because many people stop there. The first slides show how to move on; the last one says to answer the questions below.
- **Mark it up so granvl can count it:** `data-gv-deck` on the deck, `data-slide` and `data-slide-name="What people spend"` on every slide. When your own script turns the slides, keep `data-current-slide="3"` on the deck up to date. Slides are page HTML, so they fit a phone; a PDF or an embedded Google Slides or Canva deck is not counted.
- **No `data-step` on a slide.** That is for the questions, and turning a slide would count as an answer.

**The calendar in the same spot.** Put the client's inline calendar embed inside `<template data-gv-book>…</template>` beside the form, and set `embedded_widget` on the version. It works on any page with a form, not only a deck:

- A lead who qualifies (every lead, when the funnel has no rule) sees the calendar where the form was. Everyone else goes to the thank-you page as before. Delivery to the CRM does not change.
- The calendar does not load until then. A booking in it counts as usual and opens the page tagged `booked`.
- No template on the page: qualified leads go to the thank-you page tagged `qualified`, as in section 8.

**Testing it against a video.** Two versions of the same page, 50 / 50: the deck, and the video page (`get_template_html({ slug: "vsl-booked-call" })`, or the client's own). Give both the same headline promise, the same questions with the same field names, and the same `<template data-gv-book>` block, so the deck or the video is the only difference. The block's heading line takes its look from the deck page: style it to match the video page. Judge it by booked calls (`splitTests`, OPTIMIZATION.md section 1), not by who got to the end.

**Reading it.** `get_funnel_stats` returns `decks`, one per version that was read in the window: `shown` (visits), `slides[]` with `reachedPct` and `typicalSeconds`, `biggestDropAfterSlide`, and what the visits that read to the end did (`readToTheEnd`) against the ones that stopped (`stoppedEarlier`). Most people leave on slide 1 of any deck, so that drop is not counted as the biggest. Under 100 visits, say it is too early. People who finish were often more interested to begin with, so a gap between the two groups is not proof that the deck caused it. Adding or removing slides starts the figures again. The user sees the same under **Slide report** on the funnel.

---

## 9. Variant metadata — extras

### Concrete example of the five required fields

For a variant pitching homeowner insurance comparison:

```js
{
  headline: "Cut your homeowner premium 20–40% in under 2 minutes.",
  angle_hypothesis: "Targets the visitor's anxiety about overpaying — frames the existing premium as the active loss, with an embedded savings calculator as the proof point. Bypasses agent friction by promising no calls.",
  value_proposition: "Lower your homeowner premium 20–40% by switching, no agent calls, quote in under 2 minutes.",
  target_audience: "Ontario homeowners 45–65 with existing policies they renewed without shopping.",
  form_factor: "Long-form sales letter with embedded savings calculator + email gate"
}
```

### Bucket fields — still optional, still useful

The four older bucket fields are kept as an additional categorization layer (loose vocabularies, not enforced):

| Field           | Vocabulary                                                                              |
| --------------- | --------------------------------------------------------------------------------------- |
| `headline_type` | `question`, `benefit`, `curiosity`, `urgency`, `social-proof`, `pain-point`             |
| `cta_type`      | `get-started`, `learn-more`, `get-quote`, `sign-up`, `buy-now`, `book-call`, `download` |
| `angle`         | `pain-point`, `aspiration`, `urgency`, `value`, `fomo`, `authority`, `savings`          |
| `page_style`    | `minimal`, `detailed`, `video`, `testimonial-heavy`, `comparison`, `quiz`               |

Use the same vocabulary across a single user's variants — analytics group by exact string match. If you invent a new value, document it back to the user so they can keep it consistent.
