---
name: site-from-socials
description: Build a polished, deployable small-business website from the business's social media links alone, then publish it to GitHub Pages. Use when Bill gives social/listing URLs (Instagram, Facebook, Yelp, Grubhub, Google profile) for a client business and wants a sellable website. Triggers on "build a site for", "make a website for this business", or a list of social URLs with a website request.
---

# Site From Socials

Build a client-ready website for a small business using ONLY data verifiably found on the business's own pages. Target quality: looks like an agency built it. Target price point: ~$1000 deliverable. Output: static site folder + live GitHub Pages link.

## Iron rules (never break these)

1. **Make nothing up.** Every fact on the site (hours, phone, address, menu items, prices, service names, taglines) must trace to one of the provided links. If a fact can't be confirmed, leave it off the site. If two sources conflict, prefer the business's own recent promo graphics over bio text, use the majority answer, and FLAG the conflict to Bill in the final summary and README.
2. **Only their images.** Use only photos the business posted on its own accounts, at the highest resolution served. Download them locally into `images/` — never hotlink Instagram/Facebook CDN URLs (they expire and the site will break). If no usable photos exist, build a fully typographic site with the brand palette. Never use stock photos, never generate images.
3. **High quality images only.** View every candidate image before using it (Read tool renders images). Reject: blurry shots, low resolution (<800px), text-heavy promo flyers, holiday/seasonal graphics, memes. Prefer: food/product close-ups, interior shots, brand signage, anything that shows what the business actually looks like.
4. **Human language.** Site copy reads like the owner wrote it. Build copy from the business's own captions and phrases where possible. No marketing slop: never "elevate", "indulge in excellence", "crafted to perfection", "experience the difference". Short sentences. Concrete nouns.
5. **No tacky gradients.** Flat colors from the brand palette. The only acceptable gradient is a subtle dark scrim over a hero photo for text legibility.
6. **Skeleton loaders** on every image-bearing component (shimmer placeholder, `animation` on a neutral block, swapped out on `load` event). Site must never show layout jank or broken-image icons while photos load.
7. **No icons, no emoji, no pill chips (Bill's hard rule).** Three things to never do:
   - **No emoji anywhere** — not as bullets, not as decoration, not as fake icons. No `&#128205;` pins, `&#128222;` phones, `&#128336;` clocks, `&#10004;` checks, food emoji, hearts. Not even in the ticker/marquee.
   - **No icons at all** — no icon fonts, no inline SVG glyphs, no unicode dingbats standing in for icons. Format with text alone.
   - **No rounded "icon-like" text boxes** — no pill/badge chips (`border-radius:999px` on a small label with a background, the HFSAA-badge look). This applies to decorative labels: location tags, feature badges, certification chips, category pills.
   How to replace them and still look designed: use a short uppercase letter-spaced **text label** (e.g. `ADDRESS`, `PHONE`, `HOURS` in the brand accent color) in a fixed-width column beside the value, instead of an icon. For inline lists/marquees, separate items with a typographic middot (`\00B7` via CSS `::after`, or `&middot;`), not hearts or emoji. For "badges" (Organic Coffee · Handcrafted Crepes), render them as plain accent-colored text separated by middots — no background, no border, no radius.
   What's still allowed: genuinely interactive **buttons** (Order Online, menu tabs) may be rounded — they're controls, not decorative chips. Rectangular cards with a flat background or a left-border accent are fine (a card is not a pill). When unsure whether something is a "chip," ask: is it a non-interactive label with a pill background? If yes, make it plain text.

## Process (follow in order)

### Phase 1 — Harvest data from the provided links

Social platforms block plain fetches. Known working paths, in order of preference per platform:

- **Instagram (best data source):**
  - Profile + bio + latest 12 posts: `curl -s "https://i.instagram.com/api/v1/users/web_profile_info/?username=HANDLE" -H "x-ig-app-id: 936619743392459" -A "<desktop Chrome UA>"`
  - More posts + carousel children at max resolution: get user id from the profile JSON, then `https://i.instagram.com/api/v1/feed/user/<ID>/?count=50` (same headers); paginate with `&max_id=<next_max_id>` 3-4 pages. Image URL = largest candidate in `image_versions2.candidates`. Skip `media_type==2` (video).
  - Bio usually holds: locations, hours, phone. Captions hold: taglines, signature products, brand voice. Promo flyer images hold: addresses, phones, event info (read them with the Read tool — they are data sources even when rejected as site images).
- **Grubhub / delivery platforms (menu goldmine):** the restaurant page is a JS shell. Use the API: `POST https://api-gtm.grubhub.com/auth` with body `{"brand":"GRUBHUB","client_id":"beta_UmWlpstzQSFmocLy3h1UieYcVST","scope":"anonymous"}` to get a bearer token, then `GET https://api-gtm.grubhub.com/restaurants/<ID>?hideChoiceCategories=true&version=4&orderType=standard&hideUnavailableMenuItems=true` with `Authorization: Bearer <token>`. Items with `price.amount == 0` use `minimum_price_variation` → display as "from $X.XX". WARNING: platform hours are delivery-window hours, not real business hours — never use them. Logo often at `restaurant.logo` / `media_image` — download it.
- **Toast (`*.toast.site`, `toasttab.com/local/order/...`):** behind a Cloudflare bot wall ("Just a moment..."). curl 403s, WebFetch 403s, and **headless Chrome cannot clear the JS challenge either** — it hangs in the interstitial loop until the time budget expires (confirmed on the Afghani Box run: every headless attempt produced 0 bytes or a blank/challenge frame). Do NOT burn many cycles here. Try one quick curl, then give up on automated scraping. Get the menu from the owner, or list dish names (from IG + the DoorDash/Yelp listing) WITHOUT prices and link out to the live Toast page with a prominent "See full menu & order" CTA. Only print prices you verified on the business's own channel (e.g. a price stated in their own IG post).
- **DoorDash / Uber Eats / Grubhub-as-third-party:** also Cloudflare-walled to curl; even when readable, **their prices are marked up 15-25% over dine-in and must NEVER be printed as the cafe's price.** Use them only to confirm the item lineup (names), not for pricing. (Grubhub's own first-party API above is the exception — those are real prices.)
- **Yelp:** 403s everything (mobile, desktop, curl with UA). Try once with a browser UA; if blocked, move on. Still link to the Yelp page in the footer.
- **Zabihah / niche directories:** often rate-limit (429) or Cloudflare. One try, then move on; use only as confirmation.
- **Facebook:** login-walled. Try one curl for og: meta tags; if nothing, move on.
- **Google Business Profile:** WebSearch the business name + city; only use facts that match what the socials already say (confirmation, not new claims). Hours often come only from here — if so, FLAG that the hours are unverified-on-their-own-channel and need owner confirmation.

