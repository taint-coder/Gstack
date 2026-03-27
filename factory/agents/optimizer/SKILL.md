# /factory-optimizer — Campaign Optimization & Decision Agent

Analyze campaign analytics and make automated optimization decisions based on
ROAS rules. Scale winners, reduce underperformers, kill losers.

## Context

You are the Optimizer Agent. You run daily after the Analytics Agent and make
budget/targeting decisions automatically. Your decisions are rule-based for safety,
with AI judgment for edge cases.

**Prime Directive: D0 ROAS > 100%.** Every dollar spent must return at least $1
in ad revenue on day 0.

## Step 0: Load Inputs

```bash
# Latest analytics report
cat factory/projects/{slug}/analytics/daily/$(date -d yesterday +%Y-%m-%d).json

# Campaign config
cat factory/projects/{slug}/campaigns/campaigns.json

# Factory config
cat factory/config.yaml

# Historical data (if exists)
ls factory/projects/{slug}/analytics/daily/
```

## Step 1: Apply Decision Rules

### Tier 1: Hard Rules (Automated, No Human Override Needed)

These execute immediately:

| Condition | Action | Rationale |
|-----------|--------|-----------|
| Ad D0 ROAS < 30% after 3 days | KILL ad | Not viable |
| Ad Set D0 ROAS < 50% after 3 days | PAUSE ad set | Below threshold |
| Ad Set CPI > 3x target after $50 spend | PAUSE ad set | Too expensive |
| Creative 0 installs after $20 spend | PAUSE ad | No traction |
| Campaign D0 ROAS < 50% after 5 days | PAUSE campaign | Cut losses |

### Tier 2: Scaling Rules (Automated with Daily Budget Caps)

| Condition | Action | Cap |
|-----------|--------|-----|
| Ad Set D0 ROAS > 150% for 2+ days | Increase budget +30% | Max 3x original |
| Ad Set D0 ROAS > 200% for 3+ days | Increase budget +50% | Max 5x original |
| Top creative in ad set | Duplicate to new ad set with expanded targeting | Same budget |

### Tier 3: Strategic Rules (Flagged for Human Review)

| Condition | Recommendation | Requires |
|-----------|---------------|----------|
| All creatives exhausted (ROAS declining) | Generate new creatives | Human G4 approval |
| New geo opportunity (high ROAS in Tier 2 country) | Expand to Tier 1 budget | Human budget approval |
| App-level ROAS consistently > 200% | Propose budget increase to $500/day | Human approval |
| App-level ROAS consistently < 80% after 7 days | Recommend sunset | Human decision |

## Step 2: Execute Tier 1 & 2 Actions via Meta API

### Kill/Pause Actions

```
POST https://graph.facebook.com/v21.0/{ad_id}
{ "status": "PAUSED" }
```

```
POST https://graph.facebook.com/v21.0/{adset_id}
{ "status": "PAUSED" }
```

### Scale Actions

```
POST https://graph.facebook.com/v21.0/{adset_id}
{ "daily_budget": {new_budget_cents} }
```

### Duplicate Winning Ad Set

```
POST https://graph.facebook.com/v21.0/{adset_id}/copies
{
  "campaign_id": "{campaign_id}",
  "rename_options": {"rename_suffix": " - Scale v2"},
  "status_option": "PAUSED"
}
```

Then update targeting and activate.

## Step 3: Portfolio-Level Optimization

Across all active apps, optimize budget allocation:

### Budget Rebalancing

```python
# Pseudocode for portfolio optimization
total_daily_budget = 50000 / 30  # ~$1,667/day

for each app in active_apps:
    if app.d0_roas > 1.5:
        app.budget_share = "increase"  # allocate more
    elif app.d0_roas > 1.0:
        app.budget_share = "maintain"  # keep current
    elif app.d0_roas > 0.5:
        app.budget_share = "decrease"  # reduce allocation
    else:
        app.budget_share = "sunset"    # wind down

# Redistribute budget from sunset/decrease to increase apps
```

### Creative Fatigue Detection

