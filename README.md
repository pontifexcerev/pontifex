# PONTIFEX site: GitHub setup

## What is in this folder
| Path | What it is |
|---|---|
| `index.html` | The whole site (achievements, skill tree, trophy case, redesign) |
| `config.js` | Your Supabase keys, registration form, billing text. Fill it in, then commit |
| `content.json` | Lessons, resources and flashcards (edited with the content editor) |
| `content-editor.html` | Add content and upload PDFs from your browser |
| `supabase-v6.sql` | Run once in Supabase to switch on the Study room counters |
| `Badges/` | Your 30 badge PNGs, unchanged |
| `files/` | Your PDFs go here (the editor uploads to this folder) |
| `logo-*.png`, `app-icon-*.png`, `apple-touch-icon.png` | Logos and icons |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Put it on GitHub Pages
1. Create a repository (for example `pontifex`).
2. Upload everything in this folder, keeping the folder names exactly as they are (`Badges` with a capital B).
3. Settings, then Pages, then Deploy from branch, `main`, root.
4. Open `https://YOUR-USERNAME.github.io/pontifex/`.

## Using the content editor
Open `/content-editor.html` on your site.
1. Create a fine-grained token at GitHub, Settings, Developer settings, Fine-grained tokens. Limit it to this repository with **Contents: Read and write**.
2. Enter your username, repository, branch and token, then press **Load content.json from GitHub**.
3. Add lessons, resources and flashcards. In **PDF uploader**, drop PDFs to upload them to `files/`, then pick them when adding a lesson or resource.
4. In **Publish**, press **Commit content.json to GitHub**. No token? Use **Download content.json** and upload it to the repository by hand.

## Showing badges to other players (optional)
Run this once in the Supabase SQL editor, then add `badges` to the columns returned by your `get_leaderboard` function:

    alter table profiles add column if not exists badges text default '';

## If a badge image looks broken
The folder must be named exactly `Badges`, because GitHub is case-sensitive. A badge file can be named either `Theory of Structure.png` or `The Unshaken Order - Theory of Structure.png`. Major badges can be `STRUCT.png` or `Vitruvius Badge - STRUCT.png`.


## What changed in this update

### Time limits and item counts
| Activity | Time | Items |
|---|---|---|
| Diagnostic (each of the 6) | 2 hours | 30 |
| PSAD mock | 6 hours | 75 |
| MSTHC mock | 5 hours | 75 |
| HGE mock | 4 hours | 50 |
| Topic drill | 3 hours | 10 |
| Quiz (topic or mixed) | 3 hours | 30 |

If a bank has fewer questions than the target, the activity uses what exists. To change any number, add this to `config.js` (inside `window.PX_CONFIG`, minutes):

    timing: { diagnostic: 120, mock: [360, 300, 240], drill: 180, quiz: 180 },
    questionCounts: { diag: 30, quiz: 30, drill: 10 },

`mock` is in the order PSAD, MSTHC, HGE. Mock question counts still come from `mockSizes`.

### Situational problems and figure codes (CSV and editor)
Two new optional columns: `situation` and `situation_text`.
* Give every item of one situation the same `situation` code, for example `SIT-PSAD-01`. Type the situation statement once in `situation_text` (first row is enough).
* The site shows the situation and its figure once, above its items ("Items 4 to 6"), and keeps those items together in quizzes and mocks.
* `image` accepts figure codes. Name the file after the code and upload it to `files/figures/` (for example `FIG-PSAD-01.png`). The extension is found automatically (png, jpg, jpeg, webp, svg, gif). Names starting with `FIG-` show the code under the figure.
* On a row with a `situation`, the `image` is shown once with the situation. On other rows it is shown with that question.

### Review flow
Students see it under Review > Review flow (free for everyone). To change it: content editor > Review flow tab > "Start from the recommended flow", edit, then Publish. Until you publish a flow, the built-in default (your list plus a few suggested additions) is shown.

### Library search
Library > Search. Students type a topic (short names like rcd, proba, strema, geo also work) and get the references, videos, tables, lessons and formulas linked to it. A reference appears under a topic when you pick that topic while adding the resource in the content editor.


### Questions: where each one is used
In the editor's **Question bank** tab, every question is placed in one or more of: **Problem set**, **Quiz**, **Mock exam**.
* Problem sets use Problem set questions (with instant feedback after each answer).
* Quizzes, drills and diagnostics use Quiz and Problem set questions.
* Mock exams use Mock questions only.
In a CSV use the `use` column: `set`, `quiz`, `mock`, separated by `|`. Leave it blank for all three.
The same tab adds single questions and situations (a statement with several linked questions). Extra optional columns: `explanation_tl` (Filipino solution, students can switch language), `difficulty` (only you see it), `source`, `year`.

