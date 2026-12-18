---
name: polish-ui
description: >-
  Build or change a UI (web, desktop or mobile) so it is right on the first hand-off: design first, capture
  screenshots of all states, independent screenshot-only reviewer sub-agent, fix in loops.
---

# Polish UI

You build or change a user interface, and the human should not have to send it back. UI work usually fails in small ways that code review never sees: margins that don't match the rest of the app, a heading that is as loud as the content under it, a button whose purpose you only get on the second look, a label that wraps in German, a dark mode nobody opened. You catch these the way a designer would: by looking at the result, and by letting someone look who doesn't know what you meant.

So the loop is: decide how it should look, build it, capture screenshots of every state that matters, have an independent reviewer judge only the screenshots, fix, and capture again, until a fresh reviewer finds nothing worth fixing.

This skill runs on its own ("make this settings page look good", "polish the export dialog") or inside another skill, like `implement-issue`, for the part of an issue that touches the UI. When it runs inside another skill, that skill keeps owning the branch, the commits, the tests and the pull request; this skill only adds the design work, the screenshots and the review loop, and hands back a short report (see step 7).

## The run at a glance

1. Understand the screen: who uses it, for what, in which real scenarios, and what the app already has.
2. Design it before you code it: layout, hierarchy, components, states, behavior across states, inputs.
3. Build it, with realistic data.
4. Capture screenshots of every state, viewport and theme that matters.
5. Look yourself, and fix what is plainly wrong.
6. Review in an independent sub-agent, fix, and repeat with a fresh one.
7. Report what was reviewed and fixed.

## 1. Understand the screen

Before you design anything, answer in a few lines:

- **Who uses it, and for what?** The one task the screen exists for, in the user's words ("see which devices still run the old version", not "render the installations table").
- **The primary action.** What most users do here most of the time. Everything else is secondary and looks it.
- **What the user knows when they arrive,** and what they need to know before they can act.
- **The real scenarios,** each as a short story: when and why the user comes here, what already exists at that moment (e.g. no build uploaded yet, the program was renamed in a build not uploaded yet), and in which order they act. Name the normal case and the exceptions. Every element you add must serve one of these stories; if you can't say which one, leave it out.

Then learn the app's visual language, because a screen that is beautiful on its own but foreign in the app is still wrong:

- **The design system:** tokens for spacing, type sizes, colors, radii and shadows; the component library; any style guide. Find where the project keeps them (e.g. a `tokens`/`config`/`theme` folder, a component directory, a Storybook, a style-guide page, a design-test page, a Figma link in the issue).
- **Two or three existing screens that are closest** to yours in purpose, e.g. another settings page, another list with filters, another confirmation dialog. Open them in the running app and capture them the same way you will capture your own (step 4). They are your reference for spacing, density and tone, and the reviewer gets them too.
- **Mockups, screenshots or sketches** in the issue: these are requirements, not inspiration. Where your design departs from them, you need a reason you can name.

Use what exists. A new component, a new color, a new spacing value or a new interaction pattern needs a reason a reviewer would accept; "it looked slightly better" is not one. Never hard-code a value the design system has a token for.

## 2. Design before you code

Write a short design note for yourself (it is not for the reviewer). For a small change a few lines are enough; for a new screen, be thorough:

- **Layout and hierarchy:** what the eye should land on first, second, third. The order of sections. What is grouped together and what is separated. Where the primary action sits, and that it is the only element styled as primary.
- **Components:** which existing component each part uses.
- **Spacing:** which steps of the spacing scale separate what. Related items sit closer than unrelated ones; the same relationship gets the same gap everywhere on the screen.
- **Text:** headings, labels, help texts, button labels, empty-state text, error messages. Short, concrete, in the domain's words, consistent with the rest of the app. Buttons say what they do ("Publish release", not "OK"). Write them in every language the app supports and check the longest one fits.
- **States:** list every state the screen can be in. Typical ones: empty, one item, many items (enough to scroll or paginate), long names and long numbers, missing optional data, loading, validation errors, a server error, disabled or read-only for users without permission, hover, focus and pressed for interactive elements, open menus, dialogs and popovers, success messages.
- **Behavior across states:** for anything that changes with the situation (a picker with several sources, a hint, a warning), write down per state what the user sees and which actions are reachable, then check the list against the scenarios from step 1 for contradictions. The rules:
  - Show one source or path at a time. The normal case is the default view; an exception gets a quiet, always visible secondary way in ("Name changed in a build not uploaded yet? Choose from a folder"), never a second list next to the first.
  - Every path a scenario needs is reachable in every state where that scenario can happen.
  - Hints and warnings depend on saved facts (the stored value is missing from the newest build), never on what the user is typing.
  - Never warn about a choice the user just made deliberately.
  - If the right behavior isn't clear from the issue and the scenarios, don't build a guess: describe the proposed behavior to the human in a few sentences (states, what shows, when a hint appears and disappears) and build it after they agree.
