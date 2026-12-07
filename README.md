# UCD · The Global Challenge

An in-room knowledge game for University College Dublin North America Global Centre staff. Open `index.html` in a modern browser, or host it with GitHub Pages. No build process, packages, server, accounts or API keys are needed. The logo, campus photograph, CSS, JavaScript and question bank are all embedded in this one file.

## Host on GitHub Pages

1. Create a repository (a public repository works with GitHub Free), or use your existing website repository.
2. Upload **the extracted files**, not the ZIP. Put `index.html` at the root of the publishing folder. The documentation can sit alongside it; `.nojekyll` is included for a plain static site.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select the branch containing your upload (usually **main**) and **/(root)**, then **Save**.
6. Once the Pages deployment completes, use the published URL shown in Settings → Pages. Test that URL on the retreat laptop and projector.

If you already use GitHub Pages, put this game in its own folder to preserve the existing homepage. Upload `index.html` to that folder, then visit the matching subpath of the existing site.

Official setup reference: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Recommended retreat setup

Choose **The main event (25 questions)** for approximately 40–55 minutes with discussion. The 13-question option suits a 20–30 minute break; 37 questions usually need 60–80 minutes. Times depend on the number of teams and how much you discuss.

Use one host laptop and a shared screen. Teams answer on paper or whiteboards. Have everyone commit their response before the host enters it. The host selects a team, enters its answer and locks it; the next unsubmitted team is selected automatically. Locked responses are concealed until reveal. This version does not connect players' phones or provide online multiplayer.

The four rounds cover UCD history and identity, campus, academic life, and North America/global engagement. One final question follows locked wagers. Each game draws from 68 questions and shuffles the multiple-choice options. All game lengths include a timeline, campus photograph, number estimate and select-all question. One team can also use it for individual practice.

## Controls and features

- Automatic scoring and live standings; no speed bonuses.
- One double-points chip per team per game.
- Optional shared hint: halves that question's earned points for all teams, with chip effects applied before rounding to whole points.
- Optional discussion timer: starts manually, pauses for dialogs or when leaving the tab, and never submits an answer.
- Optional 30-second creative team challenges between rounds, with host awards of 0, 50 or 100 per team.
- Finale: wager 0–500 points, limited to the team's current score. Correct adds the wager; incorrect or missing subtracts it. Teams on zero can wager zero. Ties share the win.
- Undo the current reveal before advancing; host score corrections include a reason and are retained in the export.
- Projector view, optional sound, and browser fullscreen.
- Sources and explanations after every reveal; final recap with team-average base scores by round.
- Results CSV, printable recap, printable host guide and complete printable answer bank.
- Local save/resume plus downloadable JSON backup and restore.

## Saved games

Names, answers and scores remain in the browser's local storage. There is no backend and the app makes no automatic network requests. Source links open external sites only when selected. Hosting providers retain their ordinary access logs.

A save belongs to the browser and origin where it was created: a local HTML file and the GitHub-hosted version will not share the same save. Use **Download game backup** and **Restore backup** to move a game. Some browsers restrict storage for local files or private windows; keep the tab open and download a backup if the app reports a saving issue.

**Clear saved progress** ends the open game and removes its save. Starting a new game replaces the previous save after confirmation. Export a backup first if needed. Casual team names are sufficient; no applicant or staff personal data is required.

## Content and maintenance

Research was checked on **6 December 2026**. Changing information is labelled: student figures use UCD by Numbers' student census of **1 March 2025**, and scholarship deadlines explicitly refer to **2027/28**. Public UCD pages can use different dates and population scopes; the game avoids combining those figures.

Before using the game in a later recruitment cycle, review scholarship questions `g06`, `g07`, `g08`, `g16` and `f02`, and check the leadership/global network questions and dated statistical snapshots. The question bank is training material; current official requirements and terms govern advice to applicants.

To edit questions, open `index.html` in a text editor and find `const BANK=`. Each question has a unique ID, category, prompt, options, zero-based answer index (or answer array), explanation, source IDs and difficulty. Source IDs refer to `const SOURCES=`. For number questions, `exact` and `near` define the full-credit and half-credit ranges. Keep source IDs and answer indices consistent. The standard deck guarantees questions `h07`, `c01` and `a07`; preserve those IDs if replacing those questions. Maintain at least nine questions in each standard round. The host guide and footer include fixed bank counts if you change the number of questions.

There is no separate JSON file to deploy or update: the embedded bank is the source of truth.

## Accessibility and device support

The app uses native form controls, labelled fields, focus indicators, modal dialogs, live announcements, keyboard-operable order arrows, a text alternative to the photograph, responsive CSS, optional timing and sound, and reduced-motion support. Meaning is conveyed with text and symbols as well as colour. This has not received a formal accessibility conformance audit or physical projector/device testing.

Use a current browser supporting standard HTML dialogs and modern CSS (including `:has`). Check the actual retreat laptop and display before the event.

## Validation

Automated DOM tests covered 450 generated decks and a full 37-question, six-team game: all response formats, partial credit, hints, chips, final wagers, duplicate challenge-award prevention, reveal undo, timer expiration, save/resume, CSV output and backup validation. JavaScript syntax passed. Full visual browser testing was unavailable in the build environment, so inspect the layout on the retreat equipment before use.

## Assets and rights

The UCD bilingual logo and O'Reilly Hall photograph are embedded; see `SOURCES.md` for their public sources and original asset URLs. Original institutional marks and photographs remain the property of their owners. Public availability does not imply an open licence. This package is designed for the requested UCD staff retreat; normal UCD branding and image permissions apply to broader reuse.
