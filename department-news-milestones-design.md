# Department News Worker: Milestones Feature Design Record

Status: DESIGN ONLY. Nothing has been built, committed, or deployed.
Design conversation date: December 3, 2026 (Central time).
Worker: `department-news-display` (Cloudflare Worker, entry file `index.js`).
Owner: Brandon, Fargo Fire Department (GitHub `wehnerb`, Cloudflare subdomain `bwehner`).

---

## 0. How to use this document (instructions for a new chat)

If this document is pasted into a new chat together with the current `index.js` of the department news worker:

1. Treat Section 2 (decisions) as the user's settled requirements. Treat Section 3 (proposals) as suggestions that were not explicitly confirmed; ask about them or flag them when building.
2. Section 6 ("What the code looked like") describes the worker as it was on 2026-12-03. The uploaded code is the source of truth. If line numbers, function names, or behavior differ, trust the uploaded code and point out the differences. Never assume file contents.
3. Do not build until the user asks. When the user does ask to build, the deliverable is a prompt for Claude Code (a downloadable `.md` file with exact find-and-replace strings, a `CACHE_VERSION` increment, and an instruction to push to a new branch and open a PR targeting `staging`, not `main`). See Section 8.
4. Provide a confidence level and flag any guess as a guess. The user wants straight, factual answers, and wants to be called out if he is wrong.

Tag legend used in this document:

- `[DECIDED]`: stated or confirmed by the user.
- `[PROPOSED]`: suggested by Claude, not explicitly confirmed. Needs confirmation or a flag at build time.
- `[OBSERVED]`: read from the worker code on 2026-12-03. Verify against the current code.
- `[UNVERIFIED]`: believed true but not tested or confirmed.

---

## 1. Feature summary

Add an automatic "Department milestones" panel to the department news display (`?station=dept`). It is generated from a separate tab on the same Google Sheet the worker already reads. It shows:

- Birthdays (name and date only; never year or age).
- Work (service) anniversaries, with years of service.
- A retirement countdown, which turns into a celebration on the retirement day.

The data format does not have to match the news item format. The milestones are generated rows, not news items.

Primary use: the split layout, where station news fills one half of the display and department news the other half. The user still wants everything built for all layouts.

---

## 2. Decisions

### 2.1 Scope and placement

- `[DECIDED]` Shown only when `station=dept` (the department news feed).
- `[DECIDED]` Data lives in a separate tab on the existing department news spreadsheet.
- `[DECIDED]` The panel is placed above the news cards.
- `[DECIDED]` Must work in all layouts (`split`, `wide`, `tri`, `full`). The split layout is the primary one. Tri layout was mocked and approved ("tri layout looked good").
- `[DECIDED]` Cleanup job must never touch this tab (see 2.7).

### 2.2 Sheet data and opt-in

Source data per person: name, birthday, hire date, retirement date (only if announced).

- `[DECIDED]` Opt-in is required, with one opt-in column per data column, so one per category: birthday, service anniversary, retirement.
- `[DECIDED]` A blank opt-in means the item is not shown. (Claude proposed "blank means no", the user agreed to opt-in columns.)
- `[PROPOSED]` Column layout (not confirmed; the user has not approved this exact order):

| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| Name | Birthday | Show birthday | Hire date | Show service | Retirement date | Show retirement |

- `[PROPOSED]` Tab name: `Milestones` (not decided). It must be a separate constant, not an entry in `STATION_TAB_MAP`.
- `[PROPOSED]` Header row skipped (as the existing tabs do). Accepted opt-in values, case-insensitive: `Y`, `YES`, `TRUE`. A Google Sheets checkbox returns `TRUE` through `FORMATTED_VALUE`. Not decided.
- `[PROPOSED]` Date format in the sheet: `M/D/YYYY`. A birthday may also be `M/D` (year is never displayed). Hire and retirement dates need the year. Add Google Sheets data validation on the tab.

### 2.3 Birthdays

