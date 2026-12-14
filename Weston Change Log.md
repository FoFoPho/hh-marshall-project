# Weston's Review Changes - Change Log

Purpose: record every change made from Weston Prestage's review notes, with the original state, so Jake can have anything put back the way it was.

Source: Weston's email, Tue 11/17/2026 8:50 AM ("These are the errors I could see on my watch through").
Baseline before any Weston change: git commit `0b3f3fe` on main (all site text/content). Restore a file with `git checkout 0b3f3fe -- <file>`.
Video baseline: Module 1 EN v3 (YouTube KJMhsUdbdo4), ES v3 (6mGEWakqWEk).

STATUS: Forrest gave the go-ahead Dec 14 2026. Items 3, 4 and 5 applied on the site, audio included; video items 1 and 2 are live in Module 1 v4 (EN ruz5abqzyEY, ES jwGvbwuiWLg).

| # | Module | Weston's note | Proposed change | Status | Original (to revert) | New |
|---|--------|---------------|-----------------|--------|----------------------|-----|
| 1 | M1 video | 1:34 can't see the stop sign | Re-frame/replace shot (stop sign cut off at right edge) | Proposed | - | - |
| 2 | M1 video | 4:45 suddenly flips to old timey | Smooth the transition into the pre-1970 scene | Proposed | - | - |
| 3 | M5 practical | Says "review the animation" but there is none | Reword text to "photos/training examples" (EN+ES); VO audio needs re-record | Proposed | see git 0b3f3fe `content/modules.json` M5 practical.text | - |
| 4 | M6 practical | Photo 7 of 8 is a forklift in a yard, unrelated | Swap photo-07 for an electrical-themed "safe" photo | Proposed | `static/practical/m6/photo-07.jpg` (forklift in yard, answer: safe) | - |
| 5 | M11 practical | Section 4 says "review the animation" but there is none | Reword item 3 and 4 text to remove "animated" (EN+ES); VO audio needs re-record | Proposed | see git 0b3f3fe `content/modules.json` M11 practical.text | - |

## Applied changes (append here as they happen: date, file, commit, before/after)

| Date | Item | File | Before | After |
|---|---|---|---|---|
| 2026-12-14 | 4 (also Charlie #15) | `static/practical/m6/photo-07.jpg` | forklift in yard, forks over the yellow line (answer: safe) | Shot 65, coiled cord going back on its hook (answer: safe). Revert: `git checkout 64a4cb3 -- static/practical/m6/photo-07.jpg` |
| 2026-12-14 | 3 | `content/modules.json` M5 practical text (EN+ES) | "animated scenarios", "animated machine-jam scenario", "animated locked-out machine" | word "animated/animado" removed. Audio re-recorded and live Dec 14 |
| 2026-12-14 | 5 | `content/modules.json` M11 practical text (EN+ES) | "animated welding...", "an animated dangerous spill or leak" | "the welding... examples", "the dangerous spill or leak example". Audio re-recorded and live Dec 14 |
| 2026-12-14 | same wording, not flagged | `content/modules.json` M12 "animated scenarios", M8 "or short videos" | as quoted | removed. Audio re-recorded and live Dec 14 |
