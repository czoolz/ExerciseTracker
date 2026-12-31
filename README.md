# Exercise Tracker (phone)

The phone part of Exercise Reminder: a month calendar of the exercises and protein you log,
stored on the phone only. Works offline once installed.

**Open:** https://czoolz.github.io/ExerciseTracker/ in Chrome on Android, then ⋮ → Install app.

- **+ Exercise**: pick from your full exercise list (scrolls; typing narrows it; ✕ clears
  the form) or type a new one, then reps or seconds, amount, optional weight (lb or kg; empty
  = bodyweight) and sets, then Log.
  Logs to the selected day (tap a day on the calendar to back-fill).
- **Bike rides**: an exercise named like "Bike Ride" or "Cycling" asks for distance (mi or
  km) and time instead of reps, weight and sets. The day shows the distance, time, average
  speed and the month's ride count and total, and the calendar day gets a 🚲.
- **Disc golf**: an exercise with "disc golf" in its name (e.g. "Disc Golf Round") puts a 🥏
  on that calendar day and in its panel.
- **Eccentric / Chains**: tick either when logging; each has an optional weight. They show
  in smaller text under the set, and sets with different extras get their own line.
- **Day panels**: one panel per exercise; sets with different reps or weights get their own
  line inside it, each with its own ✕.
- **+ Protein**: grams for the selected day.
- **Creatine**: +2.5 g, +5 g or +10 g for the selected day (at most 10 g a day).
- **Calendar**: days with more than 5 sets turn green; 10 or more get a gold ★.
- **Body-part colors**: exercises and calendar dots are colored Legs (green), Arms (sky
  blue), Shoulders (orange), Back (blue), Core (yellow), Chest (red), Other (gray). The
  body part comes from your PC library (re-export the exercise list from the PC), else a
  guess from the name; tap a different one under "Body part" when logging to change it.
- **✕** removes one set (Undo for 5 seconds).
- **⋮ → Export to file**: share the file to Google Drive / email / USB, then on the PC:
  tray icon → Phone → Import from phone… Importing the same file twice adds nothing;
  sets removed on the phone are removed on the PC too.
- **⋮ → Import exercise list from PC**: the file from tray icon → Phone → Export exercise
  list for phone…

Your data never goes to GitHub: this repository holds only the app's code.
- **⋮ → Check for updates**: installs a newer version if there is one and restarts the app.
  The app also checks quietly when it opens and shows an "Update available" bar.
  Updating never touches your logged data.

**Releasing a new version:** bump `APP_VERSION` in `index.html`, `version` (and `notes`)
in `version.json`, and `VERSION` in `sw.js`, then push.
