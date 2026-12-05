# Screen Spec: S-F05-01 Social Gallery

| Field | Value |
| --- | --- |
| Screen ID | S-F05-01 |
| Screen name | Social Gallery |
| Actor | Visitor / GenZ Customer (secondary actor: Staff & Admin, who moderate posts on `S-F06-01`) |
| Priority | Must (FR-05-02 is Must; FR-05-01 and FR-05-03 are Should) |
| Feature | F-05 Partner Platform & Event Management |
| Activity diagrams | [AD-UC-11](../../activity/AD-UC-11.md) (actions "Select photo, write caption, tag location and tap Post", "Report a post as violating", "Open Social Gallery tab", "Reached end of the page?") |
| Mockup images | `img/S-F05-01-default.png` (default), `img/S-F05-01-default-numbered.png`, state and modal images (section 2) |
| Frame width | 390px (exported at 3x, 1170 pixels; minimum supported 375px) |
| Figma frame | `MySen App / F-05 Partner & Social / S-F05-01` |
| Status | Draft |

Document Owner: Trần Hương Ly | Last Updated: 2026-12-05

## 1. Purpose

**Shown when:** the visitor opens the Social Gallery (from `S-F04-03` or Main Navigation -> Social) to browse community photos, post a photo of their own, or report a post that breaks the rules.

**The user leaves this screen when:** the visitor taps Back (to `S-F04-03` or the Main Menu), taps the profile avatar (`S-F01-01`), or opens a screen from the shared Main Navigation. A visitor who is not signed in is sent to `S-F00-01`. Posting, reporting and paging stay on this screen.

## 2. Mockup

![S-F05-01](img/S-F05-01-default.png)

Sample data only. Names, captions, dates and counts in the images are illustrative.

