# AD-UC-05: Tích điểm & Đổi quà Loyalty (F-04)

**Người phụ trách:** Bảo Ngân
**Phạm vi:** Daily login streak (+100 xu), Milestone thường và mốc lớn (yêu cầu verified visit).
**Nguồn đối chiếu:** `F04_Loyalty_Sequence.png` (Phase 1 Earn Coins, Phase 2 Streak Management, Phase 3 Milestone Reward); FR-04-01 đến FR-04-16 trong sheet FunctionList của file Excel `Group_F_Function_List___Cost_DBIZ2`.

> Lưu ý trạng thái: mã FR theo file Excel `Group_F_Function_List___Cost_DBIZ2` (sheet FunctionList). Luồng đổi voucher không có trong Excel nên đã bỏ khỏi sơ đồ.

---

## Mục 1. Swimlane và sơ đồ

| Loại làn | Làn sử dụng |
|---|---|
| Tác nhân | Visitor / GenZ Customer |
| Hệ thống của nhóm | MySen App Platform (một làn duy nhất, không tách Backend, Frontend, Database) |
| Hệ thống bên ngoài | GPS Service, F&B Partner POS |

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
    end

    subgraph LP["MySen App Platform"]
        m0{" "}
        d0{"Customer action?"}
        p1("Check daily claim status (FR-04-05)")
        d1{"Claimed today? (FR-04-06)"}
        p2("Add +100 coins, update streak, record claim (FR-04-05)")
        p3("Show 'Daily reward already claimed' (FR-04-06)")
        p4("Send check-in data: userID, location, timestamp (FR-04-15)")
        d2{"Check-in valid? (FR-04-02)"}
        p5("Add activity-based coins for check-in (FR-04-15)")
        p6("Reject check-in and show error (FR-04-02)")
        p7("Validate transaction (FR-04-16)")
        d3{"Transaction eligible? (FR-04-16)"}
        p8("Add activity-based coins for purchase (FR-04-16)")
        p9("Ignore non-eligible transaction (FR-04-16)")
        m1{" "}
        p10("Compare coin balance with milestone thresholds (FR-04-09)")
        d4{"Milestone reached? (FR-04-10)"}
        p11("Show progress toward next milestone (FR-04-09)")
        d5{"Milestone type? (FR-04-10, FR-04-12)"}
        d6{"Already claimed? (FR-04-11)"}
        p12("Show 'Reward already claimed' (FR-04-11)")
        p13("Mark achieved, generate normal reward entitlement (FR-04-10)")
        p14("Check verified physical-engagement records (FR-04-12)")
        d7{"Physical engagement verified? (FR-04-12)"}
        p15("Mark achieved, generate premium entitlement (FR-04-13)")
        p16("Keep major reward locked, show 'Visit Dam Sen or make a qualifying purchase' (FR-04-14)")
        j1{"Claimed today? (FR-04-07)"}
        q2("Push 'Your streak is at risk. Log in today to keep it!' (FR-04-07)")
        j2{"Claimed by day cutoff? (FR-04-08)"}
        q3("Reset streak to 0, push 'Your streak has ended' (FR-04-08)")
    end

    subgraph LG["GPS Service"]
        g1["Validate check-in location (FR-04-02)"]
    end

    subgraph LF["F&B Partner POS"]
        f1["Send transaction data: userID, transactionID, amount"]
    end

    S1 --> m0
    m0 --> d0
    d0 -->|"[open app]"| c1
    d0 -->|"[check-in]"| c2
    d0 -->|"[purchase]"| c3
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
    class d0,d1,d2,d3,d4,d5,d6,d7,j1,j2 decision
    class m0,m1 merge
    class p1,p2,p3,p4,p5,p6,p7,p8,p9,p10,p11,p12,p13,p14,p15,p16,q2,q3,g1,f1,c1,c2,c3 action
    style LC fill:#E0F2FE,stroke:#0369A1
    style LP fill:#E6F4EE,stroke:#00875A
    style LG fill:#F1F5F9,stroke:#64748B
    style LF fill:#F1F5F9,stroke:#64748B
