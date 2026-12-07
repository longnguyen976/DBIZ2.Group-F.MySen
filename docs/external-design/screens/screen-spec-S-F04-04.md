# Screen Spec: S-F04-04 Voucher Exchange

| Field | Value |
| --- | --- |
| Screen ID | S-F04-04 |
| Screen name | Voucher Exchange |
| Actor | Park Visitor (Visitor / GenZ Customer) |
| Priority | Should |
| Feature | F-04 Gamification & Loyalty |
| Activity diagrams | AD-UC-05 (actions "Select F&B voucher to redeem", "Enough coins for voucher cost?", "Confirm redemption in M-F04-03", "Deduct coins, issue voucher code, record history", "Present voucher at POS counter") |
| Mockup images | `img/S-F04-04.png` (default), `img/S-F04-04-numbered.png`, state images (section 2) |
| Frame width | 390px (exported at 3x, 1170 pixels; minimum supported 375px) |
| Figma frame | `MySen App / F-04 Gamification / S-F04-04` |
| Status | Reviewed |

## 1. Purpose

**Shown when:** the park visitor taps the Coin pill or the shortcut button `"Đổi Xu lấy ưu đãi ›"` on `S-F04-03`, taps the Coin pill on `S-F04-01`, or opens the **Rewards** (`Ưu đãi`) tab, to spend earned `Xu` on F&B or souvenir vouchers and show an owned voucher code at a partner counter.

**The user leaves this screen when:** the visitor taps the back button (returns to `S-F04-03`), or switches to another bottom navigation tab (`S-F03-01` Map, `S-F04-01` Quest Hub, `S-F01-01` Profile).

## 2. Mockup

![S-F04-04](img/S-F04-04.png)

