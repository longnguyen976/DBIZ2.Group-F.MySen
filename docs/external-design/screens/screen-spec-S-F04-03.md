# Screen Spec: S-F04-03 Check-in Streak

| Field | Value |
| --- | --- |
| Screen ID | S-F04-03 |
| Screen name | Check-in Streak |
| Actor | Park Visitor (Visitor / GenZ Customer) |
| Priority | Must |
| Feature | F-04 Gamification & Loyalty |
| Activity diagrams | AD-UC-05 (actions "Open MySen App", "Tap daily check-in button", "Check daily claim status", "Add +100 coins, update streak, record claim", "QR scan / GPS check-in", "Compare coin balance with normal and major thresholds") |
| Mockup images | `img/S-F04-03.png` (default), `img/S-F04-03-numbered.png`, state images (section 2) |
| Frame width | 390px (exported at 3x, 1170 pixels; minimum supported 375px) |
| Figma frame | `MySen App / F-04 Gamification / S-F04-03` |
| Status | Reviewed |

## 1. Purpose

**Shown when:** a signed-in park visitor opens the **Rewards** (`Ưu đãi`) tab, lands here after sign-in (`S-F00-01`), or taps the "streak at risk" push notification, to see the coin balance, the 7-day login streak, claim today's `+100 Xu` daily reward, and find more ways to earn coins.

**The user leaves this screen when:** the visitor taps the park check-in mission card (goes to `S-F04-01` QR scanner), taps the shortcut button `"Đổi Xu lấy ưu đãi"` or the Coin pill (goes to `S-F04-04` Voucher Exchange), taps `"Xem phần thưởng"` in the milestone modal (`S-F04-04`), or switches to another bottom navigation tab (`S-F02-01` Vé, `S-F03-01` Map, `S-F04-01` Quest Hub, `S-F01-01` Profile, `S-F05-01` Social Gallery where the Social tab is shown).

## 2. Mockup

![S-F04-03](img/S-F04-03.png)

