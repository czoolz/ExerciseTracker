# Exercise Tracker (phone)

The phone part of Exercise Reminder: a month calendar of the exercises and protein you log,
stored on the phone only. Works offline once installed.

**Open:** https://czoolz.github.io/ExerciseTracker/ in Chrome on Android, then ⋮ → Install app.

- **+ Exercise**: pick an exercise, reps or seconds, amount and sets, then Completed or Failed.
  Logs to the selected day (tap a day on the calendar to back-fill).
- **+ Protein**: grams for the selected day.
- **✕** removes one set (Undo for 5 seconds).
- **⋮ → Export to file**: share the file to Google Drive / email / USB, then on the PC:
  tray icon → Phone → Import from phone… Importing the same file twice adds nothing;
  sets removed on the phone are removed on the PC too.
- **⋮ → Import exercise list from PC**: the file from tray icon → Phone → Export exercise
  list for phone…

Your data never goes to GitHub: this repository holds only the app's code.
After changing files, bump `VERSION` in `sw.js` so phones pick up the update.