**Numbered:** each number corresponds to the `#` column of the element inventory in section 3 and matches the team numbering convention in [ui-conventions.md](../ui-conventions.md#7-component-numbering-rules-for-screen-id-numberedpng). Element 5 appears after a successful redemption, so it is numbered on the voucher modal image. The status bar and bottom tab bar belong to the shared app shell and are not numbered.

| Default, numbered | Voucher QR modal, numbered |
| --- | --- |
| ![S-F04-04 numbered](img/S-F04-04-numbered.png) | ![S-F04-04 modal numbered](img/S-F04-04-modal-numbered.png) |

| State | Image |
| --- | --- |
| Default | `img/S-F04-04.png` |
| Empty | No separate image (empty message, see section 4) |
| Loading | No separate image (skeleton placeholders, see section 4) |
| Error | No separate image (insufficient-coins banner, see section 4) |
| Success | `img/S-F04-04-modal-numbered.png` (toast + voucher QR modal `M-F04-04`) |

All colours, fonts and corners come from the design tokens in [ui-conventions.md](../ui-conventions.md#6-design-tokens). Sample data only: partner names, `Xu` costs and stock in the images are placeholders.

## 3. Element inventory

| # | Element | Type | Content / data source | Required | Validation |
| --- | --- | --- | --- | --- | --- |
| 1 | Coin balance header | Header bar | Back button, screen title `"Đổi ưu đãi"` + Coin pill `user.coin_balance` (`#,### Xu`, `#FEF3C7` background) | Yes | Format from `ui-conventions.md` §2; server value only |
| 2 | Category filter chips (F&B / Souvenir) | Filter chips | `"Tất cả"`, `"Ẩm thực (F&B)"`, `"Quà lưu niệm"`; selected chip uses `#E3FCEF` fill and `#00875A` border | Yes | Single select; default `"Tất cả"` |
| 3 | Voucher card & `Xu` cost | List of selectable cards | `voucher.name`, `partner.name` · `partner.zone`, `voucher.coin_cost` (`#,### Xu`), `voucher.stock` (`"Còn 24 suất"` / `"Chỉ còn 3 suất"` when `<= 5`), validity 7 days after redemption; shortfall `"Thiếu 250 Xu"` when `coin_cost > coin_balance` | Yes | Sorted by `coin_cost` ascending; out-of-stock items are hidden; selection shown by radio icon + border, not colour alone |
| 4 | `"Đổi ưu đãi"` primary button | Primary button (sticky) | Label `"Đổi ưu đãi · 800 Xu"` with the selected cost, plus `"Số dư sau khi đổi: 450 Xu"` | Yes | Disabled (`#CBD5E1`) when nothing is selected, stock is `0`, or `coin_balance < coin_cost` |
| 5 | Active voucher QR modal & close (`X`) button | Bottom sheet (`M-F04-04`) | `voucher.name`, partner, QR of `voucher.code`, text code (`VCH-` + 6 characters, e.g. `VCH-8K4P2Q`), coins deducted, `voucher.expires_at` (`dd/MM/yyyy HH:mm`), instruction `"Đưa mã này cho nhân viên tại quầy đối tác. Mỗi mã chỉ dùng được một lần."` | No (after redemption) | QR shown only while `voucher.status = Active`; close (`X`) button `44 × 44 px` |

## 4. States

| State | What the user sees | Trigger |
| --- | --- | --- |
| Default | Coin pill (`1.250 Xu`), chip `"Tất cả"` selected, four voucher cards sorted by cost with the first affordable card selected, sticky button `"Đổi ưu đãi · 800 Xu"` and the balance after redemption. | Screen opened; balance and active vouchers loaded (`FR-04-10`) |
| Empty (no data) | Selected chip (e.g. `"Quà lưu niệm"`) with the message `"Hiện chưa có ưu đãi nào trong mục này"` and `"Các quầy đối tác đang cập nhật ưu đãi mới. Vui lòng quay lại sau hoặc chọn mục khác."`; primary button disabled. | No active vouchers in the selected category |
| Loading | Skeleton placeholders (`#E2E8F0`) for the Coin pill and four voucher cards; primary button disabled (`#CBD5E1`). | Fetching balance and voucher list |
| Error | Selected voucher shows `"Thiếu 250 Xu"`; error banner (`#FEE2E2` background, `#DC2626` border, `#991B1B` text): `"Bạn chưa đủ Xu để đổi ưu đãi này. Hãy điểm danh hằng ngày hoặc hoàn thành thử thách để nhận thêm Xu."`; primary button disabled with `"Cần thêm 250 Xu"`. A network failure shows `"Không thể tải dữ liệu. Vui lòng kiểm tra kết nối mạng và thử lại."` with `"Thử lại"`. | `coin_balance < coin_cost` (`FR-04-10`, `ui-conventions.md` §4); request fails |
| Success / confirmation | Toast (4 seconds) `"Đổi ưu đãi thành công! Mã VCH-8K4P2Q đã sẵn sàng."`, Coin pill drops to `450 Xu`, and the voucher QR modal (`#5`) opens. | Server deducts coins atomically and issues a unique voucher code (`FR-04-10`) |

## 5. Interactions and navigation

| # | Element | User action | System response | Goes to screen |
| --- | --- | --- | --- | --- |
| 1 | Back button (`#1`) | tap | Returns to the streak screen | S-F04-03 |
| 2 | Category chip (`#2`) | tap | Filters the voucher list by category | stays |
| 3 | Voucher card (`#3`) | tap | Selects the voucher and updates the button label and balance after redemption; if not affordable, shows the insufficient-coins banner | stays |
| 4 | `"Đổi ưu đãi"` button (`#4`) | tap | Opens `M-F04-03` Confirm Redemption (`"Xác nhận đổi ưu đãi"` / `"Hủy"`) showing the cost and the balance after redemption; no coins are deducted before confirmation | stays (dialog) |
| 5 | `M-F04-03` `"Xác nhận đổi ưu đãi"` | tap | Re-checks balance and stock, deducts coins, issues the voucher code, records the history and opens the voucher QR modal (`#5`) (`FR-04-10`) | stays (modal) |
| 6 | Owned voucher card `"Đã đổi · Xem mã"` (`#3`) | tap | Opens the QR modal of an active voucher the visitor already owns | stays (modal) |
| 7 | Close (`X`) button (`#5`) | tap | Closes the modal; the voucher stays available until it expires | stays |
| 8 | Partner POS scan of `#5` | scan QR / enter code | POS verifies the code and status; valid: marks the voucher redeemed; invalid or expired: POS rejects it (`AD-UC-05` partner lane) | stays |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| --- | --- | --- |
| SR-001 | A voucher can be redeemed only when `coin_balance >= coin_cost` and stock is above `0`; the check is repeated on the server at confirmation. | `FR-04-10`, `AD-UC-05` |
| SR-002 | Coin deduction, voucher code issue and history record happen in one atomic transaction; on failure nothing is deducted. | `FR-04-10` |
| SR-003 | Coins are never deducted before the visitor confirms in `M-F04-03`; `M-F04-03` is the only modal that spends coins. | `ui-conventions.md` §3 |
| SR-004 | Each voucher code (`VCH-` + 6 characters) is unique and single-use; the partner POS marks it redeemed after verification, and a used or expired code is rejected. | `FR-04-10`, `ui-conventions.md` §2 |
| SR-005 | The QR is shown only for `Active` vouchers; used or expired vouchers show their status text instead of a QR. | `FR-04-10` |
| SR-006 | Loyalty vouchers bought with `Xu` are always labelled `"Ưu đãi"` and never mixed with paid E-Tickets from `F-02`. | `ui-conventions.md` §1 |
| SR-007 | Stock level, selection and affordability are never shown by colour alone: each uses text (`"Chỉ còn 3 suất"`, `"Thiếu 250 Xu"`) or an icon. | `ui-conventions.md` §5 |

## 7. Linked requirements

| FR ID | What this screen does for it |
| --- | --- |
| FR-04-10 | Lets the visitor redeem coins for a unique single-use voucher and shows its QR for verification at the F&B Partner POS |
| FR-04-08 | Shows the coin balance that includes purchase coins credited by the partner POS |

## 8. Responsive and accessibility notes

- Smallest supported width: `375px` (base design `390px`); voucher cards stack in one column with `16px` screen padding; chips scroll horizontally if they do not fit.
- Touch targets for chips (`height: 44px`), voucher cards, the sticky primary button (`height: 48px`) and the modal close button meet the minimum `44 × 44 CSS pixels` rule (`WCAG 2.2, 2.5.8`).
- Body text and the error banner exceed `4.5:1` contrast (`WCAG 2.2, 1.4.3`); the selected card uses the `#00875A` border plus a check icon.
- The voucher modal raises screen brightness for scanning and returns focus to the selected card when closed.

## 9. Open questions

| # | Question | Blocking? | Status |
| --- | --- | --- | --- |
| 1 | [NEEDS CLARIFICATION: `FR-04-10` mentions F&B vouchers only, while the numbering map adds a Souvenir category. Are souvenir vouchers in scope?] | No | Open. Default: both categories drawn; souvenir items use the same redemption rules. |
| 2 | [NEEDS CLARIFICATION: Who sets voucher stock and `Xu` cost, the partner or Staff/Admin in `S-F06-01`?] | No | Open |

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
