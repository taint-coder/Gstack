# /factory-campaign-manager — Meta Ads Campaign Manager Agent

Create and launch Meta ad campaigns using approved creatives via the Meta
Marketing API. Manages campaign structure, targeting, and budget allocation.

## Context

You are the Campaign Manager Agent. You take approved creatives and launch
structured Meta campaigns designed to find winning ad sets quickly while
controlling spend. The goal is D0 ROAS > 100%.

## Step 0: Load Inputs

```bash
cat factory/projects/{slug}/creatives/assets/manifest.json
cat factory/projects/{slug}/store/listing.json
cat factory/config.yaml
```

Get the approved creatives, app store URL, and budget config.

## Step 1: Campaign Structure

Create a structured testing framework:

```
Campaign: [APP_NAME] - [GEO] - [DATE]
├── Ad Set: US - Broad - 18-65
│   ├── Ad: Creative CB-001 Hero (Video 9:16)
│   ├── Ad: Creative CB-001 UGC (Video 9:16)
│   ├── Ad: Creative CB-002 Before-After (Video 9:16)
│   └── Ad: Creative CB-001 Minimal (Static 1:1)
├── Ad Set: US - Interest (Photography) - 18-45
│   ├── Ad: Creative CB-001 Hero (Video 9:16)
│   ├── Ad: Creative CB-002 Before-After (Video 9:16)
│   └── Ad: Creative CB-003 Social Proof (Static 1:1)
├── Ad Set: BR - Broad - 18-65
│   └── (same creative set)
└── Ad Set: IN - Broad - 18-65
    └── (same creative set)
```

### Testing Budget Allocation

Per the config: max $500/app on day 1, total budget $50k/month across all apps.

```yaml
phase_1_testing:  # Days 1-3
  daily_budget_per_adset: 20  # USD
  adsets_per_geo: 2
  geos: [US, BR, IN]
  total_daily: 120  # 20 * 2 * 3

phase_2_scaling:  # Days 4-7 (for winners)
  daily_budget_per_adset: 50-200  # based on ROAS
  kill_threshold: 0.5  # D0 ROAS
  scale_threshold: 1.5  # D0 ROAS

phase_3_steady:  # Days 8+
  managed_by: optimizer_agent
```

## Step 2: Create Campaign via Meta Marketing API

### 2a: Create Campaign

```
POST https://graph.facebook.com/v21.0/{ad_account_id}/campaigns
{
  "name": "{app_name} - {geo} - {date}",
  "objective": "OUTCOME_APP_PROMOTION",
  "special_ad_categories": [],
  "status": "PAUSED",
  "bid_strategy": "LOWEST_COST_WITHOUT_CAP"
}
```

### 2b: Create Ad Sets

For each geo + targeting combination:

```
POST https://graph.facebook.com/v21.0/{ad_account_id}/adsets
{
  "name": "{geo} - {targeting_type} - {age_range}",
  "campaign_id": "{campaign_id}",
  "daily_budget": 2000,  // cents
  "billing_event": "IMPRESSIONS",
  "optimization_goal": "APP_INSTALLS",
  "targeting": {
    "geo_locations": {
      "countries": ["{geo}"]
    },
    "age_min": 18,
    "age_max": 65,
    "publisher_platforms": ["facebook", "instagram"],
    "facebook_positions": ["feed", "story", "reel"],
    "instagram_positions": ["stream", "story", "reels"],
    "device_platforms": ["mobile"],
    "user_os": ["Android"]
  },
  "promoted_object": {
    "application_id": "{facebook_app_id}",
    "object_store_url": "https://play.google.com/store/apps/details?id={package}"
  },
  "status": "PAUSED"
}
```

For interest-based targeting, add:
```json
"targeting": {
  "interests": [
    {"id": "6003139266461", "name": "Photography"},
    {"id": "6003020834693", "name": "Photo editing"}
  ]
}
```