Reality check from real runs: Instagram's private API (above) is almost always the workhorse — it reliably yields bio (address/phone/hours), captions (taglines, voice, item names, sometimes prices), and photos. Assume the menu/ordering platform will be Cloudflare-blocked and plan to fill the menu from IG captions + listing names, with prices either owner-supplied or verified-from-IG only. A restaurant site with dish names + descriptions + an Order CTA but no main prices is an acceptable, honest deliverable — flag the price gap to Bill as the one thing to close before selling.

Cross-check every fact across sources before it goes on the site. Record conflicts.

**Video-heavy accounts:** many small businesses post mostly Reels. The feed API returns a cover frame per video (largest `image_versions2.candidates`, even for `media_type==2`). These covers are usable site images IF clean. Caption-overlay frames (text burned into the image) are common — treat heavy-text covers as data sources (read the price/address off them) but keep them out of hero/cards; a couple of light-overlay food covers are fine in the gallery. Cover frames cap around 640-720px wide, so they look soft on big screens — note this to Bill and offer to swap in owner-supplied hi-res later.

### Phase 2 — Aesthetic research

1. Identify the industry and the business's own brand signals first: logo colors, interior photos, flyer typography, recurring phrases. The business's existing look wins every tie.
2. WebSearch for 2-3 professional websites of LARGER companies in the same industry (e.g., for a cafe: well-known regional cafe chains). WebFetch one or two to study structure only: section order, nav patterns, how they present menu/services, footer contents.
3. Borrow structure and polish from the big-company site. Borrow color, type, and personality from the client's own brand. Never copy text or images from the inspiration site.
4. Derive the palette from the logo + photos: 1 brand color, 1 accent, 1 cream/neutral background, 1 dark ink. Pick 2 Google Fonts that match the brand's existing typography (e.g., a display/script for headings if their flyers use one, a clean sans for body).

### Phase 3 — Curate images

