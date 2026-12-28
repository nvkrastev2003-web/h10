# h10

Personal fitness web app for one person. The owner isn't a developer and works from an iPhone: do everything yourself, keep replies short, and say exactly what to tap to test.

## How it works
- One file, `index.html`, plain HTML, CSS and JS. No build step, no libraries.
- GitHub Pages serves `main`. A push to `main` is a release.
- It runs in Bluefy on iPhone, because Safari has no Web Bluetooth.
- Polar H10: standard heart rate service, plus Polar's own service (fb005c80…) for ECG at 130 Hz.
- Five tabs: Today, Train, Plan, Food, Me. The app opens on Today.
- Storage: `localStorage.me` holds the stats and walks by day, `localStorage.plan` the workout plan and what's done, `localStorage.lifts` the weight and reps per exercise and day, `localStorage.supp` the supplement list and ticks by day (those with calories are saved as meals with `sup`), `localStorage.menu` the food ideas and foods to leave out. IndexedDB `h10` (version 3) has `s` (session summaries), `raw` (data in pieces), `m` (meals) `p` (meal photos; repeated meals share one through `pic`) and `w` (weight by day). `me.kg` follows the newest weight.
- Photo calories: the browser calls Anthropic's API directly with the owner's own key. `localStorage.ai` holds the key, `localStorage.aiUse` this month's cost. Never put the key in the repo, a log or a backup file.

## Status
Confirmed by the owner on the real strap in Bluefy (December 2026): heart rate, ECG, reconnecting, screen staying on, saved sessions, file export and alert beeps. Also confirmed there: meals, photo calories, eat again, and backup and restore. Weight chart confirmed too. A guided workout with the strap was recorded and saved there too (28 December). Not yet confirmed: daily targets and food ideas.

## Next, one at a time, waiting for an OK after each
1. Meals: done
2. Fridge: amounts go down when a meal is logged, and come back if it's deleted
3. Weight chart with a 7-day average: done
4. Daily calorie and protein targets from the stats: built, waiting for the owner's OK. One goal choice under Me sets calories, protein and the plan's goal. Goals with muscle are mostly strength days (whole body, or upper and lower with 4 a week) with extra shoulders, chest and back, using a home gym (tower, bench, dumbbells, vest, ab wheel, sit-up and back extension machine, treadmill, punch bag, skip rope), which can be ticked off without the strap, plus a weekly walking and cardio goal that builds up to 150 minutes
5. An editable 7-day menu: built as food ideas scaled to the targets, waiting for the owner's OK
6. Backup: done. Anything new that gets stored must be added to it, except the Anthropic key
7. Strength log with last time and when to go heavier: built, waiting for the owner's OK. The advice for next time (`nextBit`, `liftSum`) shows after a workout, in the session and in Plan, and the guided workout asks once before saving a weight other than the planned one
8. Simpler, story-like screens: a guided workout (one set at a time, rest countdown, short recap; `localStorage.guide` is only a bookmark, so it is not backed up) and a Today screen (workout, food, walking, at most one reminder) and a weekly recap on Today (Sunday, and Monday for the week before) are built, waiting for the owner's OK
9. Pause and resume the plan (`plan.paused`; open workouts move by whole weeks), and Start fresh under Me to delete chosen data: built, waiting for the owner's OK
10. Quick add with estimates, a supplement list on Today with general when and how advice (`TAKE`, by preset id; the owner's own doses stay on the phone), and a faster cut (`me.fast`, at most 4 weeks, BMI 22 or more, 25% and 750 kcal at most, never below rest, then 2 weeks off): built, waiting for the owner's OK
11. Burn learned from logged meals and the weight trend (`me.adj`, separate for training and paused; weekly, small steps, at most 20% from the formula, never below rest, never lower for under 18 or BMI under 20.5): built, waiting for the owner's OK
12. Food list for photos (`foods` on a meal: each food with its unit, calories and protein; the total comes from it): built, waiting for the owner's OK and a try with real photos
13. Fasting days (`me.fd`: up to 3 weekdays with 8 eating hours; same calories and protein, no breakfast idea; off under 18 or BMI under 20.5; no very low calorie days): live, not yet confirmed
14. Suggest my week in the plan form: lifting, cardio, walks and fasting set together with a 7-day preview, fasting never on lifting days; Plan shows rest days too: built, waiting for the owner's OK
15. Live zones in the guided workout, and a heart rate view per session (line, time in each zone, worked out from `raw` with today's zones; also opened from Today and Plan): built, waiting for the owner's OK
16. Changing the plan keeps this week's done workouts and their ticks (`carry`, `settle`), keeps the day after easy when it would train the same muscles, and brings back once what an older version dropped (`adopt`, `plan.ad`): built, waiting for the owner's OK
17. A Home Screen widget with the day's food ideas (asked for; the route is not agreed yet)

## Look
- The tokens and scales are at the top of the styles in `index.html`: near-black background, quiet grey fills, one red main button per screen, selected things and bars in the text colour. No loose colours, sizes or spaces.
- Me is a list of closed rows with the main number on each (`goMe('w')` opens one). Food goes: targets, Add meal, meals, then the rest. Long explanations sit behind "How this works", but privacy, health and can't-be-undone warnings stay visible.
- The owner's polish brief (December 2026) runs in steps, each with its own OK: 1 tokens, red and top bar; 2 icons and phone details; 3 Food and Me; 4 Train and Plan; 5 motion. It changes looks only, never data or calculations. All five are live.
- Motion goes through `play(element, class, ms)`, so it runs once and never on a refresh.

## Rules
- This repo is public. Never commit personal stats, health data, photos, names or keys.
- Work only in this repo. Never open, change or link to any other repo of the owner.
- Data stays on the phone. One exception, agreed with the owner in December 2026: meal photos picked when adding a meal, and the amount typed with them, go to Anthropic to estimate calories. No accounts, servers, analytics or outside scripts.
- An update must never wipe saved data. Raise the IndexedDB version and migrate.
- No calorie deficit under 18 or with a BMI under 20.5, and no target below BMR.
- Show food amounts in cups, spoons, slices or pieces, and palm-size pieces for meat and fish. No grams: the owner can't picture them.
- Meals are loose suggestions: a short title, amounts one tap away, no recipes, soups included. The calorie and protein targets are what matters.
- Show calories as estimates. Never present the ECG as medical.
- Test with a fake `navigator.bluetooth` before each push.
- Ask before anything that costs money.
