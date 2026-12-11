# Monthly visibility + prediction-grading report — 2026-12

**Date:** 2026-12-01 · **First report** (no prior `tasks/reports/*-visibility.md` exists — this run establishes the baseline for future deltas). Sources: `tasks/designs/2026-08-24-strategic-plan.md`, `conversion/corroboration-targets.md`, `tasks/progress.md`, `tasks/decisions.md`, live repo state, Ahrefs API, WebSearch.

## 1. Live checks

**Blocked:** this session's cloud environment has an empty network allowlist (`limited` access, `allowed_hosts: []`). `resonanceseo.com`, `siegemedia.com`, and `firstpagesage.com` all fail to resolve (curl: `CONNECT tunnel failed, 403`). I proposed adding the three hosts via `update_environment`; the call was refused because no one is present to approve it on an automated run. **Action needed from the owner:** either add `resonanceseo.com`, `www.siegemedia.com`, `firstpagesage.com` to this environment's allowed hosts in Settings, or run this routine with "Run now" and approve the prompt when it appears. Until then, this report cannot directly load the homepage, `/sitemap.xml`, or the two roundup pages — it substitutes repo-state inspection, Ahrefs API data, and WebSearch.

- **Homepage / sitemap fetch:** not possible this cycle (network-blocked). Local repo's `sitemap.xml` currently lists **11 `<loc>` entries** (home + case-studies index + 3 case studies + 2 services + about + contact + privacy/terms, per file read).
- **Ahrefs baseline (resonanceseo.com, 2026-12-01):** Domain Rating **0.0** (ahrefs_rank ~224.3M), organic keywords **0**, organic traffic **0**. Unchanged from the 2026-08-24 baseline (DR 0.0, 0 keywords, rank ~170.8M) — rank number drifting down is Ahrefs' index growing, not the site losing ground.
- **GSC access:** still unavailable to this session — no Ahrefs project is configured for resonanceseo.com (only Creative Market/Fontspring/Fontsquirrel projects exist), and the GSC MCP path used in August isn't present here either. Indexing counts and impressions remain a data gap.

## 2. Visibility table (WebSearch only — ChatGPT/Perplexity/Gemini prompt-testing is NOT possible from this session; that remains the owner's manual step, as the corroboration board's measurement section specifies)

| Query / target | resonanceseo.com or Aleksey Batrachenko appears? | Notes |
|---|---|---|
| "best enterprise SEO consultant" | **No** | Results surface Eli Schwartz, Aleyda Solis, and agency roundups (Siege, Zyppy, Animalz). |
| "enterprise GEO consultant" | **No** | Results surface First Page Sage, Genevate, Omniscient Digital, iPullRank, Siege Media. |
| "Aleksey Batrachenko SEO" | **Partial** | Only his self-published Twine profile (twine.net/abatrachenko) surfaces — no independent/third-party coverage found. |
| "resonanceseo.com" / "Resonance SEO" + name | **No** | Same Twine profile only; no page from resonanceseo.com itself appeared in results. |
| `site:resonanceseo.com` | **No results** | Weak signal — WebSearch itself flagged that `site:` is not reliably honored by its index, so this is not treated as confirmed non-indexing. |
| Siege Media "24 Best Enterprise SEO Consultants" | **Not found in search snippets** | Full page unreachable (network-blocked); narrowed searches for "Batrachenko" against the URL surfaced no match. Treat as unconfirmed, not a verified absence. |
| First Page Sage enterprise rankings | **Not found in search snippets** | Page itself covers agencies (not individual consultants) per the snippet retrieved; page unreachable directly. Unconfirmed. |

**Bottom line:** no evidence this month that resonanceseo.com or Aleksey Batrachenko appears in any of the target queries or roundups. Consistent with the August baseline's "near-zero organic visibility" thesis — nothing has moved.

## 3. Prediction grades (`tasks/designs/2026-08-24-strategic-plan.md` §5)

