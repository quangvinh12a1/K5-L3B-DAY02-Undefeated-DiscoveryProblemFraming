# Team

> Điền file này trên repo chung do nhóm trưởng fork. Nhóm điền phần **Thông tin nhóm** và **Thành viên**. Mỗi người tự điền phần của mình trong **Cá nhân**. Không copy file này sang repo khác.

## Thông tin nhóm

- Tên nhóm: Undefeated (1 thành viên, làm cá nhân)
- Candidate problem nhóm chọn (1 câu): Học viên làm repo dự án có hook ghi log không biết log đã được gửi lên server chấm hay chưa, vì bước cài hook bị bỏ qua mà không có cảnh báo
- Quyết định cuối (Go / Not Yet / No-Go): **Not Yet**. Rủi ro Value còn Cao vì chưa có bằng chứng ngoài trải nghiệm của tôi; cần survey ít nhất 5 câu trả lời trước 02/12/2026, ít nhất 3/5 người gặp lỗi (mục 8 báo cáo nhóm)

## Thành viên

| STT | Họ và tên | MSSV | Vai trò trong nhóm | Tài khoản GitHub |
|---:|---|---|---|---|
| 1 | Đỗ Quang Vinh | 2A202604122 | Làm toàn bộ: điều phối, kiểm chứng, research, vẽ quy trình, viết Problem Statement | quangvinh12a1 |

Không ghi email hay số điện thoại vào bảng này, vì repo có thể để public.

Gợi ý vai trò (một người có thể giữ nhiều vai): điều phối thời gian, ghi chép, người phản biện chính, phụ trách kiểm chứng (phỏng vấn/survey), phụ trách research, vẽ quy trình, viết Problem Statement.

## Phân công theo checkpoint

| Checkpoint | Người chính | Người hỗ trợ | Sản phẩm |
|---|---|---|---|
| CP3 — Hội tụ nhóm | Đỗ Quang Vinh | — | Cluster, cây OST, bảng chấm điểm |
| CP4 — Kiểm chứng | Đỗ Quang Vinh | — | Assumption map, snapshot hoặc survey |
| CP4 — Research | Đỗ Quang Vinh | — | Bảng research có link |
| CP5 — Quy trình trước/sau | Đỗ Quang Vinh | — | Quy trình + bảng before/after |
| CP5 — Problem Statement v0 | Đỗ Quang Vinh | — | Problem Statement v0 |
| CP6 — Mức can thiệp + Problem Statement v1 | Đỗ Quang Vinh | — | Ma trận, AI Canvas, eval, Problem Statement v1 |
| CP6 — Quyết định | Đỗ Quang Vinh | — | 4 rủi ro + Go/Not Yet/No-Go |

## Cá nhân

Mỗi thành viên thêm một mục theo mẫu dưới đây, tiêu đề là `HoVaTen-MSSV`.

### DoQuangVinh-2A202604122

**Phần việc phụ trách:**

- Toàn bộ phần nhóm CP3–CP6 (nhóm 1 người), cùng phần cá nhân CP1, CP2, CP7.

**Đóng góp cụ thể** (mình đã làm gì, ra sản phẩm gì):

- CP3: gom 5 candidate thành 3 cluster, vẽ cây OST, chấm điểm shortlist, chọn candidate "log không được gửi lên server chấm" và ghi lý do loại các candidate khác.
- CP4: assumption map 6 giả định; bộ câu hỏi micro survey theo The Mom Test; research 3 nguồn (Pro Git, pre-commit, Husky).
- CP5: quy trình hiện tại và tương lai (Mermaid), bảng before/after.
- CP4: mục 3.2 kiểm chứng, ghi trung thực survey chưa có câu trả lời, chỉ có log của chính mình kèm tín hiệu phản bác.
- CP5: tự viết Problem Statement v0, nhận 5 điểm phản biện từ Claude Code và đồng ý 4 điểm.
- CP6: ma trận độ mơ hồ × độ phức tạp, so sánh 4 mức (chọn Rule), 5 tiêu chí đánh giá.
- CP6: Problem Statement v1 (thu hẹp actor, 1 metric chính, bỏ giải pháp khỏi Boundary) và sửa theo 4 điểm phản biện v1.
- CP6: chấm 4 rủi ro, quyết định Not Yet, ngưỡng dừng 02/12/2026 (ít nhất 5 câu trả lời, ít nhất 3/5 người gặp lỗi).
- Có dùng Claude Code hỗ trợ; chi tiết ở mục 5 "Dùng AI" trong báo cáo cá nhân.

**Bằng chứng** (phần nào trong `group_report.md`, file nào trong `report/assets/`, commit nào):

- `report/team/group_report.md`: mục 2 (CP3), mục 3 (CP4), mục 4 và 5 (CP5), mục 6, 7, 8 (CP6).
- `report/assets/cp4-survey-questions.md`: bộ câu hỏi survey.
- Commit: `d935465` (CP3), `d56b6d6`, `c36ab54`, `2b9c683` (CP4), `303dc72`, `fdf528a` (CP5), `e773317`, `3ea38ba`, `490de17`, `fa04064` (CP6), `8a22aa6` (mục 3.2), `a6464b3` (ngưỡng dừng).

**Điều mình học được từ phần nhóm:**

*(Trích nguyên văn từ reflection của mình, mục 6.2, 6.4, 6.6 báo cáo cá nhân.)*

- "Sau đó, mình nhận ra cần tìm hiểu nguyên nhân tại sao hook chưa được cài trước khi nghĩ đến giải pháp tự động hóa."
- "Thông tin này giúp mình hiểu rằng đây không hẳn là lỗi do thao tác cá nhân mà còn liên quan đến cơ chế hoạt động của Git."
- "Sau đó mình sẽ gửi survey hoặc tìm người phản biện để kiểm chứng các giả định."