- `[DECIDED]` Show name and date only. Never show the birth year or age.
- `[DECIDED]` Look-ahead window is configurable, default 7 days. Setting it to 0 shows today only.
- `[DECIDED]` The look-ahead window applies to both birthdays and service anniversaries (one shared setting).
- `[DECIDED]` The window must roll across year boundaries (for example, Dec 30 should catch Jan 2).
- `[DECIDED]` Feb 29 birthdays: in non-leap years, show on Feb 28, and note that it is a leap day birthday. In leap years, show on Feb 29.
  - Note: the user first said "show on the 29th in non-leap years", then corrected it. Feb 29 does not exist in non-leap years, so the correct rule is Feb 28.
  - `[PROPOSED]` Label text "Leap day birthday". Use the same label in leap years too (not decided).

### 2.4 Service anniversaries

- `[DECIDED]` Years of service shown, selectable: every X years, or all years. One setting, where 1 means every year and 5 means only 5, 10, 15, and so on.
- `[DECIDED]` Uses the shared look-ahead window (same setting as birthdays).
- `[PROPOSED]` Years of service = anniversary year minus hire year. Skip anything under 1 year (the hire date itself is not an anniversary). Skip hire dates in the future.
- `[PROPOSED]` A Feb 29 hire date follows the same Feb 28 rule in non-leap years (not discussed).

### 2.5 Retirement countdown

- `[DECIDED]` Retirement date is optional and only used when announced (blank means nothing shown).
- `[DECIDED]` Shown within X days of the retirement date. X is its own setting, separate from the birthday and anniversary look-ahead.
- `[DECIDED]` It counts down each day ("N days"). On the day of retirement it switches to a celebration (multicolor confetti icon, see Section 5). After the date passes, the item drops off (not shown the day after).
- `[PROPOSED]` Example sub-label text: "Retires Jan 19, 2027" (upcoming), "Retires today" (day-of). Singular "1 day".

### 2.6 Display behavior

- `[DECIDED]` Each row has a small circular chip on the left holding the original single-color icon: cake (birthday), award/rosette (anniversary), hourglass (retirement).
- `[DECIDED]` On the right side of each row, the text normally shown is replaced by a multicolor icon on the day itself:
  - Birthday today: multicolor cake icon, replacing the word "Today".
  - Anniversary today: multicolor calendar-with-star icon (the user chose the calendar from six options).
  - Retirement day: multicolor confetti icon.
- `[DECIDED]` Rows that are not day-of keep text on the right (a date such as "Fri 12/4", or a countdown such as "47 days").
- `[PROPOSED]` My reading: icon-replaces-text applies on the day itself only; "coming up" rows keep their text. The user did not object, but did not state it either. Confirm.
- `[DECIDED]` Icons are inline SVG (no icon fonts, no emoji, no external loads).
- `[DECIDED]` The user rejected emoji-style icons in favor of Tabler-style line icons. The party popper does not exist in Tabler, so confetti was chosen for celebration.
- `[PROPOSED]` Known oddity: an anniversary row shows a rosette on the left and a calendar on the right. If it looks odd on staging, change the left or right icon.

### 2.7 Cleanup job

- `[DECIDED]` The scheduled cleanup must never touch the milestones tab.
- `[OBSERVED]` Why this matters: `runCleanup` loops over every tab in `STATION_TAB_MAP`, and `cleanupTab` treats column D as an expiration date and deletes rows more than `DELETE_EXPIRED_AFTER_DAYS` days past it, as long as columns A, B, and C are non-empty and column F (recurrence) is blank. The milestones layout would put a retirement date or hire date in a column the cleanup reads as "expiration", so rows would be deleted. The milestones tab must live in its own constant and never be added to `STATION_TAB_MAP`. At build time, verify that `runCleanup` iterates only `STATION_TAB_MAP`.
- `[PROPOSED]` Nothing is auto-deleted on this tab. Staff remove rows manually (for example, after someone retires).

### 2.8 Configuration constants

All settings live in the CONFIGURATION block at the top of `index.js`, next to existing constants like `NEW_ITEM_THRESHOLD_DAYS`.

