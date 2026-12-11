# ASCEND 3.3 — Personal workspace

ASCEND 3.3 builds on the existing ASCEND 3.2 local-first app. It keeps the original routines, wellness notes, wardrobe, collection, goals, theme controls and JSON backup flow, while adding an interactive guide library and persistent personalization.

## Run it

This is a static browser app with no build step and no backend.

1. Extract the ZIP file.
2. Open `index.html` in a modern browser, or publish the folder to a static host such as GitHub Pages.
3. The first visit opens a six-step setup tutorial. Complete it once; it will not automatically reopen on later visits.
4. To replay it, open **Settings → Replay tutorial**.

## What is new in 3.3

- **Personalization:** select multiple interests and set exactly one Main Focus from those selected interests.
- **Personalized overview:** show the Main Focus, related guide recommendations, recent guides and secondary interests. Dashboard sections can be toggled in **My focus**.
- **Guide library:** 13 structured guides covering skin care, haircare, grooming, sleep, movement, style, confidence and personal development.
- **Actionable guides:** each guide includes an overview, context, recommended approach, morning/evening ideas where relevant, steps, mistakes to avoid, realistic expectations, support guidance and related topics.
- **Persistent progress:** check off guide steps, save guides, revisit recently opened guides and review completed or in-progress guides.
- **First-run tutorial:** six stages for welcome, interests, Main Focus, dashboard setup, feature walkthrough and completion. It is shown once and can be replayed manually.
- **Settings integration:** edit interests and priorities later without restarting onboarding.
- **Future photo feature:** architecture notes are included, but no image uploader, scanner, AI claim, API endpoint or image storage is active.
- **Preserved features:** routines, wellness, grooming notes, style, goals, product collection, progress, light/dark themes, reduced motion and backup import/export remain in the app.

## Files

- `index.html` — application shell and script/style loading.
- `styles.css` — original ASCEND 3.2 visual system.
- `app.js` — original application behavior and local data migration.
- `guide-catalog.js` — structured guide content.
- `v3.js` — V3.3 personalization, onboarding, navigation additions and progress behavior.
- `v3.css` — responsive V3.3 interface additions.
- `docs/PHOTO-ANALYSIS-ARCHITECTURE.md` — future photo feature design and privacy requirements.
- `docs/TEST-CHECKLIST.md` — manual acceptance checklist.

## Data and privacy

- Existing app data remains in `localStorage` under `ascend-progress-v1`; V3.3 extends that data structure rather than replacing it.
- Personalization, onboarding completion, guide step progress, saved guides and recent guides are stored locally in the same browser.
- No account, analytics, server, AI model, photo upload or image storage is included.
- Use **Settings → Export a backup** before clearing browser data or changing browsers. Import an ASCEND JSON backup from the same section.
- The app's editorial photographs still load from Unsplash and therefore need an internet connection. Core functionality works without those images.

## Health and wellbeing content

Guides are general educational information, not diagnoses or personalized medical advice. They avoid appearance scoring, body comparisons, extreme exercise targets and guaranteed outcomes. For persistent, painful or concerning symptoms, ask a trusted adult and a qualified healthcare professional.

## Compatibility

The project is intentionally kept as a static vanilla-JavaScript app so it can run without a package manager, build pipeline or backend. No existing main-branch code is modified by this ZIP workflow.