**Numbered:** each number corresponds to the `#` column of the element inventory in section 3 and matches the team numbering convention in [ui-conventions.md](../ui-conventions.md#7-component-numbering-rules-for-screen-id-numberedpng). Rows 1 to 5 are the standard elements of the master numbering map; rows 6 to 18 are the other elements of this screen. Elements that are only visible in a state or a modal are numbered on the image of that state or modal.

| Default, numbered | Create Post sheet (M-F05-01), numbered |
| --- | --- |
| ![S-F05-01 numbered](img/S-F05-01-default-numbered.png) | ![S-F05-01 create post numbered](img/S-F05-01-create-post-numbered.png) |

| Report dialog (M-F05-02), numbered | Error, numbered |
| --- | --- |
| ![S-F05-01 report numbered](img/S-F05-01-report-numbered.png) | ![S-F05-01 error numbered](img/S-F05-01-error-numbered.png) |

| State | Image |
| --- | --- |
| Default | `img/S-F05-01-default.png` |
| Empty | `img/S-F05-01-empty.png` (numbered: `img/S-F05-01-empty-numbered.png`) |
| Loading | `img/S-F05-01-loading.png` |
| Error | `img/S-F05-01-error.png` (feed request fails, `FR-05-03`) |
| Success | Toasts only (section 4); no separate screen |
| Create Post sheet | `img/S-F05-01-create-post.png` (M-F05-01) |
| Report dialog | `img/S-F05-01-report.png` (M-F05-02) |

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#6-design-tokens). HTML sources of the images are in `mockup-html/`.

## 3. Element inventory

| # | Element | Type | Content / data source | Required | Validation |
| --- | --- | --- | --- | --- | --- |
| 1 | Feed filter tabs (`Newest` / `Featured`) | Filter chips | `Newest` (selected by default) lists published posts newest first (`FR-05-03`). `Featured` is drawn because it is in the master numbering map (see Open Questions #2) | Yes | One chip selected at a time; selected chip shows a check icon and text, not colour alone |
| 2 | Create post primary button | Primary button | Label `"Create Post"`, full width, `48px` high, fixed above the screen bottom | Yes | Opens M-F05-01; the only primary button of the screen; user must be signed in |
| 3 | Photo upload & caption modal (M-F05-01) | Bottom sheet | Title `"Create Post"`; contains rows 10 to 14 | No (opens on demand) | Closes on `Cancel`; a draft with a photo asks no confirmation but is discarded |
| 4 | Community post card | Card in a 2-column grid | `post.photo_url` (thumbnail from Cloud Storage / CDN), `post.caption`, `post.author_name`, `post.created_at` (`dd/MM/yyyy HH:mm`), `post.location_name` (`FR-05-01`, `FR-05-03`) | Yes | Only posts with status `Published` are shown; photo alt text = caption, or `"Photo by [author]"` when the caption is empty; caption shows 2 lines, then `"…"`; location line hidden when empty |
| 5 | Like & Report buttons | Two action buttons per card | `Like`: heart icon + `post.like_count`. `Report`: flag icon + text `"Report"` (`FR-05-02`) | Yes | `Report` is hidden on the visitor's own posts; `Report` opens M-F05-02; `Like` is not in W1 (see Open Questions #2); both are at least `44 x 44` px |
| 6 | Header bar | Header | Back button, title `"Social Gallery"`, profile avatar (`user.avatar_url`, initials when empty) | Yes | Avatar opens `S-F01-01`; Back button has accessible label `"Go back"` |
| 7 | Load more indicator | Loading indicator | Spinner + `"Loading more photos…"` | No | Shown only while the next page is loading (`FR-05-03`, infinite scroll) |
| 8 | Empty gallery banner | Banner | Title `"The gallery is empty"`, text `"Be the first to share a photo!"` | No | Shown only when no published posts exist (`FR-05-03`) |
| 9 | Error banner with Try Again | Banner + secondary button | `"We couldn't load the gallery."` + `"Check your connection and try again."` + button `"Try Again"` | No | Shown only when the feed request fails; `#FEE2E2` background, `#991B1B` text |
| 10 | Photo picker (in M-F05-01) | Image input | Device gallery or camera; preview of the chosen photo with file name and size | Yes | JPG or PNG only; maximum `10 MB` (placeholder, see Open Questions #1); `Post Photo` stays disabled until a photo is chosen |
| 11 | Caption input (in M-F05-01) | Text input | Label `"Caption"`, counter `"n/300"` below the field | No | Maximum 300 characters; error text below the field when exceeded |
| 12 | Location tag dropdown (in M-F05-01) | Dropdown | Label `"Location tag (optional)"`, list of park zones (`zone.name`) | No | Value must be one of the listed zones, or empty |
| 13 | Post Photo button (in M-F05-01) | Primary button | Label `"Post Photo"`; shows a spinner while the photo uploads | Yes | Disabled (`#CBD5E1`) until a photo is chosen; disabled again after the first tap until a result returns (no double post) |
| 14 | Cancel button (in M-F05-01) | Secondary button | Label `"Cancel"` | Yes | Closes the sheet and discards the draft |
| 15 | Report reason radio group (in M-F05-02) | Radio group | `"Inappropriate content"`, `"Spam"`, `"Other"` | Yes | One option must be selected; `Send Report` stays disabled until then |
| 16 | Report details input (in M-F05-02) | Text input | Label `"Details (optional)"` | No | Maximum 200 characters |
| 17 | Send Report button (in M-F05-02) | Primary button | Label `"Send Report"` | Yes | Disabled until a reason is selected; one tap sends one report |
| 18 | Cancel Report button (in M-F05-02) | Secondary button | Label `"Cancel"` | Yes | Closes the dialog; nothing is sent |

## 4. States

| State | What the user sees | Trigger |
| --- | --- | --- |
| Default | Header, filter tabs with `Newest` selected, a 2-column grid of post cards (newest first), the load more indicator at the end of the page, and the `"Create Post"` button | Visitor opens the screen and published posts are found (`FR-05-03`) |
| Empty (no data) | Filter tabs, the empty gallery banner (`#8`) and the `"Create Post"` button | No published posts exist (`FR-05-03`) |
| Loading | Skeleton post cards (`#E2E8F0`) on first load; the load more indicator under the grid when the next page loads; `Post Photo` shows a spinner while the photo uploads | Opening the screen, reaching the end of the grid, or submitting a post |
| Error | Error banner (`#9`): `"We couldn't load the gallery. Check your connection and try again."` with `"Try Again"`. After a failed upload: toast `"Upload failed. Your photo was not posted. Please try again."`; the sheet stays open and keeps the chosen photo | Feed request fails; Cloud Storage / CDN cannot be reached (`FR-05-01`) |
| Success / confirmation | Toast `"Your photo is now live."` for a clean post. Toast `"Your photo is being reviewed before it appears."` for a post held by the automated filter. Toast `"Report sent. The post is hidden while we review it."` after a report. Toasts disappear after 4 seconds | Post published; post flagged by the automated filter (`FR-05-02`); report sent |

## 5. Interactions and navigation

| # | Element | User action | System response | Goes to screen |
| --- | --- | --- | --- | --- |
| 1 | Screen | Open the Social Gallery | Queries the first page of `Published` posts, newest first, and loads thumbnails from the CDN (`FR-05-03`). No posts: shows `#8` | stays |
| 2 | Community post grid (`#4`) | Scroll to the end of the page | Queries the next page and shows `#7` until it loads (`FR-05-03`) | stays |
| 3 | Feed filter tabs (`#1`) | Tap a chip | Reloads the list for the chosen filter | stays |
| 4 | Create post primary button (`#2`) | Tap | Opens M-F05-01 | stays (modal) |
| 5 | Photo picker (`#10`), Caption input (`#11`), Location tag dropdown (`#12`) | Choose a photo, write a caption, tag a location | Shows the preview and enables `Post Photo` once a photo is chosen | stays (modal) |
| 6 | Post Photo button (`#13`) | Tap | Sends the photo to Cloud Storage / CDN (`FR-05-01`). Upload fails: error toast, no post is created, the visitor can retry. Stored: saves the post with `user_id` and timestamp, then runs the automated filter (`FR-05-02`). Not flagged: publishes the post to the feed. Flagged: holds the post hidden and adds it to the moderation queue | stays (sheet closes on success) |
| 7 | Cancel button (`#14`) | Tap | Closes the sheet and discards the draft | stays |
| 8 | Report button (`#5`) | Tap | Opens M-F05-02 | stays (modal) |
| 9 | Send Report button (`#17`) | Tap | Hides the reported post at once and adds it to the moderation queue (`FR-05-02`); shows the success toast | stays |
| 10 | Cancel Report button (`#18`) | Tap | Closes the dialog; nothing is sent | stays |
| 11 | Like button (`#5`) | Tap | Adds or removes the visitor's like and shows the server count (not in W1, see Open Questions #2) | stays |
| 12 | Error banner (`#9`) | Tap `"Try Again"` | Requests the first page again | stays |
| 13 | Header bar (`#6`) | Tap the profile avatar | Opens the visitor profile | `S-F01-01` |
| 14 | Header bar (`#6`) | Tap Back | Returns to the previous screen | `S-F04-03` or Main Menu |
| 15 | Screen (not signed in) | Open the screen without a session | Redirects to sign in and returns here afterwards | `S-F00-01` |
| 16 | Staff review (not on this screen) | Staff review a queued or reported post | Done on the moderation queue of `S-F06-01`. Violation: the post is removed and the author is notified. No violation: the post is restored to the feed (`FR-05-02`) | `S-F06-01` (owner: Hiệp) |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| --- | --- | --- |
| SR-001 | Only a signed-in visitor can post, like or report. A visitor who is not signed in is sent to `S-F00-01`. | AD-UC-11 precondition |
| SR-002 | The feed shows only `Published` posts, newest first. `Hidden pending review` and `Removed` posts are never shown. | `FR-05-03`; AD-UC-11 object states |
| SR-003 | A failed upload creates no post and keeps the chosen photo and caption so the visitor can retry. | `FR-05-01`; AD-UC-11 (d1) |
| SR-004 | A post is published only after the automated filter says "not flagged". A flagged post is hidden at once and is never shown first. | `FR-05-02`; AD-UC-11 (d2) |
| SR-005 | A reported post is hidden immediately and joins the moderation queue before any moderator looks at it. | `FR-05-02`; AD-UC-11 (s8) |
| SR-006 | If Staff confirm a violation, the post is removed and the author is notified. If not, the post is restored to the feed. | `FR-05-02`; AD-UC-11 (d4) |
| SR-007 | A visitor cannot report their own post; `Report` is hidden on it. | Screen-level decision |
| SR-008 | One tap of `Post Photo` creates at most one post, even if the visitor taps again or the network retries. | `FR-05-01` |
| SR-009 | Post status and filter state are never shown by colour alone: every status has an icon or text label. | `ui-conventions.md` §5 |
| SR-010 | Dates use `dd/MM/yyyy HH:mm`; buttons use verb-first labels; there is one primary button on the screen (`Create Post`); toasts disappear after 4 seconds. | `ui-conventions.md` §1, §2, §3 |

## 7. Linked requirements

| FR ID | Priority | What this screen does for it |
| --- | --- | --- |
| FR-05-01 | Should | Lets the visitor choose a photo, write a caption, tag a location and post it; shows the upload error and retry |
| FR-05-02 | Must | Lets the visitor report a post; shows the "being reviewed" message when a post is flagged; the moderation queue itself is on `S-F06-01` |
| FR-05-03 | Should | Shows published posts as a photo grid, newest first, with paging and the empty message |

## 8. Responsive and accessibility notes

- Smallest supported width: `375px` (base design `390px`). The grid has 2 columns with `16px` screen padding and `8px` gap; the `Create Post` button is full width.
- Tablet / desktop web: 3 to 4 columns with content width capped; M-F05-01 and M-F05-02 open as centred dialogs instead of a bottom sheet.
- Information is never carried by colour alone: the selected filter chip has a check icon, the error banner has text, post status messages have text.
- Every photo has alt text. `Like` and `Report` have text or accessible labels; the like state is announced (`aria-pressed`). Toasts are announced to screen readers (live region).
- Touch targets are at least `44 x 44` CSS pixels (`WCAG 2.2, 2.5.8`); body text contrast is at least `4.5:1` (`WCAG 2.2, 1.4.3`). Modals trap focus and return it to the button that opened them.

## 9. Open questions

| # | Question | Blocking? | Status |
| --- | --- | --- | --- |
| 1 | [NEEDS CLARIFICATION: Banned keywords, maximum photo size, caption length and page size are not in the workbook (AD-UC-11 section 6 #7).] | No | Open. Placeholders used: photo `10 MB`, caption 300 characters, page size 20 posts. |
| 2 | [NEEDS CLARIFICATION: The master numbering map in `ui-conventions.md` lists the `Featured` filter and a `Like` button, but `FR-05-01` to `FR-05-03` only cover newest-first and report. Add FRs, or remove them from the map?] | No | Open. Drawn as in the map; treated as `Could` until an FR exists. |
| 3 | [NEEDS CLARIFICATION: `FR-05-02` is Must but `FR-05-01` and `FR-05-03` are Should. If only Must is built, a report button and a moderation queue exist but no posting or feed.] | No | Open. Screen priority follows the highest FR (Must). |
| 4 | [NEEDS CLARIFICATION: The moderation queue for Staff is assumed to be part of `S-F06-01` (Hiệp). Please confirm.] | No | Open |
| 5 | [NEEDS CLARIFICATION: Is a reported post hidden for everyone or only for the reporter?] | No | Open. Drawn as hidden for everyone. |
| 6 | [NEEDS CLARIFICATION: `ui-conventions.md` §1 sets Vietnamese as the default interface language, but the team rule is no Vietnamese in the files. Texts here are English source strings for the translation file.] | No | Open |
| 7 | [NEEDS CLARIFICATION: The Social Gallery is not a tab in the bottom navigation drawn in `S-F04-01`. Is it opened from `S-F04-03` only?] | No | Open. Entry points follow `screen-transition.md` and `screen-list.md`. |

---

## Completion checklist

- [x] The mockup is a separate cropped image file, named with the Screen ID, at the frame width (`img/S-F05-01-default.png`, 390px at 3x).
- [x] The numbered image exists, and its numbers match the `#` column of the element inventory (rows 1 to 5 follow the master numbering map).
- [x] Every visible element in the mockup appears in the element inventory.
- [x] Every colour in the mockup is a design token from `ui-conventions.md` (the modal dim layer and the blue number markers are annotations only).
- [x] Every input element has a validation rule or an explicit "none".
- [x] All five states are filled in.
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen in `AD-UC-11` is covered by an interaction row.
- [ ] Figma frame uploaded (`MySen App / F-05 Partner & Social / S-F05-01`). The PNGs were rendered from HTML with the `Inter` fallback because `Be Vietnam Pro` was not available; re-export from Figma with `Be Vietnam Pro`.
