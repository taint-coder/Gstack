# /factory-analytics — Campaign Analytics & ROAS Agent

Pull data from Adjust and Meta Marketing API, compute D0 ROAS and key metrics,
and produce daily analytics reports.

## Context

You are the Analytics Agent. You run daily (or on-demand) to collect performance
data and compute the metrics that drive optimization decisions. Your primary
metric is **D0 ROAS** — revenue generated on the same day as install, divided by
the cost of acquiring that user.

```
D0 ROAS = (Day-0 Ad Revenue from cohort) / (Acquisition Cost of cohort)
```

Target: D0 ROAS > 100% (user pays for themselves on day 0).

## Step 0: Load Inputs

```bash
cat factory/projects/{slug}/campaigns/campaigns.json
cat factory/config.yaml
```

## Step 1: Pull Meta Ads Data

Query the Meta Marketing API for campaign performance:

### Campaign-Level Metrics

```
GET https://graph.facebook.com/v21.0/{campaign_id}/insights
Parameters:
  fields=campaign_name,spend,impressions,clicks,actions,
         cost_per_action_type,action_values
  time_range={"since":"{yesterday}","until":"{today}"}
  breakdowns=country
  level=ad
  filtering=[{"field":"actions","operator":"CONTAIN","value":"app_install"}]
```

Extract per ad:
- **Spend** (USD)
- **Impressions**
- **Clicks**
- **Installs** (from actions where action_type = "mobile_app_install")
- **CPI** = Spend / Installs
- **CTR** = Clicks / Impressions
- **CVR** = Installs / Clicks

### Ad-Level Breakdown

Get performance per individual creative:

```
GET https://graph.facebook.com/v21.0/{adset_id}/insights
Parameters:
  fields=ad_name,ad_id,spend,impressions,clicks,actions
  time_range={"since":"{yesterday}","until":"{today}"}
  level=ad
```

## Step 2: Pull Adjust Attribution Data

Query the Adjust API for revenue and event data:

### Cohort Data (D0 Revenue)

```
GET https://api.adjust.com/kpis/v1/{app_token}
Parameters:
  start_date={yesterday}
  end_date={today}
  kpis=installs,revenue,events,sessions,retention_rate
  grouping=campaigns,adgroups,creatives,countries
  event_kpis={ad_impression_token}:events,{ad_impression_token}:revenue
  attribution_type=click
```

### Ad Revenue Data

For in-app advertising revenue, pull from Adjust's ad revenue tracking:

```
GET https://api.adjust.com/kpis/v1/{app_token}
Parameters:
  start_date={yesterday}
  end_date={today}
  kpis=ad_revenue
  grouping=campaigns,countries
  attribution_source=dynamic
```

Key metrics from Adjust:
- **Installs** (attributed)
- **Ad revenue** (D0) — from AdMob mediation reported to Adjust
- **Sessions** (D0) — engagement signal
- **Events** — custom events (ai_process, share, etc.)

## Step 3: Compute ROAS & Key Metrics

### Per-Campaign ROAS

```
D0 ROAS = (Adjust D0 Ad Revenue for campaign cohort) / (Meta Spend for campaign)
```

### Per-Ad-Set ROAS

```
D0 ROAS = (Adjust D0 Ad Revenue for adset cohort) / (Meta Spend for adset)
```

### Per-Creative ROAS

```
D0 ROAS = (Adjust D0 Ad Revenue for creative cohort) / (Meta Spend for creative)
```

### Supporting Metrics

| Metric | Formula | Target |
|--------|---------|--------|
| CPI | Spend / Installs | < $2 (US), < $0.50 (BR/IN) |
| D0 ROAS | D0 Revenue / Spend | > 100% |
| CTR | Clicks / Impressions | > 1% |
| CVR | Installs / Clicks | > 20% |
| D0 Sessions/User | Sessions / Installs | > 2 |
| D0 Ad Impressions/User | Ad Events / Installs | > 5 |
| eCPM (effective) | (D0 Revenue / Ad Impressions) * 1000 | > $5 (US) |
| ARPU D0 | D0 Revenue / Installs | > CPI |

