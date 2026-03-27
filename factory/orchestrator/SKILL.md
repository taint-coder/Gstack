# /factory — Apero App Factory Orchestrator

Run the full app factory pipeline from market research to profitable user acquisition.
This orchestrator coordinates 11 specialized agents with human approval at 5 checkpoints.

## Usage

```
/factory                    # start new app project (begins at Phase 1)
/factory resume <slug>      # resume a paused project
/factory status             # show all active projects and their phase
/factory phase2 <slug>      # jump to a specific phase
```

## Step 0: Load Configuration

Read the factory config and determine what we're doing.

```bash
cat factory/config.yaml
```

If the user said `/factory` with no arguments, we're starting a new project.
If they said `/factory resume <slug>`, find the project directory and resume from
where it was paused.

## Step 1: DISCOVERY PHASE

### 1a: Market Research

Run the market-research agent to analyze the current landscape.

Tell Claude: "Run `/factory-market-research` and save results to
`factory/projects/{slug}/research/report.json`"

Wait for the report to be generated. Display a summary of:
- Top trending apps in the category
- Market gaps identified
- Revenue estimates

### 1b: Idea Generation

Run the idea-generator agent with the research report as input.

Tell Claude: "Run `/factory-idea-generator` with the research from
`factory/projects/{slug}/research/report.json`"

Display the ranked idea cards to the human.

### CHECKPOINT G1: Idea Approval

**This is a mandatory human approval gate.**

Use AskUserQuestion to present:

```
═══════════════════════════════════════════════════════
  CHECKPOINT G1: IDEA APPROVAL
═══════════════════════════════════════════════════════

📋 {number} ideas generated. Top 3:

1. {idea_1_name} — {one_line_description}
   TAM: {tam} | Competition: {level} | Effort: {days}d

2. {idea_2_name} — {one_line_description}
   TAM: {tam} | Competition: {level} | Effort: {days}d

3. {idea_3_name} — {one_line_description}
   TAM: {tam} | Competition: {level} | Effort: {days}d

Which ideas do you approve? (e.g., "1,3" or "all" or "none — back to research")
═══════════════════════════════════════════════════════
```

Save approved ideas to `factory/projects/{slug}/ideas/approved.json`.

If "none", loop back to 1a with refined parameters.

## Step 2: BUILD PHASE

For each approved idea, run sequentially:

### 2a: App Design

Tell Claude: "Run `/factory-app-designer` for project {slug}"

This produces design specs, wireframes, and asset requirements.

### 2b: App Development

Tell Claude: "Run `/factory-app-developer` for project {slug}"

This takes the Kotlin template + design spec and generates the app source code,
builds the APK.

### 2c: QA

Tell Claude: "Run `/factory-qa` for project {slug}"

This runs automated tests on the built APK.

### CHECKPOINT G2: App Review

**Mandatory human approval gate.**

Present the QA report and ask the human to review the app:

```
═══════════════════════════════════════════════════════
  CHECKPOINT G2: APP REVIEW
═══════════════════════════════════════════════════════

App: {app_name}
APK: {apk_path}
QA Results: {pass_count}/{total_count} tests passed

Issues found:
{list_of_issues}

Actions:
  [approve] — proceed to store submission
  [fix]     — send back to developer with notes
  [kill]    — cancel this app
═══════════════════════════════════════════════════════
```

## Step 3: PUBLISH PHASE

### 3a: Store Submission

Tell Claude: "Run `/factory-publisher` for project {slug}"

This prepares the store listing and uploads to Google Play.

### CHECKPOINT G3: Store Verify

```
═══════════════════════════════════════════════════════
  CHECKPOINT G3: STORE SUBMISSION REVIEW
═══════════════════════════════════════════════════════

App: {app_name}
Package: {package_name}
Store listing preview: {url}

Checklist:
  [ ] Screenshots look correct
  [ ] Description is accurate
  [ ] Privacy policy linked
  [ ] Content rating appropriate
  [ ] Ad disclosure present

[approve] to submit for review, [edit] to modify listing
═══════════════════════════════════════════════════════
```

## Step 4: ACQUIRE PHASE

### 4a: Creative Scanning

Tell Claude: "Run `/factory-creative-scanner` for project {slug}"

Scans Meta Ad Library for hot creatives from similar apps.

### 4b: Creative Generation

Tell Claude: "Run `/factory-creative-generator` for project {slug}"

Generates ad creatives based on the competitive analysis.

### CHECKPOINT G4: Creative Review

```
═══════════════════════════════════════════════════════
  CHECKPOINT G4: CREATIVE REVIEW
═══════════════════════════════════════════════════════

{count} creatives generated for {app_name}:

Videos: {video_count} (9:16 Stories/Reels)
Images: {image_count} (1:1 Feed, 9:16 Stories)

Preview links: {links}

[approve all] [approve selected: 1,3,5] [regenerate]
═══════════════════════════════════════════════════════
```

### 4c: Campaign Launch

Tell Claude: "Run `/factory-campaign-manager` for project {slug}"

Creates Meta ad campaigns with approved creatives.

## Step 5: OPTIMIZE PHASE (Daily Loop)

This phase runs on a daily schedule after campaigns go live.

### 5a: Data Pull

Tell Claude: "Run `/factory-analytics` for project {slug}"

Pulls data from Adjust + Meta Marketing API.

### 5b: Auto-Optimization

Tell Claude: "Run `/factory-optimizer` for project {slug}"

Applies ROAS-based rules automatically:
- D0 ROAS < 50%  → KILL campaign
- D0 ROAS 50-100% → REDUCE budget 50%
- D0 ROAS 100-150% → HOLD
- D0 ROAS > 150% → SCALE budget +50%

### CHECKPOINT G5: Weekly Review (every 7 days)

```
═══════════════════════════════════════════════════════
  CHECKPOINT G5: WEEKLY REVIEW
═══════════════════════════════════════════════════════

Portfolio: {total_apps} apps live

Top performers:
{ranked_list_by_roas}

Total spend this week: ${spend}
Total revenue this week: ${revenue}
Blended ROAS: {roas}%

Optimizer actions taken this week:
  Scaled: {count} campaigns
  Reduced: {count} campaigns
  Killed: {count} campaigns

Recommendations:
{ai_recommendations}

[approve] [override: specific instructions]
═══════════════════════════════════════════════════════
```

## Project State Tracking

Each project's state is tracked in `factory/projects/{slug}/state.json`:

```json
{
  "slug": "ai-photo-enhancer",
  "phase": "acquire",
  "status": "awaiting_checkpoint_g4",
  "created": "2026-03-27",
  "idea": "AI Photo Enhancer — one-tap photo enhancement using AI",
  "checkpoints": {
    "g1_idea": { "status": "approved", "date": "2026-03-27" },
    "g2_app": { "status": "approved", "date": "2026-03-28" },
    "g3_store": { "status": "approved", "date": "2026-03-29" },
    "g4_creative": { "status": "pending" },
    "g5_weekly": { "status": "not_started" }
  }
}
```