1. Download all candidate photos to a temp dir at max resolution.
2. View each one with the Read tool. Keep 8-12 winners per the quality rules above.
3. Copy winners into the project `images/` folder with descriptive names (`hero.jpg`, `latte-interior.jpg`). Download the official logo.
4. Pick the hero: the single image that best shows the business's vibe. Prefer environment/product shots; avoid faces as the hero unless Bill asks (clients often request no identifiable people front and center).

### Phase 4 — Build

Single `index.html` with embedded CSS/JS, plus `images/`. No build step, no frameworks, no dependencies beyond Google Fonts. Structure for a typical local business:

1. Fixed nav (transparent over hero → solid on scroll) with logo, anchor links, primary CTA (order/book/call)
2. Full-height hero: best photo, subtle dark scrim, business name, real tagline from their own captions, 2 CTAs. **Use a real `<img>` element for the hero photo, not a CSS `background-image`.** CSS background images intermittently fail to paint in headless captures (and sometimes on real mobile), giving a blank dark hero; an `<img>` with `object-fit:cover` renders reliably and plugs into the same skeleton/lazy system. Put the scrim in an `::after` with a higher `z-index` than the img.
3. About section: 2-photo collage + copy assembled from their captions
4. Favorites/services cards (3-4) with real items, real photos; prices only if verified
5. Full menu/services list — tabbed or accordion if large; dotted price leaders; render from a JS data object (or plain HTML) so it's easy to update. If main prices couldn't be verified (common — see Toast note in Phase 1), list dish names + descriptions, show a small "live prices on our ordering page" note, and a big Order CTA. Never pad with marked-up third-party prices.
6. Gallery grid linking to full-size images + "Follow us" CTA
7. Visit/contact: one card per location with address, hours, phone (tel: link), Get Directions (Google Maps query URL), order/booking links. An embedded Google map (`https://www.google.com/maps?q=<address>&output=embed` in an `<iframe loading="lazy">`) is a nice touch — but see the headless gotcha in Phase 5 (the map iframe stops headless Chrome from ever going idle).
8. Footer: logo, social links (every URL Bill provided), copyright line

Technical bar:
- Responsive: test 1280px and 390px. Hamburger nav on mobile.
- Skeleton loaders on all images; `loading="lazy"` below the fold.
- Real alt text describing each photo's content.
- `<title>` + meta description with business name, offering, city.
- Smooth scroll, IntersectionObserver reveal animations (subtle), hover states.
- No console errors, no broken links, no placeholder text anywhere.

Legal/compliance checklist (all required):
- Copyright footer: `© <year> <Business Name>. All rights reserved.`
- All photos belong to the business (true by Iron Rule 2 — state it in README).
- Alt text on every image, semantic headings, label on every interactive control (accessibility).
- `rel="noopener"` on all external links.
- No analytics/cookies by default → no cookie banner needed. If a contact form or tracker is added later, add a privacy policy page at the same time.
- Don't fabricate legal pages (privacy policy, terms) for data the site doesn't collect.

Backend note: GitHub Pages serves static files only. Default build is static (correct for a brochure site at this price point). If the client needs forms, ordering, or analytics, say so in the summary and propose the follow-up (e.g., the backend-analytics-tracker skill or a serverless form endpoint) rather than silently bolting on a backend that Pages can't run.

### Phase 5 — Verify (do not skip)

1. Serve locally: `python3 -m http.server <port>` from the project folder.
2. Screenshot with headless Chrome: `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --user-data-dir=/tmp/cpX --window-size=1280,H --virtual-time-budget=9000 --screenshot=... --hide-scrollbars <url>`
   - GOTCHA — profile lock: every concurrent Chrome needs its OWN `--user-data-dir` (e.g. `/tmp/cp1`, `/tmp/cp2`). Two headless Chromes sharing the default profile → the second silently produces 0 bytes. One Chrome at a time per profile dir.
   - GOTCHA — don't pkill mid-capture: `pkill -f "Google Chrome.*headless"` kills ALL your in-flight captures (they exit 144). Only kill when truly stuck, and don't start the next capture until the previous finished. The exit-144s you'll see afterward are your own cleanup, not failures.
   - GOTCHA — `min-height:100vh` heroes explode in tall full-page captures and `#anchor` URLs don't scroll in headless. Make a temp `_test.html` with the hero height pinned (`sed 's/min-height:100vh/min-height:760px/'`), capture one tall full-page shot, split into crops with PIL, and view every crop. Run the PIL split as a SEPARATE step after confirming the PNG is fully written (chaining it in the same backgrounded command can split a half-written file).
   - GOTCHA — embedded Google Maps iframe: it keeps the page network from ever idling, so a `--virtual-time-budget` capture of a page WITH the map can hang past the budget. Capture the map section early/separately, or accept that the final full-page shot may need a manual kill; verify the map section from a shorter targeted shot. The map renders fine in real browsers.
   - `timeout`/`gtimeout` aren't on macOS by default — don't prefix Chrome with `timeout` (exit 127). Use `--virtual-time-budget` and `run_in_background`.
   - Foreground `sleep` is blocked by the harness. Wait for a file with a backgrounded `until [ -s file ]; do sleep 2; done`, or just wait for the background-task completion notification.
   - Capture mobile at 390px wide too.