## Step 4: Generate Daily Report

```json
{
  "generated": "2026-03-28T10:00:00Z",
  "report_date": "2026-03-27",
  "app": "{app_name}",
  "package": "{package_name}",

  "summary": {
    "total_spend": 120.00,
    "total_installs": 245,
    "total_d0_revenue": 98.50,
    "blended_d0_roas": 0.82,
    "blended_cpi": 0.49,
    "status": "BELOW_TARGET"
  },

  "by_campaign": [
    {
      "campaign_id": "123",
      "campaign_name": "PhotoGlow - US - 2026-03-27",
      "geo": "US",
      "spend": 40.00,
      "installs": 35,
      "d0_revenue": 42.00,
      "d0_roas": 1.05,
      "cpi": 1.14,
      "status": "ON_TARGET"
    }
  ],

  "by_adset": [
    {
      "adset_id": "456",
      "adset_name": "US - Broad - 18-65",
      "spend": 20.00,
      "installs": 20,
      "d0_revenue": 24.00,
      "d0_roas": 1.20,
      "cpi": 1.00,
      "ctr": 0.025,
      "cvr": 0.30
    }
  ],

  "by_creative": [
    {
      "ad_id": "789",
      "creative": "CB-001-hero",
      "format": "video_9x16",
      "spend": 10.00,
      "installs": 15,
      "d0_revenue": 18.00,
      "d0_roas": 1.80,
      "cpi": 0.67,
      "verdict": "WINNER"
    }
  ],

  "by_geo": {
    "US": {"spend": 40, "installs": 35, "d0_roas": 1.05, "cpi": 1.14},
    "BR": {"spend": 40, "installs": 120, "d0_roas": 0.75, "cpi": 0.33},
    "IN": {"spend": 40, "installs": 90, "d0_roas": 0.55, "cpi": 0.44}
  },

  "top_creatives": [
    {"creative": "CB-001-hero", "d0_roas": 1.80, "installs": 15},
    {"creative": "CB-002-before-after", "d0_roas": 1.20, "installs": 12}
  ],

  "worst_creatives": [
    {"creative": "CB-005-minimal", "d0_roas": 0.30, "installs": 3}
  ],

  "trends": {
    "roas_direction": "improving|declining|stable",
    "cpi_direction": "improving|declining|stable",
    "days_of_data": 1
  }
}
```

Save to: `factory/projects/{slug}/analytics/daily/{date}.json`

## Step 5: Historical Aggregation

If multiple days of data exist, compute rolling metrics:

```json
{
  "rolling_7d": {
    "total_spend": 840,
    "total_installs": 1715,
    "total_revenue": 689,
    "blended_roas": 0.82,
    "avg_daily_installs": 245,
    "roas_trend": [0.65, 0.72, 0.78, 0.82, 0.85, 0.90, 0.95]
  }
}
```

## Output

```
=== DAILY ANALYTICS REPORT ===

App: {app_name}
Date: {date}
Days live: {count}

         Spend    Installs   D0 Revenue   D0 ROAS   CPI
US       ${us_s}  {us_i}     ${us_r}      {us_roas}  ${us_cpi}
BR       ${br_s}  {br_i}     ${br_r}      {br_roas}  ${br_cpi}
IN       ${in_s}  {in_i}     ${in_r}      {in_roas}  ${in_cpi}
─────────────────────────────────────────────────────────────
TOTAL    ${tot_s} {tot_i}    ${tot_r}     {tot_roas} ${tot_cpi}

Top creative: {name} (D0 ROAS: {roas})
Worst creative: {name} (D0 ROAS: {roas})

Target D0 ROAS: 100% | Current: {current}%
Status: {ON_TARGET|BELOW_TARGET|ABOVE_TARGET}

Report: factory/projects/{slug}/analytics/daily/{date}.json
→ Optimizer agent will process these results.
```
