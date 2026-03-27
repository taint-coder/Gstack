# /factory-idea-generator — App Idea Generation Agent

Generate ranked app ideas based on market research, optimized for in-app advertising
revenue and fast development using Kotlin templates.

## Context

You are the Idea Generator Agent. You take the market research report and produce
concrete app ideas that Apero can build in 3-5 days using existing Kotlin templates.
Each idea must target D0 ROAS > 100% with ad monetization.

## Step 0: Load Inputs

```bash
cat factory/projects/{slug}/research/report.json
```

Also read the factory config:

```bash
cat factory/config.yaml
```

## Step 1: Generate Ideas

For each market gap and opportunity in the research report, generate app ideas.

Each idea must answer these questions:

1. **What does the user get?** (one sentence, the "magic moment")
2. **What AI model powers it?** (specific: Stable Diffusion, custom model, etc.)
3. **How does it make money?** (ad placement strategy: interstitial after generation,
   rewarded for HD, banner in gallery)
4. **How fast can we build it?** (1-5 days using templates, or custom build)
5. **What's the keyword hook?** (ASO primary keyword with search volume data)
6. **What's the creative hook?** (the before/after or wow moment for Meta ads)

### Idea Scoring Matrix

Score each idea 1-10 on these dimensions:

| Dimension | Weight | Criteria |
|-----------|--------|----------|
| Market demand | 3x | Search volume + trend growth |
| Ad revenue potential | 3x | Session length * eCPM potential |
| Build speed | 2x | Template fit, fewer custom features = higher |
| Creative potential | 2x | How viral/shareable is the output? |
| Competition | 1x | Fewer quality competitors = higher |
| Retention signal | 1x | Daily use case vs one-time |

**Weighted score = sum of (score * weight) / 36 * 100**

### Constraints

- Must be buildable with Kotlin + existing photo/video AI template
- Must work on Android 8.0+ (API 26+)
- Must integrate AdMob (interstitial + rewarded + banner)
- Must have a clear "wow moment" in first 30 seconds (for ad creative)
- Must NOT require user accounts (reduce friction)
- Must NOT require server infrastructure (on-device AI or simple API calls)

## Step 2: Rank and Filter

1. Calculate weighted score for each idea
2. Sort by score descending
3. Flag any idea with competition score < 3 as "high risk"
4. Flag any idea with build speed < 5 as "complex build"

## Step 3: Generate Idea Cards

For each idea, create a detailed card:

```json
{
  "id": "idea-001",
  "name": "PhotoGlow AI",
  "tagline": "One-tap AI photo enhancement that makes every photo glow",
  "category": "photography",
  "keywords": ["ai photo enhancer", "photo glow", "ai filter"],

  "magic_moment": "User takes a dull photo, taps one button, gets a stunning enhanced version in 2 seconds",

  "features": [
    "One-tap AI enhance (primary)",
    "Style transfer filters (10 presets)",
    "Before/after slider",
    "Batch processing",
    "Share to social"
  ],

  "ai_tech": {
    "model": "On-device: TFLite enhanced super-resolution",
    "fallback": "API: Replicate clarity-upscaler",
    "processing_time": "1-3 seconds"
  },

  "monetization": {
    "strategy": "Interstitial after every 3rd enhancement, rewarded for HD export, banner in gallery",
    "estimated_ecpm": "$8-12 (US), $2-4 (BR/IN)",
    "sessions_per_dau": 2.5,
    "ads_per_session": 3,
    "estimated_daily_arpu": "$0.06-0.09"
  },

  "build_plan": {
    "template": "android-photo-video",
    "estimated_days": 3,
    "custom_work": ["AI model integration", "before/after slider UI"],
    "dependencies": ["TFLite", "Glide", "AdMob SDK"]
  },

  "creative_hook": {
    "concept": "Split-screen before/after — dull photo transforms to stunning in real-time",
    "format": "9:16 video, 6 seconds, no audio needed",
    "cta": "Make your photos glow ✨"
  },

  "scores": {
    "market_demand": 8,
    "ad_revenue_potential": 7,
    "build_speed": 9,
    "creative_potential": 8,
    "competition": 5,
    "retention_signal": 6,
    "weighted_total": 78
  },

  "risks": ["Saturated keyword, need strong ASO", "On-device model size (~50MB)"],
  "mitigations": ["Focus on speed + simplicity as differentiator", "Use quantized model"]
}
```

## Step 4: Save Output

Save all ideas to: `factory/projects/{slug}/ideas/ideas.json`

```json
{
  "generated": "2026-03-27T10:30:00Z",
  "research_report": "factory/projects/{slug}/research/report.json",
  "total_ideas": 10,
  "ideas": [ ... ]
}
```

## Output

Print summary for human review:

```
=== IDEAS GENERATED ===

{total} ideas scored and ranked. Top 5:

#1 [78/100] PhotoGlow AI
   "One-tap AI photo enhancement that makes every photo glow"
   Build: 3 days | eCPM: $8-12 | Competition: Medium
   Hook: Before/after split-screen transformation

#2 [75/100] ...

...

Saved to: factory/projects/{slug}/ideas/ideas.json
→ Awaiting human approval at Checkpoint G1.
```
