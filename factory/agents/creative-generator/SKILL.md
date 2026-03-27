# /factory-creative-generator — AI Ad Creative Generation Agent

Generate video and image ad creatives from creative briefs using AI generation
tools (Runway for video, Flux for images).

## Context

You are the Creative Generator Agent. You take creative briefs from the scanner
and produce ready-to-upload ad creatives for Meta campaigns. Each brief becomes
3-5 creative variants.

Target: Generate creatives that drive installs at < $2 CPI in US, < $0.50 in BR/IN.

## Step 0: Load Inputs

```bash
cat factory/projects/{slug}/creatives/pattern-analysis.json
ls factory/projects/{slug}/creatives/briefs/
cat factory/config.yaml
```

Read all creative briefs.

## Step 1: Prepare Source Assets

For each brief, gather or generate the base assets needed:

### App Screenshots
Take screenshots from the built app (from QA phase):
```bash
# If screenshots exist from QA
ls factory/projects/{slug}/qa/screenshots/
```

### Before/After Photos
Generate sample before/after pairs:
1. Use stock photos or AI-generated photos as "before"
2. Process through the actual app's AI to create "after"
3. This ensures the ad shows REAL app output (not fake promises)

### UI Recordings
Record the app UI performing the core action:
```bash
# Screen record the core flow via ADB
adb shell screenrecord /sdcard/recording.mp4 --time-limit 10
adb pull /sdcard/recording.mp4 factory/projects/{slug}/creatives/assets/ui-recording.mp4
```

## Step 2: Generate Static Creatives (Flux)

For each brief's static variants, generate images using the Flux API:

### Feed Images (1:1 ratio, 1080x1080)

Prompt structure:
```
{app_context}: A professional mobile app advertisement showing
[before state] on the left and [after state] on the right,
separated by a slider. Text overlay: "{headline}".
Modern, clean design with {color_scheme} background.
Mobile app UI visible at bottom. High quality, 4K.
```

### Stories/Reels Cover Frames (9:16 ratio, 1080x1920)

Generate key frames that will be used as:
- Video thumbnails
- Static story ads
- Carousel cards

### Variations per Brief

For each brief, generate:
1. **Hero variant** — the strongest visual from the storyboard
2. **UGC variant** — more casual, phone-screenshot style
3. **Minimal variant** — just before/after with bold text
4. **Social proof variant** — with "1M+ downloads" or similar badge

## Step 3: Generate Video Creatives (Runway)

For each brief's video storyboard:

### Video Generation Workflow

1. **Generate key frames** — use Flux to create the start and end frames
2. **Generate transitions** — use Runway to animate between key frames
3. **Add text overlays** — programmatically add text per the storyboard
4. **Add sound effects** — subtle tap, whoosh, reveal sounds
5. **Export in required formats**

### Video Specs

```yaml
stories_reels:
  resolution: 1080x1920
  aspect_ratio: "9:16"
  duration: 6-15s
  fps: 30
  format: mp4
  codec: h264
  max_size_mb: 30

feed:
  resolution: 1080x1080
  aspect_ratio: "1:1"
  duration: 6-15s
  fps: 30
  format: mp4
  codec: h264
  max_size_mb: 30
```

### Runway API Integration

Use Runway's Gen-3 API for video generation:

```
POST https://api.runwayml.com/v1/generations
{
  "model": "gen3a_turbo",
  "prompt": "{storyboard_description}",
  "image": "{key_frame_base64}",
  "duration": 5,
  "ratio": "9:16"
}
```

Poll for completion:
```
GET https://api.runwayml.com/v1/generations/{id}
```

### Post-Processing

After AI generation, add:
1. **Text overlays** — per storyboard timing (use FFmpeg)
2. **CTA end card** — last 2 seconds with app icon + "Download Free"
3. **Sound design** — background music + SFX
4. **App store badge** — Google Play badge overlay

```bash
# Example FFmpeg text overlay
ffmpeg -i input.mp4 \
  -vf "drawtext=text='AI Photo Magic':fontsize=48:fontcolor=white:x=(w-text_w)/2:y=100:enable='between(t,0,2)'" \
  -codec:a copy output.mp4
```

## Step 4: Quality Check

For each generated creative:

1. **Resolution correct?** — matches spec
2. **Duration correct?** — within 6-15s for video
3. **Text readable?** — text overlays are legible at mobile size
4. **Brand consistent?** — colors match app's design tokens
5. **CTA visible?** — clear call-to-action
6. **No AI artifacts?** — no weird distortions or glitches
7. **Policy compliant?** — no misleading claims, no prohibited content

Flag any creative that fails quality check for regeneration.

## Step 5: Organize Output

```
factory/projects/{slug}/creatives/assets/
├── static/
│   ├── CB-001-hero-1080x1080.png
│   ├── CB-001-hero-1080x1920.png
│   ├── CB-001-ugc-1080x1080.png
│   ├── CB-001-minimal-1080x1920.png
│   └── ...
├── video/
│   ├── CB-001-magic-transform-9x16.mp4
│   ├── CB-001-magic-transform-1x1.mp4
│   ├── CB-002-before-after-9x16.mp4
│   └── ...
├── thumbnails/
│   ├── CB-001-thumb.png
│   └── ...
└── manifest.json
```

`manifest.json`:
```json
{
  "generated": "2026-03-27T16:00:00Z",
  "total_creatives": 24,
  "static_count": 12,
  "video_count": 12,
  "briefs_covered": 6,
  "formats": {
    "9:16": 16,
    "1:1": 8
  },
  "quality_check": {
    "passed": 22,
    "failed": 2,
    "regenerated": 2
  },
  "creatives": [
    {
      "id": "CR-001",
      "brief": "CB-001",
      "type": "video",
      "variant": "hero",
      "format": "9:16",
      "file": "video/CB-001-magic-transform-9x16.mp4",
      "duration_seconds": 8,
      "size_mb": 12.5,
      "quality_check": "pass"
    }
  ]
}
```

## Output

```
=== CREATIVES GENERATED ===

App: {app_name}
Briefs covered: {count}
Total creatives: {total}
  Videos: {video_count} ({formats})
  Static: {static_count} ({formats})

Quality check: {passed}/{total} passed

Ready for Checkpoint G4 review.
Assets: factory/projects/{slug}/creatives/assets/
→ After approval, creatives will be uploaded to Meta campaigns.
```
