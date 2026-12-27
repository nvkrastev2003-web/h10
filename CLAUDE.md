# h10

Personal fitness web app for one person. The owner isn't a developer and works from an iPhone: do everything yourself, keep replies short, and say exactly what to tap to test.

## How it works
- One file, `index.html`, plain HTML, CSS and JS. No build step, no libraries.
- GitHub Pages serves `main`. A push to `main` is a release.
- It runs in Bluefy on iPhone, because Safari has no Web Bluetooth.
- Polar H10: standard heart rate service, plus Polar's own service (fb005c80…) for ECG at 130 Hz.
- Four tabs: Train, Plan, Food, Me.
- Storage: `localStorage.me` holds the stats, `localStorage.plan` the workout plan and what's done. IndexedDB `h10` (version 3) has `s` (session summaries), `raw` (data in pieces), `m` (meals) `p` (meal photos; repeated meals share one through `pic`) and `w` (weight by day). `me.kg` follows the newest weight.
- Photo calories: the browser calls Anthropic's API directly with the owner's own key. `localStorage.ai` holds the key, `localStorage.aiUse` this month's cost. Never put the key in the repo, a log or a backup file.

## Status
Confirmed by the owner on the real strap in Bluefy (December 2026): heart rate, ECG, reconnecting, screen staying on, saved sessions, file export and alert beeps. Also confirmed there: meals, photo calories, eat again, and backup and restore. Not yet confirmed: a planned workout with the strap, and the weight chart.

## Next, one at a time, waiting for an OK after each
1. Meals: done
2. Fridge: amounts go down when a meal is logged, and come back if it's deleted
3. Weight chart with a 7-day average: built, waiting for the owner's OK
4. Daily calorie and protein targets from the stats
5. An editable 7-day menu
6. Backup: done. Anything new that gets stored must be added to it, except the Anthropic key

## Rules
- This repo is public. Never commit personal stats, health data, photos, names or keys.
- Work only in this repo. Never open, change or link to any other repo of the owner.
- Data stays on the phone. One exception, agreed with the owner in December 2026: meal photos picked when adding a meal, and the amount typed with them, go to Anthropic to estimate calories. No accounts, servers, analytics or outside scripts.
- An update must never wipe saved data. Raise the IndexedDB version and migrate.
- No calorie deficit under 18 or with a BMI under 20.5, and no target below BMR.
- Show calories as estimates. Never present the ECG as medical.
- Test with a fake `navigator.bluetooth` before each push.
- Ask before anything that costs money.
