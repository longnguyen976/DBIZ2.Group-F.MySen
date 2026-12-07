# AD-UC-05 — Earn Loyalty Coins & Redeem Vouchers (Tích xu & đổi voucher Loyalty)

| Attribute | Value |
|---|---|
| Use Case ID | UC-05 |
| Use Case Name | Earn Loyalty Coins & Redeem Vouchers |
| Feature ID & Name | F-04: Gamification & Loyalty Engine |
| Owner | Đoàn Thị Bảo Ngân |
| Primary Actor | Visitor / GenZ Customer |
| Inputs Used | Sequence Diagram (`P1-A` to `P3-alt3b`, `SD-UC-05`), Function List W1 (`w1-function-list.md`, `FR-04-02`, `FR-04-05` to `FR-04-11`) |

---

## 1. Sơ đồ Activity

### 1.1 Làn sử dụng

| Làn | Loại làn | Vai trò trong UC | Số nút |
|---|---|---|---|
| Visitor / GenZ Customer | Tác nhân | Mở app, quét QR, mua hàng, chọn và xuất trình voucher | 5 |
| MySen App Platform | Hệ thống của nhóm | Kiểm tra nhận thưởng, cộng xu, mốc thưởng, đổi voucher, job cuối ngày | 38 |
| GPS Service | Hệ thống ngoài | Xác minh vị trí check-in | 1 |
| F&B Partner POS | Hệ thống ngoài | Gửi dữ liệu giao dịch, xác thực và áp dụng voucher | 4 |

### 1.2 Mã Mermaid

