# Apero App Factory — Architecture

## Overview

Apero App Factory is an autonomous multi-agent pipeline that takes an app idea
from market research to profitable user acquisition. Human approval gates exist
at 5 critical checkpoints; everything else runs autonomously.

## Target

- **App type:** Android photo/video AI apps
- **Monetization:** In-app advertising (AdMob)
- **Volume:** 5 apps/month
- **Ad spend:** $50k/month on Meta
- **Goal:** Day-0 ROAS > 100%

## Pipeline

```
Phase 1: DISCOVERY
  ┌──────────────┐    ┌──────────────┐    ╔═══════════════╗
  │ market-      │───▶│ idea-        │───▶║ HUMAN APPROVE ║
  │ research     │    │ generator    │    ║ (pick ideas)  ║
  └──────────────┘    └──────────────┘    ╚═══════════════╝
                                                 │
Phase 2: BUILD                                   ▼
  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ╔═══════════════╗
  │ app-         │───▶│ app-         │───▶│ qa           │───▶║ HUMAN APPROVE ║
  │ designer     │    │ developer    │    │              │    ║ (review app)  ║
  └──────────────┘    └──────────────┘    └──────────────┘    ╚═══════════════╝
                                                                     │
Phase 3: PUBLISH                                                     ▼
  ┌──────────────┐    ╔═══════════════╗
  │ publisher    │───▶║ HUMAN APPROVE ║
  │ (Google Play)│    ║ (verify)      ║
  └──────────────┘    ╚═══════════════╝
                             │
Phase 4: ACQUIRE             ▼
  ┌──────────────┐    ┌──────────────┐    ╔═══════════════╗    ┌──────────────┐
  │ creative-    │───▶│ creative-    │───▶║ HUMAN APPROVE ║───▶│ campaign-    │
  │ scanner      │    │ generator    │    ║ (review ads)  ║    │ manager      │
  └──────────────┘    └──────────────┘    ╚═══════════════╝    └──────────────┘
                                                                      │
Phase 5: OPTIMIZE                                                     ▼
  ┌──────────────┐    ┌──────────────┐    ╔═══════════════════╗
  │ analytics    │───▶│ optimizer    │───▶║ HUMAN REVIEW      ║
  │ (Adjust+Meta)│    │ (ROAS rules) │    ║ (weekly summary)  ║
  └──────────────┘    └──────────────┘    ╚═══════════════════╝
```

## Agents

| # | Agent | Input | Output | APIs/Tools |
|---|-------|-------|--------|------------|
| 1 | `market-research` | Category + geo | Trend report + top apps + gaps | Sensortower MCP |
| 2 | `idea-generator` | Trend report | Ranked idea cards (name, features, TAM) | Claude |
| 3 | `app-designer` | Approved idea | Figma-ready specs, wireframes, asset list | Claude + image gen |
| 4 | `app-developer` | Design spec + Kotlin template | Built APK + source code | Claude Code + Gradle |
| 5 | `qa` | APK + test plan | QA report + bug fixes | ADB + Appium/Maestro |
| 6 | `publisher` | Signed APK + store listing | Published app URL | Google Play API |
| 7 | `creative-scanner` | Competitor app IDs | Hot creative analysis + trends | Meta Ad Library API |
| 8 | `creative-generator` | Creative brief | Video/image ad creatives | AI video/image gen APIs |
| 9 | `campaign-manager` | Creatives + targeting | Live Meta campaigns | Meta Marketing API |
| 10 | `analytics` | Campaign IDs + app ID | ROAS report + cohort data | Adjust API + Meta API |
| 11 | `optimizer` | Analytics report | Campaign actions (scale/pause/kill) | Meta Marketing API |

## Human Checkpoints

| Gate | What human reviews | Go/No-Go criteria |
|------|-------------------|-------------------|
| G1: Idea Approval | Idea cards + market data | TAM > $X, competition gap exists |
| G2: App Review | Working APK + QA report | Core features work, no P0 bugs |
| G3: Store Submit | Store listing + screenshots | Branding OK, policy compliant |
| G4: Creative Review | Ad creatives | On-brand, not policy-violating |
| G5: Weekly Review | ROAS dashboard + optimizer actions | Budget allocation, kill/scale decisions |

## Data Flow

Each agent reads from and writes to a shared project directory:

```
factory/projects/{project-slug}/
├── research/          # market-research output
│   └── report.json
├── ideas/             # idea-generator output
│   ├── ideas.json
│   └── approved.json  # human-filtered
├── design/            # app-designer output
│   ├── spec.md
│   ├── wireframes/
│   └── assets/
├── build/             # app-developer output
│   ├── source/
│   └── app-release.apk
├── qa/                # qa output
│   └── report.json
├── store/             # publisher output
│   ├── listing.json
│   └── screenshots/
├── creatives/         # creative-scanner + generator output
│   ├── competitor-analysis.json
│   ├── briefs/
│   └── assets/
├── campaigns/         # campaign-manager output
│   └── campaigns.json
├── analytics/         # analytics output
│   └── daily/
│       └── YYYY-MM-DD.json
└── decisions/         # optimizer output
    └── actions.json
```

## Tech Stack

- **Orchestrator:** Shell + Claude Code skills (gstack-style SKILL.md)
- **App Development:** Kotlin + Gradle (template-based)
- **Testing:** Maestro (mobile UI testing)
- **Store Publish:** Google Play Developer API v3
- **Ad Platform:** Meta Marketing API v21.0
- **Attribution:** Adjust API
- **Creative Gen:** Runway/Kling for video, Flux/DALL-E for images
- **Market Data:** Sensortower MCP (already configured)

## Configuration

```yaml
# factory/config.yaml
company: apero
platform: android
category: photo_video_ai
monetization: in_app_advertising

targets:
  apps_per_month: 5
  monthly_ad_spend: 50000
  d0_roas_target: 1.0  # 100%

apis:
  sensortower: mcp      # already configured as MCP server
  meta_marketing: env   # META_ACCESS_TOKEN
  google_play: env      # GOOGLE_PLAY_SERVICE_ACCOUNT_JSON
  adjust: env           # ADJUST_API_TOKEN

creative_tools:
  video: runway          # or kling
  image: flux            # or dall-e

templates:
  kotlin_base: templates/android-photo-video/
```