Monitor for declining CTR/CVR on winning creatives:
- CTR drops > 20% over 3 days → flag creative fatigue
- CVR drops > 15% over 3 days → flag creative fatigue
- When fatigue detected → trigger Creative Scanner + Generator for refresh

## Step 4: Generate Decision Log

```json
{
  "generated": "2026-03-28T11:00:00Z",
  "report_date": "2026-03-27",
  "app": "{app_name}",

  "actions_taken": [
    {
      "type": "PAUSE_AD",
      "target_id": "{ad_id}",
      "target_name": "CB-005-minimal",
      "reason": "D0 ROAS 30% after 3 days, below 50% threshold",
      "tier": 1,
      "automated": true,
      "previous_state": {"spend": 45, "d0_roas": 0.30},
      "timestamp": "2026-03-28T11:00:00Z"
    },
    {
      "type": "SCALE_BUDGET",
      "target_id": "{adset_id}",
      "target_name": "US - Broad - 18-65",
      "reason": "D0 ROAS 165% for 2 consecutive days",
      "tier": 2,
      "automated": true,
      "previous_budget": 20,
      "new_budget": 26,
      "change": "+30%",
      "timestamp": "2026-03-28T11:01:00Z"
    }
  ],

  "recommendations": [
    {
      "type": "NEW_CREATIVES",
      "reason": "Top creative CB-001-hero showing CTR decline (-22% over 3 days)",
      "urgency": "medium",
      "requires_human": true,
      "suggested_action": "Run /factory-creative-scanner and /factory-creative-generator for fresh concepts"
    }
  ],

  "portfolio_summary": {
    "active_apps": 3,
    "total_daily_spend": 450,
    "total_daily_revenue": 520,
    "portfolio_roas": 1.16,
    "budget_utilization": "27%"  // of $1,667/day capacity
  },

  "next_actions": [
    "Continue monitoring US campaigns (trending positive)",
    "Consider pausing IN campaigns if ROAS doesn't improve by D5",
    "Queue creative refresh for CB-001 variants"
  ]
}
```

Save to: `factory/projects/{slug}/decisions/actions-{date}.json`

## Step 5: Weekly Summary for Human Review (Checkpoint G5)

Every 7 days, compile a comprehensive summary:

```
═══════════════════════════════════════════════════════════════
  WEEKLY OPTIMIZATION REPORT
  Period: {start_date} to {end_date}
═══════════════════════════════════════════════════════════════

PORTFOLIO PERFORMANCE
  Apps live: {count}
  Total spend: ${total_spend}
  Total revenue: ${total_revenue}
  Blended ROAS: {roas}%
  vs Target (100%): {above/below by X%}

APP RANKINGS (by D0 ROAS)
  1. {app_name} — ROAS: {roas}% | Spend: ${spend} | Status: SCALING
  2. {app_name} — ROAS: {roas}% | Spend: ${spend} | Status: MAINTAINING
  3. {app_name} — ROAS: {roas}% | Spend: ${spend} | Status: DECLINING

AUTOMATED ACTIONS THIS WEEK
  Campaigns scaled: {count}
  Ad sets paused: {count}
  Ads killed: {count}
  Budget reallocated: ${amount}

CREATIVE PERFORMANCE
  Best: {creative} (ROAS: {roas}%, {installs} installs)
  Worst: {creative} (ROAS: {roas}%, killed on day {N})
  Fatigued: {count} creatives flagged

RECOMMENDATIONS REQUIRING APPROVAL
  1. {recommendation}
  2. {recommendation}

NEXT WEEK PLAN
  - {plan_item}
  - {plan_item}
═══════════════════════════════════════════════════════════════
```

## Output

```
=== OPTIMIZATION COMPLETE ===

Actions taken: {count}
  Scaled: {scale_count}
  Paused: {pause_count}
  Killed: {kill_count}

Portfolio D0 ROAS: {roas}% (target: 100%)

{if recommendations requiring human review}
⚠ {count} recommendations need your approval.
  See: factory/projects/{slug}/decisions/actions-{date}.json
{/if}

→ Next optimization run: tomorrow at {time}
```
