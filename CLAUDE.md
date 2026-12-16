# GFP Quiz Funnel

The symptom quiz at `quiz.goodforpets.co` (Vite + React + TS + Tailwind) for cold Meta traffic. Sue answers a short, emotionally paced quiz, gets a verdict, and buys from the live PDP buy box injected on the result page. The hero is always 5 Strain Probiotic+.

Detail (product and plan IDs, pixel, Klaviyo, Supabase tables, build history): `NOTES.md`. The README is stale (pre-buy-box; calls the Landing Hub "the AI generator"). `docs/` holds retention-hub material: read only, never edit from here.

## Key files
- `src/components/quiz/QuizFunnel.tsx`: flow, steps, `ENTRY_HOOK` ad-matched landers, `TRIED` list.
- `src/components/quiz/Result.tsx`, `src/data/buybox.ts`, `public/bb/`: result page and injected buy box.
- `src/lib/recommend.ts` (scoring, verdict), `commerce.ts` (cart POST, IDs), `tracking.ts`, `subscribe.ts`, `submissions.ts`, `donation.ts`.

## Run and deploy
`npm run dev` (workspace launch config `quiz-funnel`, port 8091); `npm run build` must be clean. Netlify auto-deploys on push; if nothing is live in ~2 min, check credits.

## Will's quiz rules
- Arc over taps: judge each step by its emotional job (tension, desire, validation, vindication, hope), not tap count. The goal question and its "you're in the right place" card stay.
- Never ask her to rank or visibly demote symptoms. Every step must earn conversion: acquisition, not data gathering.
- No mid-funnel email capture: the lander promises "No email needed to see your result".
- Ad landers open with the ad's exact hook (`?symptom=<id>`; bare URL defaults to scooting).
- Before/after labels only on real customer photos.

## Gotchas
- Cart adds are a form POST to the apex `goodforpets.co/cart/add` (www drops the cart cookie; permalinks drop `selling_plan`). The hidden `_quiz_id` property stitches orders to quiz rows.
- Prices are hard-coded in `commerce.ts` and `buybox.ts`: update both if the offer changes.
- Use `||`, never `??`, for env fallbacks.
- Verify at 390px.