| Constant (proposed names) | Meaning | Default |
|---|---|---|
| `MILESTONE_LOOKAHEAD_DAYS` | Days ahead for birthdays and anniversaries. 0 = today only | 7 `[DECIDED]` |
| `SERVICE_MILESTONE_EVERY_N_YEARS` | 1 = every year. 5 = 5, 10, 15... | Not decided; propose 1 |
| `RETIREMENT_COUNTDOWN_DAYS` | Show retirement countdown within this many days | Not decided; mockups used 90 only as an example |
| `MILESTONES_TAB_NAME` | Sheet tab name, kept separate from `STATION_TAB_MAP` | `Milestones` `[PROPOSED]` |

Names and defaults other than the 7-day look-ahead are proposals. Column indexes for the new tab should be named constants (like the existing `COL_*` constants), not magic numbers.

---

## 3. Open questions (not yet decided)

1. Tab name, column order, and accepted opt-in values (Section 2.2).
2. Default values for `SERVICE_MILESTONE_EVERY_N_YEARS` and `RETIREMENT_COUNTDOWN_DAYS`.
3. Placement in `wide` and `full`: the panel is above the news cards (decided for the panel in general), but the first wide mockup showed it in a right-hand column beside the news. Confirm which, and design `full` (1920x1075), which was never mocked.
4. Sort order within the panel: day-of rows first, then upcoming rows by date is the mock's behavior. Order among types on the same date is unspecified.
5. Whether to cap the number of rows so the panel cannot push news off screen or force the scroll.
6. Label for Feb 29 birthdays in leap years, and Feb 29 hire dates.
7. Whether the multicolor icon replacement applies only on the day itself (Section 2.6).
8. Whether staff want a way to hide a row temporarily without deleting it (the opt-in column already does this).

---

## 4. Date and time rules

All time handling uses Central time with DST (`America/Chicago`), per project rules.

`[PROPOSED]` implementation approach (not yet written):

- Compute "today" once per request as Central year, month, day using `Intl.DateTimeFormat` with `timeZone: 'America/Chicago'` and `formatToParts`.
- Do date math in whole calendar days using `Date.UTC(y, m - 1, d) / 86400000`. UTC has no DST, so day differences cannot be off by one around the DST changes (a Central day can be 23 or 25 hours long, which breaks 24-hour-millisecond math).
- The sheet values are plain dates with no time, so no timezone conversion of them is needed. Do not reuse `parseSheetDateTime` for them: it requires a time component, and its fallback (`new Date(s)`) can land on the wrong day.
- For a month/day, the occurrence in year Y is `Date.UTC(Y, m-1, d)`. If it is Feb 29 and Y is not a leap year, use Feb 28.
- To roll across years, test the occurrence in the current year and the next year. Include it when `0 <= occurrenceDay - todayDay <= MILESTONE_LOOKAHEAD_DAYS`.
- Anniversary years = occurrence year minus hire year. Show only if years >= 1 and `years % SERVICE_MILESTONE_EVERY_N_YEARS === 0`.
- Retirement: `offset = retirementDay - todayDay`. Show when `0 <= offset <= RETIREMENT_COUNTDOWN_DAYS`. Offset 0 is the celebration state. A negative offset is not shown.
- Build the `Intl.DateTimeFormat` object once per request, not per row. `[OBSERVED]` the existing `parseSheetDateTime` builds one per call. `[UNVERIFIED]` Claude has not measured CPU time. The notes say the free tier has a 10 ms CPU limit per request, so avoid per-row formatter construction.

Code style: string concatenation and `var`/`function` style like the existing file. No template literals (project rule).

---

## 5. Visual design

### 5.1 Display context

- Dark display background; cards are translucent white over it. Existing worker constants cover text colors and card colors; reuse them where they fit.
- Hardware: Raspberry Pi 4B, Chromium with no GPU acceleration, 1920x1080 display. The worker is loaded in an iframe by APS SmartHub.
- Layout sizes: `wide` 1735x720, `split` 852x720, `tri` 558x720, `full` 1920x1075.
- Display time is 15 seconds per slide (`DISPLAY_DURATION_SECONDS`). The existing scroll animation handles overflow. More panel rows means more scrolling.

