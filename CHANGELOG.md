# Changelog

## Unreleased

- Recalibrated `activityFactor` (`1.25–2.10` with piecewise curve for high daily step counts and training), added an `+8%` athletic BMR adjustment when `muscular` is enabled, and raised high-calorie portion scaling (`PORTION_SCALE` up to `2.3`, `650 g` scalable cap) for 3,800–4,200 kcal plans.
- Added an optional `customTdee` calibration input (`#sCustomTdee`, tucked inside collapsed `#personalSettings` to keep Step 1 uncluttered) and a one-click `Apply` button on Step 5 adaptive feedback.
- Fixed reachability for all dairy products (manual selection for milk, kefir, ryazhanka, yogurt, sour cream, and cream), reclassified sweet curd mass (`d13`) as a sweet, opened `vp07`–`vp12` and plant-based dishes (`m02`, `m13`, `m16`) where appropriate, fixed dark chocolate (`s01`) on vegan diets, and added missing gluten exclusions on cheesecake (`s11`) and Kinder Bueno (`s42`).
- Added diet type, fiber, and unit selection to the custom-product form, and aligned `sanitizeCustomProduct` bounds (`950` kcal, proper `cb` fallback).
- Enforced `maxPerWeek` product limits across single-day duplicates, day regeneration, and copy-day-to-week actions.
- Fixed client-mode swap portion units (`ml` / `g dry` / `g raw`), 1 g rounding for calorie-dense swaps, `calculationAge` in the BMR formula tooltip, and suppressed numeric targets/forecasts when medical safety blocks calculation.
- Hid `#personalSettings` and guarded settings handlers in locked client links; hid the training promo banner in client mode; switched `.tiles` to a 5-column desktop grid; added a plain-text shopping list copy button (`#btnCopyShop`).
- Stream-bounded `DecompressionStream` hash decoding (`decompressWithLimit`) against zip-bomb payloads, synced `?v=51` cache-busting across all CSS/JS assets in `index.html` and `sw.js`, removed the redundant startup `alert()`, and expanded EN translations and regression tests.
- Preserve effective exclusions in client links and disable swaps on older links.
- Keep underage and invalid ages visible and block automated generation while the age is outside the supported range.
- Align manual selection with calculation, shopping and printing. Store built-in exclusion tags on food records.
- Validate imported programs before replacing the open profile and preserve legacy exclusions.
- Report portions with estimated quality values and document the first source-verified entries.
- Cover the full client flow in Chromium, including PDF generation.

### Security

- Closed DOM XSS through imported meal times: all time labels are bounded, normalized, and escaped in the app and print view.
- Replaced broad object merging during JSON/hash import with explicit allowlists and range validation.
- Limited compressed and raw shared payload sizes.
- Reduced simplified-view links: they no longer contain the client name, waist, medical screening, weight history, or check-ins.
- A simplified-view link can no longer unlock specialist controls and is explicitly described as a bearer link, not authorization.
- Opening a shared link no longer silently overwrites the browser's saved profile.

### Privacy and reliability

- Added visible local-storage failure reporting and controls to save or delete the local copy.
- JSON backups now include the specialist note, completion checklist, active day, and UI mode.
- Added explicit warnings before copying full-profile links.

### Accessibility and PWA

- Corrected field grouping and tab roles, removed labels containing multiple labelable controls, and fixed a generic ARIA label.
- The service worker now deletes only caches owned by this app.
- Offline app-shell fallback is limited to document navigation; missing scripts and images return an error.

### Tests and documentation

- Added negative tests for hostile imported times and state, simplified-link data minimization, non-overwriting link imports, cache isolation, and navigation-only fallback.
- Documented privacy, the portable JSON format, browser support, and food-data provenance limits.
