# EE Academic Workspace - Degree Hub (Demo)

A single-file, Hebrew (RTL) academic workspace for Electrical Engineering students:
semester planning, weekly timetable with conflict detection, course notebooks,
task tracking, and grade/GPA simulation. Built as a personal degree-management
hub and published here as a portfolio project.

**Live demo:** open `index.html` and click "טעינת סמסטר הדגמה" (load demo
semester), shown in the middle of the empty home screen and at the bottom-left,
or open the page with `?demo=1` to load it automatically.

The demo loads a realistic second-year semester from the actual EE program:
semester 3 (fall, e.g. Linear Systems, Complex Functions, Probability, Logic
Design) or semester 4 (spring, e.g. Signals and Systems, Intro to Circuits),
depending on today's date. Groups are picked from the real catalog so that no
two sessions clash, plus sample tasks and personal events. One more click
removes it.

## Features

- **Semester wizard** - builds a semester from the degree program: pick courses,
  pick a group per component (lecture / tutorial / lab), done. For the 2026-27
  academic year the semester start and end dates are prefilled from the
  official Bar-Ilan academic calendar.
- **Academic calendar built in** - Bar-Ilan 2026-27 holidays and exam periods
  (Hanukkah, Purim, Passover, Shavuot and more) are preloaded, and classes are
  hidden automatically on no-class days. Editable under Settings.
- **Weekly calendar** - time-grid week view with a now-line, per-course colors,
  and automatic conflict marking when sessions overlap.
- **Course pages** - each course gets an overview, rich-text notebooks
  (Quill + KaTeX + MathLive for math notation), files, and tasks.
- **Tasks** - due dates, statuses, per-course filtering, quick-add from the
  dashboard.
- **Grade simulator** - weighted grade components per course and GPA view
  per semester and for the whole degree.
- **Degree program view** - the full EE curriculum with required/elective roles
  and credit tracking.
- **Local-first** - no server, no account. All data lives in the browser's
  `localStorage`; JSON export/import for backup.

## Tech

- One `index.html` holds the whole app: vanilla HTML/CSS/JS, no build step (fonts and editor/math libraries load from CDNs, see Limitations).
- CDN libraries: Quill (rich text), KaTeX and MathLive (math), Google Fonts
  (Heebo, Frank Ruhl Libre).
- Embedded, read-only snapshot of the Bar-Ilan University EE curriculum and
  course catalog (course numbers, names and group times; staff names removed),
  used by the semester wizard.

## Run it

Any static host works:

- Locally: just open `index.html` in a browser.
- GitHub Pages: Settings -> Pages -> deploy from branch, root folder. Then
  visit `https://<user>.github.io/<repo>/?demo=1`.

## Limitations (standalone demo)

- **Course file attachments** (PDFs, images per course) relied on server-side
  storage in the original version and are disabled in this standalone demo.
  Calendar, tasks, notes and the grade simulator work fully in the browser.
- **Some degree-planning tools are not included**: full degree-requirement
  checking and the automatic timetable generator lived in a separate app.
- **Internet required at least on first load**: the fonts and the editor/math
  libraries (Quill, KaTeX, MathLive) load from public CDNs. This is not a
  fully offline app.
- **Smoke-tested, not exhaustively tested**: the demo seeding, dashboard and
  week view were verified by rendering; not every feature was exercised
  end to end in the standalone form.

## Privacy

This repository contains none of the original user's entered data: no grades,
enrolled courses, tasks, events or notes. The app stores everything the user
enters only in that user's own browser (localStorage), never in the file
itself. A link to a private companion app was removed before publishing.

What remains embedded is a read-only snapshot of the public Bar-Ilan
University EE curriculum and course catalog: course numbers, course names
and group times. Lecturer and teaching-assistant names were removed from the
catalog for this public version; users can add staff details to their own
courses inside the app.

The demo semester is fictional and generated on click. It uses a separate
storage namespace, so it cannot touch the real data of anyone who also runs
the original app in the same browser.

## Screenshots

| Dashboard with demo data | Week view with demo data |
| --- | --- |
| ![Dashboard](screenshots/home.png) | ![Week view](screenshots/week.png) |