**Numbered:** each number corresponds to the `#` column of the element inventory in section 3 and matches the team numbering convention in [ui-conventions.md](../ui-conventions.md#7-component-numbering-rules-for-screen-id-numberedpng). The status bar and bottom tab bar belong to the shared app shell and are not numbered.

| Default, numbered | Success (milestone modal M-F04-02) |
| --- | --- |
| ![S-F04-03 numbered](img/S-F04-03-numbered.png) | ![S-F04-03 success modal](img/S-F04-03-modal.png) |

| State | Image |
| --- | --- |
| Default | `img/S-F04-03.png` |
| Empty | No separate image (see section 4) |
| Loading | No separate image (skeleton placeholders, see section 4) |
| Error | No separate image (error banner, see section 4) |
| Success | `img/S-F04-03-modal.png` (daily reward toast + milestone modal `M-F04-02`) |

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#6-design-tokens). Sample data only: balances, partner names and dates in the images are illustrative.

## 3. Element inventory

| # | Element | Type | Content / data source | Required | Validation |
| --- | --- | --- | --- | --- | --- |
| 1 | Coin balance header | Header bar | Screen title `"Chuỗi điểm danh"` + Coin pill `user.coin_balance` (`#,### Xu`, `#FEF3C7` background) | Yes | Format from `ui-conventions.md` §2; always the server value, never computed on the device |
| 2 | 7-day streak tracker strip | Streak card | `streak.current_days` (e.g. `"Chuỗi 4 ngày liên tiếp"`) + `streak.days[]` for Monday to Sunday with status claimed / missed / today / upcoming (`FR-04-05`) | Yes | Each day uses an icon (`✓` claimed, `✕` missed, `!` today pending) plus colour, never colour alone; `"Bắt đầu chuỗi của bạn hôm nay"` when `current_days = 0` |
| 3 | Daily check-in primary button | Primary button | Label `"Điểm danh nhận 100 Xu"`; after a claim `"✓ Đã điểm danh hôm nay"` (disabled, `#CBD5E1`) (`FR-04-05`, `FR-04-06`) | Yes | Enabled only when `daily_claim.claimed_today = false`; one claim per visitor per calendar day (UTC+7) |
| 4 | Bonus mission list cards | List of cards | Park checkpoint check-in (`+150 Xu` per station, `FR-04-07`), partner POS purchase (latest credit from `coin_history[]`, `FR-04-08`), next normal milestone progress (`coin_balance` / next threshold, `FR-04-10`), and a major-milestone note `"Cần ghé công viên"` (`BR-03`) | Yes | Status shown by pill text (`Sẵn sàng`, `Tự động`, `%`) and not by colour alone; progress values are non-negative integers |
| 5 | Shortcut button to Voucher Catalog | Secondary button | Label `"Đổi Xu lấy ưu đãi ›"` | Yes | None (navigation only) |

## 4. States

| State | What the user sees | Trigger |
| --- | --- | --- |
| Default | Coin pill (`1.450 Xu`), streak card `"Chuỗi 4 ngày liên tiếp"` with today marked `!`, enabled button `"Điểm danh nhận 100 Xu"`, three bonus mission cards (check-in station, partner purchase, normal milestone `1.450 / 1.500 Xu`), the major-milestone note, and the shortcut button `"Đổi Xu lấy ưu đãi ›"`. | Screen opened; wallet, streak and milestone data loaded (`FR-04-05`, `FR-04-10`) |
| Empty (no data) | Coin pill `0 Xu`, streak title `"Bắt đầu chuỗi của bạn hôm nay"` with all days upcoming, enabled check-in button, milestone card `0 / 1.000 Xu`, and an empty note `"Bạn chưa có Xu nào"` with how to start earning. | New visitor with no coin history |
| Loading | Skeleton placeholders (`#E2E8F0`) for the Coin pill, streak card and mission cards; check-in button disabled (`#CBD5E1`). | Fetching wallet, streak and milestone data |
| Error | Error banner (`#FEE2E2` background, `#DC2626` border, `#991B1B` text): `"Không thể tải dữ liệu. Vui lòng kiểm tra kết nối mạng và thử lại."` plus secondary button `"Thử lại"`; check-in button disabled. A rejected park check-in returns from `S-F04-01` with its own error message (`FR-04-07`). The balance never changes on an error. | Wallet or streak request fails |
| Success / confirmation | Toast (4 seconds) `"+100 Xu! Chuỗi của bạn đã lên 5 ngày."`, the button changes to `"✓ Đã điểm danh hôm nay"` and the Coin pill updates to `1.550 Xu`. If the new balance crosses a normal milestone, modal `M-F04-02` opens: `"Bạn đã mở khóa mốc thường 1.500 Xu!"` with button `"Xem phần thưởng"`. | Server records the daily claim (`FR-04-05`); milestone entitlement generated (`FR-04-10`) |

## 5. Interactions and navigation

| # | Element | User action | System response | Goes to screen |
| --- | --- | --- | --- | --- |
| 1 | Coin pill (`#1`) | tap | Opens the voucher catalogue with the current balance | S-F04-04 |
| 2 | Daily check-in button (`#3`) | tap | Checks today's claim status. Not claimed: credits `+100 Xu`, increments the streak, records the claim and shows the success toast (`FR-04-05`). Already claimed: no coins added, shows `"Bạn đã nhận thưởng điểm danh hôm nay."` (`FR-04-06`) | stays |
| 3 | Coin update (system event) | none (after a daily claim, check-in or purchase) | Compares the balance with milestone thresholds. Normal threshold reached and not claimed: generates the entitlement and opens `M-F04-02` (`FR-04-10`). Already claimed: no duplicate (`FR-04-11`). Major threshold reached without a verified park visit: stays locked with `"Cần ghé công viên"` (`BR-03`) | stays (modal) |
| 4 | Park check-in mission card (`#4`) | tap | Opens the shared QR scanner; a verified scan inside the geofence adds activity coins (`FR-04-07`, `ADR-005`) | S-F04-01 |
| 5 | Milestone mission card (`#4`) | tap | Shows the park map so the visitor can plan the visit a major milestone needs | S-F03-01 |
| 6 | Shortcut button (`#5`) | tap | Opens the voucher catalogue | S-F04-04 |
| 7 | `M-F04-02` `"Xem phần thưởng"` / close (`X`) | tap | Opens the unlocked reward / closes the modal and keeps the updated balance | S-F04-04 / stays |
| 8 | Error banner `"Thử lại"` | tap | Re-requests wallet, streak and milestone data | stays |
| 9 | Streak push notification | tap `"Chuỗi của bạn sắp bị mất. Đăng nhập hôm nay để giữ chuỗi!"` | Opens the app on this screen (`FR-04-09`) | S-F04-03 |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| --- | --- | --- |
| SR-001 | Only a signed-in visitor can see coins and claim the daily reward; without a session the app redirects to sign in and returns here afterwards. | `AD-UC-05`; `S-F00-01` |
| SR-002 | The daily reward is `+100 Xu`, at most once per visitor per calendar day (UTC+7). A repeat claim adds nothing and the button stays disabled. | `FR-04-05`, `FR-04-06`, `BR-02` |
| SR-003 | A scheduled end-of-day job sends a "streak at risk" push to a visitor who has not logged in today; if the visitor still has not logged in by the cutoff, the streak resets to `0` and a "streak has ended" push is sent. | `FR-04-09`, `BR-02`, `ADR-004` |
| SR-004 | Park check-in coins are added only after the QR signature and GPS geofence (`<= 30 m`) are verified on `S-F04-01`; a rejected check-in adds no coins. | `FR-04-07`, `FR-04-02`, `ADR-005` |
| SR-005 | Purchase coins come only from a validated, non-duplicate `transactionID` sent by the F&B Partner POS or ticketing; this screen only displays them. | `FR-04-08` |
| SR-006 | Milestones are checked after every coin update. Normal: `1.000 / 1.500 / 2.000 Xu`. Major: `5.000 / 15.000 / 25.000 Xu`, which also need a verified park visit or qualifying purchase. Each milestone reward is issued once only. | `FR-04-10`, `FR-04-11`, `BR-03` |
| SR-007 | Balance, streak and milestone status always come from the server; the app never adds coins locally, so two devices cannot double-claim. | `FR-04-06`, `FR-04-11` |
| SR-008 | Streak days and mission status are never shown by colour alone: each uses an icon or a Vietnamese text label. | `ui-conventions.md` §5 |

## 7. Linked requirements

| FR ID | What this screen does for it |
| --- | --- |
| FR-04-05 | Shows the 7-day streak and lets the visitor claim the `+100 Xu` daily reward |
| FR-04-06 | Blocks a second claim on the same day and shows that the reward was already claimed |
| FR-04-07 | Links to the park checkpoint check-in that earns activity coins |
| FR-04-08 | Shows the latest purchase coins credited from the F&B Partner POS |
| FR-04-09 | Opens from the streak-at-risk push and reflects the streak reset |
| FR-04-10 | Shows progress to the next milestone and the milestone-unlocked modal `M-F04-02` |
| FR-04-11 | Prevents a milestone reward from being shown or issued twice |

## 8. Responsive and accessibility notes

- Smallest supported width: `375px` (base design `390px`); cards stack in one column with `16px` screen padding and `12px` card gap.
- Touch targets for the check-in button (`height: 48px`), shortcut button, mission cards and bottom tabs meet the minimum `44 × 44 CSS pixels` rule (`WCAG 2.2, 2.5.8`).
- White text on the `#00875A` streak card is `4.6:1`; body text and the error banner exceed `4.5:1` (`WCAG 2.2, 1.4.3`).
- Balance and streak changes are announced to screen readers (live region); the modal traps focus and returns it to the check-in button when closed.

## 9. Open questions

| # | Question | Blocking? | Status |
| --- | --- | --- | --- |
| 1 | Resolved: the daily reward is claimed on button tap, not on app open (`AD-UC-05` updated, A-02). Opening the app only shows this screen. | No | Resolved (claim on button tap) |
| 2 | [NEEDS CLARIFICATION: How many coins does one park checkpoint check-in earn (`FR-04-07` "activity-based coins")?] | No | Open. Default: `+150 Xu` per station, as drawn. |
| 3 | Are milestones compared with the spendable balance or with lifetime coins earned? With the balance, redeeming vouchers can drop a visitor below a milestone again. | Yes (business rule) | Pending team decision. Assumed: spendable balance (`AD-UC-05` A-07, Q1). |

---

## Completion checklist

- [x] The mockup is a separate cropped image file, named with the Screen ID, at the frame width.
- [x] The numbered image exists, and its numbers match the `#` column of the element inventory.
- [x] Every visible element in the mockup appears in the element inventory (the status bar and bottom tab bar are the shared app shell).
- [x] Every colour in the mockup is a design token from `ui-conventions.md`.
- [x] Every input element has a validation rule or an explicit `"none"`.
- [x] All five states are filled in.
- [x] Every navigation target is a Screen ID that exists in the Screen List.
- [x] Every element that displays data names the field it displays.
- [x] Every linked FR exists in the Function List, and every action of this screen in `AD-UC-05` is covered by an interaction row.
