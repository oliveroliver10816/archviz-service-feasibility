# ArchViz Service — feasibility (archviz-service)

**What it is:** A one-page verdict sheet answering Bob's question of 2026-07-27: *can we build an
engine on our server, make animated architectural graphics, and sell them to architects who resell to
their clients?* Triggered by an X post (TechByNagma, 2026-07-26) hyping **Pascal Editor**.

**Status:** **DELIVERED — decision pending with Bob. NOTHING BUILT, NOTHING SPENT ($0).**
Verdict = **CONDITIONAL GO**: the service is real, the *engine* is the wrong thing to build, and the
*buyer* should probably not be architects. Gated behind a $25 / 10-day demand test that has NOT run.

## Live assets
- **Live:** https://oliveroliver10816.github.io/archviz-service-feasibility/ — verified HTTP 200.
- **Repo:** `oliveroliver10816/archviz-service-feasibility` (PUBLIC, required for Pages). Collaborators
  SilentAurora245 + mary3862jon added. Account is CLEAN — no `oliveroliver10816.github.io` user-page
  repo, so no CNAME inheritance.
- Build dir: `/root/workspace/archviz-service` — `index.html` + `robots.txt` only.
- `noindex,nofollow` meta + `robots.txt` Disallow all.

## The findings (all sourced, source list is on the page)
- **The X post is bait.** Pascal Editor is real (MIT, 18,081★, 2,479 forks, created 2025-10-16, active)
  but the 99s video shows **white clay massing geometry only** — no materials, lighting, photorealism
  or render output. **It has no rendering engine**, so it is not the thing you'd sell.
  The post's "firms pay $50K+ per seat" is **off by ~15×**: Revit lists $2,915/yr, AEC Collection
  $3,375–3,795/yr.
- **The price ladder collapsed.** Stills: studio $2,000–8,000, freelance $300–1,200, India
  ₹8,000–15,000/view, **AI platforms from $0.04** ($29/mo unlimited). Motion is the only line item
  still holding value: **$1,500–12,000 per finished minute, $50–200/sec.**
- **The exact product already exists and is commoditised.** Reel-E: render→cinematic clip in 2 min,
  **$9–15/video, 18,000+ users, 30+ countries**, explicitly lists architects. Also Rendore, VisioMake,
  MeltFlex. Building "the engine" = shipping the 5th copy of a $9 product.
- **⚠ "Our BEAST server" does not exist.** This box: **6 vCPU / 14 GB RAM / NO GPU**, hangs ~daily,
  mid-migration. The dual-GPU rig (RTX PRO 6000 + 5090) is still at buy-checklist stage — **not
  ordered**. Renting beats capex: Seedance 2.0 = $0.76 per 5s 720p ($0.15/sec), so a 30s reel ≈ $4.50
  in compute.
- **Architects are the weakest buyer in the chain.** 19,000+ US firms but **74% under 10 staff**, 28%
  sole practitioners; **small-firm billings fell by half 2015–2023** while large firms gained 40% share;
  **AIA ABI June 2026 = billings still weak.**
- **The moat is the human check, not the model.** AI video invents geometry (documented: stairs to
  nowhere, windows sliding over columns), so it is stuck at mood-board work. Sellable promise =
  *"your approved render, moved, nothing invented, checked by a human."*

## Decisions recorded on the page
Four routes, CAD-layer colour-coded:
1. **RED — generic AI reel tool for architects → DO NOT BUILD** (Reel-E at $9, 18k users).
2. **AMBER — direct-to-small-firm animation service → WEAK** (this is literally what Bob described).
3. **GREEN — white-label animation overflow for archviz studios → BEST FIT.** They already have paying
   clients + deadlines, complex animation takes them 7–14 days, target list is hundreds not 19,000, and
   it preserves Bob's "they resell it" model one rung up the chain. **Hypothesis, not proven.**
4. **CYAN — competition / planning-approval packages → PREMIUM but LUMPY.**

## Next step (the only one)
**The 10-day test, ~$25, no hardware.** 6 spec clips from published renders → 1 proof page → send 40
archviz studios + 40 small firms their OWN render animated → count replies, split by buyer type.
**Gate: 6+ replies or 2+ price questions → build a thin intake pipeline (still renting compute).
0–1 replies → drop it, and do not let it return as a hardware purchase.**
Not started. Needs Bob's go.

## Open questions for Bob
- Run the test, or drop the idea outright?
- If we run it: studios-first (green) confirmed, or does he insist on architects (amber)?
- Which video model for the spec clips — the Veo/Flow accounts (free-ish) or a paid API key
  (BytePlus account does not exist yet)?
