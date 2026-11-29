# Focus Room

A quiet desk to work at: a focus timer on the monitor, your top three priorities, a brain dump diary, and reminders on the chalkboard. Formerly Locked In Room.

The monitor previews your first unfinished priority and its time box. Choose "Start priority" (or press Space) to begin, or use a priority's play button to pick another task. The chalkboard keeps current and overdue reminders visible, with a compact preview of the next one; click the preview or "Reminders" to open the full list.

Reset stops the timer, restores the default length, and clears the task from the monitor. Your priorities stay on the note; use a priority's play button to choose it again, or "Start focus" for a session without a task.

During a focus session, press D to jot a stray thought into the brain dump without stopping the timer. The break pop-up lists what you caught.

Open it at https://toneyzhen.github.io/focus-room/, or open `index.html` in a browser. There's nothing to install. Your data stays in that browser's local storage.

Each browser keeps its own copy, and so does each address you open the page from, so the live site, `localhost:8123` and a double-clicked `index.html` are three separate rooms. Stick to one. To back up or move everything, open Settings in the top-right corner and use "Download backup", then "Restore from a backup" in the other room. Restoring replaces what's there.

`node check.mjs` checks the page for duplicate or missing element ids, and tests the reminder, timer-length, stats and backup rules.
