# Social Trend Research (社交趋势调研)

AI-powered social media trend sensing for consumer product development. Turn Xiaohongshu, Douyin, and Weibo into a real-time consumer preference radar.

## What This Skill Does

Instead of asking consumers what they want (stale surveys), this skill teaches AI agents to **observe** what people organically discuss and share. It provides a repeatable 5-step workflow:

1. **Collect** — Pull posts from 3 platforms using 3 keyword groups (industry + sensory + edge signals)
2. **Clean** — AI-powered dedup, ad filtering, noise removal
3. **Extract** — NLP: discussion volume, week-over-week growth, sentiment ratio
4. **Grade** — STRONG / WATCH / NOISE by quantitative thresholds
5. **Brief** — Standardized weekly trend brief for product team decisions

## Installation

### Claude Code

Copy the skill to your Claude Code skills directory:

```bash
cp -r social-trend-research ~/.claude/skills/
```

Then invoke it in any conversation:

```
/social-trend-research
```

### Other AI Coding Tools

This skill follows the [agentskills.io](https://agentskills.io) specification. Most AI coding tools that support skills will auto-discover `SKILL.md` files.

## When to Use

- "What are people talking about on Xiaohongshu for [category]?"
- "Analyze trending flavors in the beverage market"
- "Detect emerging food/drink preferences from social media"
- "Build a weekly trend monitoring rhythm for our product team"
- "Replace customer surveys with social listening for product inspiration"

## The Key Insight: Edge Signals

The most valuable signals don't come from industry keywords — they come from the **edges**. When "liquid fasting" (液断) or "ASMR chewing sounds" (咀嚼音ASMR) suddenly surge in discussion, adjacent food categories are rarely far behind. Traditional surveys can't ask about preferences consumers don't yet know they have.

## Keywords — 3 Groups

| Group | Examples | Captures |
|-------|----------|----------|
| Industry Main | 奶茶新品, 果茶, roast milk tea | Competitor moves, category heat |
| Sensory Signals | 糊嘴感, 爆汁, 糯叽叽, 空气感 | Texture/mouthfeel shifts |
| Edge Signals | 液断, 抗炎饮食, 药食同源 | Cross-category spillover (2-6 month lead) |

## Signal Grading

| Grade | Condition | Action |
|-------|-----------|--------|
| STRONG | Growth >200% + positive sentiment | Act now |
| WATCH | Growth 50-200% | Track 3 weeks |
| NOISE | Growth <50% | Archive |

## Requirements

- Claude Pro / ChatGPT Plus subscription (for AI text processing)
- Optional: Qian-gua (千瓜) or Xin-hong (新红) subscription for Xiaohongshu data (~¥800-1200/month)
- Optional: Jiliang Suanshu (巨量算数) for Douyin data (free tier available)
- Python environment for automation (optional)

## License

MIT — use, modify, and share freely.

## Author

Created for the "AI-Driven Beverage Hit Product Incubation Engine" project. Adaptable to any consumer product category.