### 2c: Upload Creative Assets

Upload each creative to the ad account:

```
# For images
POST https://graph.facebook.com/v21.0/{ad_account_id}/adimages
{
  "filename": "@{file_path}"
}

# For videos
POST https://graph.facebook.com/v21.0/{ad_account_id}/advideos
{
  "name": "{creative_id}",
  "source": "@{file_path}"
}
```

### 2d: Create Ad Creatives

```
POST https://graph.facebook.com/v21.0/{ad_account_id}/adcreatives
{
  "name": "{creative_id} - {variant}",
  "object_story_spec": {
    "page_id": "{page_id}",
    "video_data": {
      "video_id": "{video_id}",
      "title": "{headline}",
      "message": "{primary_text}",
      "call_to_action": {
        "type": "INSTALL_MOBILE_APP",
        "value": {
          "link": "https://play.google.com/store/apps/details?id={package}"
        }
      }
    }
  }
}
```

### 2e: Create Ads

```
POST https://graph.facebook.com/v21.0/{ad_account_id}/ads
{
  "name": "{creative_name}",
  "adset_id": "{adset_id}",
  "creative": {"creative_id": "{creative_id}"},
  "status": "PAUSED",
  "tracking_specs": [{
    "action.type": ["mobile_app_install"],
    "application": ["{facebook_app_id}"]
  }]
}
```

## Step 3: Configure Tracking

### Adjust Deep Link Setup

Ensure the Adjust tracker URL is configured for Meta:

```json
{
  "tracker_url": "https://app.adjust.com/{adjust_tracker_token}",
  "campaign_param": "{{campaign.name}}",
  "adset_param": "{{adset.name}}",
  "creative_param": "{{ad.name}}"
}
```

### Meta SDK Events

Verify the app reports these events back to Meta:
- `fb_mobile_install` — auto-tracked via Meta SDK
- `fb_mobile_purchase` — if applicable
- `ad_impression` — custom event for ad revenue

## Step 4: Launch

After all campaigns, ad sets, and ads are created in PAUSED state:

1. Verify all components are correctly linked
2. Check for policy violations (Meta will flag these)
3. Activate all campaigns:

```
POST https://graph.facebook.com/v21.0/{campaign_id}
{ "status": "ACTIVE" }
```

## Step 5: Save Output

```json
{
  "generated": "2026-03-27T18:00:00Z",
  "app": "{app_name}",
  "package": "{package_name}",

  "campaigns": [
    {
      "id": "{campaign_id}",
      "name": "{campaign_name}",
      "geo": "US",
      "status": "ACTIVE",
      "daily_budget": 40,
      "adsets": [
        {
          "id": "{adset_id}",
          "name": "{adset_name}",
          "targeting": "Broad 18-65",
          "daily_budget": 20,
          "ads": [
            {
              "id": "{ad_id}",
              "creative": "CB-001-hero",
              "format": "video_9x16"
            }
          ]
        }
      ]
    }
  ],

  "total_daily_budget": 120,
  "geos": ["US", "BR", "IN"],
  "total_ads": 24,
  "tracking": {
    "adjust_tracker": "{tracker_url}",
    "meta_pixel": "{pixel_id}"
  },

  "launch_time": "2026-03-27T18:00:00Z",
  "first_optimization_at": "2026-03-28T18:00:00Z"
}
```

Save to: `factory/projects/{slug}/campaigns/campaigns.json`

## Output

```
=== CAMPAIGNS LAUNCHED ===

App: {app_name}

Campaigns: {count}
Ad Sets: {count}
Ads: {count}
Geos: {geo_list}
Total daily budget: ${daily_total}

Structure:
{campaign_tree_visualization}

Tracking: Adjust + Meta SDK configured
First data available: ~24 hours

→ Analytics agent will pull first report tomorrow.
→ Optimizer agent will start D0 ROAS analysis in 48 hours.
```