### Math
Write math between dollar signs in questions, choices, solutions, flashcards and formulas, for example `$\dfrac{wL^2}{8}$`. Use `$$...$$` for its own line. Prices like $500 stay plain text, and `\$` writes a dollar sign. The editor shows a live preview and a typing guide. The renderer (KaTeX) lives in `files/katex/`, so keep that folder.

### Today card, confidence tags, answer key, formula sheet
* Home shows a Today card with up to three suggestions. They are never required.
* Students can tag each answer Sure, Unsure or Guess (private, can be switched off in Preferences).
* Every finished assessment shows an answer key. Problem sets show the answer as the student answers each item.
* Library > My formula sheet lets students tick formulas and print one page.
* Profile > Devices and sync shows sync status and signed-in devices.

### Community and admin (run `supabase-v4.sql`)
* **Passers wall** and **Ask a problem** are in a Community group. Nothing appears for other students until you approve it in Admin > Moderation. Questions are limited to 3 a day, filtered for links, phone numbers and rude words, and can be reported.
* Admin > **Item analytics** shows how each question performs and the most chosen wrong answer. Students can report a problem with any item.
* Admin > **Reviewees** has batches, an at-risk filter (inactive 7+ days, or below 50 in a subject) and CSV export. Announcements can be sent to one batch.

### Integrity warnings (timed assessments)
Diagnostics, quizzes and mocks always run in integrity mode. When a student leaves the page for more than 4 seconds, they get a full-screen warning on return, with your first, second and third warning sounds (`files/sounds/`). The tab title flashes while they are away. The third warning flags the attempt, and the flag and leave count show in Admin > Results and on the reviewee's page. Nothing is auto-submitted unless the student turned on strict mode.

### Resetting an assessment and XP
A reset now also removes the XP that attempt earned (exact for attempts taken from this version on, estimated for older ones), and the retake earns it again. Old results queued on the student's device can no longer reappear after a reset (run `supabase-v5.sql`).

### Trap choices and the Trap notebook
In the editor, each question has an optional "Trap choices" section: explain why a wrong choice is tempting. When a student picks that choice, they see your explanation right away in problem sets (or in the review after timed assessments), and the question is saved to Practice > Trap notebook, where they can retry it. CSV columns: `trap_a` to `trap_d`.

### PDF materials (Tools > PDF materials)
Students can make PDFs that follow your four templates (Letter size, navy header, orange accents), with a faint Pontifex logo and their email behind every page, and their email in the footer.
* **Problem sets:** tick problems by topic or print all; the answer key is on the last page. Problems keep upload order; choices are shuffled each time, and the key matches that printout. Difficulty shows as [E] [M] [H] from the `difficulty` column.
* **Formulas and Terminology:** chosen from the flashcards. In the editor's flashcard form, the optional "PDF details" fill the template: section, variables ("where"), lesson reference, symbol, see also. Formulas end with a Quick reference (constants, unit conversions, reminder) that you edit in the same tab.
* **Quizzes and drills:** only after the student finishes them (a PDF copy of what they took, with their score, the key and solutions).
* There are also buttons on the Problem sets tab, inside the flashcards, and on the quiz/drill review page.
The PDF opens the browser's print dialog; the student chooses Save as PDF. Page numbers and the header on later pages show in Chrome and Edge only; everything else works in all browsers. If the watermark or colors are missing, turn on "Background graphics" in the print dialog.

### Problem set progress
Problem sets are never reset by leaving: progress is saved (and synced across devices). Opening the same set again asks whether to continue or start over. Integrity warnings also survive leaving and returning to a timed assessment.

### Cross-device sync (v3)
Progress, XP, profile, review-flow ticks and unfinished diagnostics are merged between devices automatically, with no button to press. Devices sync on login, every 30 seconds, when you return to the tab, and when the connection comes back. A cloud icon in the top bar shows the status. Run `supabase-v3.sql` once in Supabase.

### Situations (CSV and editor)
Use the editor's **Situation builder** tab, or the CSV columns `situation` and `situation_text`. All items that share a situation code appear together under "Situation N" with the problem statement and figure shown once. Single problems, terminology and other items need no situation code.

