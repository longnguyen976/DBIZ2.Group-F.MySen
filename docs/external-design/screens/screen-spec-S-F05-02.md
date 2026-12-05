# Screen Spec: S-F05-02 Partner Rental & Booking

| Field | Value |
| --- | --- |
| Screen ID | S-F05-02 |
| Screen name | Partner Rental & Booking |
| Actor | F&B / Retail Partner (rental tab); Indie Artist & Creator (performance tab); Visitor / GenZ Customer (read-only event calendar tab). Secondary actor: Staff & Admin, who maintain spaces and decide requests on `S-F06-01` |
| Priority | Must (FR-05-05 is Must; FR-05-04, FR-05-06, FR-05-07 and FR-05-08 are Should) |
| Feature | F-05 Partner Platform & Event Management |
| Activity diagrams | [AD-UC-06](../../activity/AD-UC-06.md) (actions "Choose a space and submit rental request", "Resubmit request?"), [AD-UC-07](../../activity/AD-UC-07.md) (actions "Submit performance schedule", "Resubmit schedule?", "Open Events tab and pick date and category") |
| Mockup images | `img/S-F05-02-rental.png` (default, Rental Spaces tab), `img/S-F05-02-rental-numbered.png`, tab, state and modal images (section 2) |
| Frame width | 1440px for the Admin & Partner Web Portal (minimum supported 1280px); 390px for the mobile Events view (exported at 3x) |
| Figma frame | `MySen Portal / F-05 Partner & Social / S-F05-02` and `MySen App / F-05 Partner & Social / S-F05-02-calendar-mobile` |
| Status | Draft |

Document Owner: Trần Hương Ly | Last Updated: 2026-12-05

## 1. Purpose

**Shown when:** a signed-in partner opens the portal to browse rental spaces and send a rental request; a signed-in Indie artist submits a performance schedule and checks its result; or any signed-in user (including a visitor in the mobile app, Events tab) opens the event calendar to see approved performances.

**The user leaves this screen when:** the user confirms Log Out (`S-F00-01`), goes back to the Main Menu, or opens another screen from the shared navigation. Requesting a space, submitting a schedule, resubmitting and filtering the calendar all stay on this screen.

The screen has three tabs, shown by role: Partner sees `Rental Spaces` and `Event Calendar`; Indie artist sees `Performances` and `Event Calendar`; Visitor sees `Event Calendar` only.

## 2. Mockup

![S-F05-02](img/S-F05-02-rental.png)

Sample data only. Space names, prices, artist names and dates in the images are illustrative.