| Prediction | Horizon | Grade | Evidence |
|---|---|---|---|
| Dead CSS purge → ~1,620 lines, zero visual diff | Immediate (Aug 24) | **HIT** (already graded live 2026-08-25) | `tasks/progress.md`; current `styles.css` is 1,921 lines, which is legitimate P1/P2 feature growth after the purge, not a regression — still well under the 4,000-line flag. |
| WebP for dekamarkt/KPN logos; no perf change | Immediate | **HIT (adjusted)** | Progress notes record WebP re-encodes were *larger* than the existing PNGs, so PNGs were correctly kept — the "no perf regression" half of the prediction held; the literal WebP conversion didn't ship, for a documented reason. |
| `verify-site` playwright path fixed | Immediate | **HIT** | Per progress.md, made machine-portable in P0. |
| Delete `test-page/`, −830KB, no live impact | Immediate | **HIT** (already graded live 2026-08-25) | Progress.md: live-verified `/test-page/` 404s. |
| GSC restored within 7 days, sitemap submitted | 7 days | **HIT** (already graded 2026-08-25) | Progress.md: "property back online, sitemap submitted for the first time ever." |
| FAQPage JSON-LD rich-result eligible within 2 weeks of GSC restore | ~2026-09-08 | **UNGRADEABLE** | Schema itself shipped and was live-verified serving; rich-result *eligibility* requires GSC URL Inspection, which this session cannot reach (no Ahrefs project, no GSC tool). Data gap, not invented. |
| BP 58 → ≥95 after pausing LinkedIn Insight in GTM | Next Lighthouse run | **UNGRADEABLE** | GTM container `GTM-W5Z6KJ8D` is still wired into `index.html` unchanged; whether Insight is paused is a GTM-console setting invisible from code, and live Lighthouse is network-blocked this cycle. Last known BP: 58 (2026-08-25). |
| Manual Calendly click-verify | Immediate | **UNGRADEABLE** | No owner confirmation on file. |
| Booked-call rate ≥2× within 60 days of GSA/GA data existing | ~2026-10-24 (past) | **UNGRADEABLE** | No GA4/analytics access this session. |
| Email capture ≥1% of visitors within 60 days | ~2026-10-24 (past) | **UNGRADEABLE** | Same — no analytics access. |
| Site ranks for own-name + ≥5 non-brand keyword impressions within 90 days of indexing | ~2026-11-23 (past) | **MISS** | True GSC impressions are a data gap, but Ahrefs' independent crawl shows **0 organic keywords** ranking at all (including brand name) as of today — strong corroborating evidence against the prediction. |
| All new pages indexed within 30 days of GSC submission | ~2026-09-24 (past) | **UNGRADEABLE** | No GSC access; the `site:` WebSearch check returned nothing, but that signal is explicitly unreliable (noted above) and isn't used to grade this. |
| `/security` vendor-readiness page ships | (part of P2 scope) | **MISS** | No `/security` page exists on the live IA; `SECURITY.md` at repo root is a generic repo-security doc, not the planned marketing page. Progress.md already flagged this as deferred pending owner facts — still open. |
| GEO framework produced → swapped to primary capture → ≥2× capture rate within 60 days of swap | Swap hasn't happened | **NOT DUE** | `conversion/geo-readiness-framework-draft.md` (full draft v1, 2026-08-25) exists but is still marked "DRAFT for owner edit" — the CTA swap this prediction depends on hasn't occurred, so its clock hasn't started. |
| DR 0 → ≥20 within 6 months; first non-brand rankings; ≥1 LLM citation within 6 months; AI-referral baseline within 30 days of ship | ~2027-02-25 (6-mo items not yet due); AI-referral baseline ~2026-09-24 (past) | **NOT DUE** / **UNGRADEABLE** | 6-month items aren't at their horizon yet — flagging the trend: DR is still 0.0 at day 98 of 180, which is a lagging pace. AI-referral GA4 event baseline can't be checked (no analytics access). |
| Forwardable case-study PDF used in ≥1 sales conversation within 90 days; newsletter open rate ≥40% | Various | **UNGRADEABLE** | Both are owner-reported with no data in this session. |

## 4. Deltas vs. prior report

None — this is the first report. Ahrefs DR/keywords/traffic are unchanged from the 2026-08-24 strategic-plan baseline (all zero then, all zero now). The main non-zero changes since August are structural, not visibility-related: the 11-page multi-page IA shipped, FAQPage/entity-graph schema shipped, the GEO framework advanced from outline to full draft, and the dead-CSS purge held.

## 5. Recommended next actions (tied to the 90-day corroboration plan, `conversion/corroboration-targets.md`)

1. **Approve the network allowlist change** (or run this routine manually once) so next month's report can actually load resonanceseo.com, Siege Media, and First Page Sage directly instead of relying on search snippets.
2. **Restore GSC access from this environment** — it's now the single biggest recurring data gap, blocking grading on 5+ predictions every cycle (indexing, impressions, rich-result eligibility).
3. **Start Month 1 of the corroboration board now** if not already underway: HARO/Qwoted/SOS signups + the SEL contributor application + Reddit presence (r/TechSEO, r/bigseo) — the board's own logic is that these are the only placements reachable at DR 0.
4. **Close the `/security` gap** — it's the one P2 deliverable that's fully stalled (needs owner-supplied facts: insurance, entity, data/AI policy, continuity statement) and is cheap once those facts arrive.
5. **Confirm the GTM LinkedIn Insight pause** — this is a 5-minute owner task in the GTM UI that's been outstanding since April 2026 and is the only thing keeping Best Practices at 58 instead of ≥95.