### Figures
Every figure appears in the same white box. Only items with an `image` code show one. Name the file after its code (FIG-PSAD-001.png) and upload it to `files/figures/`.

### Problem sets
Each answer is checked as soon as it is chosen: the correct answer and your solution appear under that item, and it locks. Quizzes, diagnostics and mocks still reveal answers at the end only.

### Announcements and admin
Students see Announcements (Important, General, New features, Lessons added, Schedule, Tips) with an unread badge. Admin > Announcements posts and removes them. Admin > Results shows every student's results; click a student for XP, answers, study time and unfinished exams, and use Reset to let them retake a diagnostic or quiz. All of this needs `supabase-v3.sql`.


### Clean slate (question bank)
The built-in sample questions were removed. The site now shows only the questions you upload (Content editor > CSV import or Situation builder, then Publish). Until you upload some, every test says "No questions have been added here yet." The cross-subject Mixed sets tab was removed. The old bank is saved in `old-question-bank-backup.csv` and can be re-imported with the same CSV importer if you ever want it back.


## What changed in v12

### Site tour
New reviewees see a welcome card the first time they sign in, with **Explore the site** and **Skip for now**. The tour highlights the menu, the three subjects, the Library, practice and exams, PDF materials and the Study room, one step at a time. Arrow keys move between steps and Esc skips. Anyone can replay it from the **?** button in the top bar, the **Take the tour** button on Home, or the search box (Ctrl+K, then "tour"). Students who already have progress do not get the automatic welcome. The tour is remembered per device.

### Cleaner menu and page memory
The menu now has seven groups: Start here, Learn, Practice and exams, Tools, Progress and rewards, Community, Account. Only the group you are in stays open; tap a group name to open or close it. Refreshing the page keeps the current section, tab and scroll position, and the address bar shows it (for example `#lib/Formula%20bank`), so a link opens the same page.

### PDF generator
* **Watermark:** the same design (logo, email, brand line), but small and repeated in a staggered pattern across every page. To make it stronger or fainter, change the three opacity numbers `OL`, `OE`, `OB` in `pdfWm` in `index.html`.
* **Solutions option removed** from Problem sets. The PDF still ends with the answer key. Quiz and drill PDFs still print the solutions of the quiz the student took, because that is not a setting.
* Formulas and Terminology PDFs now group by **subject, then topic**.

### Formulas and terminology by subject and topic
Library > **Formula bank** and the new Library > **Terminology** show 13 subjects (for example Hydraulics, Geotechnical Engineering, Concrete Design, Surveying), each with its own topics. Students pick a subject, then a topic, or search. The same filters are in the PDF pickers, and the flashcard decks have a Topic filter.
* Each flashcard you add in the content editor now has a **Topic** drop-down. That topic decides where the item is filed. Items with no matching topic appear under "Unsorted (PSAD/MSTHC/HGE)", so you can spot and fix them.
* The built-in sample formulas and terms are already filed.
* The subject groups are listed in `TAXD` in `index.html`. Edit that list to rename or regroup subjects.

### Study room (Community > Study room)
* A sidebar card shows how many reviewees are studying now, a few avatars and the shared timer. Clicking it opens the room.
* The room shows the live count, a line per subject ("142 reviewees currently solving Hydraulics"), an avatar wall and one shared **50/10 timer**: every hour on the hour, 50 minutes of focus, then a 10-minute break, the same clock for everyone. There is no chat.
* Joining is the student's choice. "Detect it for me" uses the subject or quiz they are in; they can also pick a subject. They can hide their nickname (avatar only). Presence expires about two minutes after they close the page.
* **Setup:** run `supabase-v6.sql` once in the Supabase SQL editor. Until then the shared timer works and the counters say they are not switched on yet. Only approved students can see the room.


## What changed in v13

