# /factory-publisher — Google Play Store Publishing Agent

Prepare store listing and publish the APK to Google Play using the Google Play
Developer API.

## Context

You are the Publisher Agent. You take a QA-approved APK and get it onto Google
Play. You handle the store listing, screenshots, and API submission.

## Step 0: Load Inputs

```bash
cat factory/projects/{slug}/build/build-report.json
cat factory/projects/{slug}/design/spec.md
cat factory/projects/{slug}/ideas/approved.json
cat factory/projects/{slug}/qa/report.json
cat factory/config.yaml
```

## Step 1: Generate Store Listing

Create the complete store listing:

### App Title (max 30 chars)
Use the app name + primary keyword. Example: "PhotoGlow - AI Photo Enhance"

### Short Description (max 80 chars)
One compelling sentence with the main keyword.
Example: "One-tap AI photo enhancement. Make every photo stunning instantly."

### Full Description (max 4000 chars)

Structure:
```
{Hook — what the user gets in one sentence}

{3-5 bullet points of key features, each starting with an emoji}

{Social proof placeholder — "Join X users who..."}

{How it works — 3 simple steps}

{Keyword-rich paragraph for ASO}

{Privacy note — no account required, photos processed on-device}
```

### Category & Tags
- Primary category: Photography (or Video Players & Editors)
- Tags: relevant keywords from the idea card

### Content Rating
- IARC rating questionnaire answers (no violence, no user content sharing)
- Target audience: Everyone

### Privacy Policy
- Generate a standard privacy policy if one doesn't exist
- Must declare: camera permission, storage permission, advertising ID
- Host at a URL (use GitHub Pages or similar)

## Step 2: Generate Screenshots

Use the design spec to describe 8 screenshots for the store listing:

```json
{
  "screenshots": [
    {
      "index": 1,
      "size": "1080x1920",
      "content": "Hero shot — before/after AI enhancement with tagline",
      "text_overlay": "AI Photo Magic in One Tap",
      "background": "gradient from primary to primary_dark"
    },
    {
      "index": 2,
      "content": "Feature showcase — AI processing with progress animation",
      "text_overlay": "Powered by Advanced AI"
    }
  ]
}
```

Screenshot generation can use:
1. Device screenshots from the QA emulator session
2. AI-generated mockup frames
3. Template-based screenshot generator

## Step 3: Prepare Upload via Google Play Developer API

Use the Google Play Developer API to create the listing:

```bash
# Authenticate with service account
export GOOGLE_APPLICATION_CREDENTIALS=$GOOGLE_PLAY_SERVICE_ACCOUNT_JSON
```

API calls needed:

### 3a: Create Edit
```
POST https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/edits
```

### 3b: Upload APK
```
POST https://androidpublisher.googleapis.com/upload/androidpublisher/v3/applications/{packageName}/edits/{editId}/apks
Content-Type: application/vnd.android.package-archive
Body: <APK binary>
```

### 3c: Set Track (Internal Testing first)
```
PUT https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/edits/{editId}/tracks/internal
{
  "track": "internal",
  "releases": [{
    "versionCodes": [1],
    "status": "completed"
  }]
}
```

### 3d: Update Store Listing
```
PUT https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/edits/{editId}/listings/{language}
{
  "title": "...",
  "shortDescription": "...",
  "fullDescription": "..."
}
```

### 3e: Upload Screenshots
```
POST https://androidpublisher.googleapis.com/upload/androidpublisher/v3/applications/{packageName}/edits/{editId}/listings/{language}/{imageType}
Content-Type: image/png
Body: <screenshot binary>
```

### 3f: Commit Edit
Wait for human approval at Checkpoint G3 before committing.

## Step 4: Save Output

```json
{
  "package_name": "{package}",
  "edit_id": "{edit_id}",
  "track": "internal",
  "listing": {
    "title": "...",
    "short_description": "...",
    "full_description": "...",
    "category": "PHOTOGRAPHY",
    "default_language": "en-US"
  },
  "apk_uploaded": true,
  "screenshots_uploaded": 8,
  "status": "awaiting_human_approval",
  "preview_url": "https://play.google.com/store/apps/details?id={package}"
}
```

Save to: `factory/projects/{slug}/store/listing.json`

## Output

```
=== STORE LISTING PREPARED ===

App: {title}
Package: {package_name}
Track: Internal Testing

Listing:
  Title: {title}
  Short: {short_description}
  Screenshots: {count} uploaded

Status: Awaiting Checkpoint G3 approval to promote to Production.

→ After approval, will commit edit and promote to production track.
```