**Numbered:** each number corresponds to the `#` column of the element inventory in section 3 and matches the team numbering convention in [ui-conventions.md](../ui-conventions.md#7-component-numbering-rules-for-screen-id-numberedpng). Rows 1 to 4 are the standard elements of the master numbering map; rows 5 to 17 are the other elements of this screen. Elements that are only visible on one tab, in a state or in a modal are numbered on that image.

| Rental Spaces tab, numbered | Performances tab, numbered |
| --- | --- |
| ![S-F05-02 numbered](img/S-F05-02-rental-numbered.png) | ![S-F05-02 performances numbered](img/S-F05-02-performances-numbered.png) |

| Event Calendar tab, numbered | Mobile Events view (Visitor), numbered |
| --- | --- |
| ![S-F05-02 calendar numbered](img/S-F05-02-calendar-numbered.png) | ![S-F05-02 calendar mobile numbered](img/S-F05-02-calendar-mobile-numbered.png) |

| Confirm Rental Request dialog (M-F05-03), numbered | Error, numbered |
| --- | --- |
| ![S-F05-02 confirm numbered](img/S-F05-02-confirm-numbered.png) | ![S-F05-02 error numbered](img/S-F05-02-rental-error-numbered.png) |

| State | Image |
| --- | --- |
| Rental Spaces tab (default) | `img/S-F05-02-rental.png` |
| Performances tab | `img/S-F05-02-performances.png` |
| Event Calendar tab | `img/S-F05-02-calendar.png`, mobile: `img/S-F05-02-calendar-mobile.png` |
| Empty | `img/S-F05-02-rental-empty.png` (rental, numbered: `img/S-F05-02-rental-empty-numbered.png`); `img/S-F05-02-calendar-empty.png` (calendar, numbered: `img/S-F05-02-calendar-empty-numbered.png`) |
| Loading | `img/S-F05-02-rental-loading.png` |
| Error | `img/S-F05-02-rental-error.png` (list request fails) |
| Success | Toasts and banners only (section 4); no separate screen |
| Confirm dialog | `img/S-F05-02-confirm.png` (M-F05-03) |

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#6-design-tokens). HTML sources of the images are in `mockup-html/`.

## 3. Element inventory

| # | Element | Type | Content / data source | Required | Validation |
| --- | --- | --- | --- | --- | --- |
| 1 | Partner/Service category tabs | Tab bar | `"Rental Spaces"` \| `"Performances"` \| `"Event Calendar"`; tabs shown depend on the role (section 1) | Yes | One tab active at a time (green underline + bold text, not colour alone); opens on the first tab of the role |
| 2 | Rental space / Tour package card | Card in a 2-column list | `space.name`, `space.location`, `space.size_m2` (`"[n] m²"`), `space.price` (`#,### đ`), availability badge `space.availability_status` (`"Available"` or `"Booked"`), button `"Request Space"` (`FR-05-07`). A tour package variant is not in W1 and is not built (see Open Questions #2) | Yes | Badge always has icon + text. `Available`: button is enabled. `Booked`: button is disabled and labelled `"Booked"`. The selected card has a `2px` primary border |
| 3 | Date & slot picker | Date and time inputs | Rental tab: `"Start date"`, `"End date"` (`dd/MM/yyyy`). Performances tab: `"Date"`, `"Start time"`, `"End time"` (`HH:mm`). Calendar tab: `"Date"` filter (`dd/MM/yyyy`) | Yes (rental, performances); No (calendar, default today) | Rental: start date not in the past, end date not before start date. Performances: date not in the past, end time after start time. Errors appear below the field |
| 4 | Send Request primary button | Primary button | Rental tab: `"Send Request"`. Performances tab: `"Send Schedule"` (`FR-05-04`, `FR-05-08`) | Yes | Disabled (`#CBD5E1`) until all required fields are valid; the only primary button visible on a tab; rental opens M-F05-03, performance submits directly |
| 5 | Header bar | Header | Logo + `"MySen Partner Portal"`, notification bell with unread count (`notification.unread_count`), account menu (`partner.display_name`, `"Log Out"`). Mobile Events view: Back button + title `"Events"` | Yes | Bell opens the list of request and schedule results; `"Log Out"` asks for confirmation before leaving |
| 6 | Contact phone input | Text input | Label `"Contact phone"` (rental form) | Yes | 10 digits starting with `0`, spaces allowed; error below the field |
| 7 | Notes input | Text area | Label `"Notes (optional)"` (rental form) | No | Maximum 500 characters |
| 8 | My Requests list | List of cards | `request.space_name`, `request.start_date` – `request.end_date`, status chip `request.status` (`"Pending"`, `"Approved"`, `"Rejected"`) (`FR-05-08`) | Yes | Newest first; chip always has icon + text |
| 9 | Rejection reason & Edit & Resubmit button | Text + secondary button | `request.reject_reason`; button `"Edit & Resubmit"` | No | Shown only on `Rejected` requests; the button opens the form pre-filled with the rejected data |
| 10 | Stage dropdown | Dropdown | Label `"Stage"`, list of stages (`stage.name`, `stage.zone`) (`FR-05-04`) | Yes | Value must be one of the listed stages |
| 11 | Performance category dropdown | Dropdown | Label `"Category"` (`event.category`, e.g. Music, Dance, Theatre, Art) (`FR-05-04`) | Yes | Value must be one of the listed categories |
| 12 | My Schedules list | List of cards | `event.date`, `event.start_time` – `event.end_time`, `stage.name`, `event.category`, status chip `event.status` (`"Pending"`, `"Approved"`, `"Rejected"`), reason (conflict or rejection) and `"Edit & Resubmit"` on rejected items (`FR-05-04`, `FR-05-05`) | Yes | Newest first; chip always has icon + text; reason and resubmit button only on `Rejected` items |
| 13 | Calendar category filter chips | Filter chips | `"All"` plus one chip per category (`FR-05-06`) | Yes | One chip selected at a time; selected chip shows a check icon and text |
| 14 | Event list | List of cards | Approved performances for the chosen date and category: `event.start_time` – `event.end_time`, `event.artist_name`, `stage.name`, `stage.zone`, `event.category` (`FR-05-06`) | Yes | Only `APPROVED` events are listed, sorted by start time |
| 15 | Empty / no results banner | Banner | Rental: `"No rental spaces are listed yet"` + `"Please check back soon."`; My Requests: `"You have no requests yet. Choose a space to send your first request."` + button `"Browse Spaces"`; Calendar: `"No events found"` + `"Try another date or category."` | No | Shown only when the list is empty (`FR-05-06`) |
| 16 | Error banner with Try Again | Banner + secondary button | `"We couldn't load the rental spaces."` + `"Check your connection and try again."` + button `"Try Again"` (same pattern for schedules and the calendar) | No | Shown only when a list request fails; `#FEE2E2` background, `#991B1B` text |
| 17 | Confirm Rental Request dialog (M-F05-03) | Modal | `"Send this rental request?"`, space name, size, price, rental period, buttons `"Confirm Request"` (primary) and `"Cancel"` (secondary) | No (opens on demand) | `"Confirm Request"` is disabled after the first tap until a result returns (no double submit) |

## 4. States

| State | What the user sees | Trigger |
| --- | --- | --- |
| Default | Rental tab: space cards with availability badges, the request form (`#3`, `#6`, `#7`, `#4`) and My Requests with status chips. Performances tab: the schedule form and My Schedules. Calendar tab: date filter, category chips and the event list | The user opens the screen and the lists load |
| Empty (no data) | Rental: `#15` in the list area and `"Browse Spaces"` in My Requests. Performances: `"You have not sent a schedule yet. Fill in the form to send your first one."` in My Schedules. Calendar: `"No events found"` | No spaces are listed, the user has no requests or schedules, or no approved event matches the filter (`FR-05-06`) |
| Loading | Skeleton cards (`#E2E8F0`) while lists load; `Send Request` / `Send Schedule` and `Confirm Request` show a spinner while the request is sent | Opening the screen, switching tab, changing a filter, or sending |
| Error | Error banner (`#16`) with `"Try Again"`. If the space is no longer available: banner `"This space is no longer available. Please choose another space."` and the user returns to the list. If a schedule clashes with an approved event: banner `"This time clashes with an approved event at [stage] ([start]–[end]). Please choose another time."` and the form keeps its values | A list request fails; the space was booked by another approval (AD-UC-06 d1); the schedule clashes with an approved event (AD-UC-07 d1, `FR-05-05`) |
| Success / confirmation | Toast `"Request sent. The Operations team will review it."` and the request appears as `Pending` in My Requests. Toast `"Schedule sent. Staff will review it before it is published."` and the schedule appears as `Pending`. When a result arrives (bell and banner): `"Your request for [space] was approved."`, `"Your request for [space] was rejected. See the reason below."`, `"Your event on [date] was approved and is now in the calendar."` Toasts disappear after 4 seconds | Request created as `PENDING` (`FR-05-08`); schedule created as `PENDING` (`FR-05-04`); Staff decide (`FR-05-05`, `FR-05-08`) |

## 5. Interactions and navigation

| # | Element | User action | System response | Goes to screen |
| --- | --- | --- | --- | --- |
| 1 | Screen | Open the screen | Shows the tabs allowed for the role; loads rental spaces and the partner's requests, or the artist's schedules, or the events of the chosen date (`FR-05-06`, `FR-05-07`) | stays |
| 2 | Category tabs (`#1`) | Tap a tab | Shows the selected tab's content | stays |
| 3 | Rental space card (`#2`) | Tap `"Request Space"` | Checks that the space is still `Available` (`FR-05-07`). Available: selects the card and fills the request form. Not available: shows the "no longer available" banner and returns to the list | stays |
| 4 | Date & slot picker (`#3`), Contact phone (`#6`), Notes (`#7`) | Fill in the form | Validates each field and enables `Send Request` when all required fields are valid | stays |
| 5 | Send Request button (`#4`, rental) | Tap | Opens M-F05-03 with the space, price and period | stays (modal) |
| 6 | Confirm Request button (`#17`) | Tap `"Confirm Request"` | Creates the request in `PENDING` state and notifies the Operations team (`FR-05-08`); shows the success toast; the request appears in My Requests | stays |
| 7 | Cancel button (`#17`) | Tap `"Cancel"` | Closes the dialog; the form data is kept | stays |
| 8 | Stage (`#10`), Category (`#11`), Date & slot picker (`#3`) | Fill in the schedule form | Validates each field and enables `Send Schedule` | stays |
| 9 | Send Schedule button (`#4`, performances) | Tap | Creates a `PENDING` event listing (`FR-05-04`). If it clashes with an approved event at the same stage and time: rejects it with the conflict reason and creates no listing (`FR-05-05`). Otherwise queues it for Staff approval and notifies Staff | stays |
| 10 | Edit & Resubmit button (`#9`, `#12`) | Tap | Opens the form pre-filled with the rejected data; sending creates a new `PENDING` request or listing (AD-UC-06 d3, AD-UC-07 d3) | stays |
| 11 | Date picker (`#3`) and category chips (`#13`) | Choose a date or category | Queries `APPROVED` events that match (`FR-05-06`); no match: shows `#15` | stays |
| 12 | Notification bell (`#5`) | Tap | Opens the list of request and schedule results (approved, rejected with reason, conflict) | stays |
| 13 | Account menu (`#5`) | Tap `"Log Out"`, then confirm | Ends the session (`FR-01-06`) | `S-F00-01` |
| 14 | Empty banner (`#15`) | Tap `"Browse Spaces"` | Scrolls to the space list | stays |
| 15 | Error banner (`#16`) | Tap `"Try Again"` | Requests the lists again | stays |
| 16 | Header bar (`#5`, mobile Events view) | Tap Back | Returns to the previous screen | `S-F04-03` or Main Menu |
| 17 | Screen (not signed in or role not allowed) | Open a tab that needs a role the user does not have | Redirects to sign in, or shows only the `Event Calendar` tab | `S-F00-01` |
| 18 | Staff review (not on this screen) | Staff create or update spaces, review requests and schedules, approve or reject | Done on `S-F06-01` (owner: Hiệp). The result comes back here as a status change and a notification (`FR-05-05`, `FR-05-07`, `FR-05-08`) | `S-F06-01` |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| --- | --- | --- |
| SR-001 | Only a signed-in partner can send a rental request and only a signed-in Indie artist can send a performance schedule. The `Event Calendar` tab is read-only and open to every signed-in role. | AD-UC-06, AD-UC-07 preconditions |
| SR-002 | A space can be requested only when its status is `Available`. A `Booked` space cannot be requested. | `FR-05-07`; AD-UC-06 (d1) |
| SR-003 | A new request starts in `PENDING` state and the Operations team is notified. | `FR-05-08` |
| SR-004 | A space is marked `Booked` only when Staff approve a request, not when a partner sends one. | `FR-05-07`; AD-UC-06 (s6) |
| SR-005 | The partner is notified of the result. A rejected request shows the reason. | `FR-05-08`; AD-UC-06 (s7, s9) |
| SR-006 | A rejected partner or artist can edit and resubmit. Each resubmission creates a new `PENDING` request or listing. | AD-UC-06 (d3), AD-UC-07 (d3) |
| SR-007 | A performance schedule that clashes with an `APPROVED` event at the same stage and time is rejected with the conflict reason and creates no listing. The clash is checked again when Staff approve. | `FR-05-05`; AD-UC-07 (d1, d2) |
| SR-008 | The calendar lists only `APPROVED` events that match the chosen date and category. `PENDING` and `REJECTED` events are never shown to visitors. | `FR-05-06`; AD-UC-07 (s7) |
| SR-009 | Creating or updating spaces and approving or rejecting requests and schedules are done by Staff on `S-F06-01`, not on this screen. | `FR-05-05`, `FR-05-07` |
| SR-010 | Availability and request status are never shown by colour alone: every badge and chip has an icon and a text label. | `ui-conventions.md` §5 |
| SR-011 | Prices use `#,### đ`; dates use `dd/MM/yyyy`; times use `HH:mm`; buttons use verb-first labels; there is one primary button per tab; toasts disappear after 4 seconds. | `ui-conventions.md` §1, §2, §3 |

## 7. Linked requirements

| FR ID | Priority | What this screen does for it |
| --- | --- | --- |
| FR-05-04 | Should | Lets the Indie artist submit a performance schedule (date, time slot, stage, category) and resubmit if rejected |
| FR-05-05 | Must | Shows the clash error at submission and the approval, rejection reason and conflict notices; the approval itself is on `S-F06-01` |
| FR-05-06 | Should | Shows the public event calendar with date and category filters and the "no events found" message |
| FR-05-07 | Should | Shows space details (location, size, price) and the `Available` / `Booked` status maintained by Staff |
| FR-05-08 | Should | Lets the partner send a rental request, see its status and result, and resubmit if rejected |

## 8. Responsive and accessibility notes

- Web portal: designed at `1440px`, smallest supported `1280px`. Rental tab has two columns (space cards on the left, request form and My Requests on the right, `440px`); Performances tab has the form on the left and My Schedules on the right.
- Mobile app (Visitor): only the `Event Calendar` tab is shown, as the Events view at `390px` (smallest `375px`): one column, the date filter on top, category chips that scroll horizontally, event cards stacked. See `img/S-F05-02-calendar-mobile.png`.
- Information is never carried by colour alone: availability badges, status chips and the active tab have an icon or a text label.
- Date and phone fields have visible labels and errors below the field. Touch targets and buttons are at least `44 x 44` CSS pixels (`WCAG 2.2, 2.5.8`); body text contrast is at least `4.5:1` (`WCAG 2.2, 1.4.3`).
- Status changes and toasts are announced to screen readers (live region). The dialog traps focus and returns it to `"Send Request"`.

## 9. Open questions

| # | Question | Blocking? | Status |
| --- | --- | --- | --- |
| 1 | [NEEDS CLARIFICATION: `FR-05-08` does not list the request form fields, and `FR-05-04` does not include a performance title or description. Start and end date, contact phone and notes are assumed for rentals; none for performances.] | No | Open |
| 2 | [NEEDS CLARIFICATION: The master numbering map names a "Tour package card", and UC-06 mentions sponsorship deals, but no FR covers tour packages or sponsorship (AD-UC-06 section 6 #6). They are not built on this screen.] | No | Open |
| 3 | [NEEDS CLARIFICATION: In the Function List, `FR-05-07-FE` and `FR-05-08-FE` point to `S-F06-01`, and `FR-05-04-FE` and `FR-05-06-FE` point to `S-F05-02`. This spec follows the assignment: the partner and artist forms and the calendar are on `S-F05-02`; Staff screens are on `S-F06-01`. Please update the FE rows (Long).] | No | Open |
| 4 | [NEEDS CLARIFICATION: One screen serves three actors on two channels (web portal and mobile Events view). Should the Event Calendar become its own screen (for example `S-F05-03`) in the Screen List?] | No | Open. Kept as one screen with role-based tabs. |
| 5 | [NEEDS CLARIFICATION: Can a rejected partner or artist resubmit, and how often? Drawn as no limit.] | No | Open |
| 6 | [NEEDS CLARIFICATION: Two partners may request the same space at the same time. Is a hold period needed?] | No | Open |
| 7 | [NEEDS CLARIFICATION: What is the unit of `space.price` (per day, per month, per rental period)? The cards show the amount only.] | No | Open |
| 8 | [NEEDS CLARIFICATION: Must a visitor be signed in to see the Event Calendar? `FR-05-06` does not say.] | No | Open. Drawn as signed-in only. |
| 9 | [NEEDS CLARIFICATION: Priority of the screen follows the highest FR (`FR-05-05`, Must), although the approval itself is on `S-F06-01`.] | No | Open |
| 10 | [NEEDS CLARIFICATION: `ui-conventions.md` §1 sets Vietnamese as the default interface language, but the team rule is no Vietnamese in the files. Texts here are English source strings for the translation file.] | No | Open |

---

## Completion checklist

- [x] The mockup is a separate cropped image file, named with the Screen ID, at the frame width (`img/S-F05-02-rental.png`, 1440px at 3x; mobile view 390px at 3x).
- [x] The numbered image exists, and its numbers match the `#` column of the element inventory (rows 1 to 4 follow the master numbering map).
- [x] Every visible element in the mockup appears in the element inventory.
- [x] Every colour in the mockup is a design token from `ui-conventions.md` (the modal dim layer and the blue number markers are annotations only).
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen in `AD-UC-06` and `AD-UC-07` is covered by an interaction row.
- [ ] Figma frames uploaded. The PNGs were rendered from HTML with the `Inter` fallback because `Be Vietnam Pro` was not available; re-export from Figma with `Be Vietnam Pro`.
