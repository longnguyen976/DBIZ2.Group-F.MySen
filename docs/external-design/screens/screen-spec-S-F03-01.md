# Screen Spec: S-F03-01 Interactive Park Map

| Field | Value |
| --- | --- |
| Screen ID | S-F03-01 |
| Screen name | Interactive Park Map |
| Actor | Visitor / GenZ Customer |
| Priority | Must (FR-03-01 to FR-03-04); Should (FR-03-05, as in W1) |
| Feature | F-03 Interactive Map & Park Navigation |
| Activity diagrams | AD-UC-03 (map and location, search and route, wait-time refresh) |
| Sequence diagram | SD-UC-03 (SEQ-UC03-A to SEQ-UC03-D) |
| Mockup images | `img/S-F03-01.png` (default), `img/S-F03-01-numbered.png`, state images (section 2) |
| Frame width | 390px (exported at 3x, 1170 pixels; minimum supported 375px) |
| Status | Draft |

Document Owner: Nguyễn Thị Phúc An | Last Updated: 2026-12-05

## 1. Purpose

**Shown when:** the visitor taps the **Map** tab in the bottom navigation, or "Open Park Map" on `S-F04-03`, to see the 2.5D/3D park map with points of interest (POIs), their own position, to search for an attraction, check its wait time and status, and get walking directions.

**The user leaves this screen when:** the visitor taps the back button (returns to the previous screen) or switches to another bottom navigation tab (`S-F04-01` Quest Hub, `S-F04-04` Vouchers, `S-F01-01` Profile). Search, attraction details and the route are shown on this screen as results, a bottom sheet and a map overlay, so they do not open another screen.

**Source trace:** `AD-UC-03` nodes `s3, r1` (load and render the map), `s1, d1, s2, g1, p1, d3` (location), `a2, s7, d2, s8-s11` (search), `a3, g2, s12` (route), `t2, w1, d4, w2, w3` (refresh). The Staff update flow (`start2, st1, s13, s14, st2`) is not on this screen.

## 2. Mockup

![S-F03-01](img/S-F03-01.png)

