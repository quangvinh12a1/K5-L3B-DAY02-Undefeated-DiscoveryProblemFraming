# Báo cáo cá nhân — 2A202604122_DoQuangVinh

> Đổi tên file theo quy tắc `MSSV_HoTen.md`, ví dụ `20241234_NguyenVanAn.md` (MSSV trước, dấu `_`, họ tên viết liền không dấu). Sửa cả dòng tiêu đề phía trên cho khớp.
> Template chi tiết và prompt mẫu cho từng mục: [docs/01-worksheet.md](../../docs/01-worksheet.md).
> Mỗi thành viên một file trong `report/individual/` trên repo nhóm: copy template này thành file mới, điền, rồi commit bằng tài khoản GitHub của bạn. Không viết hộ người khác.

## 1. Thông tin học viên

- Họ tên: Đỗ Quang Vinh
- MSSV: 2A202604122
- Email trường (không bắt buộc, repo có thể để public):
- Tên nhóm: Undefeated (làm cá nhân)
- Link repo nhóm: https://github.com/quangvinh12a1/K5-L3B-DAY02-Undefeated-DiscoveryProblemFraming

---

## 2. Scan problem (CP1)

Lăng kính: **Lặp lại** · **Tốn thời gian** · **Cần đọc, tổng hợp nhiều thông tin** · **Pain từ người khác**.

| # | Lăng kính | Job Story: Khi… tôi muốn… để… | Ai chịu ảnh hưởng? | Dấu hiệu thật (thời gian, tần suất, số người, bằng chứng) |
|---:|---|---|---|---|
| 1 | Lặp lại | Khi chuẩn bị nộp bài lab lên LMS, tôi muốn chắc chắn tên repo và tên file báo cáo đúng quy định, để không bị trừ 5 điểm vì sai tên | Tôi và học viên cùng lớp AI20K (mỗi lab đều phải nộp) | Lab Day 02 (30/11/2026): tôi đặt sai tên repo 2 lần trước khi đúng. Mất dưới 10 phút để đối chiếu với SUBMISSION.md. Việc này lặp lại ở mỗi lab có quy định đặt tên riêng |
| 2 | Tốn thời gian | Khi bắt đầu làm trong repo dự án có yêu cầu nộp log quá trình làm việc, tôi muốn biết chắc log đã được ghi và gửi lên server chấm, để không mất điểm phần log mà không hề hay biết | Tôi và các học viên làm repo dự án có hook ghi log | Repo P-155: hook `pre-push` chưa được cài từ 25/11 đến 30/11/2026 nên thư mục `.ai-log` trống, 0 log được gửi. Mất dưới 15 phút để lấy key và tìm ra nguyên nhân |
| 3 | Cần đọc, tổng hợp nhiều thông tin | Khi nhận đề lab mới, tôi muốn nắm được mình phải làm và nộp những gì, để bắt tay vào làm ngay mà không bỏ sót mục bị chấm điểm | Tôi và học viên cùng lớp | Đề Day 02 có 6 file hướng dẫn (README, RULES, CHECKPOINTS, RUBRIC, SUBMISSION, worksheet). Mỗi lab tôi mất dưới 15 phút đọc trước khi bắt đầu, nhưng vẫn suýt nộp sai tên repo (dòng 1) |
| 4 | Lặp lại | Khi tạo API key mới trên portal (key chỉ hiện đúng 1 lần), tôi muốn lưu key vào đúng file `.env` của đúng repo, để không phải thu hồi và tạo lại key, và không lỡ commit key lên GitHub | Tôi và học viên AI20K phải dùng key cho từng repo dự án | Trang API keys trên Phoenix của tôi có 3 token đã tạo. Ngày 30/11/2026 tôi phải dán key mới vào `.env` của P-155. RULES.md trừ 5 điểm nếu commit key. |
| 5 | Tốn thời gian | Khi mỗi ngày có thêm một lab mới, tôi muốn mở nhanh đúng thư mục repo của lab đang làm, để không sửa nhầm hay commit nhầm sang repo khác | Tôi | Thư mục `C:\aithucchien_2` đang chứa ít nhất 6 thư mục lab (`K5-Day8…`, `day8-goc`, `day9`, `K5-Day15…`, `P-155`, Day 02), lồng trong một repo git khác và ở trạng thái untracked. Đã sửa hoặc commit nhầm repo 1–2 lần |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |

**Nếu có dùng AI để gợi ý thêm:** ý nào AI gợi ý mà bạn giữ lại, ý nào bỏ và vì sao.

- Dòng 1–5 là ý do Claude Code gợi ý, dựa trên những việc tôi gặp thật khi làm lab Day 02 và repo P-155 ngày 30/11/2026. Tôi giữ cả 3 vì đều là trải nghiệm của chính tôi, và tự điền số liệu thật.

---