### 5.2 Split layout panel (mocked at about 372 px wide)

```
+--------------------------------------------------+
| (confetti, amber) Department milestones          |
|--------------------------------------------------|
| [cake chip] Happy birthday, Capt. D. Larson [CAKE]|  <- day-of, pink tint
| [award chip] Eng. R. Hall                  [CAL*] |  <- day-of, amber tint
|             15 years of service today            |
| [hourglass chip] Lt. P. Nguyen            [CONF] |  <- day-of, neutral tint
|             Retires today                        |
|  COMING UP                                       |
| [cake chip] FF M. Okafor                 Fri 12/4|
| [award chip] FF T. Ibarra                Sun 12/6|
|             10 years of service                  |
| [hourglass chip] Lt. J. Berg              48 days|
|             Retires Jan 20, 2027                 |
+--------------------------------------------------+
  (news cards follow below the panel)
```

`[CAKE]`, `[CAL*]`, and `[CONF]` are the multicolor icons from Section 5.4. All names above are fictional.

### 5.3 Tri layout (mocked at about 210 px wide)

- Header text shortens to "Milestones".
- One line per person; sub-labels shorten (for example "15 years", "Retires today"). Upcoming dates use `12/4` instead of `Fri 12/4`.
- Chip 24 px, right icon 22 px.
- The user approved this version.

### 5.4 Colors and styles from the mockups

Row structure: a flex row with an icon chip (circle, 28 px; 24 px in tri), a text block, and a right-aligned tag or icon. Text sizes in the mock: name 13 px, sub-label 11 px, header 13 px, and the countdown tag 13 px.

| Element | Color |
|---|---|
| Panel background | `rgba(255,255,255,0.05)`, border `1px solid rgba(255,255,255,0.12)`, radius 6 px |
| Header icon (confetti) | `#fac775` |
| Birthday chip | bg `rgba(244,114,182,.2)`, icon `#f9a8d4` |
| Anniversary chip | bg `rgba(250,199,117,.2)`, icon `#fac775` |
| Retirement chip | bg `rgba(133,183,235,.2)`, icon `#85b7eb` |
| Birthday day-of row | bg `rgba(244,114,182,.14)`, border `1px solid rgba(244,114,182,.35)` |
| Anniversary day-of row | bg `rgba(250,199,117,.14)`, border `1px solid rgba(250,199,117,.35)` |
| Retirement day-of row | bg `rgba(255,255,255,.07)`, border `1px solid rgba(255,255,255,.2)` |
| "COMING UP" label | `rgba(255,255,255,0.5)`, 11 px, letter-spacing 0.04em |
| Upcoming date tag | birthday `rgba(255,255,255,.75)`, anniversary `#fac775`, countdown `#85b7eb` |

