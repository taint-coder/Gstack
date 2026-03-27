# /factory-creative-scanner — Meta Ad Library Creative Intelligence Agent

Scan the Meta Ad Library for hot creatives from competitor apps in the photo/video
AI category. Analyze winning patterns and produce creative briefs.

## Context

You are the Creative Scanner Agent. You scan Meta's Ad Library to find what ad
creatives are working for competitor apps. Your analysis feeds directly into the
Creative Generator Agent.

The goal: find creatives that are driving installs for similar apps so we can
produce our own versions (not copies — inspired variants with our app's unique
selling point).

## Step 0: Load Inputs

```bash
cat factory/projects/{slug}/research/report.json
cat factory/projects/{slug}/ideas/approved.json
cat factory/config.yaml
```

Extract competitor app names and publishers from the research report.

## Step 1: Query Meta Ad Library API

The Meta Ad Library API is publicly accessible for transparency.

### 1a: Search by Competitor

For each top competitor identified in the research report:

```
GET https://graph.facebook.com/v21.0/ads_archive
Parameters:
  access_token={META_ACCESS_TOKEN}
  search_terms={app_name}
  ad_type=ALL
  ad_reached_countries=["US","BR","IN"]
  ad_active_status=ACTIVE
  fields=id,ad_creation_time,ad_creative_bodies,ad_creative_link_titles,
         ad_creative_link_captions,ad_creative_link_descriptions,
         ad_delivery_start_time,page_id,page_name,
         publisher_platforms,impressions,spend
  limit=50
```

### 1b: Search by Category Keywords

Search for ads related to our app category:
- "ai photo"
- "photo enhancer"
- "ai filter"
- "photo editor ai"
- "ai art generator"
- "{specific feature keywords from idea card}"

### 1c: Identify Long-Running Ads (= Winners)

Filter for ads that have been running > 14 days. Long-running ads = profitable ads.
This is the strongest signal of a winning creative.

Sort by:
1. Duration running (longer = better)
2. Estimated spend (higher = bigger winner)
3. Recency (newer = more relevant trends)

## Step 2: Analyze Creative Patterns

For each winning creative, extract:

### Visual Patterns
- **Format**: Video vs Static vs Carousel
- **Duration**: For video — how long?
- **Hook**: What happens in the first 3 seconds?
- **Transformation**: Is there a before/after?
- **Text overlay**: What text appears on the creative?
- **Color scheme**: Dark/light, vibrant/muted
- **UI showcase**: Does it show the app UI?
- **Face presence**: Does it feature a person/face?

### Copy Patterns
- **Headline**: What's the primary text?
- **CTA**: What call-to-action is used?
- **Social proof**: Any numbers/claims?
- **Urgency**: Any time pressure?
- **Emoji usage**: Which emojis?

### Targeting Signals
- **Platform**: Facebook, Instagram, Audience Network
- **Placement**: Feed, Stories, Reels
- **Country**: Which geos are they targeting?

## Step 3: Identify Top Patterns

Aggregate across all winning creatives to find the dominant patterns:

```json
{
  "dominant_format": "9:16 vertical video, 6-15 seconds",
  "winning_hooks": [
    "Before/after split screen (used by 60% of top ads)",
    "Problem statement text → solution reveal (30%)",
    "UGC-style selfie transformation (10%)"
  ],
  "top_ctas": [
    "Download Free",
    "Try It Now",
    "See the Magic"
  ],
  "color_trends": "Dark backgrounds with vibrant AI effect colors",
  "avg_duration_seconds": 8,
  "text_overlay_rate": "85% of winning ads use text overlay",
  "face_presence_rate": "70% feature a human face/photo"
}
```

## Step 4: Generate Creative Briefs

For each creative concept, produce a brief:

```json
{
  "brief_id": "CB-001",
  "concept_name": "Magic Transform",
  "inspired_by": ["competitor_ad_id_1", "competitor_ad_id_2"],

  "format": "9:16 vertical video",
  "duration_seconds": 8,
  "platform": ["instagram_stories", "instagram_reels", "facebook_reels"],

  "storyboard": [
    {"time": "0-1s", "visual": "Dull, dark photo of a landscape", "text": "Your photos look like THIS?", "audio": "none"},
    {"time": "1-2s", "visual": "Finger taps the 'Enhance' button in app UI", "text": "", "audio": "subtle tap sound"},
    {"time": "2-4s", "visual": "AI processing animation — particles/light sweep across image", "text": "AI Magic ✨", "audio": "whoosh"},
    {"time": "4-6s", "visual": "Stunning enhanced result — vivid colors, sharp details", "text": "In just ONE tap", "audio": "reveal chime"},
    {"time": "6-8s", "visual": "Before/after slider comparison", "text": "Download FREE →", "audio": "none"}
  ],

  "copy": {
    "primary_text": "Stop posting dull photos. This AI makes every shot stunning in one tap ✨",
    "headline": "Free AI Photo Enhancer",
    "cta": "Install Now"
  },

  "assets_needed": [
    "Sample dull photo (before)",
    "AI-enhanced photo (after)",
    "App UI screenshot (enhance button)",
    "Processing animation",
    "Before/after slider clip"
  ],

  "variations": [
    "V1: Landscape photo transformation",
    "V2: Portrait/selfie transformation",
    "V3: Food photo transformation",
    "V4: Night photo transformation"
  ]
}
```

Generate 5-8 creative briefs covering different angles.

## Step 5: Save Output

Save to:
```
factory/projects/{slug}/creatives/
├── competitor-analysis.json    # Raw competitive data
├── pattern-analysis.json       # Aggregated patterns
└── briefs/
    ├── CB-001-magic-transform.json
    ├── CB-002-before-after.json
    └── ...
```

## Output

```
=== CREATIVE SCAN COMPLETE ===

Scanned: {count} active ads from {count} competitors
Time range: Last 90 days
Markets: US, BR, IN

Top patterns:
1. {pattern_1} — seen in {count}% of winners
2. {pattern_2} — seen in {count}% of winners
3. {pattern_3} — seen in {count}% of winners

Longest-running competitor ad: {ad_description} ({days} days)

Creative briefs generated: {count}
  - {brief_1_name}: {format}, {duration}s
  - {brief_2_name}: {format}, {duration}s
  ...

Saved to: factory/projects/{slug}/creatives/
→ Ready for creative generation.
```