## 3. Top 3 Problem Cards + quy trình nháp (CP2)

### Bảng chọn top 3

| Rank | Problem | Vì sao chọn | Điều còn chưa chắc |
|---:|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

### Problem Card #1

| Trường | Nội dung |
|---|---|
| Job Story | Khi …, tôi muốn …, để … |
| Actor | |
| Thời điểm / bối cảnh | |
| Quy trình hiện tại (3–7 bước) | |
| Bottleneck (bước nào, mất bao nhiêu phút) | |
| Impact (nếu không giải thì sao) | |
| Success metric (baseline → target) | |
| Phương án không dùng AI | |
| Giả thuyết về AI (nếu có) | |
| Cảm nhận nhanh | No AI / Rule / Workflow / Agent / Chưa biết |

Quy trình nháp hiện tại:

```text

```

### Problem Card #2

| Trường | Nội dung |
|---|---|
| Job Story | Khi …, tôi muốn …, để … |
| Actor | |
| Thời điểm / bối cảnh | |
| Quy trình hiện tại (3–7 bước) | |
| Bottleneck (bước nào, mất bao nhiêu phút) | |
| Impact (nếu không giải thì sao) | |
| Success metric (baseline → target) | |
| Phương án không dùng AI | |
| Giả thuyết về AI (nếu có) | |
| Cảm nhận nhanh | No AI / Rule / Workflow / Agent / Chưa biết |

Quy trình nháp hiện tại:

```text

```

### Problem Card #3

| Trường | Nội dung |
|---|---|
| Job Story | Khi …, tôi muốn …, để … |
| Actor | |
| Thời điểm / bối cảnh | |
| Quy trình hiện tại (3–7 bước) | |
| Bottleneck (bước nào, mất bao nhiêu phút) | |
| Impact (nếu không giải thì sao) | |
| Success metric (baseline → target) | |
| Phương án không dùng AI | |
| Giả thuyết về AI (nếu có) | |
| Cảm nhận nhanh | No AI / Rule / Workflow / Agent / Chưa biết |

Quy trình nháp hiện tại:

```text

```

### Card muốn pitch nhất

- Card số:
- Vì sao:
- Câu hỏi muốn nhóm phản biện:

### AI đã phản biện card thế nào

| Điểm yếu AI chỉ ra | Đồng ý? | Đã sửa gì |
|---|---|---|
| | | |

---

## 4. Tôi đã tham gia phần nào (CP3 → CP7)

| Hoạt động | Tôi đã làm gì? | Kết quả / ảnh hưởng tới bài nhóm |
|---|---|---|
| Pitch Problem Card | | |
| Phản biện bài của bạn khác | Câu hỏi tôi đã đặt: | |
| Nhận phản biện | Câu hỏi tôi nhận được: | Tôi đã sửa gì: |
| Gom cluster / cây OST | | |
| Chọn candidate problem | | |
| Kiểm chứng / research | | |
| Quy trình nhóm | | |
| Problem Statement | | |
| Mức can thiệp AI | | |
| Quyết định | | |

---

## 5. Dùng AI

| Checkpoint | Tôi dùng AI để làm gì? | AI hữu ích ở đâu? | AI sai hoặc hời hợt ở đâu? | Tôi sửa gì bằng nhận định của mình? |
|---|---|---|---|---|
| CP1 Scan | | | | |
| CP2 Problem Card | | | | |
| CP4 Research | | | | |
| CP5 Quy trình | | | | |
| CP5–6 Problem Statement | | | | |
| CP6 Mức can thiệp / quyết định | | | | |

---

## 6. Reflection (CP7)

Trả lời bằng trải nghiệm thật của bạn, tối thiểu 200 từ cho các câu 6.1–6.6 (không tính 6.7, câu này được chấm riêng ở tiêu chí C5). **Không dùng AI để viết thay.**

**6.1. Tôi học được gì khi nghe top 3 problems của các bạn khác?**

**6.2. Nhóm có lúc nào bị "solution-first" (nghĩ giải pháp trước khi hiểu vấn đề) không? Lúc đó nhóm nhận ra và xử lý thế nào?**

**6.3. Tôi có đổi ý sau khi bị phản biện không? Kể một lần cụ thể.**

**6.4. Kết quả kiểm chứng (phỏng vấn/survey/research) có làm tôi bất ngờ không? Điều gì?**

**6.5. Điều khó nhất khi viết Problem Statement là gì?**

**6.6. Nếu làm lại, tôi sẽ đổi gì? Tôi sẽ phản biện nhóm mạnh hơn ở điểm nào?**

**6.7. Hiểu bài:** giải thích bằng 5–8 câu, không nhìn tài liệu, chuỗi *problem → quy trình → metric → boundary → mức can thiệp AI → quyết định* của bài nhóm mình.

---

## 7. Tài liệu tham khảo

-