**Numbered:** each number corresponds to the `#` column of the element inventory in section 3 and matches the team numbering convention in [ui-conventions.md](../ui-conventions.md#7-component-numbering-rules-for-screen-id-numberedpng). When several identical pins exist, the number is shown once, on the first pin. Elements 5 and 6 appear only after an attraction is selected, so they are numbered on the details and route images.

| Default, numbered | Details, numbered | Route, numbered |
| --- | --- | --- |
| ![S-F03-01 numbered](img/S-F03-01-numbered.png) | ![S-F03-01 details numbered](img/S-F03-01-details-numbered.png) | ![S-F03-01 route numbered](img/S-F03-01-route-numbered.png) |

| State | Image | Numbered image |
| --- | --- | --- |
| Default | `img/S-F03-01.png` | `img/S-F03-01-numbered.png` |
| Location not allowed | `img/S-F03-01-no-location.png` | `img/S-F03-01-no-location-numbered.png` |
| Loading | `img/S-F03-01-loading.png` | `img/S-F03-01-loading-numbered.png` |
| Empty (no match) | `img/S-F03-01-empty.png` | `img/S-F03-01-empty-numbered.png` |
| Closed attraction | `img/S-F03-01-closed.png` | `img/S-F03-01-closed-numbered.png` |
| Error | `img/S-F03-01-error.png` | `img/S-F03-01-error-numbered.png` |
| Success: details | `img/S-F03-01-details.png` | `img/S-F03-01-details-numbered.png` |
| Success: route | `img/S-F03-01-route.png` | `img/S-F03-01-route-numbered.png` |

> Sample data only. Attraction names, wait times and distances in the images are illustrative. UI text in the images is Vietnamese, as required by `ui-conventions.md`.

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#6-design-tokens).

## 3. Element inventory

| # | Element | Type | Content / data source | Required | Validation |
| --- | --- | --- | --- | --- | --- |
| 1 | Back button & Coin pill | Header | Back button, screen title, coin balance pill (`#,### Xu`, `user.coin_balance`) | Yes | Back returns to the previous screen. Coin format from `ui-conventions.md` section 2 |
| 2 | Search input & Search button | Text input + secondary button | Placeholder "Search attractions or places"; Search button (`FR-03-03`). Search feedback (not-found message with similar names, closed message, error message with Try Again) appears directly below this element | Yes | Trimmed, non-empty text to submit; button disabled while empty or while the map loads. Maximum length [NEEDS CLARIFICATION: not defined] |
| 3 | Interactive park map canvas & "You are here" marker | Map | 2.5D/3D park map from the MySen backend through the Map SDK (`FR-03-01`); visitor position marker (`FR-03-02`); route line (`FR-03-04`); location-unavailable notice banner | Yes | Whole park visible on open. Position marker only when location permission is granted; it moves while the screen is open and is removed when the screen closes |
| 4 | Attraction pin & status badge | Map markers | One pin per available POI with name and status badge `Open` / `Closed` (`FR-03-01`, `FR-03-05`) | Yes | Icon plus text label, never colour alone. Touch target at least 44 by 44 CSS pixels |
| 5 | POI detail bottom sheet & close (X) button | Bottom sheet | Attraction name, zone, status badge, wait time, walking time, route summary (`X min · Y m`) after a route is shown; Close modal button (X) (`FR-03-03`, `FR-03-04`, `FR-03-05`) | No | Opens for one attraction at a time; refreshes wait time and status while open. Wait time and walking time are never added together. Covers at most half of the map height |
| 6 | Get Directions primary button | Primary button | Label "Get Directions" (`FR-03-04`) | No | Shown only when the attraction is Open and a current position is available. Full width, 48px height |
| 7 | Bottom navigation bar | Shared app navigation | Map (active) / Quest / Vouchers / Profile | Yes | Shared app shell. Touch target at least 44 by 44 CSS pixels |

## 4. States

| State | What the user sees | Trigger |
| --- | --- | --- |
| Default | Map with attraction pins (#4), the "You are here" marker (#3), search bar (#2), no sheet | Visitor opens the screen; map data loads; location permission is granted (`FR-03-01`, `FR-03-02`) |
| Location not allowed | Same map and pins, no position marker, a warning banner over the map: "Your location is not available, so the map is shown without your position." No walking time and no "Get Directions" | Visitor denies location permission (`FR-03-02`) |
| Loading | Skeleton placeholders on the map (`#E2E8F0`) with a spinner and "Loading map"; the Search button is disabled | Screen opens; map data is loading |
| Empty (search finds nothing) | Banner below #2: "No matching results found. Did you mean:" with a similar-name chip; the map stays visible | Search returns no match (`FR-03-03`) |
| Closed attraction | Error-style banner below #2: the attraction "is currently closed. Please choose another attraction on the map."; the pin shows `Closed` with icon and text; no wait time and no #6 | Matching or selected attraction has status Closed (`FR-03-03`, `FR-03-05`) |
| Error | Error banner (`#FEE2E2` background, `#991B1B` text): "Unable to load data. Please check your network connection and try again." with a secondary "Try Again" button; no partial results | Data source unavailable or returns an error (`FR-03-03`) |
| Success: details | Bottom sheet (#5) with status, wait time and walking time, and "Get Directions" (#6) | Visitor taps a pin or a search result (`FR-03-03`, `FR-03-05`) |
| Success: route | Route line on the map (#3) and route summary in the sheet (#5), for example `8 min · 450 m` | Visitor taps "Get Directions" (`FR-03-04`) |

## 5. Interactions and navigation

| # | Element | User action | System response | Goes to screen |
| --- | --- | --- | --- | --- |
| 1 | Screen | Open the screen | Loads map data and POI list, renders the map and pins (`FR-03-01`), then requests location permission. Granted: shows and keeps updating the position marker while the screen is open. Denied: keeps the map without a marker and shows the notice (`FR-03-02`) | stays |
| 2 | Search input & Search button (`#2`) | Type a name and tap Search | Queries POI data (`FR-03-03`). Error: error banner. No match: not-found message and similar names. Match, Closed: closed message, no route. Match, Open: result with location, status, wait time, walking time | stays |
| 3 | Similar-name chip (`#2` feedback) | Tap | Searches for that name, as in row 2 | stays |
| 4 | Try Again button (`#2` feedback) | Tap | Repeats the same search | stays |
| 5 | Attraction pin (`#4`) or search result | Tap | Opens the detail sheet (`#5`); refreshes wait time and status periodically while open (`FR-03-05`) | stays |
| 6 | Close modal button (X) (`#5`) | Tap | Closes the sheet and stops the refresh | stays |
| 7 | Get Directions button (`#6`) | Tap | The Map SDK calculates the walking route on the device and shows the route line and summary (`FR-03-04`; `SD-UC-03` SEQ-UC03-C) | stays |
| 8 | Back button (`#1`) | Tap | Stops position updates and returns to the previous screen | previous screen |
| 9 | Coin pill (`#1`) | Tap | Opens the loyalty wallet and voucher catalogue | S-F04-04 |
| 10 | Bottom navigation (`#7`) | Tap a tab | Switches to that main screen | S-F04-01 / S-F04-04 / S-F01-01 |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| --- | --- | --- |
| SR-001 | The park map and POI list come from the MySen backend. The visitor's position and the walking route are calculated on the device by the Map SDK. | FR-03-01; FR-03-04; `SD-UC-03` |
| SR-002 | The position marker is shown only while location permission is granted, updates while the screen is open and stops when it closes. Without permission the map and POIs still work. | FR-03-02; `AD-UC-03 d1, d3` |
| SR-003 | A search ends in exactly one outcome: error, no match, match with attraction Closed, or match with attraction Open. A failed or empty search never shows misleading results. | FR-03-03; `AD-UC-03 d2` |
| SR-004 | A route is offered only for an Open attraction and only when a current position is available. | FR-03-04; `AD-UC-03 s11, s12` |
| SR-005 | Walking time and wait time are separate values, each shown on its own, never added together. | `SD-UC-03` notes |
| SR-006 | While an attraction is being viewed, wait time and status refresh periodically. A Closed attraction shows its Closed status instead of a wait time. | FR-03-05; `AD-UC-03 t2, w1, d4` |
| SR-007 | Wait time and status are saved by Staff through the operations interface. This screen reads the stored values only, so a Staff update appears at the next refresh or search, not instantly. | FR-03-06; `AD-UC-03 s13` |
| SR-008 | Open / Closed status and the "You are here" marker are never shown by colour alone: each has an icon and a text label. | `ui-conventions.md` section 5 (`WCAG 2.2, 1.4.1`) |
| SR-009 | One primary button per screen ("Get Directions"). Search and Try Again are secondary buttons (outline style). Button labels are verb-first. | `ui-conventions.md` sections 1 and 3 |
| SR-010 | Coin balance uses `#,### Xu`; distance and walking time use `X min · Y m` (or `km` from 1000 m); times use `HH:mm`. | `ui-conventions.md` section 2 |
| SR-011 | Messages follow the patterns in `ui-conventions.md` section 4: closed attraction, empty search result, network / data load error. | `ui-conventions.md` section 4 |

## 7. Linked requirements

| FR ID | Priority | What this screen does for it |
| --- | --- | --- |
| FR-03-01 | Must | Shows the 2.5D/3D park map and the pins (#3, #4) |
| FR-03-02 | Must | Shows and updates the position marker while the screen is open (#3); shows the notice when permission is denied |
| FR-03-03 | Must | Provides search and shows results, the not-found message with similar names, the closed message and the retry message (#2, #5) |
| FR-03-04 | Must | Shows the walking route, walking time and distance after "Get Directions" (#3, #5, #6) |
| FR-03-05 | Should | Shows and refreshes the wait time and Open / Closed status of the attraction being viewed (#4, #5) |
| FR-03-06 | Must | Not on this screen. This screen shows the values Staff save |

## 8. Responsive and accessibility notes

- Design baseline 390px; smallest supported width 375px. The search bar and header stay on one row; the sheet covers at most half of the map height so the position marker stays visible.
- Body text contrast at least 4.5:1; state is never carried by colour alone (`WCAG 2.2, 1.4.3`, `1.4.1`).
- Map pins, buttons and bottom tabs have a touch target of at least 44 by 44 CSS pixels (`WCAG 2.2, 2.5.8`).
- Wait-time and status changes and the "currently closed" message are announced to screen readers (live region). Map pins and the sheet are reachable by keyboard and screen-reader focus; closing the sheet returns focus to the pin or result that opened it.

## 9. Open questions

| # | Question | Blocking? | Status |
| --- | --- | --- | --- |
| 1 | [NEEDS CLARIFICATION: priority. W1 lists FR-03-05 as Should and FR-03-02, FR-03-03 as Must; the cost sheet lists FR-03-02 as Should and FR-03-03 as Could. Which is correct?] | No | Open (W1 priorities used) |
| 2 | [NEEDS CLARIFICATION: FR-03-02 defines no prompt to enable location after a denial.] | No | Open (notice only, no prompt) |
| 3 | [NEEDS CLARIFICATION: FR-03-04 needs a current location. What does the visitor get when it is unavailable?] | Yes | Open (button hidden) |
| 4 | [NEEDS CLARIFICATION: refresh interval for position and wait time is not defined in FR-03-02 and FR-03-05.] | No | Open |
| 5 | [NEEDS CLARIFICATION: how a visitor clears a route or a search is not defined.] | No | Open (not drawn) |
| 6 | [NEEDS CLARIFICATION: what does the visitor see if map data cannot load at open, or GPS / Beacon returns no position?] | No | Open (loading state only) |
| 7 | [NEEDS CLARIFICATION: `ui-conventions.md` section 7 allows 7 numbered elements for this screen. Search feedback messages and the location notice are documented as part of #2 and #3, not as separate numbers. Confirm with the integrator.] | No | Open |
| 8 | [NEEDS CLARIFICATION: `S-F03-02` (Staff update screen) is not in the Screen List, and W1 row `FR-03-06-FE` points to `S-F06-01`. Is the Staff update form part of `S-F06-01`?] | No | Open |