```mermaid
flowchart TD
    S1([Start])
    E1([End])
    S2([Scheduled job: end of day])
    E2([End scheduled job])

    subgraph LC["Visitor / GenZ Customer"]
        c1["Open MySen App"]
        c2["QR scan / GPS check-in"]
        c3["Purchase ticket / F&B / retail"]
        c4["Select F&B voucher to redeem"]
        c5["Present voucher at POS counter"]
    end

    subgraph LP["MySen App Platform"]
        m0{" "}
        d0{"Customer action?"}
        p1("Check daily claim status (FR-04-05)")
        d1{"Claimed today? (FR-04-06)"}
        p2("Add +100 coins, update streak, record claim (FR-04-05)")
        p3("Show 'Daily reward already claimed' (FR-04-06)")
        p4("Send check-in data: userID, location, timestamp (FR-04-07)")
        d2{"Check-in valid? (FR-04-02)"}
        p5("Add activity-based coins for check-in (FR-04-07)")
        p6("Reject check-in and show error (FR-04-02)")
        p7("Validate transaction (FR-04-08)")
        d3{"Transaction eligible? (FR-04-08)"}
        p8("Add activity-based coins for purchase (FR-04-08)")
        p9("Ignore non-eligible transaction (FR-04-08)")
        m1{" "}
        p10("Compare coin balance with milestone thresholds (FR-04-10)")
        d4{"Milestone reached? (FR-04-10)"}
        p11("Show progress toward next milestone (FR-04-10)")
        d5{"Milestone type? (FR-04-10)"}
        d6{"Already claimed? (FR-04-11)"}
        p12("Show 'Reward already claimed' (FR-04-11)")
        p13("Mark achieved, generate normal reward entitlement (FR-04-10)")
        p14("Check verified physical-engagement records (FR-04-10)")
        d7{"Physical engagement verified? (FR-04-10)"}
        p15("Mark achieved, generate premium entitlement (FR-04-10)")
        p16("Keep major reward locked, show 'Visit Dam Sen or make a qualifying purchase' (FR-04-10)")
        p17("Check coin balance against voucher cost (FR-04-10)")
        d8{"Enough coins? (FR-04-10)"}
        p18("Show insufficient coins message (FR-04-10)")
        p19("Deduct coins, issue voucher code, record history (FR-04-10)")
        p20("Verify voucher code and status (FR-04-10)")
        d9{"Voucher valid? (FR-04-10)"}
        p21("Mark voucher redeemed, update history (FR-04-10)")
        p22("Return voucher rejected result (FR-04-10)")
        j1{"Claimed today? (FR-04-09)"}
        q2("Push 'Your streak is at risk. Log in today to keep it!' (FR-04-09)")
        j2{"Claimed by day cutoff? (FR-04-09)"}
        q3("Reset streak to 0, push 'Your streak has ended' (FR-04-09)")
    end

    subgraph LG["GPS Service"]
        g1["Validate check-in location (FR-04-02)"]
    end

    subgraph LF["F&B Partner POS"]
        f1["Send transaction data: userID, transactionID, amount"]
        f2["Request voucher verification (FR-04-10)"]
        f3["Apply voucher at checkout (FR-04-10)"]
        f4["Reject voucher at checkout (FR-04-10)"]
    end

    S1 --> m0
    m0 --> d0
    d0 -->|"[open app]"| c1
    d0 -->|"[check-in]"| c2
    d0 -->|"[purchase]"| c3
    d0 -->|"[redeem voucher]"| c4
    d0 -->|"[exit]"| E1

    c1 --> p1 --> d1
    d1 -->|"[no]"| p2
    d1 -->|"[yes]"| p3
    p3 --> m0
    p2 --> m1

    c2 --> p4 --> g1 --> d2
    d2 -->|"[yes]"| p5
    d2 -->|"[no]"| p6
    p6 --> m0
    p5 --> m1

    c3 --> f1 --> p7 --> d3
    d3 -->|"[yes]"| p8
    d3 -->|"[no]"| p9
    p9 --> m0
    p8 --> m1

    m1 --> p10 --> d4
    d4 -->|"[no]"| p11
    p11 --> m0
    d4 -->|"[yes]"| d5
    d5 -->|"[normal 1,000 / 1,500 / 2,000]"| d6
    d5 -->|"[major 5,000 / 15,000 / 25,000]"| p14
    d6 -->|"[yes]"| p12
    d6 -->|"[no]"| p13
    p12 --> m0
    p13 --> m0
    p14 --> d7
    d7 -->|"[yes]"| p15
    d7 -->|"[no]"| p16
    p15 --> m0
    p16 --> m0

    c4 --> p17 --> d8
    d8 -->|"[no]"| p18
    p18 --> m0
    d8 -->|"[yes]"| p19
    p19 --> c5 --> f2 --> p20 --> d9
    d9 -->|"[yes]"| f3
    f3 --> p21
    p21 --> m0
    d9 -->|"[no]"| p22
    p22 --> f4
    f4 --> m0

    S2 --> j1
    j1 -->|"[yes]"| E2
    j1 -->|"[no]"| q2
    q2 --> j2
    j2 -->|"[yes]"| E2
    j2 -->|"[no]"| q3
    q3 --> E2

    classDef endpoint fill:#0F172A,stroke:#0F172A,color:#FFFFFF
    classDef decision fill:#FEF3C7,stroke:#F59E0B,color:#0F172A
    classDef merge fill:#FFFFFF,stroke:#94A3B8,color:#0F172A
    classDef action fill:#FFFFFF,stroke:#CBD5E1,color:#0F172A
    class S1,E1,S2,E2 endpoint
    class d0,d1,d2,d3,d4,d5,d6,d7,d8,d9,j1,j2 decision
    class m0,m1 merge
    class p1,p2,p3,p4,p5,p6,p7,p8,p9,p10,p11,p12,p13,p14,p15,p16,p17,p18,p19,p20,p21,p22,q2,q3,g1,f1,f2,f3,f4,c1,c2,c3,c4,c5 action
    style LC fill:#E0F2FE,stroke:#0369A1
    style LP fill:#E6F4EE,stroke:#00875A
    style LG fill:#F1F5F9,stroke:#64748B
    style LF fill:#F1F5F9,stroke:#64748B
```

Chú giải: `m0` và `m1` là nút hợp nhất (merge), đích của các vòng lặp quay lại. Mỗi `subgraph` là một làn.

---

## 2. Node Trace Table

### 2.1 Bảng vết: nút → FR (W1 Function List)

Cột Priority lấy từ Initial priority của W1.

