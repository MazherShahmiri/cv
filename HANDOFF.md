# Kairos Website — Session Handoff

Written 2026-12-14. The user (Mazher/Mazz) is switching Claude accounts and will
paste this to a brand-new Claude Code session with zero memory of any of this.
Read this whole document before touching anything. It is intentionally long —
don't skip sections.

---

## 1. What this project is

A real, production marketing website for **Kairos**, a retention-marketing
agency the user is starting. Kairos does Klaviyo-based email/SMS (and some
WhatsApp) retention marketing for DTC/e-commerce brands — cohort analysis,
flow builds, campaign calendars, deliverability work. This is **not a demo or
a CV site** — it's the user's actual live business website, already
registered and deployed.

- **Live domain:** `kairosretention.com` (bought on Namecheap, DNS/nameservers
  now on Cloudflare)
- **Hosting:** Cloudflare Pages, auto-deploying from the git branch below
- **Repo:** `MazherShahmiri/cv` on GitHub
- **Working branch:** `claude/website-design-overhaul-2tsccb` (this is the
  branch Cloudflare Pages deploys from — NOT `main`. `main` is still the old
  stale initial-commit state and should generally be left alone unless the
  user explicitly asks to merge.)
- **Working directory in the sandbox:** `/home/user/cv`
- **Tech stack:** 100% static HTML/CSS/vanilla JS. No build step, no
  framework, no package.json. Fonts are self-hosted woff2 files (Archivo,
  Archivo Black, IBM Plex Mono — already downloaded into `fonts/`, do not
  re-fetch from Google Fonts). Everything (charts, dashboard mockups, icons)
  is hand-built inline SVG/CSS, not images or stock assets.
- **Budget constraint that has shaped every decision:** the user wants free
  or near-free tools only. This is why Cloudflare Pages (free), Cloudflare
  Email Routing (free forwarding), Calendly free tier, and Web3Forms free
  tier were chosen over paid alternatives. Keep defaulting to free options
  unless the user explicitly says they're open to paying for something.

### ⚠️ README.md in the repo is STALE — do not trust it

