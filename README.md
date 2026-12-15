# Course Hub: Access to decent work for refugees and other forcibly displaced persons

Participant Course Hub for the ITCILO online course (A9720020), 2027 edition, 10 May to 18 June 2027.
Static site, no build step, no external scripts: `index.html` (the hub) and `simulation.html` (the simulation *The Right to Work*).

Status: **skeleton draft**. Dates and activity code come from the ITCILO course page; content comes from the course handbook, Modules 1 to 4 (2026 edition). There is no 2027 agenda or group case study brief yet, so every item still to be supplied is shown on the page as a highlighted placeholder.

## Deployment

GitHub Pages: Settings, Pages, deploy from branch `main`, folder `/ (root)`. The site then runs at
`https://m-albertazzi.github.io/decent-work-refugees/`.
The hub is public. The Zoom room should use a waiting room or a passcode; the meeting ID is not shown on the page.

## Filling the placeholders

All settings are at the top of the script in `index.html`:

| Constant | What to add |
|---|---|
| `ZOOM_URL` | one Zoom link used for every live session |
| `FEEDBACK_URL` | eCampus Feedback activity URL (also used in the footer) |
| `CASE_BRIEF_URL` | eCampus link to the group case study brief |
| `sessions[].d`, `s`, `e` | the date (`YYYY-MM-DD`) and Turin start and end times of each live session; one a week is assumed until the agenda is confirmed |
| `sessions[].people` | resource persons, once confirmed (currently "Resource person to be confirmed") |
| `assessment` | number of forum posts and quizzes, and the points, once confirmed |
| `COHORT`, `COUNTRY_GEO` | participant tallies per ILO region (never one record per person) and map positions |
| `SHOW_PLACEHOLDERS` | set to `false` once every placeholder is filled |

Live session times are Turin time. The `.ics` calendar files use `Europe/Rome`, so they convert to each participant's time zone. Calendar buttons appear once a session has a date, a time and the Zoom link.

## Design decisions

- Tabs: Overview (six weeks, ILO approach, requirements, certificate), Timetable, Case Study (the group work), Participants, Simulation, Resources, Survey.
- Weeks 1 to 4 follow the four handbook modules; Week 5 is the group case study; Week 6 is the final individual assignment and closing.
- Palette derived from the course illustration A9718836 (plum and mauve wall, red cap, gold motifs, blush). Tokens are defined once in `:root`; text meets WCAG AA, and the bright red and gold are used as fills only.
- White ITCILO logo on the dark sidebar.
- Speakers are not published in this draft: every session lists "Resource person to be confirmed".
- Participants tab shows aggregate figures only: country, gender, ILO region and type of institution.
- Course requirements follow the ITCILO online structure (forum 20, quiz 30, group work 20, final assignment 30), to be confirmed for this course.

## The simulation

`simulation.html` contains the scene data as JSON in `<script id="scene">`. The same JSON generates the Word storyboard, so the two always match. To edit the scenario, change the JSON and regenerate both.

- Set in Meridia, a fictional host country of 600,000 refugees from neighbouring Vastoria. The learner heads the Refugee Employment Unit of the Ministry of Labour.
- Three decisions, one per module: the legal route to work (Module 2); how to use a livelihoods package (Module 4); protecting refugee workers after a workshop fire (Module 3).
- Four indicators that pull against each other: refugee self-reliance, host community support, rights at work, and institutional capacity.
- One gated option in Decision 3 (a local compact for decent work), available only if a tripartite committee with the mayors was created in Decision 1.
- Nothing is collected or sent; the page only keeps an optional resume in the learner's own browser.

### Facilitating with a group

Ask participants to complete it individually in Week 4, after Module 4, and to bring their copied takeaways to their group for the case study in Week 5. The link to the case study brief will be added when the brief is confirmed.

### Validation status

Pending technical validation. The instrument readings and practice notes listed in the storyboard (section 9) should be confirmed by ILO technical colleagues before the simulation is promoted.

## Tests run before publishing

Every tab at 1400 px and 390 px in two time zones (no errors other than the hero image before upload, no horizontal overflow); all 21 playable paths reach an ending; the gated option locks and unlocks as designed; no fixed strategy maximizes all four indicators, and the strongest, middle and weakest strategies end in three different endings.

## Slides and recordings

Presentations are published on the hub as PDF files; recordings stay on the eCampus only.

1. The course team puts the PowerPoint files in the shared Drive or SharePoint folder.
2. Each file is converted to PDF and added to the `slides/` folder of this repository.
3. `slides/slides.json` lists them under the session code exactly as in the timetable (for example "Live session 1"), for example `"KEY": [ { "title": "Opening presentation", "file": "slides/file.pdf" } ]`.
4. A "Slides (PDF)" button then appears under that session in the timetable, and the latest slides appear in the "This week" card on the Overview.

The hub is public: only publish slides that the presenters have agreed to share publicly.

## Calendar reminders

Calendar files (.ics) carry two reminders for each live session: 30 minutes before and 10 minutes before.

