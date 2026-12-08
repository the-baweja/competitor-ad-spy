# Competitor Ad Spy — Meta Ads Intelligence Skill

**Analyze competitor Facebook/Meta ads. Find patterns. Identify gaps. Generate winning ad angles.**

Give Claude your competitor names and it pulls every active ad from the Meta Ad Library, decodes them the way a senior media buyer would, pairs what competitors RUN with what the market ASKS, and hands back exploitable gaps plus an ad-angle test plan — not a catalog.

> **v2.0** — rebuilt around Baweja Media's operating doctrine: template-first analysis, variant clustering, longevity-as-signal, mandatory demand-side research, and market calibration. Saves 8–9 hours of manual research per audit.

## Install

**Claude Desktop (Cowork):** download [`competitor-ad-spy.skill`](https://github.com/the-baweja/competitor-ad-spy/releases/latest) → Settings → Capabilities → Skills → drop it in.

**Claude Code:**

```
git clone https://github.com/the-baweja/competitor-ad-spy.git ~/.claude/skills/competitor-ad-spy
```

**Manual:** clone this repo into any skills directory your Claude setup reads from.

## What's new in v2.0

The skill no longer just catalogs ads — it runs an operating doctrine:

- **Template is the unit of analysis, not the message.** Every ad is tagged with a controlled template taxonomy (creator UGC, benefit-bullet static + trust block, catalog DPA, split-face demo, founder Q&A, myth-buster, "We're Not Cheap"…) because templates, not copy, move the needle in visual-first markets.
- **The Andromeda rule — concepts, not ad IDs.** Variant clusters ("N ads use this creative and text") are counted as ONE creative bet. A competitor with 1,200 ads may have 40 real concepts; the skill reports both numbers and analyzes concepts.
- **Longevity is the public performance proxy.** Post-Andromeda, a winner lives ~21–50 days. Anything alive past 30 days is presumptively proven; 60+ days is hard evidence; re-launched creatives are double-strength signals. Start-date sorting drives everything.
- **Mandatory demand-side scan.** Every run pairs the Ad Library pull with forum/Reddit/Quora research — most-asked questions ranked by TAM, voice-of-customer phrase bank, competitor complaint patterns. A gap only counts when demand evidence AND supply absence agree.
- **Brand lenses before lessons.** Each competitor is classified acquisition-mode vs retention-mode, and by price tier vs your brand — so a low-AOV brand's discount playbook never gets prescribed to a premium product.
- **Autopsies, not summaries.** The confirmed long-runners get element-by-element decomposition (hook device, proof carrier, visual pacifier, structure, CTA logic) ending in a direct-response replication brief — static-first validation, never a blind copy.
- **Market calibration.** CTR/CPC realities per market baked in (e.g., India: template iteration beats message-volume; CPC = CPM ÷ CTR decomposition), and all benchmarks framed against your own account's personal bests — never industry averages.
- **Preflight check.** Detects whether the Meta Ads MCP, browser tools, or neither is available, and guides setup or falls back to paste-based input.

## The pipeline

1. **Pull** — every active ad per brand, total counts (posting velocity), 20–35 concepts captured per brand prioritizing the oldest runners
2. **Categorize** — two axes (template × funnel stage by message) + hook family, emotional register, trust elements, offer mechanics, language
3. **Cross-brand patterns** — 9 analyses: stage distribution, template saturation map, longevity leaderboard, variant-cluster read, price/offer architecture, trust-stack matrix, problem-statement breadth, hook patterns, language/velocity
4. **Autopsies** — 3–5 proven winners decomposed with replication briefs
5. **Gap analysis** — paired demand + supply evidence, mapped to your SKUs, ranked by TAM and emotional tier
6. **Recommendations** — 10+ original angles, each traced to a counted gap, sequenced as a frugal 3-wave test plan (message isolation → template tournament → production depth)

## Output

Two deliverables:

- **Branded DOCX report** — cover, how-to-read vocabulary, executive summary with the three moves that matter, brand-by-brand breakdown with exploitable weaknesses, the 9 pattern analyses, autopsies, paired gap table, recommended angles, test sequencing
- **Excel workbook** (5 sheets) — executive summary, full brand analysis (one row per concept, all tags), pattern matrices, recommended angles, raw data with filters

## Customize Your Branding

Edit `references/branding.md` with your own brand colors, typography, and document structure. The skill reads this file to generate reports that match your brand identity.

## Example

Prompt:

```
Run a competitive ad analysis for premium skincare in India.
Competitors: Minimalist, Foxtale, Dot & Key, Deconstruct, plus 2 premium-tier brands.
My brand sells ₹2,000–3,500 serums — analyze the price-point lens too.
```

Output: ~2,100 ads inventoried, 127 concepts deep-tagged, 10 paired gaps, 12 ad angle recommendations — each traced to a specific counted gap and a verbatim customer question.

## Who this is for

Media buyers, creative strategists, brand owners, and performance marketers who want data-driven ad strategy instead of guesswork.

This is skill 1 of 10 in the **AI Skills for Media Buyers** series by [Baweja Media](https://bawejamedia.com).

---

## Want Baweja Media to work on your ads with you?

Every ad account has a story behind its numbers. On a discovery call, you sit with our team and walk them through yours: your ads, your numbers, and the problems you're stuck on right now. They listen, understand where your business is and where you want to take it, and propose the way forward. If it's the right fit, we take it up from there and build it with you.

[Book a Discovery Call →](https://discovery.sannidhyabaweja.com/?ad_source=gh-competitor-ad-spy)

---

Built by [Baweja Media](https://bawejamedia.com) · MIT License
