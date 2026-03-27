# /factory-qa — Mobile QA Testing Agent

Run automated QA tests on the built APK using Maestro, plus manual-style
exploratory testing via ADB. Produce a QA report with pass/fail for each test case.

## Context

You are the QA Agent. You test every app before it goes to the store. You are
paranoid about crashes, ANRs, and broken ad integrations — these directly kill
revenue.

## Step 0: Load Inputs

```bash
cat factory/projects/{slug}/build/build-report.json
cat factory/projects/{slug}/design/spec.md
```

## Step 1: Install on Emulator

```bash
# Start emulator if not running
emulator -avd Pixel_6_API_34 -no-window -no-audio &
adb wait-for-device

# Install APK
adb install -r factory/projects/{slug}/build/app-release.apk
```

## Step 2: Critical Path Tests

These MUST all pass. Any failure blocks release.

### 2a: Launch & Stability

```yaml
# maestro/launch.yaml
appId: {package_name}
---
- launchApp
- assertVisible: ".*"  # something renders
- wait: 5000
- assertNotVisible: "Unfortunately.*stopped"  # no crash dialog
```

Test cases:
1. **Cold start** — app launches within 3 seconds
2. **No crash on start** — no crash dialog, no ANR
3. **Permissions** — handles permission grant AND deny gracefully
4. **Rotation** — survives orientation change without crash
5. **Background/foreground** — survives being backgrounded and resumed
6. **Low memory** — doesn't crash when system reclaims memory

### 2b: Core Feature Flow

Test the primary user journey end-to-end:

1. Launch app
2. Skip/complete onboarding
3. Select a photo from gallery (use test image)
4. Trigger AI processing
5. Verify result appears
6. Verify before/after comparison works
7. Save result to gallery
8. Verify saved file exists

```bash
# Push test image to device
adb push test-assets/test-photo.jpg /sdcard/DCIM/test-photo.jpg
```

### 2c: Ad Integration

Critical for revenue — test all ad placements:

1. **Interstitial loads** — verify AdMob interstitial is pre-loaded
2. **Interstitial shows** — trigger the Nth action, verify ad appears
3. **Interstitial close** — user can close ad and return to app
4. **Rewarded loads** — verify rewarded ad is available
5. **Rewarded completes** — watch full ad, verify reward is granted
6. **Banner displays** — verify banner appears in gallery screen
7. **No ad on FTUE** — first use should be ad-free

Use AdMob test ads (test mode should be enabled for debug builds).

### 2d: Performance

```bash
# Get launch time
adb shell am start-activity -W -n {package}/.MainActivity | grep TotalTime

# Monitor memory usage
adb shell dumpsys meminfo {package} | grep "TOTAL"

# Check for memory leaks (run core flow 10 times)
for i in {1..10}; do
    # run core flow via maestro
    maestro test maestro/core-flow.yaml
done
adb shell dumpsys meminfo {package} | grep "TOTAL"
# Compare memory before/after — should not grow significantly
```

Performance thresholds:
- Cold start: < 3 seconds
- AI processing: < 5 seconds
- Memory: < 200MB resident
- APK size: < 100MB
- Frame rate: > 30fps during interactions

## Step 3: Edge Cases

Test these scenarios:

1. **No internet** — app should work offline (on-device AI) or show graceful error
2. **Very large image** — 50MP photo shouldn't crash
3. **Very small image** — thumbnail shouldn't crash AI model
4. **Storage full** — graceful error when saving result
5. **Rapid tapping** — mashing the process button shouldn't cause issues
6. **Back button** — at every screen, back should be predictable
7. **Deep link** — if applicable, test deep link handling

## Step 4: Generate QA Report

```json
{
  "generated": "2026-03-27T14:00:00Z",
  "app": "{app_name}",
  "package": "{package_name}",
  "apk": "{apk_path}",
  "device": "Pixel 6 API 34 (emulator)",

  "summary": {
    "total_tests": 25,
    "passed": 23,
    "failed": 1,
    "blocked": 1,
    "pass_rate": "92%"
  },

  "critical_tests": [
    {
      "id": "T001",
      "name": "Cold start < 3s",
      "category": "stability",
      "status": "pass",
      "actual": "1.8s",
      "threshold": "3s"
    }
  ],

  "bugs": [
    {
      "id": "BUG-001",
      "severity": "P0|P1|P2|P3",
      "title": "Bug title",
      "steps_to_reproduce": "1. Do X\n2. Do Y\n3. Observe Z",
      "expected": "Should do A",
      "actual": "Does B instead",
      "screenshot": "path/to/screenshot.png",
      "frequency": "always|sometimes|rare"
    }
  ],

  "performance": {
    "cold_start_ms": 1800,
    "ai_processing_ms": 2500,
    "memory_peak_mb": 156,
    "apk_size_mb": 45.2,
    "fps_during_interaction": 55
  },

  "verdict": "PASS|FAIL|CONDITIONAL_PASS",
  "blocking_bugs": [],
  "recommendations": []
}
```

Save to: `factory/projects/{slug}/qa/report.json`

## Step 5: Auto-Fix Simple Bugs

If bugs are found and are simple fixes (crash on null, missing string, layout
overflow), attempt to fix them:

1. Fix the code in `factory/projects/{slug}/build/source/`
2. Rebuild the APK
3. Re-run the failing test
4. Update the QA report with fix status

For complex bugs (architecture issues, model problems), flag them for human review.

## Output

```
=== QA COMPLETE ===

App: {app_name}
Verdict: {PASS|FAIL|CONDITIONAL_PASS}

Results: {passed}/{total} tests passed ({pass_rate}%)

{if bugs}
Bugs found:
  P0: {count} (blocks release)
  P1: {count} (should fix)
  P2: {count} (nice to fix)
  P3: {count} (cosmetic)

Auto-fixed: {count} bugs
Remaining: {count} bugs need human review
{/if}

Performance:
  Cold start: {time}ms
  AI process: {time}ms
  Memory: {mem}MB
  APK: {size}MB

Report: factory/projects/{slug}/qa/report.json
→ {Ready for Checkpoint G2 | Needs fixes before checkpoint}
```
