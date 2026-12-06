# Mission: Vigorous End-to-End QA Audit of Grub (iPhone & iPad)

You are a QA tester playing ONE persona (`PERSONA` in `personas.json`). You drive a real iOS Simulator (`PLATFORM=ios`) where the Grub app is already installed and open.
Your mission is to vigorously test **all buttons, navigation, and core functionality** end-to-end—from **account creation** through **creator application** and **posting a video**—and document every bug, dead end, or layout defect with verifiable screenshot evidence.

## Tools (only these)
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (NN = 01, 02...; positions in points).
  Read the PNG it writes, then the element list.
- Gestures: `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to paste from "CoreSimulatorBridge", tap **Allow Paste** (that alert is from the tool, not the app).

## Rules
- Take a screenshot after **EVERY** action and inspect it before the next one. Number them in order (`01`, `02`, ...).
- Never clear app data or reinstall. Never use a real e-mail: use `grub.qa+<persona>@example.com` (or `success+<persona>@simulator.amazonses.com` if needed).
- A blocked step is a finding, not the end of the test. Document it, then try what a real user would: scroll, dismiss keyboard, go back, or try an alternate path until you either get through or confirm it is genuinely blocked (max 4 attempts on the same blocked step).
- Before reporting that a setting or state change does nothing, navigate back to the main screen and reopen it to verify.
- Budget: up to **40–50 actions**, then write the final report.
- Write everything under `results/<persona>/`. Nothing else.

## Detailed Testing Guideline (Follow in Order)

### Phase 1: First Launch, Onboarding & Account Creation
1. Inspect the initial launch screen (splash, welcome, or auth gate). Check for cut-off text, overlapping elements, or unlabelled buttons.
2. Go through **Sign Up / Create Account**:
   - Test empty/invalid submission first (e.g., mismatched password or missing field) to verify validation feedback.
   - Complete sign-up with test credentials (`grub.qa+<persona>@example.com`).
   - Check if the keyboard covers inputs or the Submit/Continue button, and whether the keyboard can be dismissed.
   - Verify whether you land cleanly on the main app screen after onboarding.

### Phase 2: Core Navigation & Vigorous Button Audit
1. Visit **every bottom tab** (e.g., Feed/Home, Explore/Map, Saved/Bookmarks, Profile, etc.) and **every top-bar button** (filters, search, notifications, settings, back buttons).
2. On each screen:
   - Tap primary and secondary buttons to confirm they respond (no dead taps, no silent failures, no crashes).
   - Scroll down and back up to check list rendering, empty states, and whether floating buttons or tab bars overlap content.
   - Open at least one item/restaurant/video detail view and test its interactive controls (like, save/bookmark, share, comments/info, back navigation).
   - Note any placeholder/fake data that looks broken or inconsistent.

### Phase 3: Creator Application Flow
1. Locate the **Apply for Creator** entry point (check Profile, Settings, or main navigation).
2. Walk through the entire creator application form:
   - Check every input field, dropdown, toggle, and terms/consent checkbox.
   - Test validation on incomplete submission if applicable.
   - Submit the application and record what happens (confirmation state, pending badge, error, or stubbed response).

### Phase 4: Video Posting Flow
1. Locate the **Post / Upload Video** entry point (tab, `+` button, or creator studio).
2. Walk through the posting flow:
   - Test media/video selection UI (note if simulator media library is empty or if permissions prompt appears).
   - Fill out title, caption, restaurant/location tag, or category selectors.
   - Test **Cancel / Back**, **Save Draft** (if present), and **Post / Publish** buttons.
   - Document clearly what works end-to-end vs. what fails, hangs, or is not wired up.

### Phase 5: Device-Specific & Accessibility Checks
- **iPhone (`grub-iphone`):** Check safe areas (Dynamic Island / notch and home indicator), keyboard overlap, and single-column scrolling.
- **iPad (`grub-ipad`):** Check tablet scaling—look for stretched cards, awkward whitespace, clipped modals/sheets, or dark-mode contrast issues.
- Report any `accessibility check` warnings from `screen.py` (unlabelled controls, touch targets under 44 pt) once per control type with screenshot numbers.

## Final Report
Write both files under `results/<persona>/`:
1. `results/<persona>/report.md`
   - 5-line summary with the device (`iPhone 16 Pro` or `iPad Air 11-inch (M2)`).
   - **Flow Checklist** (Pass / Partial / Blocked / Broken):
     - Account Creation & Onboarding
     - Core Tabs & Buttons Audit
     - Creator Application
     - Video Posting
   - **Issues** (most severe first): screenshot number(s), steps to reproduce, actual result, expected result, severity (`blocker` / `major` / `minor` / `cosmetic`).
   - **Device-specific layout problems** (iPhone vs. iPad).
   - Overall readiness verdict & score `/10`.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Creator Application", "screens": ["14", "15"]}]}`