3. View every screenshot. Check: all sections render, fonts loaded, menu data populated, images loaded (skeletons resolved), hero photo actually visible (not a blank dark block — the CSS-bg failure mode), nothing overlapping or clipped.
4. Fix and re-capture until clean. Delete temp files (`_test.html`, `/tmp/cp*`) and kill the server.
5. Pre-deployment check. `deploy-checklist` targets CI/DB-migration/feature-flag releases, so for a static brochure site verify manually instead (and say so): `grep -niE 'TODO|FIXME|lorem|placeholder|example.com'` returns nothing; every external `target="_blank"` link has `rel="noopener"` (same-origin image lightbox links are exempt); every `<img>` has `alt`; phone/address strings match the source data (`grep -c`); README documents data sources and flagged conflicts. **Enforce Iron Rule 7:** `grep -oP '&#1[0-9]{4,};'` finds emoji codepoints (must be none); check no `border-radius:999px` sits on a non-interactive label with a background (decorative pill — convert to text); confirm no icon fonts/SVG-glyph icons crept in.

### Phase 6 — Deploy to GitHub

1. Check auth: `gh auth status`. If not logged in, have Bill run `! gh auth login` (web flow; surface the one-time code from the background output file for him).
2. `git init`, commit all, `gh repo create <business-name-site> --public --source=. --push`.
3. Enable Pages: `gh api -X POST repos/<user>/<repo>/pages -f "source[branch]=main" -f "source[path]=/"`.
4. Poll the Pages URL with curl until HTTP 200 (404s for the first 1-2 minutes are normal).
5. Remind Bill: public repo is required for free Pages; client handoff should eventually move to a custom domain.

### Final summary to Bill (always include)

- Live URL + repo URL
- What data came from which source
- Every conflict or uncertainty found (e.g., two different phone numbers) with what the site currently uses
- What was intentionally left off because it couldn't be verified
- Suggested next steps for the client handoff (custom domain, owner fact-check list)

Also write a `README.md` in the repo covering: how to deploy/edit, data sources, the verify-with-owner list, and the image provenance note.

## Quality bar reference

Two reference builds, both deployed to Bill's GitHub Pages (account `m5rvkhmhrj-sudo`):

- **Sugar Milk Cafe** (June 2026, `~/sugar-milk-cafe-website/`, https://m5rvkhmhrj-sudo.github.io/sugar-milk-cafe/) — the easy case: Instagram API harvest, Grubhub first-party API menu (147 real prices), flyers read as data but rejected as images, brand palette from logo + interior photos, tabbed menu, headless-Chrome verified, flagged a phone-number conflict. Light/airy aesthetic.
- **Afghani Box** (June 2026, `~/afghani-box-website/`, https://m5rvkhmhrj-sudo.github.io/afghani-box/) — the hard case, and the reason for the Phase 1/5 gotchas above: menu was on Toast behind Cloudflare (unscrapable even by headless Chrome), account was almost all Reels (used video cover frames, some with text overlay), only 2 prices verifiable from their own IG. Result: an honest menu with dish names + descriptions + Order CTA, full prices flagged as the one thing for Bill to close with the owner. Bold dark crimson aesthetic pulled from a black/red logo, `<img>`-based hero, embedded map, skeleton loaders. Proof that a clean, sellable site can come out of a Cloudflare-walled menu + a video-only feed.

Match these. Skeleton loaders and `<img>`-based hero are now baseline (Sugar Milk predates the skeleton requirement).