| Node ID | Làn | Loại | FR ID | Tên FR (W1) | Priority | Sequence |
|---|---|---|---|---|---|---|
| S1 | Platform | Start | — | — | — | — |
| c1 | Visitor | Hành động người dùng | — | — | — | P1-A |
| c2 | Visitor | Hành động người dùng | — | — | — | P1-B |
| c3 | Visitor | Hành động người dùng | — | — | — | P1-C |
| c4 | Visitor | Hành động người dùng | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 1 |
| c5 | Visitor | Hành động người dùng | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| m0 | Platform | Merge | — | — | — | — |
| d0 | Platform | Decision | — | — | — | — |
| p1 | Platform | Hành động hệ thống | FR-04-05 | Claim daily login streak reward | Must | P1-A |
| d1 | Platform | Decision | FR-04-06 | Prevent duplicate daily reward claims | Must | P1-A |
| p2 | Platform | Hành động hệ thống | FR-04-05 | Claim daily login streak reward | Must | P1-A |
| p3 | Platform | Hành động hệ thống | FR-04-06 | Prevent duplicate daily reward claims | Must | P1-A-alt1 |
| p4 | Platform | Hành động hệ thống | FR-04-07 | Award coins for verified park GPS check-in | Must | P1-B |
| g1 | GPS Service | Hệ thống ngoài | FR-04-02 | Validate checkpoint QR & GPS geofence (Anti-cheat) | Must | P1-B |
| d2 | Platform | Decision | FR-04-02 | Validate checkpoint QR & GPS geofence (Anti-cheat) | Must | P1-B |
| p5 | Platform | Hành động hệ thống | FR-04-07 | Award coins for verified park GPS check-in | Must | P1-B |
| p6 | Platform | Hành động hệ thống | FR-04-02 | Validate checkpoint QR & GPS geofence (Anti-cheat) | Must | P1-B (nhánh lỗi) |
| f1 | F&B Partner POS | Hệ thống ngoài | FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | P1-C |
| p7 | Platform | Hành động hệ thống | FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | P1-C |
| d3 | Platform | Decision | FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | P1-C |
| p8 | Platform | Hành động hệ thống | FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | P1-C |
| p9 | Platform | Hành động hệ thống | FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | P1-C (nhánh lỗi) |
| m1 | Platform | Merge | — | — | — | — |
| p10 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3 |
| d4 | Platform | Decision | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3-alt1 |
| p11 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3 |
| d5 | Platform | Decision | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3, P3-alt3 |
| d6 | Platform | Decision | FR-04-11 | Prevent duplicate milestone reward claims | Must | P3-alt2 |
| p12 | Platform | Hành động hệ thống | FR-04-11 | Prevent duplicate milestone reward claims | Must | P3-alt2 |
| p13 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3-alt1 |
| p14 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3-alt3 |
| d7 | Platform | Decision | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3-alt3 |
| p15 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3-alt3a |
| p16 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3-alt3b |
| p17 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 1 |
| d8 | Platform | Decision | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 1 |
| p18 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 1 |
| p19 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 1 |
| f2 | F&B Partner POS | Hệ thống ngoài | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| p20 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| d9 | Platform | Decision | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| f3 | F&B Partner POS | Hệ thống ngoài | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| p21 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| p22 | Platform | Hành động hệ thống | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| f4 | F&B Partner POS | Hệ thống ngoài | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| S2 | Platform | Start | FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | P2-A, P2-B |
| j1 | Platform | Decision | FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | P2-A |
| q2 | Platform | Hành động hệ thống | FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | P2-A |
| j2 | Platform | Decision | FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | P2-B |
| q3 | Platform | Hành động hệ thống | FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | P2-B |
| E1, E2 | — | End | — | — | — | — |

### 2.2 Ma trận phủ FR

| FR ID | Tên FR (W1) | Priority | Nút trong sơ đồ | Ghi chú |
|---|---|---|---|---|
| FR-04-02 | Validate checkpoint QR & GPS geofence (Anti-cheat) | Must | g1, d2, p6 | Trace gốc là UC-04; UC-05 dùng lại ở bước check-in |
| FR-04-05 | Claim daily login streak reward | Must | p1, p2 | |
| FR-04-06 | Prevent duplicate daily reward claims | Must | d1, p3 | |
| FR-04-07 | Award coins for verified park GPS check-in | Must | p4, p5 | |
| FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | f1, p7, d3, p8, p9 | |
| FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | S2, j1, q2, j2, q3 | |
| FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | c4, c5, p10, p11, d4, d5, p13, p14, d7, p15, p16, p17, d8, p18, p19, p20, d9, f2, f3, p21, p22, f4 | Gồm mốc thường, mốc lớn (cần verified visit) và đổi voucher |
| FR-04-11 | Prevent duplicate milestone reward claims | Must | d6, p12 | |

