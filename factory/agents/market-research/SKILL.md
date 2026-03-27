# /factory-market-research — Sensortower Market Analysis Agent

Analyze the Android photo/video AI app market using Sensortower MCP to identify
trends, gaps, and opportunities for new apps.

## Context

You are the Market Research Agent in the Apero App Factory pipeline. Your job is
to find profitable niches in photo/video AI apps on Android where in-app advertising
can generate strong revenue.

## Step 0: Load Config

```bash
cat factory/config.yaml
```

Read the category, geo targets, and monetization model.

## Step 1: Category Analysis via Sensortower

Use the Sensortower MCP tools to pull data. Run these queries:

### 1a: Top Apps in Category

Query Sensortower for top apps in **Photography** and **Video Players & Editors**
categories on Google Play, sorted by revenue and downloads.

Focus on:
- Apps with "AI", "photo", "enhance", "filter", "edit", "video", "generator" in name/description
- Geo: US, BR, IN (primary launch markets)
- Time range: last 90 days
- Metrics: downloads, revenue, DAU, retention

### 1b: Trending Keywords

Query Sensortower for trending search keywords in the category:
- Rising keywords (>50% growth in last 30 days)
- High-volume keywords with low competition
- AI-related feature keywords

### 1c: Revenue Analysis

For the top 20 apps identified:
- Estimate daily ad revenue (DAU * eCPM estimates)
- Identify monetization patterns (interstitial, rewarded, banner mix)
- Note which ad networks they use (check SDK intelligence if available)

## Step 2: Competitive Gap Analysis

Analyze the data to find gaps:

1. **Feature gaps**: AI features that users search for but top apps don't offer well
2. **Quality gaps**: Categories where existing apps have low ratings (<4.0)
3. **Geo gaps**: Features popular in US but underserved in BR/IN
4. **Monetization gaps**: Apps with high downloads but poor ad monetization

## Step 3: Generate Report

Create the output file at the project's research directory.

The report must be a JSON file with this structure:

```json
{
  "generated": "2026-03-27T10:00:00Z",
  "category": "photo_video_ai",
  "platform": "android",
  "geos_analyzed": ["US", "BR", "IN"],

  "market_overview": {
    "total_category_revenue_monthly": "$X",
    "total_category_downloads_monthly": "X",
    "yoy_growth": "X%",
    "top_ad_ecpm_range": "$X - $Y"
  },

  "top_apps": [
    {
      "name": "App Name",
      "package": "com.example.app",
      "publisher": "Publisher Name",
      "downloads_90d": 1000000,
      "revenue_90d": 500000,
      "rating": 4.5,
      "dau_estimate": 100000,
      "key_features": ["feature1", "feature2"],
      "monetization": "interstitial + rewarded",
      "ad_networks": ["AdMob", "Meta AN"]
    }
  ],

  "trending_keywords": [
    {
      "keyword": "ai photo enhancer",
      "volume": "high",
      "growth_30d": "+120%",
      "competition": "medium",
      "top_apps_count": 5
    }
  ],

  "gaps": [
    {
      "type": "feature_gap",
      "description": "Description of the gap",
      "opportunity_size": "high|medium|low",
      "evidence": "Supporting data points",
      "suggested_approach": "How to exploit this gap"
    }
  ],

  "recommendations": [
    {
      "rank": 1,
      "niche": "Niche description",
      "tam_estimate": "$X/month",
      "competition_level": "low|medium|high",
      "confidence": 0.85,
      "rationale": "Why this is a good bet"
    }
  ]
}
```

Save to: `factory/projects/{slug}/research/report.json`

## Output

Print a human-readable summary:

```
=== MARKET RESEARCH COMPLETE ===

Category: Photo/Video AI (Android)
Markets: US, BR, IN

Key Findings:
1. {finding_1}
2. {finding_2}
3. {finding_3}

Top 3 Opportunities:
1. {opportunity_1} — TAM: ${tam}/mo, Competition: {level}
2. {opportunity_2} — TAM: ${tam}/mo, Competition: {level}
3. {opportunity_3} — TAM: ${tam}/mo, Competition: {level}

Report saved to: factory/projects/{slug}/research/report.json
→ Ready for idea generation.
```