- **Inputs:** for every field, ask whether the system can derive the value (from an uploaded file, an existing record, another setting) or offer it as a choice (the programs in the uploaded build, the existing permission keys). Derive or offer it, and keep typing by hand only as a fallback. Where a wrong value would fail later (at the release, at the customer), check it when it is entered or uploaded and say so there, in the user's words, with the way to fix it.
- **Sizes and themes:** the window or viewport sizes the app supports (at least the largest common one and the smallest supported one; for the web also a phone), light and dark theme, and other appearance settings the app has (accent colors, font scaling, right-to-left).

For a new screen or a substantial redesign, build it like a mockup first: the view with realistic, hard-coded or fixture data and no behavior behind it, through steps 4 to 6 until the review is clean. Wire up the behavior afterwards. Changing a layout is cheap while nothing depends on it.

## 3. Build it

Follow the project's conventions for views, components and styles. Some rules that make a UI feel finished:

- **Alignment:** everything sits on a shared edge. Text in a card lines up with the card's heading, icons are vertically centered with their label, form fields in a column have the same width unless their content says otherwise, numbers in a column are right-aligned and use tabular figures.
- **Spacing rhythm:** only values from the scale. Gaps inside a group are smaller than gaps between groups. Padding of similar containers is the same across the app.
- **Hierarchy through few means:** size, weight and color, not all three at once, and not borders and backgrounds around everything. One primary action per view.
- **Text never breaks the layout:** long names truncate with an ellipsis and a tooltip or wrap cleanly; nothing overflows its container; no single word alone on the last line of a heading where you can avoid it.
- **Interaction is visible:** everything clickable looks clickable and has hover and focus states; destructive actions look destructive and ask for confirmation the way the app does elsewhere; disabled elements say why where the user would wonder.
- **Empty states help:** they say what would be here and how to get it there, with the action to do so.

Use realistic data while you build: names and numbers of the length real users have, not "Test" and "1".

## 4. Capture screenshots

You judge a UI by looking at it, so capture it exactly as a user would see it. Use the way the project already has, and fall back to the platform's tools:

| Platform | Ways to capture |
| --- | --- |
| Web app | The project's browser test stack (e.g. a throwaway feature/system/e2e spec with Capybara, Playwright or Cypress that sets up each state, signs in and saves screenshots), or a script against the running dev server (Playwright is often installed), or a browser tool you have (built-in browser, Claude in Chrome). |
| Desktop app | The app's UI test framework if it has screenshot support (e.g. XCUITest, WinAppDriver, Qt Test, Playwright for Electron), or computer use / the OS screenshot tool on a build you started (`screencapture -l <window id>` on macOS, a window capture on Windows or Linux). |
| Mobile app | The simulator or emulator (`xcrun simctl io booted screenshot`, `adb exec-out screencap -p`), or the project's snapshot tests. |