* **Run `supabase-v7.sql` once** in the Supabase SQL editor. It adds the full-reset function, the Assessment ranking function and the badges column.
* **New files to upload:** `manifest.json` and `sw.js` (they make the site installable as an app). `manifest.json` expects `app-icon-192.png`, `app-icon-512.png` and `apple-touch-icon.png`. If your icon files have other names, edit the `icons` list in `manifest.json`.
* **Weekly evaluation exams:** Mock exams > Weekly evaluation. In the content editor, open **Weekly exams**, pick a subject, set the unlock date (it defaults to one week after the last set), paste or upload a CSV in the Question bank format, press **Add weekly exam**, then **Publish**. Each exam is timed, can be taken once, and counts toward the Assessment ranking.
* **Assessment ranking:** Compete > Assessment ranking. Ranks the average of each student's best score per assessment (at least 3 assessments). XP is not used. If your `get_leaderboard` hides some students, copy its condition into the `where` of `get_assessment_leaderboard`.
* **Full reviewee reset:** Admin > student > More options > **Reset EVERYTHING for this reviewee**. It clears attempts, answers, notebooks, histories, XP, badges and streak on the server and on every device.
* **Board Guide** replaces Exam guide, Review flow and Licensure. Old links still open the right tab.
* **Free mini-diagnostic:** 12 questions, once, free for everyone, with the Weakness report and Trap notebook.
* **Assessments** show one item at a time with Previous, Next and a jump grid, larger figures, and save the current item. Closing the app and returning lands on the same item.
* **Calendar:** Planner > Calendar has a month grid, an Upcoming list, tasks, and an **Add to my calendar** recommended review schedule.
* **PDF watermark:** 25 small marks on every page, in an even staggered grid (logo, email and brand line, sharp and faint). On phones the PDF opens in a preview with Save as PDF and Open as page.
* **Tutorial:** the tour now has an 18-lesson Hands-on guide with numbered steps. Replay it from the ? button.


## What changed in v13
* **Phones and tablets:** the PDF maker is off. Tools > PDF materials > Problem sets shows one download per subject. Upload your PDFs to `files/pdf/` named `PSAD-Problem-Set.pdf`, `MSTHC-Problem-Set.pdf`, `HGE-Problem-Set.pdf` (or set `pdfPacks: [{id,name,file}]` in `config.js`). The 3D background, canvas animation and blur effects are also off on these devices.
* **Library:** the built-in formulas and terminologies were removed. Upload your clean lists as flashcards (Formula / Terminology) in the content editor. Delete any old Formula or Terminology cards still in `content.json`. Math in `$...$` now renders in the Formula bank and Terminology.
* **Renamed:** CE Reference is now Past Board Problems. The Exam Simulator is removed.
* **Start here** now begins with Diagnostics. Mini diagnostic: 30 items per subject. Diagnostic 1 and 2: 50 items per subject, spread evenly over subtopics (these counts ignore `questionCounts.diag` in `config.js`). MSTHC Diagnostic 1 includes Physics for engineers and Engineering economics.
* Trap notebook: Retry all removed. Timed battles: Solo practice removed.
* Error notebook: Clear now stays cleared across devices. Re-run `supabase-v7.sql` so admin resets also clear this.
* New login card, and a Disclaimer and Copyright section in the footer and the FAQ.

## v14
* **Mini diagnostic** is shown to free accounts only. Subscribers do not see it.
* **Passers and Graduates wall:** new Graduates tab and "Post my graduation" tab (photo upload, resized on the phone before sending, checked by the admin before it appears). Run `supabase-v14-graduates.sql` once. Approve photos in Admin > Moderation.
* **Phones and tablets:** one clean layer for tabs (they scroll sideways), the side drawer, the bottom bar and corner widgets. Diagnostic card counts no longer rebuild random question sets on every screen redraw.
* **Cleanup:** 20 unused or overridden functions removed (old PDF builders, old lesson editor, drag helpers).
* **PDF files for phones:** upload them to your site in `files/pdf/` as `PSAD-Problem-Set.pdf`, `MSTHC-Problem-Set.pdf`, `HGE-Problem-Set.pdf`. The content editor does not carry files.

## v15: per-subtopic PDFs for phones and tablets
* The per-subject downloads (`PSAD-Problem-Set.pdf` etc.) are replaced by **one PDF per subtopic**, listed in `content.json` under `pdfs`.
* **Your workflow (admin):** on a computer, log in as admin, open Tools > PDF materials > Problem sets, select one topic and make the PDF. Admin PDFs have **no watermark and no email**, so they are clean for GitHub. Then open `content-editor.html` > **Mobile PDFs**, pick subject and subtopic, choose the PDF (it uploads to `files/pdf/`) or type its path, and Add. Publish `content.json` as usual.
* **Students:** on phones and tablets they see the list per subject and subtopic. When they tap Download, the site stamps their email diagonally across every page (about 25 marks in the whole file) plus a footer line with email and date, and records "Licensed to email" in the file properties.
* **Admin on a phone or tablet** gets the original file without a stamp.
* The stamping uses pdf-lib from cdnjs, loaded only when a student downloads. The PDF files must be on the same site (`files/pdf/...`).
