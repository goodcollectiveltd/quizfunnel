# GFP Quiz Funnel: project notes

Durable detail moved out of Claude's auto-memory (5 Oct 2026). Dated entries are snapshots; check the code before relying on a specific.

## Current flow (as of 23 Sep 2026)
Lander (ad-matched hook) → name (or one name box per dog in multi-dog mode) → symptoms → impact beat → goal → proof card (goal echo + real review/before-after) → size (per dog in multi-dog mode) → poos (4 plain-English options) → tried (filtered by symptom) → did-it-work → vindication card → analysing beat → result with the injected PDP buy box.

### Decision history
- **6 Jul 2026, mentor review:** sharper personalised explainers ("No wonder it hasn't stuck for [dog]"), symptom-matched outcome bullets, ~5s dog-named loader. Cut 15 to 10 questions.
- **7 Jul:** goal question "What would mean the most for [dog]?" (`answers.goal`, sent to Klaviyo as `hoped_outcome`). Confirmation card images: real customer before/afters only for skin and ears; paws/tummy/happy use aspirational stock with no before/after labels. The 51% mission card moved to the result page, showing the live donation total from Will's published Google Sheet (`DONATION_SOURCE_URL` in `src/lib/donation.ts`, single-cell tab; hides the figure if unreachable). Will updates the number by editing the sheet.
- **13 Jul, CVR restructure** (quiz was running 73% behind advertorials): age, diet, signs checklist and the "80% immune" card cut (fields remain in `QuizAnswers`, unasked). Will restored the goal question: **arc over taps**, informational redundancy is not emotional redundancy; she must state the desire, not read it.
- **13 Jul, no symptom ranking:** ranking and per-symptom depth steps replaced by one impact beat ("How much is it affecting you both, day to day?", `IMPACT`), or the entry symptom's sufferer-language depth question when she arrived via `?symptom=`. Sent as `impact`. Result card: "What we're tackling: all N, at one root".
- **13 Jul, goals and routing:** the goal question offers only goals matching ticked symptoms, plus "happy again". The hero is always 5 Strain Probiotic+; the old skin → Skin & Gut Duo routing is gone (the Duo commerce config still sits in `commerce.ts`).
- **Ad-matched landers (`ENTRY_HOOK`):** `quiz.goodforpets.co/?symptom=<paw-licking|itchy-skin|gunky-ears|scooting>`. Live 21 Sep: scooting ("The carpet shuffle isn't a party trick.", Elaine), paw-licking ("Still licking his paws raw?", Julie), itchy-skin ("The itch no cream could fix.", Chris), gunky-ears ("Gunky, smelly ears again?", Nicola). The bare URL defaults to scooting (`ENTRY_SYMPTOM` fallback in `QuizFunnel.tsx`); remove that fallback when traffic diversifies. Scooting proof uses the real Danny Joseph Pinner review with an initials avatar (no photo exists).
- **23 Sep, dynamic tried list:** `TRIED[].for` + `triedFor(a)`. Glands only for scooting (never paw-licking, Will's ask); ear drops and tear-stain wipes have their own vindication explainers.
- **23 Sep, multi-dog v2:** lander toggle `multiDog`; `answers.dogs: {name, size}[]` is the source of truth, `dogName` mirrors the joined string, `answers.size` the biggest. `multi_dog` + `dogs` go to Klaviyo/capture.
- **23 Sep, harsher verdict:** bands <45 "Significantly out of balance", <60 "Clearly out of balance", else "Out of balance"; `gutScore` capped at 72.
- **Held:** no mid-funnel email capture (if revisited: post-result or genuinely skippable, never a gate); no deeper per-symptom drill-downs; no scooting or tear-staining photos (none exist).

## Result page and buy box (23 Sep 2026, live)
- Injects the live PDP buy box (same as GFP-Theme and `/p/5reasons`): assets copied to `public/bb/`, markup from `buyBoxHtml({size, multiDog})` in `src/data/buybox.ts` (quiz size pre-selected, toy → small). From the product card down the page mirrors the PDP in the PDP's own tokens (Inter body, ink #131315, red #EF1612, Poppins 700): proof row (4.5★ / 20,000+ bought / Best Seller), title, 3 benefit bullets, buy box. No dose card or chips.
- `Result.tsx` intercepts the submit and routes it through `commerce.ts submitCartAdd`: a form POST to apex `https://goodforpets.co/cart/add` with `selling_plan` and `properties[_quiz_id]`. Fires AddToCart + InitiateCheckout, forwards attribution on `return_to`. Verified live: 2 Tubs £53.54 "Deliver every 90 days".
- **Crew mode (multi-dog):** size selector dropped; "Sized for your crew: …" line; every `capsPerDay` overridden to the crew total so supply days, per-day price and Loop cadence fit the household. Default bundle = smallest lasting the crew 60+ days.
- Why form POST: Shopify cart permalinks silently drop `selling_plan`; www → apex 301 drops the fresh cart cookie; `/cart/add.js` is CORS/cookie-blocked cross-domain.
- Older React buy box notes: cadence label shows the true run-rate (`deliveryLabel`), not the capped Loop plan (Will's call, don't "fix").

## IDs (in `commerce.ts` and `buybox.ts`, prices hard-coded)
- 5 Strain Probiotic+ product `15681925546328`: 1 Tub `57197308674392` (CF99045, £44.99 / sub £31.49), 2 Tubs `57197308707160` (CF99045-2, £76.49 / £53.54), 3 Tubs `57197308739928` (CF99045-3, £107.97 / £75.58).
- Probiotic Loop plans: 30d `693194850648`, 45d `693194883416`, 60d `693194916184`, 90d `693194785112` (fallback), and in `buybox.ts` also 120d `693275427160`, 180d `693275361624`, 270d `693275394392`. 30% off first order, 20% recurring.
- Skin & Gut Duo (legacy routing): variants `57127134593368` / `57127134626136` / `57127134658904`; plans 30d `691305709912`, 40d `691311903064`, 60d `691308495192`, 90d `693139767640`, 120d `691311935832`, 180d `693139800408`, 240d `692923171160`.
- UGC in `company-context/image-bank/products/ugc/` is all consented (Will, 6 Jul 2026).

## Tracking and data (activated 10 Jul 2026)
IDs are hard-coded prod defaults; env vars override. Netlify env vars weren't being set (GitHub Actions secrets only feed the orphan GitHub Pages workflow in `.github/workflows/deploy.yml`).
- **No Meta pixel** (`src/lib/tracking.ts`): No Meta pixel off Shopify (hard line 6). Landers and the quiz use PostHog only; fbclid and UTMs are forwarded on the store URL so the store's own Shopify pixel records the funnel. Never load pixel 3813384208943708 or send Meta events, browser or server side (no CAPI, no `META_CAPI_TOKEN`). Quiz events (quiz_start, quiz_step_viewed, quiz_completed and the rest) go to PostHog (and GA4 if set) only.
- **Klaviyo** (`src/lib/subscribe.ts`): site ID `USiMTH`, quiz-finishers list `TqNn3M`, single opt-in.
- **Supabase** (Landing Hub project `uzpqgeodcbfgymipefwb`): table `quiz_submissions` (RLS, service-role only); edge functions `quiz-capture` (upsert by quiz_id, email attaches on opt-in) and `shopify-order-webhook` (HMAC-verified, stitches order + email via `_quiz_id`). Views: `quiz_analytics`, `quiz_symptoms`, `quiz_daily_summary`. Backend code lives in `gfp-checkin/` (retention hub: read only from here). Funnel side: `src/lib/submissions.ts`.
- Gotchas: Netlify once held `VITE_KLAVIYO_*` as empty strings, which beat `??` and dead-code-eliminated Klaviyo from the bundle, hence `||` everywhere. Tables created via the Management API need explicit `grant all ... to service_role`.
- Meta audit (17 Jul): dataset "Good For Pets Pixel" has CAPI healthy for commerce events via the Facebook & Instagram Shopify app (data sharing at Maximum). Upper-funnel EMQ ~6 is near its ceiling for anonymous traffic.
