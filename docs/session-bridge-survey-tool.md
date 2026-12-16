# Session Bridge — Post-Purchase Survey: Typeform vs custom quiz

Handoff for a new session. Goal: **decide whether GFP's post-purchase survey stays on Typeform or is built custom.** Will thinks he can build something far more customisable himself and wants that pressure-tested honestly.

## Where the survey sits
- We built a **7-email post-purchase flow** in Klaviyo (first-order only; timings day 35 / 65 / 95; founder "Will" voice). Copy: `company-context/_archive/retention/email/post-purchase-flow-handoff.md` and the sharpened v2 in `Downloads/GFP Post-Purchase Flow v2.pdf`.
- **Email 4 (day 35)** has a 3-button tap: **A real difference / Some change / Not yet**.
- Each button **opens the survey** (the tapped answer passed in as a hidden field / prefilled Q1), AND the **click is the segmentation signal**: Klaviyo conditional-splits on which button was clicked → review ask / keep-going nudge / "not yet" save (Email 7).

## The survey has TWO jobs — keep them separate
1. **Segmentation** = handled by the **button click in Klaviyo**, NOT by the survey tool. **The survey-tool choice does not affect segmentation.** (This is the key thing that changed the calculus.)
2. **Research data** = the survey's real job: capture **why people buy** + satisfaction. Will calls this "the most important source of data we have on customers."

## Where this session landed (the recommendation Will wants to challenge)
Claude recommended **Typeform**, because:
- Segmentation is decoupled (Klaviyo handles it off the click), so the survey needs **no deep integration**.
- Typeform is better at *research* surveys with **zero build**: easy question editing, logic, built-in analytics, exports.
- A custom quiz on the quiz-funnel architecture is a **real build, not a cheap reuse** — that repo is a PRE-purchase acquisition funnel, a different animal.
- Middle path offered: keep Typeform but **pipe responses into Supabase via a webhook** to own the data and join it to orders/LTV. Best of both, modest effort.

## What Will wants to explore in the new session
He believes he can build a **far more customisable** quiz himself. Open questions:
1. What would a custom quiz genuinely give that Typeform can't? (deeper branching/logic, full branding, in-site embedding, owned+joinable data, adaptive questions based on their purchase/symptoms)
2. What's the **real** build + maintenance cost, honestly?
3. Given **segmentation is already solved**, is the extra customisation worth the build?
4. Is there a hybrid that gets 90% of the benefit for 10% of the effort (Typeform + Supabase webhook now, custom later)?

## Files to read
- `GFP-Quiz-Funnel/` — the existing quiz app (Vite + React + Tailwind, **no backend yet**, Klaviyo client-side). This IS the "quiz funnel architecture" Will means.
- `GFP-Quiz-Funnel/docs/post-purchase-checkin-build-plan.md` — a full custom-survey build plan (written earlier this session).
- `GFP-Quiz-Funnel/docs/checkin-backend-framework.md` — backend + isolation spec for a custom survey.
- Existing Typeform survey id `rgtzAGoN` — a 24-Q, 6-min market-research survey; NOT built for post-purchase outcomes (no "did it work?" question). Good for research, not segmentation.
- Memory: `post-purchase-flow.md` (goals, timings, gift = any free NON-probiotic supplement @ day 95, first-order-only).

## Facts the new session needs
- Subscription platform = **Loop**. Supabase is available (org uses it on other projects).
- Segmentation (happy / some / not-yet) is done by **Klaviyo tracking the E4 button click** — no survey integration required for it.
- Gift = free non-probiotic supplement (Omega/Joint/Multivit/Calming, ~£32.99) at day 95 for a before/after.

## Guardrails
- Will already pushed back on over-engineering once this session ("this is too much"). **Don't over-build; match effort to payoff.**
- Don't drag segmentation back into the debate — it's solved.
- **Recommend, don't just enable.** Be honest about build + maintenance cost, and about what customisation actually buys in ROI terms.