Prefer a scripted capture over clicking by hand: you will capture every state again in every round, and a script makes the rounds comparable and cheap. Keep the script out of the change (e.g. in the project's ignored `tmp/` folder, or delete it at the end), unless the project wants screenshot tests.

**When the project's own setup doesn't run here** (e.g. it starts only in Docker and the images can't be pulled, or the browser driver of its test stack doesn't match the installed browser), don't give up on screenshots. Start the app directly (its dev server with a local database), and capture with a script against it, e.g. Playwright, which is often installed. Put the data for every state in a throwaway seed script next to the capture script, so each round starts from the same data. Make the seed data consistent in itself: dates, sizes and counts that contradict each other (a bundle "valid for 90 days" whose dates are 93 days apart) look like bugs to the reviewer and cost a round.

**Before each capture, make sure the app shows the current code.** Asset watchers often read their file list only at start (e.g. esbuild's glob imports): after adding a style or script file, or after a rebase or merge that brought in new files, restart the asset build, or the screenshots show stale styles that look like broken layout.

Capture:

- **Every state from step 2**, each in its own screenshot, set up with realistic data.
- **Every size and theme from step 2.** Not every state needs every combination: the main state in all sizes and themes, the other states at the main size in the main theme, and the states whose layout changes with size (tables, toolbars, forms) also at the smallest size.
- **The whole screen** for context, so the reviewer sees the new part next to navigation and neighbors, **and a close-up** of the changed part at 2x pixel density (device scale factor 2, or an element screenshot zoomed in), where details like 4px misalignments become visible.
- **On small sizes and inside scrolling containers, the viewport, not the element.** An element screenshot of a part that scrolls under a sticky header, or of a dialog that scrolls inside itself, comes out clipped or with empty bands, and the reviewer reports that as broken design. Scroll the part into view and capture what the user sees. For a state after an action (a form submitted with errors), capture the viewport right after the action, since that is what the user is left looking at.
- **The reference screens** from step 1, in the same size and theme.

Name each file after what it shows, e.g. `01-list-many-items-desktop-light.png`, `07-delete-dialog-phone-dark.png`, and keep one folder per round (`round-1/`, `round-2/`, …).

If you can't capture screenshots at all (no way to run the app here, no display), say so to the human in one line, do the rest of the work, and list in the report what nobody has looked at. Never claim a UI is reviewed when no one saw it.

## 5. Look yourself first

Open every screenshot and go through the checklist in step 6. Fix what is plainly wrong (a missing state, overflowing text, an untranslated label, a broken dark mode) and capture again. This is a cheap pass so the reviewer's attention goes to what you can't see yourself, not a replacement for it.

## 6. Independent review, in loops

The review runs in a fresh sub-agent (in Claude Code: the `Agent` tool with the `general-purpose` agent), never in this session. You know what each element is supposed to mean, so you see the design you intended. A reviewer who only gets the screenshots sees what a user sees: whether the purpose is clear, where the eye goes, and what looks off.

So the brief carries as little of your view as possible: no code, no design note, no explanation of your choices, nothing you are unsure about, no findings of earlier rounds. Only the screenshots, one neutral line per file on what it shows, and the user's task in one sentence.

One exception keeps the rounds from repeating themselves: **conventions of the whole app** that this change follows and must not change, e.g. the app's date format, where its dialogs put their buttons, or how its forms place hints under checkboxes. A fresh reviewer flags them again in every round, and you decline them every time. List them in the optional line of the brief, each only if you can point to an existing screen that does it the same way. Never use that line to explain or defend a choice of this change. Likewise, if a screenshot has a capture artifact you can't avoid (e.g. a sticky header over an element capture), say so in that file's line.

Give it this brief:

```text
You review the design of a user interface from screenshots alone. You have not seen it before,
and you get no code and no explanation, on purpose: judge it the way a demanding product
designer and a first-time user would.

The screen is part of <app, in a few words, e.g. "a web app where software vendors publish
updates for their applications">. Users come to it to <the task, in the user's words>.

Screenshots of the screen, open each with the Read tool:
<path> - <state, size, theme, e.g. "many items, desktop 1440x900, light">
...
Reference screenshots of existing screens of the same app, for its visual language:
<path> - <what the screen is>
...
<Optional: Conventions of the whole app, which this screen follows on purpose; don't report
them: <e.g. "dates as 'December 07, 2026'", "Cancel at the left and the primary button at the
right edge of every dialog">.>

First, before you list problems, answer briefly from the screenshots alone:
1. What is this screen for, and what would you do first?
2. Where does your eye go first, second, third?
3. Anything you would hesitate over, misread, or not find?

Then list everything that looks off, unfinished or inconsistent. Check at least:
- alignment: shared edges, centered icons and labels, columns, baselines
- spacing: consistent gaps for the same relationship, grouping, padding compared to the
  reference screens, cramped or loose areas
- hierarchy: one clear primary action, headings that rank right, visual noise (too many
  borders, backgrounds, colors, weights)
- consistency with the reference screens: components, sizes, radii, colors, density, tone
- text: wording, truncation, wrapping, overflow, lone words, labels that don't say what
  happens, mixed languages
- states: empty, error, loading, disabled and long-content screenshots that look broken or
  unhelpful
- sizes and themes: anything that breaks on the small size or in the dark theme, contrast
- affordance: what looks clickable but isn't, or is clickable but doesn't look it
- across the states of one element: two alternatives shown at once, a warning right after
  a choice the user made, a way that is missing in one state but there in another
- inputs: values the user has to type although the screen could offer or fill them in

For each finding give: severity (High: a user would misunderstand or not manage the task,
or it looks broken; Medium: clearly unpolished or inconsistent, a designer would send it
back; Low: a matter of taste), the screenshot and where in it, what is wrong, and a concrete
fix in visual terms (e.g. "the gap between the heading and the table is about half the gap
the reference cards use; make them equal"). Don't hedge and don't praise: report only what
should change. If nothing should, say so.
```

Then go through the findings:

- **Compare the reviewer's answers to the three questions with your intent.** If they read the screen's purpose, the first action or the order differently from what you meant, that is a High finding even if no item in their list says so: the design doesn't communicate.
- **Fix every High and Medium finding you agree with,** and Low findings that are cheap and clearly right. If the screen is built with commits (e.g. inside `implement-issue`), commit the fixes by topic, never as one "Fix review findings" commit.
- **Leave a finding you disagree with,** and note a one-sentence reason for the report. "The reviewer doesn't know our design system" is a valid reason only when you can point to the screen or token that does it the same way.
- **Capture all screenshots again,** in a new round folder.

Then review again, in a **new** sub-agent with the same brief and the new screenshots. A reviewer who saw the last round judges the fixes against its own earlier findings; a fresh one judges the screen. Before you start it, check yourself that each fix of the last round actually shows in the new screenshots.

Stop when a round brings no High or Medium finding. Stop after four rounds at the latest, and carry what remains into the report as open points. Each round costs a full sub-agent run, so also stop early when a round brings no High finding and the Medium ones left are all findings you decline with a reason, or changes to the whole app rather than to this screen. If two rounds in a row raise the same kind of finding about the same area, the problem is the design, not the details: go back to step 2 for that part instead of nudging pixels.

## 7. Report

End with a short report, to the human, or to the calling skill for its pull request:

- what the screen does now, in two sentences,
- the states, sizes and themes that were captured,
- how many review rounds ran, the findings fixed per round (severity and one line each), and the ones left with the reason,
- design decisions the human should look at, e.g. a new component or a departure from a mockup,
- findings that concern the whole app rather than this screen (a date format, how all dialogs lay out their buttons), as suggestions for the human, kept apart from this change's open points,
- where the final screenshots are. Attach the most telling ones (main state at the main size, smallest size, dark theme) where the human will see them: in the chat, or on the issue if the tracker's tools can upload images. A GitHub pull request description can't take uploads from here, so name the screenshots there instead of linking local paths.

If screenshots go into a GitHub comment or description (e.g. committed to the branch), the human often reads them in the GitHub mobile app, which shows broken markdown for some forms. So:

- no tables: one image per line, with a bold line above it saying what it shows,
- each image as `<img src="https://github.com/<owner>/<repo>/raw/<commit sha>/<path>" alt="…">` (add `width="390"` for phone screenshots): the `/raw/` path pinned to a commit, not a `/blob/…?raw=true` link and not a branch name that moves,
- after posting, fetch the comment's rendered HTML (`gh api -H "Accept: application/vnd.github.html+json" …/issues/comments/<id> --jq .body_html`) and check that every image became an `<img>` and none is left as literal markdown text.

Delete throwaway capture scripts from the working tree, or make sure they are ignored, so they don't end up in a commit.