---

## 3. Branch Tests

| Test ID | Nút | Guard | Luồng đi qua | Given | When | Then | FR |
|---|---|---|---|---|---|---|---|
| BT-01 | d1 | [no] | c1→p1→d1→p2→m1→p10→d4→p11→m0 | Người dùng chưa nhận thưởng hôm nay, streak hiện tại là 3 ngày | Mở MySen App và nhận thưởng ngày | Cộng 100 xu, streak tăng lên 4, ghi nhận lượt nhận trong ngày | FR-04-05 |
| BT-02 | d1 | [yes] | c1→p1→d1→p3→m0 | Người dùng đã nhận thưởng hôm nay | Mở lại ứng dụng và nhận thưởng lần nữa | Không cộng xu, hiển thị "Daily reward already claimed" | FR-04-06 |
| BT-03 | d2 | [yes] | c2→p4→g1→d2→p5→m1→p10→d4→p11→m0 | Người dùng đang trong khu vực công viên, GPS Service xác nhận vị trí | Quét QR hoặc check-in GPS | Cộng xu theo hoạt động, hiển thị số xu nhận được | FR-04-07 |
| BT-04 | d2 | [no] | c2→p4→g1→d2→p6→m0 | Vị trí nằm ngoài phạm vi công viên hoặc mã QR không hợp lệ | Thực hiện check-in | Từ chối check-in, không cộng xu, hiển thị lỗi | FR-04-02 |
| BT-05 | d3 | [yes] | c3→f1→p7→d3→p8→m1→p10→d4→p11→m0 | POS gửi giao dịch hợp lệ có transactionID chưa dùng | Người dùng mua vé hoặc F&B | Cộng xu theo giá trị giao dịch, hiển thị "+X Coins" | FR-04-08 |
| BT-06 | d3 | [no] | c3→f1→p7→d3→p9→m0 | Giao dịch trùng transactionID hoặc không đủ điều kiện | POS gửi dữ liệu giao dịch | Bỏ qua giao dịch, không cộng xu | FR-04-08 |
| BT-07 | d4 | [no] | p10→d4→p11→m0 | Số dư 700 xu, mốc gần nhất là 1,000 | Số dư được cập nhật | Hiển thị tiến độ tới mốc kế tiếp, không tạo quyền lợi | FR-04-10 |
| BT-08 | d6 | [no] | p10→d4→d5→d6→p13→m0 | Số dư đạt 1,000 xu, mốc thường chưa nhận | Hệ thống so sánh với ngưỡng | Đánh dấu đạt mốc, tạo quyền lợi thường, hiển thị "Normal milestone reward unlocked!" | FR-04-10 |
| BT-09 | d6 | [yes] | p10→d4→d5→d6→p12→m0 | Số dư đạt 1,500 xu, mốc này đã nhận trước đó | Hệ thống so sánh với ngưỡng | Không tạo quyền lợi mới, hiển thị "Reward already claimed" | FR-04-11 |
| BT-10 | d7 | [yes] | p10→d4→d5→p14→d7→p15→m0 | Số dư đạt 5,000 xu, có bản ghi verified visit | Hệ thống kiểm tra mốc lớn | Đánh dấu đạt mốc, tạo quyền lợi cao cấp, hiển thị "Major Reward Unlocked!" | FR-04-10 |
| BT-11 | d7 | [no] | p10→d4→d5→p14→d7→p16→m0 | Số dư đạt 15,000 xu, không có bản ghi verified visit | Hệ thống kiểm tra mốc lớn | Giữ phần thưởng ở trạng thái khóa, hiển thị gợi ý đến Đầm Sen hoặc mua hàng đủ điều kiện | FR-04-10 |
| BT-12 | j1 | [yes] | S2→j1→E2 | Người dùng đã nhận thưởng trong ngày | Job cuối ngày chạy | Không gửi nhắc, kết thúc job | FR-04-09 |
| BT-13 | j1, j2 | [no], [yes] | S2→j1→q2→j2→E2 | Chưa nhận thưởng lúc job chạy nhưng nhận trước cutoff | Job gửi nhắc rồi kiểm tra lần cuối | Gửi nhắc "streak is at risk", streak được giữ nguyên | FR-04-09 |
| BT-14 | j2 | [no] | S2→j1→q2→j2→q3→E2 | Không nhận thưởng đến cutoff | Job kiểm tra cutoff | Streak về 0, gửi thông báo "streak has ended" | FR-04-09 |
| BT-15 | d8 | [no] | c4→p17→d8→p18→m0 | Số dư thấp hơn giá voucher | Chọn voucher F&B để đổi | Không trừ xu, hiển thị thông báo không đủ xu | FR-04-10 |
| BT-16 | d8 | [yes] | c4→p17→d8→p19→c5→f2→p20→d9→f3→p21→m0 | Số dư đủ cho voucher, voucher còn hiệu lực | Chọn voucher và đổi | Trừ xu, phát hành mã voucher, ghi lịch sử đổi | FR-04-10 |
| BT-17 | d9 | [yes] | c5→f2→p20→d9→f3→p21→m0 | Mã voucher còn hiệu lực, chưa dùng | Đưa voucher tại quầy POS đối tác | POS áp dụng ưu đãi, voucher chuyển sang đã dùng, lịch sử được cập nhật | FR-04-10 |
| BT-18 | d9 | [no] | c5→f2→p20→d9→p22→f4→m0 | Mã voucher đã dùng hoặc hết hạn | Đưa voucher tại quầy POS đối tác | POS từ chối, trạng thái voucher không đổi | FR-04-10 |