```

---

## Mục 2. Bảng vết nút (Node Trace Table)

Cột "FR ID" lấy theo file Excel (sheet FunctionList). Cột "Nguồn" ghi nguồn của bước đó trong sơ đồ tuần tự hoặc phần bổ sung.

| Node | Làn | Nội dung | Loại | FR ID | Nguồn |
|---|---|---|---|---|---|
| S1 | Hệ thống | Start | Start | n/a | n/a |
| c1 | Customer | Open MySen App | Hành động người dùng | n/a | Phase 1A |
| c2 | Customer | QR scan / GPS check-in | Hành động người dùng | n/a | Phase 1B |
| c3 | Customer | Purchase ticket / F&B / retail | Hành động người dùng | n/a | Phase 1C |
| m0 | Platform | Merge điểm quay lại | Merge | n/a | n/a |
| d0 | Platform | Customer action? | Decision | n/a | n/a |
| p1 | Platform | Check daily claim status | Hành động hệ thống | FR-04-05 | Phase 1A |
| d1 | Platform | Claimed today? | Decision | FR-04-06 | Phase 1A |
| p2 | Platform | Add +100 coins, update streak, record claim | Hành động hệ thống | FR-04-05 | Phase 1A |
| p3 | Platform | Show daily reward already claimed | Hành động hệ thống | FR-04-06 | Phase 1A |
| p4 | Platform | Send check-in data | Hành động hệ thống | FR-04-15 | Phase 1B |
| g1 | GPS Service | Validate check-in location | Hệ thống ngoài | FR-04-02 | Phase 1B |
| d2 | Platform | Check-in valid? | Decision | FR-04-02 | Phase 1B |
| p5 | Platform | Add activity-based coins for check-in | Hành động hệ thống | FR-04-15 | Phase 1B |
| p6 | Platform | Reject check-in and show error | Hành động hệ thống | FR-04-02 | Nhánh lỗi bổ sung |
| f1 | F&B POS | Send transaction data | Hệ thống ngoài | FR-04-16 | Phase 1C |
| p7 | Platform | Validate transaction | Hành động hệ thống | FR-04-16 | Phase 1C |
| d3 | Platform | Transaction eligible? | Decision | FR-04-16 | Phase 1C |
| p8 | Platform | Add activity-based coins for purchase | Hành động hệ thống | FR-04-16 | Phase 1C |
| p9 | Platform | Ignore non-eligible transaction | Hành động hệ thống | FR-04-16 | Nhánh lỗi bổ sung |
| m1 | Platform | Merge sau cập nhật xu | Merge | n/a | n/a |
| p10 | Platform | Compare coin balance with thresholds | Hành động hệ thống | FR-04-09 | Phase 3 |
| d4 | Platform | Milestone reached? | Decision | FR-04-10 | Phase 3 |
| p11 | Platform | Show progress toward next milestone | Hành động hệ thống | FR-04-09 | Phase 3 |
| d5 | Platform | Milestone type? | Decision | FR-04-10, FR-04-12 | Phase 3 |
| d6 | Platform | Already claimed? | Decision | FR-04-11 | Phase 3 |
| p12 | Platform | Show reward already claimed | Hành động hệ thống | FR-04-11 | Phase 3 |
| p13 | Platform | Mark achieved, normal entitlement | Hành động hệ thống | FR-04-10 | Phase 3 |
| p14 | Platform | Check verified physical-engagement records | Hành động hệ thống | FR-04-12 | Phase 3 |
| d7 | Platform | Physical engagement verified? | Decision | FR-04-12 | Phase 3 |
| p15 | Platform | Mark achieved, premium entitlement | Hành động hệ thống | FR-04-13 | Phase 3 |
| p16 | Platform | Keep major reward locked, show prompt | Hành động hệ thống | FR-04-14 | Phase 3 |
| S2 | Platform | Scheduled job: end of day | Start | FR-04-07, FR-04-08 | Phase 2 |
| j1 | Platform | Claimed today? (job check) | Decision | FR-04-07 | Phase 2 |
| q2 | Platform | Push streak-at-risk reminder | Hành động hệ thống | FR-04-07 | Phase 2 |
| j2 | Platform | Claimed by day cutoff? | Decision | FR-04-08 | Phase 2 |
| q3 | Platform | Reset streak to 0, push streak-ended | Hành động hệ thống | FR-04-08 | Phase 2 |
| E1, E2 | n/a | End | End | n/a | n/a |

---

## Mục 3. Kịch bản kiểm thử nhánh (Branch Tests)

| ID | Nút rẽ | Given | When | Then |
|---|---|---|---|---|
| BT-01 | d1 [no] | Người dùng chưa nhận thưởng hôm nay, streak hiện tại là 3 ngày | Mở MySen App và nhận thưởng ngày | Cộng 100 xu, streak tăng lên 4, ghi nhận lượt nhận trong ngày |
| BT-02 | d1 [yes] | Người dùng đã nhận thưởng hôm nay | Mở lại ứng dụng và nhận thưởng lần nữa | Không cộng xu, hiển thị "Daily reward already claimed" (FR-04-06) |
| BT-03 | d2 [yes] | Người dùng đang ở trong khu vực công viên, GPS Service xác nhận vị trí | Quét QR hoặc check-in GPS | Cộng xu theo hoạt động, hiển thị số xu nhận được |
| BT-04 | d2 [no] | Vị trí nằm ngoài phạm vi công viên hoặc mã QR không hợp lệ | Thực hiện check-in | Từ chối check-in, không cộng xu, hiển thị lỗi |
| BT-05 | d3 [yes] | POS gửi giao dịch hợp lệ có transactionID chưa dùng | Người dùng mua vé hoặc F&B | Cộng xu theo giá trị giao dịch, hiển thị "+X Coins" |
| BT-06 | d3 [no] | Giao dịch trùng transactionID hoặc không thuộc nhóm đủ điều kiện | POS gửi dữ liệu giao dịch | Bỏ qua giao dịch, không cộng xu |
| BT-07 | d4 [no] | Số dư 700 xu, mốc gần nhất là 1,000 | Số dư được cập nhật | Hiển thị tiến độ tới mốc kế tiếp, không tạo quyền lợi |
| BT-08 | d6 [no] | Số dư đạt 1,000 xu, mốc thường chưa nhận | Hệ thống so sánh với ngưỡng | Đánh dấu đạt mốc, tạo quyền lợi thưởng thường, hiển thị "Normal milestone reward unlocked!" |
| BT-09 | d6 [yes] | Số dư đạt 1,500 xu, mốc này đã nhận trước đó | Hệ thống so sánh với ngưỡng | Không tạo quyền lợi mới, hiển thị "Reward already claimed" (FR-04-11) |
| BT-10 | d7 [yes] | Số dư đạt 5,000 xu, có bản ghi verified visit | Hệ thống kiểm tra mốc lớn | Đánh dấu đạt mốc, tạo quyền lợi cao cấp, hiển thị "Major Reward Unlocked!" |
| BT-11 | d7 [no] | Số dư đạt 15,000 xu, không có bản ghi verified visit | Hệ thống kiểm tra mốc lớn | Giữ phần thưởng ở trạng thái khóa, hiển thị gợi ý đến Đầm Sen hoặc mua hàng đủ điều kiện |
| BT-16 | j1 [yes] | Người dùng đã nhận thưởng trong ngày | Job cuối ngày chạy | Không gửi nhắc, kết thúc job |
| BT-17 | j1 [no], j2 [yes] | Chưa nhận thưởng lúc job chạy nhưng nhận trước cutoff | Job gửi nhắc rồi kiểm tra lần cuối | Gửi nhắc "streak is at risk", streak được giữ nguyên |
| BT-18 | j2 [no] | Không nhận thưởng đến cutoff | Job kiểm tra cutoff | Streak về 0, gửi thông báo "streak has ended" |

---

## Mục 4. Giả định và điểm cần xác nhận

1. **Làn thông báo.** Sơ đồ tuần tự có Notification Service, nhưng danh sách làn được phép của UC-05 không gồm Messaging Providers (FCM/APNs). Bản này gộp việc đẩy thông báo vào MySen App Platform. Nếu giảng viên yêu cầu thể hiện FCM/APNs, thêm một làn ngoài và hai nút tương ứng ở q2, q3.
2. **Làn Park Check-in / Ticketing-POS.** Sơ đồ tuần tự dùng một hệ thống này cho cả check-in và giao dịch. Bản này tách thành GPS Service (check-in) và F&B Partner POS (giao dịch), đúng theo làn chuẩn. Giao dịch mua vé tại cổng được coi là đi qua F&B Partner POS; cần xác nhận.
3. **Chu kỳ quay lại.** Mọi nhánh kết thúc đều đi về m0, theo ghi chú "Phases 1 and 3 repeat after every coin update". Mốc thưởng được kiểm tra sau mỗi lần cộng xu thông qua m1.
4. **Bộ ngưỡng mốc.** Lấy từ sơ đồ tuần tự: thường 1,000 / 1,500 / 2,000; lớn 5,000 / 15,000 / 25,000.
5. **Một khái niệm "đã nhận hôm nay".** Streak chỉ tăng khi người dùng nhận thưởng trong ngày, nên "đã đăng nhập hôm nay" và "đã nhận thưởng hôm nay" là cùng một trạng thái. Bản này bỏ nhánh "Logged in today?" riêng và để job cuối ngày dùng chung trạng thái "Claimed today?" (j1, j2). Nếu sau này streak tính theo đăng nhập không cần nhận thưởng, cần tách lại.

## Mục 5. Kiểm tra cú pháp

Chưa render trong môi trường này. Cần dán đoạn mã vào Mermaid Live Editor để xác nhận sơ đồ hiển thị đúng trước khi nộp.

## Mục 6. Prompt Critic cho AI rà soát

```
Bạn là reviewer nghiệp vụ và Mermaid. Rà soát sơ đồ activity AD-UC-05 sau:
1. Lỗi cú pháp flowchart TD (subgraph, nhãn có ký tự đặc biệt, mũi tên).
2. Hành động hệ thống nào thiếu mã FR ở cuối nhãn.
3. Decision nào thiếu guard rõ ràng trên mọi nhánh ra.
4. Vòng lặp lùi nào không đi qua nút merge.
5. Nút nào vi phạm danh sách làn cho phép.
6. Lỗ hổng nghiệp vụ: nhận thưởng trùng, race condition khi hai thiết bị cùng claim, mốc lớn không có verified visit.
7. Hai decision khác nhau có cùng câu hỏi (trùng nghiệp vụ) hay không.
Trả về bảng: vị trí, vấn đề, mức độ, đề xuất sửa.
```

Kết quả rà soát AI: _chưa thực hiện_.

## Mục 7. Peer Review

Tệp nhận xét: `review-TeamXX.md` _(chưa có)_.
