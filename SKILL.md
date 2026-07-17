---
name: social-trend-research
description: Use when researching consumer market trends, detecting emerging preferences from social media, or needing to replace traditional surveys with social listening for product development. Triggers on tasks like "trend analysis", "what are people talking about on Xiaohongshu", "social media sentiment", "emerging consumer signals", "market sensing for new products".
---

# Social Trend Research (社交趋势调研)

Use social media as a real-time sensor for consumer preferences. Instead of asking people what they want (surveys), observe what they organically discuss and share. This skill provides a repeatable, AI-assisted workflow for collecting, filtering, and grading trend signals from Chinese social platforms.

## When to Use

- Researching what consumers are excited about in a product category
- Replacing or supplementing traditional surveys with social listening
- Identifying emerging trends before they hit mainstream
- Monitoring competitor dynamics through public social chatter
- Building a weekly trend sensing rhythm for product teams

## When NOT to Use

- Academic research requiring rigorous sampling methodology
- Real-time crisis monitoring (requires different infrastructure)
- Non-Chinese market research (the platforms differ, though the signal-grading logic is portable)

## Core Pattern

```
Collect → Clean → Extract → Grade → Brief
(Mon)    (Mon)   (Tue)     (Tue)   (Wed)
```

## Quick Reference

| Step | Action | Duration | Output |
|------|--------|----------|--------|
| 1. Collect | Pull posts from 3 platforms using 3 keyword groups | 3h automated | Raw dataset |
| 2. Clean | AI-powered dedup, ad filtering, noise removal | 1h | Clean dataset |
| 3. Extract | NLP: discussion volume, week-over-week growth, sentiment ratio | 2h | Metrics per topic |
| 4. Grade | Classify into STRONG / WATCH / NOISE by quantitative thresholds | 1h | Signal report |
| 5. Brief | Compile into standardized weekly trend brief | 2h | Decision-ready doc |

## Implementation

### Step 1: Data Collection

**Platform Priority:**

| Priority | Platform | Why |
|----------|----------|-----|
| P0 | Xiaohongshu (小红书) | Epicenter of beverage/food aesthetics, female-dominant |
| P0 | Douyin (抖音) | Mass taste preference + viral potential signals |
| P1 | Weibo (微博) | Hot search validation, topic diffusion |
| P1 | Dianping (大众点评) | Authentic consumption feedback |

**Three Keyword Groups:**

| Group | Example Keywords | Purpose |
|-------|-----------------|---------|
| Industry Main | 奶茶新品, 果茶, xx测评, [brand names] | Competitor dynamics, category heat |
| Sensory Signals | 糊嘴感, 爆汁, 糯叽叽, 空气感, 冰博客 | Texture/mouthfeel preference migration |
| Edge Signals | 液断, 抗炎饮食, 咀嚼音ASMR, 中式养生水 | Cross-category trend spillover |

**Critical rule:** The Edge Signals group captures trends that will matter in 2-6 months. Never skip it. Traditional surveys can't ask about preferences consumers don't yet know they have — but the edges of their social feeds will show you.

**Weekly volume target:** ≥ 5000 raw posts (≥ 2800 after cleaning). Below this, expand keywords.

### Step 2: AI Cleaning

Use this prompt template:

```
Filter these social media posts about [category]. Exclude:
1. Labeled ads, sponsorships, giveaways (广告, 合作, 抽奖)
2. Brand official account posts
3. Image-only posts with <10 meaningful Chinese characters
4. Content unrelated to food/beverage
5. Duplicate URLs already seen this week

Return: platform | summary (≤50 chars) | matched keyword | sentiment (positive/negative/neutral)
```

### Step 3: Metric Extraction

For each topic cluster, compute three metrics:

| Metric | Formula | Purpose |
|--------|---------|---------|
| Discussion Volume | Post count + engagement (likes+collects+comments+shares) within the week | Absolute signal strength |
| Week-over-Week Growth | (ThisWeek − LastWeek) / LastWeek × 100% | Signal acceleration |
| Sentiment Ratio | Positive count / Negative count | Signal quality (is the buzz good or bad?) |

### Step 4: Signal Grading

Apply these thresholds:

| Grade | Condition | Action |
|-------|-----------|--------|
| 🔴 STRONG | WoW growth > 200% AND sentiment ratio > 1.5 | Trigger concept incubation this week |
| 🟡 WATCH | WoW growth 50%–200% | Track for 3 weeks; convert to STRONG if sustained |
| 🟢 EMERGING | 0 last week → ≥100 this week | Put in watch pool, re-evaluate next week |
| ⚪ NOISE | WoW growth < 50% OR sentiment ratio ≤ 1 | Archive, no action |

**Signal lifecycle rules:**
- WATCH signals decaying for 2 consecutive weeks → demote to NOISE
- STRONG signal dropping below 50% growth in week 2 → demote to WATCH
- Same direction already triggered in past 3 months → skip duplicate

### Step 5: Weekly Brief

Standard format:

```
# Weekly Trend Signal Brief — [Brand Name]
> Period: YYYY-MM-DD to YYYY-MM-DD | Generated: YYYY-MM-DD

## Overview
| Metric | This Week | Last Week | Change |
|--------|-----------|-----------|--------|
| Total Collected | X | Y | ±Z% |
| Valid Posts | X | Y | ±Z% |
| STRONG Signals | X | Y | ±Z |

## STRONG Signals (Action Required)
### Signal 1: [Trend Name]
- Volume: XXX (WoW +XX%)
- Sentiment: Positive XX% / Negative XX% / Neutral XX%
- Category implication: [what product direction this suggests]
- Suggested concept direction: [1-2 sentences]

## WATCH Pool
| Trend | Weeks in Pool | Volume | WoW | Direction | Forecast |
|-------|---------------|--------|-----|-----------|----------|
| XX | W3 | XXX | +XX% | ↑ | Likely convert |

## Next Week
- Recommended concept triggers: 1-2
- Keywords to add:
- Keywords to remove:
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Too few edge keywords → missed emerging trends | Review edge keywords weekly; add 1-2 from manually browsing social feeds |
| STRONG signals > 5 per week | Threshold is too loose; raise to 250% |
| Zero STRONG signals for 2+ weeks | Keywords too narrow or API rate-limited; expand keywords, check API quotas |
| Sentiment always skews positive | NLP over-reacts to descriptive positives like "好吃"; adjust prompt to distinguish descriptive vs. evaluative sentiment |
| Skipping the brief because "nothing interesting" | The brief itself is the forcing function. Even a quiet week teaches you what you're NOT seeing |

## Real-World Application

This method was designed for a 7000+ store national beverage chain launching ~20 new products per year with monthly release cadence. A 4-layer pipeline feeds from this trend sensing layer into concept generation, parallel development (recipe/visual/copy agents), and a dual-gate launch system (AI prediction + 3-city gray release). Core insight: AI does the volume work; humans make the choices at decision gates.