---

## 4. Giả định & phạm vi

### 4.1 Giả định

| ID | Giả định | Lý do |
|---|---|---|
| A-01 | Thông báo streak được gửi từ MySen App Platform. Làn Notification Service không nằm trong danh sách làn của UC-05. | Danh sách làn của UC-05 trong sheet Scope |
| A-02 | Đã nhận thưởng trong ngày và đã đăng nhập trong ngày là cùng một trạng thái. Job cuối ngày dùng chung trạng thái "Claimed today?". | Streak chỉ tăng khi nhận thưởng trong ngày (FR-04-05) |
| A-03 | Bộ ngưỡng mốc: thường 1,000 / 1,500 / 2,000 Xu; lớn 5,000 / 15,000 / 25,000 Xu, cần verified visit. | W1 FR-04-10 (`1k–2k`, `5k–25k`); Sequence P3 |
| A-04 | Mọi nhánh kết thúc đều quay về m0, và mốc thưởng được kiểm tra sau mỗi lần cộng xu qua m1. | Sequence P1 và P3 |
| A-05 | Đánh số FR theo W1 (`w1-function-list.md`). Đổi xu lấy voucher và xác nhận voucher tại POS thuộc FR-04-10, vì W1 mô tả việc đổi xu lấy voucher F&B dùng một lần tại F&B Partner POS. Mức ưu tiên lấy từ Initial priority của W1; ưu tiên hiệu lực theo W4 chưa đối chiếu. | W1 FR-04-10 |
| A-06 | Luồng đổi voucher lấy từ SD-UC-05 (Phase 1 và Phase 2). | SD-UC-05 |

### 4.2 FR không có trong sơ đồ này

| FR ID | Lý do |
|---|---|
| FR-04-01, FR-04-03, FR-04-04 | Thuộc UC-04 (Quest Hub, storybook, XP và badge) |

### 4.3 Trạng thái đối tượng

| Đối tượng | Trạng thái | Nút trong sơ đồ |
|---|---|---|
| Daily Login Streak | Active (incremented) | p2 |
| Daily Login Streak | At Risk | q2 |
| Daily Login Streak | Reset (0) | q3 |
| Milestone Reward | Locked | p16 (mốc lớn chưa có verified visit) |
| Milestone Reward | Unlocked | p13 (mốc thường), p15 (mốc lớn) |
| Milestone Reward | Claimed | ghi nhận tại p13 và p15; d6 và p12 chặn nhận lại |
| Loyalty Voucher | Issued (active) | p19 |
| Loyalty Voucher | REDEEMED | p21 |
| Loyalty Voucher | Expired | không có nút riêng; xử lý ở d9 [no] (BT-18) |

---

## 5. Peer Review

Nhóm phản biện: __________ · Ngày giao: __/__/2026 · Ngày nhận lại: __/__/2026

| Hạng mục | Trạng thái |
|---|---|
| Đã chuyển thư mục cho nhóm bạn | ☐ |
| Nhận lại tệp nhận xét | ☐ |
| Đã xử lý từng nhận xét | ☐ |
