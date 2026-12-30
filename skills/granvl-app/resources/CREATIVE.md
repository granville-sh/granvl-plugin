# Creative

Read this before you make a set of ad creatives: static images, storyboard
videos, raw clips, or a script the advertiser films. SKILL.md ("Images and
static ad creative", "Video") has the tool flow; this file covers what goes
into a creative, how to check it, size it, name it and test it, and how to
finish a UGC video on the user's machine.

[COPYWRITING.md](./COPYWRITING.md) applies to every word on an image or in a
script, and the restricted-category rules in SKILL.md apply to what an image
shows and what a script says: a creative runs under its campaign's
`ad_category`.

---

## 1. The concept card

Write one card per concept before anything is rendered, and show the set to
the user. Render only what they approve; when they already said to go ahead
("make five and build the ads"), render without asking again. A set is 3 to
5 cards that differ in angle, hook type or format. Two cards that differ only
in wording are one concept.

```
concept:         <short name, snake_case>
angle:           <the strategy Angle>      icp: <the ICP>
hook_type:       <one value from the hook vocabulary, section 2>
awareness:       unaware | problem | solution | product
format:          <format slug> at <aspect>
headline:        "<exact on-image text, 3 to 8 words>"
supporting line: "<exact text>" (optional)
cta:             <the true commitment: Get a quote, Check eligibility, Book a call>
facts used:      <each verified fact and its source, or none>
category notes:  <the ad_category and what it rules out here>
name:            <the creative name, section 8>
```

Where the fields go: `format` → `get_creative_format`; the angle, headline,
supporting line, facts and aspect → `compose_creative_brief` (`angle`,
`headline`, `supporting_text`, `facts`, `aspect_ratio`); `name` → the
upload's file name; the Angle and ICP ids → `angle_id` / `icp_id` on the
upload.

Example, for a mortgage brokerage (`ad_category: CREDIT_LENDING`, confirmed
with the user):

```
concept:         renewal_compare_first
angle:           Compare first      icp: Homeowners whose fixed term ends within a year
hook_type:       timely_local
awareness:       problem
format:          calendar-punch at 4:5
headline:        "2027 renewals: compare before you sign"
cta:             Compare options
facts used:      none on the image
category notes:  no age, gender or ZIP targeting; no rate on the image unless
                 the user gives the rate, the APR and the terms
name:            mortgage_renewal_compare_first_timely_local_calendar_punch_4x5_v1
```

The headline talks about the market, not the reader, which keeps it clear of
Meta's personal-attributes rule. Its ad body, with a blank line between
paragraphs (a bracketed note means the claim needs a source or the user's
confirmation before it runs, or it comes out):

```
2027 renewals: compare before you sign.

Many fixed terms signed in 2022 come up for renewal next year, and the options have changed since then. [source needed]

Answer five questions and a broker walks you through what is available. Comparing does not commit you to anything. [confirm with the user]
```

---

## 2. The hook vocabulary

The hook is the headline on an image, the opening of an ad body, or the first
beat of a video. Give every concept one `hook_type`, written exactly as below:
the value goes into names and copy-line rationales.

| hook_type | What it is | Fits (awareness) | Watch for |
|---|---|---|---|
| `question_situation` | A question about a situation or the market ("What changes when a fixed term renews?") | problem | Meta: never ask about the reader's own traits ("Are you in debt?", "your bad credit"). Ask about the situation. |
| `problem_in_action` | The friction as it happens: a leak spreading, a pile of paperwork | problem | No staged damage or health scares. Show the real thing, or label an illustration. |
| `result_first` | Opens on what the customer gets (the quote, the report, the inspection), then explains | solution, product | Show the deliverable, never a promised saving, approval or outcome. |
| `contrast` | Before and after, with and without, the usual way and this one | solution | Both sides must be true; label an illustration. Meta restricts before-and-after images for health, so skip it there. |
| `number` | One verified number carries it: a fee, a deadline, a count | problem, solution | Only numbers the user gave you (`facts`). A rate needs the APR and the terms. |
| `myth_fact` | Names a common belief and corrects it | problem | The correction needs a source. |
| `timely_local` | A date, a season, a rule change or a place | any | Verify the date or rule. Name a city or region, never a ZIP code, for housing, credit, banking, debt relief and employment. |
| `proof` | A real review, count, rating or award | product | Documented and permissioned only. Never an AI face or voice as a customer. |
| `open_loop` | Starts a question the ad answers in its first lines | unaware, problem | The answer must arrive in the ad. No bait. |
| `audience_callout` | Names who it is for by situation or job ("For roofers who quote from the truck") | any | Never by age, family status, health, finances or any other personal attribute. |
| `objection_first` | Answers the reason people hold off ("A quote does not commit you") | solution, product | True only. No "guaranteed approval", no "bad credit OK". |
| `demo` | Shows the thing itself: the form, the report, the product in use | product | The real screen or the brand kit's product images, never an invented interface. |

For a video the hook is beat 1: under 12 words, and it must work with the
sound off (the caption carries it). Write three hooks for one body and make
them with `create_video_variant`, changing only the first beat (section 9).

---

## 3. Check every image before it becomes a creative

`generate_image` returns a preview of the render with its result. Look at
each one before `upload_ad_creative` or a build uses it (with your own image
model, look at your render before `upload_image`):

- Every word on it matches the text you composed, spelled right. An extra or
  garbled word means Try again, with a note naming the fix. With `text`
  (section 12) the words are exact; check the picture itself has none.
- No invented contact or identity details: phone numbers, URLs, social
  handles, emails, street addresses, licence or registration numbers. If the
  ad needs one, use the user's real one, written into the on-image text.
- No marks you were not given: other companies' logos, government seals,
  "approved" or "certified" badges, star ratings, review counts.
- The wordmark, the colours and the product match the brand kit (its logo
  and product images).
- Nobody who reads as a real customer giving a testimonial.
- No broken hands or faces, and no AI gloss (glowing edges, plastic skin,
  robots) unless the format asks for it.
- The aspect fits where it will run (section 7).
- The image makes the same claim as the copy it runs with.

Fix what fails before it reaches the bucket, then tell the user in one line
what you checked.

---

## 4. Write spoken lines the way they should be said

The voice reads each beat's `line` exactly, and the captions show it exactly.

- Put the figure in `overlay` (drawn sharp) and say it in words in `line`:
  overlay "$1,200 a year", line "That is about twelve hundred dollars a year."
- Spell out anything a voice can misread: rates ("six point four nine
  percent"), ranges ("two to three days"), times ("by nine a.m."), slashes
  ("twenty-four seven"). Phone numbers go on the end card, never in the voice.
- A rare brand or place name: listen to the finished video. If it is misread,
  a respelling would show in the captions too, so move the name instead: say
  "our team" in the line and put the name in `overlay` or the end card, with
  `update_video_beat` on that beat only.
- No quotation marks in a line. The only directions are the bracketed cues
  the voice supports ("[warmly]", "[break]"), which are never captioned.
- Rates, prices and guarantees in a script follow the ad-copy rules: the
  user's verified numbers only, with the terms the category requires.

---

## 5. Video lengths

A storyboard runs at about 150 spoken words a minute, plus a short tail per
beat, plus an end card of about 2.6 seconds. `pause` adds its own seconds.

| Length | Spoken words | Beats | Use |
|---|---|---|---|
| 15 s | about 20 to 25 | 4 | Stories, Reels and Shorts, retargeting, one idea |
| 30 s | about 55 to 60 | 6 to 8 | The default for cold prospecting |
| 45 s | about 90 to 95 | 9 to 11 | Explaining a process |
| 60 s | about 120 to 130 | 12 to 15 | Considered purchases (mortgage, solar) |

Check `estimated_seconds` on the storyboard before `render_video`, and trim
lines rather than speeding the voice up.

**Cartoon story ads (changed 2026-12-05 and 2026-12-06):** about 60 seconds, vertical 9:16
only, every scene a 5-second animated clip from its drawn frame. One made-up
person tells their own story in the first person, in this order: the hook, who
I am, the problem, what I tried, the turn, the payoff, the ask.

| Scenes | Words a scene | Length |
|---|---|---|
| 10 to 14 | about 10 to 13 (13 at most) | about 45 to 70 s with the end card |

- A 13-word line reads in about 5 seconds, the length of its clip; a longer
  line is refused naming the scene, so split it into two scenes. A line that
  still runs past its clip finishes over the scene's drawn frame.
- Describe the one character once in `characters` (age, build, face, hair,
  clothes): it goes into every scene, so every frame draws the same person.
  Never a real person, a celebrity or a character from a show, film or game,
  and never name a show, studio or model.
- Each scene's `visual` is what the frame shows; its `action` is what moves in
  the clip (a gesture, a reaction, rain falling). Nobody talks to camera: the
  narration carries the words.
- The narrator is one of six (2026-12-06), in `narrator_options`: Brian, Will
  and Adam (male), Sarah, Bella and Matilda (female). Do not ask for it while
  writing: the voice comes after the storyboard. The user plays the samples
  and picks on the drawn board (the storyboard card of `review_video_stills`),
  and the pick goes with the approval. No other voice narrates a story.
- Cost: about 45 credits a scene before the narration and render, so a
  12-scene story is about 613 credits, roughly four times a stills video of the
  same script. Show the user the written board and its split before drawing,
  then the drawn board, with the narrator pick, before any clip (SKILL.md
  "Cartoon story ads").
- Music and voice change afterwards on the same run (`render_video`
  `music_track_id` / `voice_id`): the render only, or the voice and the render.
  The narrator can still change after the video exists, to another of the six.

---

## 6. Briefing a raw clip (`generate_video`)

One shot, briefed in six short parts, in this order:

1. **Frame and device:** "vertical 9:16, handheld phone footage at chest
   height".
2. **Subject and setting:** "a roofer's gloved hands lifting a cracked
   shingle, overcast daylight".
3. **Camera:** "slight handheld sway, slow push-in, no gimbal moves, no cuts".
4. **Action** across the clip's length (Veo 3.1: 4 to 8 seconds; Seedance
   2.5: up to 30).
5. **Audio:** `audio` is on by default; describe the ambience and say "no
   voice", or pass `audio: false` when the clip will sit under a voice-over.
6. **Look and avoid:** "no on-screen text, no logos, no watermarks, no extra
   people, no distorted hands, no glow or halo, no lens flare".

`aspect_ratio` takes '16:9', '9:16', '1:1', '4:3', '3:4' or '21:9' (no 4:5).
Use `first_frame_asset_id` when the shot must start from the real product.
No real person's likeness without documented consent, nobody speaking as a
customer, and no text in the clip: captions and cards are the storyboard's
job.

---

## 7. Sizes by placement

Render a concept once for each placement it runs in, rather than letting the
platform crop it.

- **Meta feeds:** 4:5 (1080x1350) first; 1:1 (1080x1080) also works.
- **Meta Stories and Reels:** 9:16 (1080x1920). Keep text, faces and the offer
  out of roughly the top 250 px and bottom 340 px, where Meta draws the
  profile and the buttons (check Meta's current guidance when it matters).
- **Google Demand Gen image ads:** landscape 1.91:1, square 1:1, portrait 4:5
  (1080x1350) and vertical 9:16 (1080x1920, at least 600x1067); every ad
  needs at least one landscape or square image, up to 20 across the ratios,
  plus a square logo of at least 128x128.
- **Storyboard videos:** 1:1, 4:5 or 9:16 (no 16:9).
- **Cartoon story ads:** 9:16 (720x1280) only (2026-12-05).
- **UGC presenter videos:** 9:16 (1080x1920) by default; 16:9 (1280x720) when
  the user asks for a wide one (`create_ugc_video` `aspect: '16:9'`,
  2026-11-28, from new photos only).
- **UGC b-roll ads:** 9:16 (1080x1920) only, 10 seconds (`create_ugc_video`
  `recipe: 'b-roll'`, 2026-11-28).

Most library formats default to 1:1, so pass `aspect_ratio` to
`compose_creative_brief` ('1:1', '4:5', '9:16') and to `generate_image`. On
Meta, put each ratio where it fits with `create_meta_adset`
`placement_formats`: `['feeds']` for the 4:5 and 1:1 versions,
`['stories_reels']` for 9:16. Leave both `placement_formats` and
`placements` out for automatic placements.

---

## 8. Name every creative

Name each creative before it is uploaded, by the convention in SKILL.md
"Naming": `{offer}_{angle}_{hook_type}_{format}_{aspect}_v{n}`, all lowercase
with single underscores, the format slug written with underscores
(`calendar-punch` → `calendar_punch`), the aspect as `1x1`, `4x5`, `9x16`,
`16x9` or `191x1`. A one-ad-per-creative Meta ad takes the creative's file
name as its name, so the file name is the ad name. Stamp `angle_id` and
`icp_id` on the upload.

---

## 9. Test one thing at a time

- **Hook test:** the same angle, format and copy, three hook types. On Meta,
  one testing flow per angle (`create_testing_flow`, `copy_source: 'winners'`,
  the default, holds the copy constant; `ad_format: 'one_per_creative'` so
  each creative is judged on its own).
- **Format test:** the same concept and hook, three formats.
- **Video hook test:** three `create_video_variant` runs from one source,
  each changing only the first beat (`beats: [{ id: <its id, usually 'b1'>,
  line }]`), then `add_creatives_to_testing_flow` with their `creative_id`s.

**Which part of a video to change** (Meta): read `video` in
`get_creative_performance` (or on `get_spend_summary` `byAd` rows, for ads not
built from the bucket) and compare it with the account's own other videos,
never with a benchmark from the web. All rates are 0..1:

- `hookRate`: 3-second plays ÷ impressions. Did the opening stop them?
- `holdRate`: ThruPlays (to the end, or 15 seconds) ÷ 3-second plays. Did they
  stay?
- `watched.p25` / `p50` / `p75` / `p100`: the share of impressions that got
  that far. The biggest step down is where people leave.
- `impressions`, `plays`, `thruPlays`: the counts behind them. Under about
  1,000 impressions, say it is too early.

| What you see | What to change |
| --- | --- |
| Low `hookRate` | The first 3 seconds: a new hook, same body (the video hook test above) |
| Good `hookRate`, low `holdRate` | The middle: find the biggest drop in `watched` and cut or rewrite that part |
| Both good, low link CTR | The offer or the call to action |
| Good link CTR, few leads | Not the video: the landing page (`get_ad_to_lander_performance`) |

A high hook rate is not a win by itself: a video that stops people and brings
no leads still loses.

Image ads have no `video` and never dilute a campaign's rates. On an ad Meta
split by asset each video has its own `hookRate` only; `holdRate` and
`watched` are null. A video ad with no `video` has not synced since
2026-12-30, or nobody played it.

Judge on granvl's own leads, and on qualified leads where the funnel has a
rule (`get_creative_performance`, `get_ad_to_lander_performance`), not on the
platform's conversion count alone, and only once each creative has had a
fair share of the spend (the testing flow's rules, or
[OPTIMIZATION.md](./OPTIMIZATION.md)). Then `save_learning` on the landing
variant the ads sent traffic to: the hook types or formats compared in
`change_summary`, the metric and both numbers. Record losers and
inconclusive tests too. A test result is evidence for this brand and this
audience, never a promise for the next one.

---

## 10. UGC: a generated presenter, or the advertiser films it

Three ways to make UGC-style video, and the user picks:

- **A generated presenter** (`setup_video { kind: 'ugc', script, brief }`,
  SKILL.md): a made-up person talks to camera in a phone-selfie video with
  captions. Quick, no filming. The script comes first (write it with the
  user if they have none, about 30 seconds); the call makes photos (usually
  three) of a presenter you describe, the user approves one on the card, and
  the same card follows the video (one card per run: no other video call for
  it until the user asks). The person is always generated, never a real or famous
  one and never a lookalike, with no photo of a person and no voice sample
  anywhere. The presenter talks to the viewer about the offer; it never
  speaks as a customer ("I saved $400"), as an expert ("as a doctor") or as a
  named person at the business. The finished ad is marked as an AI presenter;
  at launch granvl declares it as AI-generated on TikTok and Google Demand Gen
  by default (`ai_generated`), and Meta applies its own label when it detects AI. Script
  craft: contractions, short sentences, numbers as words ("fifteen years"),
  "Honestly," as a lead-in, one clip's worth per group of sentences, the call
  to action last; the tool says the length limits.
- **A b-roll ad** (`create_ugc_video { recipe: 'b-roll', scene,
  overlay_text }`, 2026-11-28): ten seconds of ordinary phone footage of a
  place, no presenter and no speech, with one block of text on top in the
  TikTok look. The call makes three photos of the scene, the user picks one
  on the card (the one cost question), and one clip is made from it with the
  place's own sound. Use it when the message carries the ad (a "POV:" line,
  a plain fact, a question) and a person on screen would not add to it.
  See "Writing a b-roll ad" below.
- **The advertiser films it** (below): for a lead-gen brand the strongest
  UGC is often the owner, broker, agent or installer on their own phone.
  granvl writes it, they film it, granvl files and tests it. One kit per
  concept:

1. **The script, 30 to 45 seconds:**
   - Hook (0 to 3 s): a line from the hook vocabulary, straight to camera.
     Write three; they film all three.
   - Problem (3 to 10 s): the situation in customers' own words (the
     research report's customer voice).
   - How it works (10 to 25 s): what happens after the tap, in plain steps.
   - CTA (the last 5 s): the true commitment, and only what is true.
2. **Shot list:** a selfie at eye level near a window; two or three shots of
   the real work (the job site, the office, the paperwork, the quiz on a
   phone); a screen recording of the form when the lander is a quiz.
3. **Delivery notes:** the phone held vertical (9:16), a quiet room, one line
   per take, the hook read three ways, anything important kept in the middle
   of the frame (feeds can crop vertical video). Feeds play muted: ask them to
   add captions in their phone's video editor before sending the files.
4. **Required lines:** their name, and any licence or registration line their
   regulator requires. Ask the user for the exact wording; never guess it.
5. **Upload:** `start_creative_upload` → PUT the file → `finish_creative_upload`
   with a conventional `filename` (one file per hook, e.g.
   `mortgage_renewal_compare_first_question_situation_ugc_9x16_v1.mp4`),
   `angle_id`, `icp_id`, and `testing_flow_id` to file it into the hook test
   (its ad sets use automatic placements). In an ad set you build yourself,
   `placement_formats: ['stories_reels']` keeps 9:16 files in Stories and
   Reels.

Never script anyone to pose as a customer, and never write results they
cannot document. A spokesperson says "we" and "our clients". A testimonial is
a real customer's own words, used with their permission.

### A presenter script from buyers' own words

When the brand has a research report (`list_research_documents`, `get_research_document`), don't start from a blank page. Draft three scripts from its customer quotes and let the user pick:

1. **One worry per script.** Take three different worries, each backed by a real quote. No quote behind it, no script on it.
2. **Open on the worry in the buyer's words,** turned to face the viewer: "Putting off life insurance because you don't want a medical?" Use their words for the worry, never the quote read out as the presenter's own story.
3. **Then what happens:** what the offer does about that worry, in one or two plain steps, then the call to action. About 60 to 90 words.
4. **The presenter is not a customer.** No "I was putting it off too", no "then I found this". It says "you" and "they". The rule above about never speaking as a customer or an expert has no exception for a real quote.
5. **List every claim under each script** ("some policies skip the medical", "a licensed broker calls you", "takes two minutes") and ask the user to confirm each one before `setup_video`. Drop a claim they can't back up.

Show each one as: the buyer's quote with its link, the script, the claims to confirm. Three scripts on three worries is also a fair hook test (section 9).

### Writing a b-roll ad

You write the `scene` from the offer; you write `overlay_text` with the user.

**The scene** reads like one ordinary moment someone filmed and left in
their camera roll:

- `what`: what the phone films, as a phrase ("looking along a quiet
  residential street of single-family houses on an overcast morning, the
  phone held at chest height pointing ahead"). One place, one moment.
- `details`: four to eight plain, specific things in view ("bins at the end
  of a driveway", "a mug of coffee with steam rising"). No brand names, no
  words on signs or screens, no logos, no licence plates: they are refused.
- `people`: incidental at most, small, seen from behind or from the side,
  their faces not clear ("A few people are small in the distance, seen from
  behind, their faces not clear."), or "There are no people in view." Never
  anyone looking at, facing or talking to the camera, and never a selfie,
  a portrait or a close-up: the footage is generated, and a face would read
  as a real person.
- `country`: where the market is (the United States by default), so the
  houses, cars and street furniture match.
- `light`: one sentence; flat overcast light reads as most real.
- `top`: what fills the plain top third of the frame (sky, a plain wall):
  the text sits over the upper middle, so keep that part empty.
- `camera`: how the phone is held ("handheld and almost still, with the
  small natural sway of a hand, drifting very slowly to the left."). It does
  not pan to a new view or follow anyone.
- `motion`: what moves in the ten seconds, small and continuous (steam,
  leaves, a car passing, a person walking away). No new subject taking over
  the frame.
- `sounds`: the place's own sounds, three to five. No speech, no music.

**`style: 'timelapse'`** is a phone propped up and left recording, about an
hour played in ten seconds, slightly jittery. It was tested on someone
working at a desk, seen from behind ("you run the business and the
marketing" angles), and its fixed wording speaks of a person, a desk and a
screen: use it for that kind of scene only, with `camera` "completely
fixed, as the phone is leaning on a shelf: no movement at all."

**`style: 'propped'`** (2026-12-05) is a phone propped up and left
recording at normal, real-time speed: no time-lapse, no slow motion, the
camera completely fixed. It was tested on someone working at a desk in a
bright, minimal room, seen side-on from a phone on the floor against the
far wall, and its fixed wording also speaks of a person, a desk and
screens: use it for that kind of scene only, with `camera` "completely
fixed, as the phone is leaning against the wall: no movement at all."
Everything else is `handheld` (the default).

**The text** (`overlay_text`, up to 220 characters) is the ad: one idea in
plain words, the way people post it ("POV: your roof is 15+ years old and
you have no idea what a new one costs. Get a free estimate before winter
does it for you."). It is set 24 characters a line, white with a black
outline, for the whole video, so 6 to 9 short lines is the sweet spot. Or
write it as a list, one item per line ("wake up", "coffee", "launch the
ads", "leads come in", "repeat"): when every line is up to 24 characters,
the lines are kept exactly as written (blank lines dropped, 12 lines at
most, a longer list is refused); if any line is longer, the whole text is
wrapped as plain words. No emoji, no word longer than a line (a long URL),
and never a first-person result or testimonial ("I saved $400"): the
footage is generated.

**Sound:** the clip carries the place's own sound only. Tell the user that
on TikTok a trending sound is added in TikTok when they post it (granvl
never adds music to it). The finished ad is generated footage: at launch
granvl declares it as AI-generated on TikTok and Google Demand Gen by default
(`ai_generated`), and Meta applies its own label when it detects AI.

The scene and the text are fixed once saved: for a change, make a new
b-roll video. New photos of the same scene: `approve_video_stills
{ approve: false }`, then `render_video`.

---

## 11. Finish a UGC video on the user's machine

Only with a shell and files (Claude Code, Cowork, Codex); a chat-only host
cannot edit files, so offer the product's options. Try those first:
`render_video { run_id, redo_clip: n }` remakes one clip, `caption_preset`
changes the captions, and a wording change is a new `create_ugc_video` run
(every clip charged again). Edit locally for the rest: a pause or stray word
at the start or end, a pause between lines, a shorter cut, or parts of two
runs joined (same presenter and caption style).

- **The file:** `output_url` (from `poll_video_render` or `list_video_runs`)
  is the finished mp4, 1080x1920 at 30 fps with the captions burned in;
  download it into the working folder. The raw clips and word timings are
  not available, so there is no version without captions: find the pauses
  with `silencedetect` (below) and by looking at the frames.
- **The tool:** the video tool already installed, usually `ffmpeg`. Never
  install software without asking; with none, offer the product's options.
  Examples, times adjusted to the video:

```bash
ffmpeg -i ad.mp4 -af silencedetect=noise=-35dB:d=0.3 -f null -   # pauses (raise noise if the background is loud)
ffmpeg -i ad.mp4 -ss 0.4 -to 14.2 -c:v libx264 -crf 18 -pix_fmt yuv420p -r 30 \
  -c:a aac -b:a 192k -movflags +faststart ad_trim.mp4             # keep 0.4 s to 14.2 s, frame-accurate
ffmpeg -i a.mp4 -i b.mp4 -filter_complex "[0:v][0:a][1:v][1:a]concat=n=2:v=1:a=1[v][a]" \
  -map "[v]" -map "[a]" -c:v libx264 -crf 18 -pix_fmt yuv420p -r 30 \
  -c:a aac -b:a 192k -movflags +faststart ad_joined.mp4           # join two parts of the same size
```

- **Keep:** 9:16 at 1080x1920 (a wide video, 16:9 at 1280x720). Another size
  only by scaling the whole frame down and padding (4:5:
  `-vf "scale=-2:1350,pad=1080:1350:(ow-iw)/2:0"`), never stretched and never
  cropped into the face; for a wide video the user wants, make one with
  `create_ugc_video` `aspect: '16:9'` rather than padding a vertical one. Cut on a pause: a cut
  mid-phrase cuts a burned-in caption, so trim the ends or cut where one
  clip jumps to the next. Never splice words into a sentence the presenter
  did not say; no new claims, testimonials or expert poses.
- **Then:** `ffprobe` the result (duration, 1080x1920) and tell the user what
  was cut. Upload it (`start_creative_upload` → PUT → `finish_creative_upload`,
  an mp4 up to 250 MB) under a new name (section 8, the next `_v{n}`) so the
  original stays. The upload is a new creative, so it is not declared as
  AI-generated by default: pass `ai_generated: true` when launching it on
  TikTok or Google Demand Gen (Meta applies its own label when it detects AI).

---

## 12. Editable ad text (`generate_image` `text`)

For an ad with a headline, an offer line or a button, pass the words in `text`
instead of writing them into the brief. The picture is made without words and
the words go on top as real text: spelling is exact, and a new price or
headline later costs no credits.

```
generate_image({
  brief: "<the picture only: subject, setting, light, style>",
  aspect_ratio: "4:5",
  text: {
    headlines: ["New driveway in one day", "Fixed by Friday"],   # one to five
    offer: "From $2,900",
    button: "Get a quote",
    sizes: ["4:5", "1:1"]
  }
})
```

- `finished_ads` lists one image per headline and size (`creative_id`, `url`),
  already in the Creative library: use the `creative_id` in a build, with no
  `upload_ad_creative`. `picture_url` is the picture without words.
- To change the words later, send `text: { image_id: "<asset_id>", ... }` and
  no `brief`. Fields you leave out stay; `remove: ["offer"]` takes a line off.
  It adds new finished ads and leaves the earlier ones, so an ad that is
  running does not change.
- `image_id` also takes an image the user uploaded or made before. If that
  picture has words drawn into it already, the new words sit on top of them:
  make a new picture instead.
- Limits: headline 120 characters, offer 160, button 40. Shorter reads better.
- Latin letters, numbers and common signs only: emoji and other alphabets are
  refused before anything is made. For those, write the words into the brief.
- Everything in the editor can be done from here. `layouts` takes one entry per
  ad size: `{ size: "1:1", button: { shift_x: 0.1, top: 0.8, scale: 1.2 },
  crop: { x: 0.5, y: 0 } }`. `top` is the block's top edge (0 to 1 of the
  height), `shift_x` moves it left or right of its own place (share of the
  width), `scale` is 0.5 to 2, `crop` picks the part of the picture that shows.
  `reset: ["1:1"]` goes back to the automatic places.
- The automatic places are good: leave `layouts` out unless something is in the
  way or the user asks. Results list `blocks` (left, top, width, height as
  shares). To put a block's left edge at 0.1, add `0.1 - blocks.<name>.left` to
  its current `shift_x`. On 9:16 keep words between 0.14 and 0.65: the
  platform's own buttons cover the rest.
- Positioning takes a few tries: send `draft: true` until it looks right. It
  saves and returns a picture per size, and adds nothing to the library. Then
  call once without `draft`. `{ image_id, draft: true }` alone reads what is
  there now: do that first when the user may have edited it.
- `only_headlines: [2]` makes finished ads of the second headline only.
- `image_id` also takes the `creative_id` of a finished ad made this way.
- `edit_text_url` opens the same text in the granvl editor, for a user who wants
  to do it by hand or download the files.
- A picture made for 1:1 is cropped for 9:16. When the user needs stories, ask
  for a 9:16 or 4:5 picture and look at every size.
- If `text_error` comes back, the picture is made and paid for: send the words
  again with `image_id`, do not make the picture again.
- Write the words into the brief, without `text`, when they are part of the
  picture: a notes app, a text message, a handwritten sign.
- Section 3 still applies: look at each finished ad (words on a face, a crop
  that cuts the product).