Project rule: no hardcoded colors when a shared constant exists. These are new colors, so either add them as named constants (for example in the worker's CONFIGURATION block or `shared/colors.js`) or reuse existing constants where they match. Not decided.

### 5.5 Icons (inline SVG; Tabler Icons)

- Source: Tabler Icons v3.55.0, outline set, MIT license (`[OBSERVED]` license and version read from the package on 2026-12-03). Icons are 24x24, stroke width 2, round caps and joins, `fill="none"`.
- Left chips use single-color versions (stroke `currentColor`). The right-hand day-of icons are multicolor, with a different stroke color per path.
- Define each symbol once in a hidden `<svg>` and reference it with `<use>`, to avoid repeating paths per row. `[UNVERIFIED]` Claude has not confirmed that `<use href>` (without `xlink:href`) renders on the Pis' older Chromium. Test on staging, and fall back to inlining the paths per row if needed.
- Size the icons with `width`/`height` attributes. Give the icon an `aria-label` or equivalent where the icon carries meaning that the row text does not repeat. The row text already says "Retires today" and so on.
- No Google Fonts, no icon fonts, no emoji. The notes say external font loading on the Pis is unreliable and system font fallback is inconsistent.

Single-color left-chip icons (paths, stroke `currentColor`):

```
cake (birthday):
  M3 20h18v-8a3 3 0 0 0 -3 -3h-12a3 3 0 0 0 -3 3v8
  M3 14.803c.312 .135 .654 .204 1 .197a2.4 2.4 0 0 0 2 -1a2.4 2.4 0 0 1 2 -1a2.4 2.4 0 0 1 2 1a2.4 2.4 0 0 0 2 1a2.4 2.4 0 0 0 2 -1a2.4 2.4 0 0 1 2 -1a2.4 2.4 0 0 1 2 1a2.4 2.4 0 0 0 2 1c.35 .007 .692 -.062 1 -.197
  M12 4l1.465 1.638a2 2 0 1 1 -3.015 .099l1.55 -1.737

award (anniversary):
  M6 9a6 6 0 1 0 12 0a6 6 0 1 0 -12 0
  M12 15l3.4 5.89l1.598 -3.233l3.598 .232l-3.4 -5.889
  M6.802 12l-3.4 5.89l3.598 -.233l1.598 3.232l3.4 -5.889

hourglass-high (retirement):
  M6.5 7h11
  M6 20v-2a6 6 0 1 1 12 0v2a1 1 0 0 1 -1 1h-10a1 1 0 0 1 -1 -1
  M6 4v2a6 6 0 1 0 12 0v-2a1 1 0 0 0 -1 -1h-10a1 1 0 0 0 -1 1

confetti (panel header, single color #fac775): same paths as the multicolor confetti below.
```

Multicolor day-of icons (the right-hand icons). Per-path stroke colors:

```
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <symbol id="ms-cake" viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M3 20h18v-8a3 3 0 0 0 -3 -3h-12a3 3 0 0 0 -3 3v8" stroke="#f9a8d4"/>
      <path d="M3 14.803c.312 .135 .654 .204 1 .197a2.4 2.4 0 0 0 2 -1a2.4 2.4 0 0 1 2 -1a2.4 2.4 0 0 1 2 1a2.4 2.4 0 0 0 2 1a2.4 2.4 0 0 0 2 -1a2.4 2.4 0 0 1 2 -1a2.4 2.4 0 0 1 2 1a2.4 2.4 0 0 0 2 1c.35 .007 .692 -.062 1 -.197" stroke="#60a5fa"/>
      <path d="M12 4l1.465 1.638a2 2 0 1 1 -3.015 .099l1.55 -1.737" stroke="#facc15"/>
    </symbol>
    <symbol id="ms-calstar" viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M11 21h-5a2 2 0 0 1 -2 -2v-12a2 2 0 0 1 2 -2h12a2 2 0 0 1 2 2v3.5M4 11h11" stroke="#60a5fa"/>
      <path d="M16 3v4M8 3v4" stroke="#f87171"/>
      <path d="M17.8 20.817l-2.172 1.138a.392 .392 0 0 1 -.568 -.41l.415 -2.411l-1.757 -1.707a.389 .389 0 0 1 .217 -.665l2.428 -.352l1.086 -2.193a.392 .392 0 0 1 .702 0l1.086 2.193l2.428 .352a.39 .39 0 0 1 .217 .665l-1.757 1.707l.414 2.41a.39 .39 0 0 1 -.567 .411l-2.172 -1.138" stroke="#facc15"/>
    </symbol>
    <symbol id="ms-confetti" viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M4 5h2M5 4v2" stroke="#f472b6"/>
      <path d="M11.5 4l-.5 2" stroke="#60a5fa"/>
      <path d="M18 5h2M19 4v2" stroke="#4ade80"/>
      <path d="M15 9l-1 1" stroke="#a78bfa"/>
      <path d="M18 13l2 -.5" stroke="#facc15"/>
      <path d="M18 19h2M19 18v2" stroke="#60a5fa"/>
      <path d="M14 16.518l-6.518 -6.518l-4.39 9.58a1 1 0 0 0 1.329 1.329l9.579 -4.39" stroke="#fb923c"/>
    </symbol>
  </defs>
</svg>
```

Usage example: `<svg class="ri" width="28" height="28" aria-label="Retires today"><use href="#ms-confetti"/></svg>`. (Size 22 in tri.) Note this snippet was written for the mockups. It must be converted to the worker's string-concatenation style when built, and the `id` values must be unique on the page.

Icon options that were considered and not chosen: confetti-only (chosen for retirement), balloon, gift, sparkles (retirement day-of); rosette, medal, trophy, shield-with-star, flame (anniversary right-hand icon; calendar-with-star was chosen). Tabler has no party popper or party hat icon `[OBSERVED]`.

---

## 6. What the worker code looked like (2026-12-03)

`[OBSERVED]` from the uploaded `index.js` (about 719 lines). Verify all of this against the current file.

- Runtime: Cloudflare Worker, `fetch` handler plus `scheduled` handler (cron cleanup). `GET`/`HEAD` only. `/healthz` endpoint. Imports from `./shared/` (`fetch-helpers.js`, `html.js`, `google-auth.js`, `colors.js`, `layouts.js`).
- Secrets: `GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_PRIVATE_KEY`, `GOOGLE_SHEET_ID`. The token is requested with scope `https://www.googleapis.com/auth/spreadsheets` (read and write).
- URL params: `station` (`dept`, `1` to `8`; maps through `STATION_TAB_MAP` to tab names `Department News`, `FS#1` to `FS#8`), `layout` (`split` default, `wide`, `full`, `tri`), `bg=dark`.
- `fetchSheetRows(env, token, tabName)`: reads range `<tab>!A:G`, `valueRenderOption=FORMATTED_VALUE`, drops the header row (`slice(1)`), caches with the Workers Cache API. The cache key includes `CACHE_VERSION` (was 4), the sheet ID, and the encoded tab name. `CACHE_SECONDS` was 300. The range is hardcoded to `A:G`, so it needs a parameter for the milestones tab.
- `parseSheetDateTime(raw)`: parses `M/D/YY H:MM AM/PM` as Central time. The regex requires a time. Fallback is `new Date(s)`. Builds a new `Intl.DateTimeFormat` on every call.
- `processRows(rows, now)`: converts news rows to items (columns: title 0, text 1, posted 2, expiration 3, posted by 4, recurrence 5, stop after 6); handles recurring items; sorts new items first.
- `renderHtml(items, layout, tabName, darkBg)`: builds the whole page with string concatenation (no template literals). Content sits in `#scroller` > `#scroll-inner`. An inline script applies a one-time CSS keyframe scroll if content overflows by more than 20 px. The `layout` argument is accepted but not used inside `renderHtml`, and `LAYOUTS` is imported but not used in this file. Layout sizing relies on the viewport (`100vh`) and `rem`. For tri/narrow handling, use CSS media queries on viewport width or add a layout class; both would work within the one-URL constraint. Claude could not see `shared/layouts.js`.
- Cleanup: `runCleanup(env)` loops over `Object.entries(STATION_TAB_MAP)` and calls `cleanupTab`, which deletes expired non-recurring rows through Sheets `batchUpdate` (`deleteDimension`).
- Display timing constants: `DISPLAY_DURATION_SECONDS = 15`, `SCROLL_PAUSE_SECONDS = 5`, scroll speed clamps 20 to 75 px/s.
- Existing styles: card background alternating `COLOR_REGULAR_A/B` and `COLOR_NEW_A/B`; `FONT_SIZE_TITLE = 2.6rem`, `FONT_SIZE_META = 0.8rem`, `FONT_SIZE_BODY = 1.4rem`. The mockups used much smaller pixel sizes because the mock is scaled down. Real sizes should follow the worker's `rem` scale, and the real display sizes will need checking against the Pi.

---

## 7. Constraints and risks

### 7.1 Privacy and security

- `[DECIDED]` Opt-in per category, blank means hidden; never display birth year or age.
- `[PROPOSED]` The worker emits only what is displayed (rows inside the window). It should not log names or dates, and should not expose the raw sheet.
- `[UNVERIFIED]` Claude assumes the worker URLs (`<name>.bwehner.workers.dev`) are publicly reachable, because nothing in `index.js` adds authentication. If so, anyone with the URL can see the names and dates currently shown. Confirm whether the URLs are reachable without authentication. The sheet itself is private.
- Project rule: everything visible in the code is public; anything private is a secret. Keep personnel data in the sheet only, never in the repo.
- All sheet text rendered into HTML must go through `escapeHtml` (the existing helper in `shared/html.js`).
- Be defensive on malformed data: skip rows with unparseable dates instead of failing the whole page, and `console.error` without logging personal data.

### 7.2 Platform

- Free tier only (project rule). The feature adds at most one cached Sheets read per dept page load, which falls within the same Worker request.
- `[UNVERIFIED]` CPU: the free tier has a 10 ms CPU limit per request. Keep per-row work light (Section 4). Not measured.
- No `X-Frame-Options: SAMEORIGIN` (breaks the iframe loading).
- Pi/Chromium quirks from the project notes: hardware acceleration disabled; `document.fonts.ready` resolves too early; `ResizeObserver` fires before layout settles; CSS keyframe animations are more reliable than requestAnimationFrame loops. Do not change the existing scroll logic without a reason.
- Displays accept only a single static URL: no extra parameters per display beyond what the iframe URL already contains.

---

## 8. Build and delivery process (project rules)

These come from the user's project instructions and notes; apply them when building.

1. Before any code suggestion for a Worker, confirm you have the current code (ask the user to upload it). Never suggest edits based on assumed file contents.
2. Code must be well commented (each section clearly labeled), follow current best practices, and be reviewed for errors and security issues before it is presented.
3. Deliver the change as a prompt for Claude Code, as a downloadable `.md` file with exact find-and-replace strings and an increment of `CACHE_VERSION`. State what to do, and end it with an instruction such as: "When finished, push to a new branch and open a PR targeting the staging branch, not main."
4. The user tests on staging (`department-news-display-staging.bwehner.workers.dev` by the naming pattern in the notes) on actual Pi hardware before merging to `main`. Things to test: tri and split layouts, the icons (`<use href>`), scroll behavior with the added panel, and day-of rows (temporarily set sheet dates to today).
5. After the change ships, remind the user to update the documentation in the `ffd-display-system-documentation` repo (commit directly to `main`). The docs should cover: how the milestones tab works, the sheet layout, the config constants, and the opt-in model, plus anything IT would need to support it.
6. `[OBSERVED]` The notes list a separate open issue on this worker: the scroll animation was intermittently failing on Pi hardware, and a CSS keyframe fix was on staging pending hardware confirmation. The state of that issue may have changed. Check before assuming.

Suggested test cases for the build (not yet written):

- Lookahead 0 and 7; window crossing Dec 31 to Jan 1.
- Feb 29 birthday in a leap year and a non-leap year (shows Feb 28, with the label).
- Hire dates in the current year (skipped), exact N-year multiples, and N = 1.
- Retirement: exactly the threshold, one day out, the day itself, and the day after (hidden).
- Blank or malformed dates, blank opt-in, and an opted-in row with a blank date.
- The DST change days (March and November) for countdown arithmetic.
- An empty milestones tab, a missing tab, and a Sheets API error (the news must still render).
- Cleanup job: confirm it never reads or deletes from the milestones tab.

---

## 9. Mockup history (for context)

The mockups were rendered in chat and are not reproduced as files. In order:

1. Wide layout: news cards on the left, a milestones panel on the right (cake, award, hourglass chips).
2. Split layout (department half) with the panel above the news cards, plus a tri layout. Birthdays without year or age.
3. Retirement-day icon comparison: confetti, balloon, gift, sparkles.
4. Multicolor confetti on the right of the retirement day-of row (hourglass kept on the left).
5. Multicolor cake, plus six anniversary icon options (rosette, medal, trophy, shield-star, flame, calendar-star).
6. Final: day-of rows show multicolor cake, calendar-star, and confetti on the right, with original single-color icons kept on the left (Section 5.2).

All names in the mockups (Capt. D. Larson, FF M. Okafor, Eng. R. Hall, FF T. Ibarra, Lt. P. Nguyen, Lt. J. Berg) are fictional.