There's a `README.md` in the repo root describing the site as a generic
"plug and play" template with `★ SWAP` placeholders, 8 case studies, no
Calendly embed yet, etc. **This was written very early in the project and
has not been updated since.** Nearly everything it describes as "still to
swap" has actually already been done (domain is live, Calendly is embedded,
there are 9 case studies not 8, email is live, etc.). Don't follow its
instructions or report its claims to the user as current state — this
HANDOFF.md document is the source of truth, not README.md. (Optionally: the
next session could rewrite README.md to match reality, but that's not
urgent and wasn't asked for.)

---

## 2. How we got here (chronological history, so you understand *why* things are the way they are)

1. **False start (reverted):** Very early in an earlier, unrelated
  conversation, I (the previous Claude) built an unrelated personal CV
  "jaw-dropping website" without being asked to. The user objected strongly
  ("I didn't tell you to") and said to delete everything. I reset the
  branch back to the original commit and confirmed nothing was lost. This
  is irrelevant history now except as context for why the user is sometimes
  terse/sharp when correcting direction — they've been burned by
  over-eager unrequested changes before. **Lesson: don't build/ship things
  the user hasn't asked for. Confirm before large changes.**

2. **Pivot to Kairos:** The user then asked for a real production site for
  their retention-marketing agency. Requirements given over many turns:
  - Dark theme, orange/black, matching a "K" logo with a diagonal stripe
    motif (115° stripes — baked into the CSS as a recurring visual motif)
  - Non-boxy, "jaw-dropping" design with scroll-triggered motion
  - Multi-page: Home, Case Studies (hub + individual pages), About, Book
  - Case studies must be **realistic but fully anonymized** (no real brand
    names) across 9 verticals: supplements, pet care, apparel, jewelry,
    beauty, coffee, home & candles, activewear, baby & mom
  - **SMS must be woven into flows/campaigns, not a separate program** — the
    user was explicit: "Doesn't need to have the sms separate just cover it
    in the flow and campaigns"
  - **No pricing/billing language anywhere on the site** (no $/mo
    retainers, no package tiers — the whole point is a free-audit-first
    funnel)
  - Full SEO: meta tags, OG tags, JSON-LD (Organization + FAQPage schemas),
    sitemap.xml, robots.txt
  - Fast performance: no frameworks, self-hosted fonts

3. **Domain, hosting, email (all done, all live):**
  - Domain `kairosretention.com` bought via Namecheap
  - Nameservers moved to Cloudflare; site deployed on Cloudflare Pages from
    the `claude/website-design-overhaul-2tsccb` branch
  - **Cloudflare Email Routing** set up to forward `info@kairosretention.com`
    → the user's personal Gmail. Hit a real snag: old Namecheap email-
    forwarding MX records (`eforward1-5.registrar-servers.com`) plus an old
    SPF TXT record were left over from before the nameserver switch and
    blocked Cloudflare from adding its own MX records ("Existing
    non-Cloudflare MX records conflict with Email Routing"). Fixed by
    deleting those 5 old MX records + the old SPF TXT record from the DNS
    zone, then re-clicking "Lock" in Email Routing settings. **This is
    fully working now** — `info@kairosretention.com` is a real, working
    forwarding alias.
  - **Important limitation understood and accepted:** `info@` is a
    *forwarding alias*, not a real mailbox with its own Google account. It
    can *receive* mail fine, but nothing can *send as* that address for
    free. This matters a lot for the Calendly issue below.

4. **Calendly booking (done, but with a known limitation — see Section 4):**
  - Free Calendly account, connected to the user's personal Google account
  - Real link: `https://calendly.com/mazharshahmiri-bhip/30min`
  - Embedded inline on `book.html` with theme params matching the site's
    dark/orange palette (`background_color=171310&text_color=f5efe7&primary_color=f1662d&hide_gdpr_banner=1`)
  - **Tried and abandoned:** changing the Calendly account's login email to
    `info@kairosretention.com`. Got a "no account found" error. This is
    because Google OAuth login requires a *real* Google account with an
    actual mailbox — a free forwarding alias isn't a real Google account and
    can't be used to log into anything. Pursuing this further would require
    paid Google Workspace (~$6-7/mo for a real `info@kairosretention.com`
    Gmail mailbox). We explicitly decided NOT to pursue that given the
    budget constraint, and instead planned the free workaround: renaming the
    Calendly **display name** from "Mazhar Shahmiri" to "Kairos" (this
    doesn't change the underlying email address, just how the name reads on
    invites — see Section 4, this was *agreed to* in the most recent
    exchange but **not yet verified as done** — it's a change the user makes
    in their own Calendly account settings, I cannot do it for them from
    here).

5. **Contact form:** Web3Forms (free tier, just needs a free access key)
  wired into `book.html` as a fallback form alongside the Calendly widget.
  **The `access_key` hidden input still has the literal placeholder value
  `YOUR-WEB3FORMS-KEY`** — the user has never provided a real key. Until a
  real key is pasted in, `js/main.js` detects the placeholder and shows a
  polite "form isn't connected yet, email us instead" message rather than
  silently failing (see `js/main.js` around line 123).

6. **Founder photo / About page:**
  - User generated AI photos with Nano Banana/Gemini and asked me for
    prompts along the way. Final chosen photo had a Nano Banana/Gemini
    watermark (small sparkle/star) in one corner.
  - I removed it with Python PIL: cropped a clean patch of similar
    texture/lighting from elsewhere in the image, pasted it over the
    watermark with a feathered elliptical Gaussian-blur alpha mask so the
    blend is invisible. Final image lives at `assets/mazz.jpg`.
  - **Mobile rendering bug (fixed):** the `<img>` had an explicit HTML
    `height="900"` attribute, which blocked the CSS `aspect-ratio: 4/5`
    rule on `.portrait img` from computing a scaled height — so on mobile
    the photo rendered at full native 900px tall, looking stretched/cropped
    wrong. Fixed by adding `height: auto;` to the `.portrait img` CSS rule
    in `css/style.css`. Verified via Playwright: image box went from
    `{width: 348, height: 900}` (broken) to `{width: 348, height: 435}`
    (correct 4:5 ratio).
  - **Caching gotcha:** even after deploying the CSS fix, the user's phone
    kept showing the old broken layout because the browser had cached
    `style.css`. Fixed by adding a `?v=2` cache-busting query string to
    every `<link rel="stylesheet" href="css/style.css?v=2">` reference
    across **all 13 HTML pages**. **If you ever change `css/style.css`
    again and need users' browsers to pick it up immediately, bump this to
    `?v=3` (and so on) across all pages** — there's no other cache-busting
    mechanism in place.
  - Founder bio copy was iterated a few times for length/tone; current copy
    in `about.html` is simplified prose, no em dashes (see Section 7).

7. **Brand/tool icons saga (resolved — text-only, no icons):**
  - Originally added generic hand-drawn icons for the "stack we operate"
    marquee (Klaviyo, Shopify, WooCommerce, Lifetimely, Triple Whale,
    Recharge, Gorgias, Claude AI, Okendo — originally also Meta Ads).
  - User twice said the logos were wrong/fake-looking.
  - I researched **Simple Icons** (a real open-source, permissively-licensed
    brand-logo SVG library) to see what was legitimately available. Only
    **3 of 9** tools (Shopify, WooCommerce, Anthropic/Claude) actually had
    real icons in that library.
  - Decision: mixing 3 real logos + 6 fake ones would look worse and more
    dishonest than no icons at all, so **all logos were reverted to plain
    text wordmarks** (the `.mk` CSS class — just styled `<span>` text, no
    icon markup at all). This is the current, final, accepted state — don't
    re-add icons unless the user explicitly asks again, and if they do,
    push back gently on mixing real + fake logos.
  - **Meta Ads was removed entirely** from the stack list per user request
    ("remove meta ads") — it's not in the current marquee list.
  - Current stack marquee list (in `index.html`, `.marquee-track`): Klaviyo,
    Shopify, WooCommerce, Lifetimely, Triple Whale, Recharge, Gorgias,
    Claude AI, Okendo. Same list (as chips) appears on `about.html`.

8. **LinkedIn / social links:** Real company LinkedIn URL wired in:
  `https://www.linkedin.com/company/kairos-media-tech/`. **No Instagram or
  X/Twitter links** — those accounts don't exist yet, so those social slots
  were deliberately left out rather than linking to placeholder `#` hrefs.
  This appears in every page footer and in the JSON-LD `sameAs` array on
  `index.html`.

9. **Ninth case study added (Baby & Mom):** User asked for a 9th vertical,
  loosely inspired by itzyritzy.com but **fully genericized — no real brand
  or product names used anywhere**. Two distinct angles baked into that
  case study specifically: (a) stage-based lifecycle flows, because a
  baby's needs change every few months (newborn → sitting up → crawling →
  toddler) and most brands blast the same generic content regardless of
  age, and (b) gift-giver vs. parent segmentation, since a large chunk of
  "customers" on baby/registry brands are actually grandparents/aunts/
  friends buying off a shared registry, not the parent — and brands usually
  treat them identically, which wastes the relationship. User also asked
  that **all case study copy stay very simple/plain-language** so a
  business owner gets an instant "aha, this is what I was missing" feeling
  just skimming it — this plain-language bar applies across all 9 case
  studies, not just baby & mom.

10. **The big "Problem" framing rewrite (just completed this session, now
  live):** User gave very specific, exact feedback across several messages
  about how "The problem" section of each case study should read:
  - First: expand it from one clipped sentence to a fuller 2-3 sentence
    scene-setter (done for all 9).
  - Then: **"the problem faced would be the problem with which the brand
    came to us"** — i.e. it should read like the specific, quantified
    complaint the brand brought to Kairos when they first reached out
    (example the user gave: *"We have good repeat buyers for the 2nd
    purchase but then 90% of customer churn for the third purchase and
    ghost the brand"*).
  - **Critical correction (verbatim from the user), easy to get wrong if you
    re-edit these pages later: "Wait the problem you'll say not like 'we
    have bad 2nd time purchase' you'll say 'they had bad 2nd time
    purchase'"** — meaning the problem paragraph must be **third-person
    narrative** ("They had X, but Y% did Z") describing what the client was
    facing, **NOT a first-person quote** framed as something the brand
    literally said to us (don't write "Here's what the brand told us: 'We
    have...'"). This distinction matters and the user corrected it
    explicitly once already — don't regress on it.
  - All 9 case studies now follow this exact pattern. Example (supplements):
    *"They had a strong second purchase rate; customers happily bought
    again without any push. But nearly 60% cancelled the moment their
    third shipment came due and ghosted the brand for good, and nobody on
    the team could explain why."*

11. **Em dash removal (just completed this session, now live):** User said:
  **"there are alot of long dashes I don't like them remove them all"** —
  meaning every em dash (—, U+2014) anywhere on the site. I did a full
  sweep and **rephrased sentences naturally** rather than just deleting the
  character or doing a dumb find-replace. Verified with
  `grep -rl "—" --include="*.html" --include="*.css" --include="*.js" ...`
  returning **zero matches** across the whole repo before committing. **If
  you write any new copy for this site, do not use em dashes** — use
  commas, colons, middle dots (·, already used as a visual separator
  throughout e.g. "Email · SMS · Retention"), or just split into two
  sentences. En dashes in numeric ranges (e.g. "60–90 day window",
  "$50k – $150k / mo") were left alone — the user's complaint was
  specifically about long dashes used as sentence-separators, not numeric
  ranges, and this reading has not been contradicted.

12. **This session's Calendly investigation (in progress — see Section 4
  for full detail and exact next steps):** User reported via a screenshot
  that the calendar invite email, when someone books a call, shows as
  coming from `mazharpriv@gmail.com` (their personal Gmail) under the name
  "Mazhar Shahmiri", not anything professional. Also separately reported
  that the Calendly widget's own built-in booking flow (pick a time → type
  name/email → click its own "Book" button) **completes a full booking by
  itself**, completely bypassing the separate Web3Forms qualifying-questions
  form sitting right below it on `book.html` — so anyone can book a call
  without ever answering Store URL / Monthly revenue / biggest retention
  headache, making that second form pointless in practice.

---

## 3. Current file-by-file state (as of the last commit, `73deb82`)

All of these are **committed and pushed** to
`origin/claude/website-design-overhaul-2tsccb`. Working tree is clean.

```
/home/user/cv/
├── README.md              ← STALE, see warning in Section 1
├── index.html              Home page
├── case-studies.html       Case studies hub (grid of 9 cards)
├── about.html               About / founder page
├── book.html                 Booking page (Calendly + Web3Forms form + FAQ)
├── case-studies/
│   ├── supplements.html     \
│   ├── pets.html             \
│   ├── apparel.html           \  All 9 fully rewritten this/last session:
│   ├── jewelry.html            >  third-person quantified "Problem" framing,
│   ├── beauty.html            /   zero em dashes, consistent dash-row naming
│   ├── coffee.html           /    (middle dots · not em dashes), consistent
│   ├── home.html             /    cite punctuation ("Role, brand" not
│   ├── activewear.html      /     "Role — brand").
│   └── baby.html            /
├── css/style.css             Single stylesheet, design tokens at top
├── js/main.js                Scroll reveals, counters, Calendly-aware form logic
├── fonts/*.woff2              Self-hosted Archivo/Archivo Black/IBM Plex Mono
├── assets/
│   ├── kairos-wordmark.png    Logo wordmark (used in header/footer)
│   ├── kairos-mark.png         Logo mark (used as og:image)
│   ├── favicon.png
│   └── mazz.jpg                 Founder photo, watermark-removed, used in about.html
├── sitemap.xml                All 13 pages listed, final domain, correct
└── robots.txt                 Points to sitemap, Allow: /
```

### Design tokens (css/style.css, top of file)
```
--bg: #0B0A09        (near-black background)
--bg-2: #100E0C
--surface: #171310
--surface-2: #1F1A15
--text: #F5EFE7
--muted: #A89D8F
--orange: #F1662D    (primary brand orange — matches the Calendly embed's primary_color param)
--ember: #FF8A50
--deep: #C2410C
--good: #4CC38A
```
Visual motif: 115° diagonal stripes (`.stripes` class, used in page heroes),
echoing the diagonal stripe in the Kairos "K" logo mark.

### Key reusable CSS component classes (useful if adding more case studies or pages)
- `.case`, `.case-grid`, `.case-copy`, `.case-stats`, `.cstat` — case study
  layout (Problem/Gap/Fixes/Result structure, stat counters)
- `.dash`, `.dash-top`, `.dash-metrics`, `.dm`, `.dash-rows`, `.drow`, `.rbar`
  — the fake "Klaviyo dashboard" mockup panels used in every case study
- `.chart-card`, `.panel-title`, inline SVG with classes `sv-grid`, `sv-bar`,
  `sv-line`, `sv-line-soft`, `sv-draw`, `sv-pop`, `sv-label`, `sv-value` —
  the hand-drawn animated charts (bars/lines reveal on scroll via
  `sv-draw`/`sv-pop` classes toggled by JS)
- `.mk` — stack marquee text wordmarks (no icons, see Section 2.7)
- `.chip` — small pill labels (category tags, "Email"/"SMS" tags, etc.)
- `.reveal`, `.reveal-d1` … `.reveal-d3` — scroll-triggered fade/slide-in
  animation classes, driven by an IntersectionObserver in `js/main.js`.
  Respects `prefers-reduced-motion`.

### js/main.js — what's in it
- IntersectionObserver-driven `.reveal` animations
- Animated number counters (`[data-count]` attributes, used in KPI strip and
  case study stat blocks)
- Mobile nav toggle
- Footer year auto-fill (`#year` spans)
- Booking form submit handler (lines ~117-148): checks if
  `access_key` is still the literal placeholder `YOUR-WEB3FORMS-KEY`; if so,
  shows a "form isn't connected yet, email us instead" message and does
  **not** attempt to POST. Once a real key is pasted into `book.html`, this
  check naturally stops triggering and the real Web3Forms POST flow runs
  (success → "Got it, we'll reply within one business day."; failure →
  "Something went wrong, email us at info@kairosretention.com").

---

## 4. ⚠️ ACTIVE / UNFINISHED WORK — read this carefully, this is where you pick up

This is the thread that was **mid-conversation** when the user decided to
switch accounts. Nothing below has been implemented in code yet — it's all
agreed-upon plan, waiting on the user to do two things in their own Calendly
account before I make the matching code change.

### Issue A: Calendar invite shows personal Gmail, not a professional address

**Root cause (already explained to the user, they understand it):** Calendly
is connected to the user's personal Google account. The actual calendar
invite `.ics` email is generated by *Google Calendar's* invite system tied
to that connected account, not by Calendly's own mailer — so it will always
show the connected Google account's real address as the organizer. This
can't be changed for free. A true fix would require paid Google Workspace
(~$6-7/mo) to make `info@kairosretention.com` a real mailbox/Google account,
which the user has not opted into (and we already explicitly decided months
ago, in an earlier part of this project, not to pursue this exact same idea
for the same cost reason).

**Agreed free workaround (user said yes to this, via AskUserQuestion, in the
very last exchange before this handoff):** Rename the Calendly profile's
display name from "Mazhar Shahmiri" to **"Kairos"**. This makes invites read
as "Kairos <mazharpriv@gmail.com>" instead of "Mazhar Shahmiri
<mazharpriv@gmail.com>" — more professional-looking even though the address
itself is unchanged.

**This is a change the user makes themselves in their Calendly account
settings — I cannot do it from the code/repo.** Exact instructions I already
gave them (repeat these if they haven't done it yet, or confirm with them
that it's done):
1. Go to calendly.com → profile icon (top right) → Account / Edit Profile
2. Change the **Name** field from "Mazhar Shahmiri" to "Kairos" (or
   "Mazz · Kairos" if they want their own name to still show too)
3. Save

**Next step for you:** Ask the user whether they've done this yet. There is
nothing in the codebase to change for this part — it's purely a Calendly
account setting. If they say it's done, there's nothing further to do here
unless the user wants to revisit the idea of paid Google Workspace later.

### Issue B: Two disconnected forms on book.html — Calendly's own widget lets people book without ever answering the qualifying questions

**What's happening (confirmed with the user, this is the real reading of
their report):** `book.html` currently has, stacked on top of each other
inside `.booking-panel`:
1. The **Calendly inline widget** (`<div class="calendly-inline-widget">`)
   — this has its OWN built-in flow: pick a date/time → Calendly asks for
   Name + Email → click Calendly's own "Schedule Event" button → booking is
   instantly confirmed. This happens **entirely inside the Calendly iframe**
   and is totally independent of anything else on the page.
2. A **separate custom HTML form** (`#audit-form`, POSTs to Web3Forms) below
   it, asking for Name, Work email, Store URL, Monthly revenue (dropdown),
   and "biggest retention headache" (textarea), with its own "Request my
   audit" submit button.

The user tested this themselves: they picked a date in the Calendly widget,
typed name/email into *Calendly's own* fields, clicked book, and the meeting
was confirmed — **without ever touching the second form**. So in practice,
nobody is forced to answer Store URL / Monthly revenue / retention headache
before booking a call, which defeats the purpose of collecting that
qualifying info before the audit.

**Agreed plan (I proposed this, user hasn't explicitly re-confirmed the
exact wording yet, but the direction is clear from their own description of
the problem — confirm with them before implementing if you want to be
extra careful, but this is very likely correct):**

**Part 1 — Calendly-side change (user does this themselves, not code):**
Add the qualifying questions as **native Calendly booking questions** so
they're asked as part of the SAME flow someone uses to actually book,
instead of being a separate, skippable form. Instructions I already gave
the user:
1. Go to the event type ("30min") → Edit → **Booking questions** (may be
   labeled "Invitee Questions" depending on Calendly's current UI)
2. Add, as required questions:
   - "Store URL" — short text, required
   - "Monthly revenue" — dropdown with options: Under $50k/mo, $50k–$150k/mo,
     $150k–$500k/mo, $500k+/mo — required
   - "What's your biggest retention headache?" — long text, optional
3. Save

**Part 2 — code change on book.html (this is what YOU should do once the
user confirms Part 1 is done, or if they ask you to just go ahead now):**
Simplify the existing `#audit-form` so it's no longer a confusing duplicate
of what Calendly now asks. Turn it into a lightweight fallback/alternative
contact option for people who aren't ready to book a call yet — e.g. just
Name, Email, and a short message, with copy like "Not ready to book a call?
Email us instead" — rather than a full second copy of the qualifying
questions. Remove the now-redundant Store URL / Monthly revenue fields from
the on-site form specifically (they'll live in Calendly's own booking
questions instead). Keep the Web3Forms POST wiring as-is (it already
degrades gracefully if the key is still a placeholder — see Section 2.5 /
3 `js/main.js` notes). Don't forget to keep this change em-dash-free and in
the established tone/voice.

**What I told the user, verbatim, right before this handoff was requested:**
*"Once that's done, I'll simplify book.html so the custom form isn't a
confusing duplicate anymore, I'll turn it into a lightweight 'prefer not to
book yet? email us instead' fallback (just name, email, message) rather
than a second copy of the same qualifying questions. Want me to make that
code change now, or wait until you've set up the Calendly questions first
so we can confirm the flow together?"*

**So: the very next thing to do in this conversation is find out from the
user (a) whether they've renamed the Calendly display name, (b) whether
they've added the Calendly booking questions, and (c) whether they want the
`book.html` form simplification done now regardless, or only after
confirming the Calendly side. Do not assume — ask.**

---

## 5. Other outstanding/unfinished items (not currently being discussed, but still open)

- **Web3Forms access key is still a placeholder** (`YOUR-WEB3FORMS-KEY` in
  `book.html` line ~116). The user needs to sign up free at
  web3forms.com, get an access key, and give it to you to paste in. Until
  then the form shows a graceful "not connected yet, email us" fallback
  (see Section 3, js/main.js notes) rather than silently failing — this is
  intentional and working as designed, just not the final state.
- **README.md is stale** (see Section 1 warning) — not urgent, but worth
  fixing or deleting at some point so it doesn't mislead a future session
  or a human contributor.
- No other known bugs or pending requests as of this handoff. The site is
  fully deployed and live at kairosretention.com; every visible page element
  the user has asked about has been addressed except the two Calendly
  items in Section 4.

---

## 6. Workflow / environment notes for whoever picks this up

- **This runs as a Claude Code cloud session.** The container is ephemeral —
  anything not committed and pushed to git is gone if the container
  recycles. Always commit + push real work; don't leave things sitting as
  uncommitted changes, and don't assume local files outside the repo
  persist.
- **Git identity / attribution:** commits in this project so far end with
  `Co-Authored-By: Claude <noreply@anthropic.com>`-style trailers matching
  whatever the active session's attribution convention is at the time —
  just follow whatever attribution instruction your own system prompt gives
  you (it changes per-model/session and isn't something to hardcode from
  this doc).
- **Branch discipline:** only commit/push to
  `claude/website-design-overhaul-2tsccb`. Don't push to `main` or create
  new branches unless the user explicitly asks. This is the branch
  Cloudflare Pages auto-deploys from, so anything pushed here goes live on
  kairosretention.com automatically within a short delay.
- **No destructive git operations** without explicit confirmation (no
  force-push, no reset --hard, no history rewriting) — standard caution,
  nothing special here beyond the usual rules.
- **Testing changes locally:** there's no build step. You can just open the
  HTML files directly or run a throwaway local server (e.g.
  `python3 -m http.server` from the repo root) to preview. Playwright
  (Chromium) has been used in earlier sessions for visual verification and
  is available in this sandbox at `/opt/pw-browsers/chromium` if you need
  to screenshot/verify a layout change — but check it's still installed
  before assuming so, environments can vary.
- **HTML validity check trick used last session:** a quick Python
  `html.parser`-based tag-balance checker was used to sanity-check that
  targeted string edits didn't break markup structure across all 13 HTML
  files before committing — worth reusing if you make a lot of small
  surgical edits again (safer and faster than a full Playwright screenshot
  pass for pure text changes).
- **The user's communication style:** very direct, sometimes terse or with
  typos/autocorrect artifacts (e.g. "wich", "byose" for "whole website",
  "I am attacking" for "I am attaching"). Don't be afraid to ask a
  clarifying question (via AskUserQuestion or just in chat) when a message
  is genuinely ambiguous rather than guessing and doing the wrong thing —
  this has worked well in this project. The user responds well to being
  told plainly what's technically possible vs. not (e.g. the Google
  Workspace / Calendly OAuth limitation) rather than being given false hope
  or a workaround that quietly doesn't fully solve the problem.
- **Tone/voice already established for site copy:** plain, direct,
  confident, no corporate fluff, no em dashes, numbers-forward, short
  paragraphs. Match this if writing any new copy.

---

## 7. Quick-reference: things NOT to regress on

These have each been explicitly corrected by the user at least once — don't
accidentally undo them in future edits:

1. **No em dashes anywhere on the site** (HTML, CSS comments, JS user-facing
   strings). Middle dots (·), colons, or commas instead.
2. **"The problem" sections must be third-person narrative** ("They had X,
   but Y%..."), never a first-person quote framed as something the brand
   said to us.
3. **No pricing/billing language anywhere** on the public site.
4. **SMS is woven into flows/campaigns copy, not a standalone "SMS program"
   section** separate from email.
5. **No fake/mismatched brand logos** — text wordmarks only for the stack
   marquee, no Meta Ads in the list.
6. **No Instagram/X social links** — those accounts don't exist, don't add
   placeholder `#` links for them.
7. **Case study copy stays plain-language / simple**, not jargon-heavy —
   the "aha, this is what I was missing" bar the user set.
8. **All case study brand details are anonymized/generic** — no real client
   or product names, ever, even when a case study was loosely "inspired by"
   a real company the user mentioned privately (e.g. baby & mom / ItzyRitzy).

---

*End of handoff. If anything in this document conflicts with what you
observe directly in the repo, trust the repo (run `git log`, `git status`,
`git diff`, and re-read the actual files) — this document was accurate as
of commit `73deb82` on branch `claude/website-design-overhaul-2tsccb`, but
code is ground truth, not prose.*
