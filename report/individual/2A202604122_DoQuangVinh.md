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
| 1 | Không biết log làm việc đã được gửi lên server chấm chưa (dòng 2 CP1) | Quy trình vẽ được rõ từng bước. Bottleneck là một bước cụ thể: không có tín hiệu nào báo hook chưa cài. Hậu quả đo được: 5 ngày, 0 log được gửi | Mới có bằng chứng từ chính tôi. Chưa biết bạn khác có quên cài hook không |
| 2 | Đặt sai tên repo và tên file khi nộp lab (dòng 1 CP1) | Impact rõ: trừ 5 điểm mỗi lab. Lặp lại ở mọi lab. Quy tắc đặt tên viết sẵn nên dễ so sánh No AI / Rule | Có thể chỉ là lỗi đọc vội của riêng tôi |
| 3 | Sửa hoặc commit nhầm sang repo khác khi có nhiều thư mục lab (dòng 5 CP1) | Đã xảy ra 1–2 lần. Nguyên nhân nằm ở cách sắp xếp thư mục, vẽ được quy trình | Thời gian mất cho mỗi lần chưa đo chính xác |

Dòng 3 (đọc nhiều file hướng dẫn) và dòng 4 (lưu API key) không vào top 3 vì trùng nguyên nhân với card #2 và card #1.

### Problem Card #1

| Trường | Nội dung |
|---|---|
| Job Story | Khi bắt đầu làm trong repo dự án có yêu cầu nộp log quá trình làm việc, tôi muốn biết chắc log đã được ghi và gửi lên server chấm, để không mất điểm phần log mà không hề hay biết |
| Actor | Học viên AI20K làm repo dự án có hook ghi log (trường hợp của tôi: repo P-155) |
| Thời điểm / bối cảnh | Sau khi clone repo dự án mới, trước lần `git push` đầu tiên |
| Quy trình hiện tại (3–7 bước) | 1. Tạo API key trên Phoenix · 2. Dán key vào `.env` · 3. Cài hook `pre-push` theo README (bước này bị bỏ qua mà không ai biết) · 4. Làm việc với công cụ AI và push code · 5. Tự kiểm tra: mở `.ai-log`, đọc `submit_log.py`, tìm ra hook chưa được cài |
| Bottleneck (bước nào, mất bao nhiêu phút) | Bước 3: cài hook là bước thủ công, không có cảnh báo khi bị bỏ qua. Hậu quả chỉ lộ ra ở bước 5, mất khoảng 10 phút để tìm nguyên nhân, và lúc đó đã trễ 5 ngày |
| Impact (nếu không giải thì sao) | Từ 25/11 đến 30/11/2026 không có log nào được gửi lên. Nếu không tự kiểm tra thì mất điểm phần AI log (deliverable #4 của Demo Day) |
| Success metric (baseline → target) | Số ngày repo không gửi được log mà tôi không biết: 5 ngày → 0 ngày (biết ngay ở lần push đầu tiên). Đo bằng ngày đầu tiên dòng `[ai-log] Submitted N entries` xuất hiện khi push |
| Phương án không dùng AI | Script setup tự cài hook. Hook in cảnh báo khi `.env` thiếu key. Checklist "đã thấy dòng Submitted khi push chưa" |
| Giả thuyết về AI (nếu có) | Không cần AI. Vấn đề là thiếu một bước kiểm tra, không phải thiếu khả năng đọc hiểu |
| Cảm nhận nhanh | Rule |

Quy trình nháp hiện tại:

```text
HIỆN TẠI — khoảng 15 phút, nhưng trễ 5 ngày mới phát hiện

[1 Tạo key trên Phoenix: 3'] → [2 Dán key vào .env: 2']
→ [3 Cài hook pre-push: 0' — bị bỏ qua] ← BOTTLENECK
→ [4 Làm việc + git push: không gửi log, không báo lỗi]
→ [5 Tự kiểm tra .ai-log, đọc script, tìm nguyên nhân: 10']
```

### Problem Card #2

| Trường | Nội dung |
|---|---|
| Job Story | Khi chuẩn bị nộp bài lab lên LMS, tôi muốn chắc chắn tên repo và tên file báo cáo đúng quy định, để không bị trừ 5 điểm vì sai tên |
| Actor | Học viên AI20K nộp lab qua repo GitHub (tôi, lớp L3B) |
| Thời điểm / bối cảnh | Lúc fork hoặc đổi tên repo và tạo file báo cáo, thường ở đầu buổi lab hoặc ngay trước deadline |
| Quy trình hiện tại (3–7 bước) | 1. Đọc SUBMISSION.md tìm mẫu tên · 2. Đặt tên repo và tên file · 3. Tự đối chiếu tên với mẫu từng phần (hoa/thường, tên nhóm hay họ tên) · 4. Đổi tên lại trên GitHub và cập nhật remote |
| Bottleneck (bước nào, mất bao nhiêu phút) | Bước 3: đối chiếu bằng mắt, khoảng 3 phút mỗi lần, nhưng bỏ sót lỗi nhỏ (`Day02` thay vì `DAY02`, họ tên thay vì tên nhóm). Ở Day 02 tôi đã sai 2 lần |
| Impact (nếu không giải thì sao) | Trừ 5 điểm mỗi lab đặt sai tên repo hoặc tên file |
| Success metric (baseline → target) | Số lần đặt sai tên trước khi đúng: 2 lần → 0 lần ở 3 lab tiếp theo. Đo bằng số lần phải đổi tên repo hoặc file |
| Phương án không dùng AI | Một đoạn kiểm tra bằng regex (script hoặc GitHub Action) so tên repo và tên file với mẫu, báo lỗi ngay |
| Giả thuyết về AI (nếu có) | Không cần AI. Mẫu tên là quy tắc cố định, regex kiểm tra được hoàn toàn |
| Cảm nhận nhanh | Rule |

Quy trình nháp hiện tại:

```text
HIỆN TẠI — dưới 10 phút mỗi lần, đã lặp 2 lần ở Day 02

[1 Đọc SUBMISSION.md: 3'] → [2 Đặt tên repo/file: 1']
→ [3 Đối chiếu tên bằng mắt: 3'] ← BOTTLENECK (sót lỗi hoa/thường, tên nhóm)
→ [4 Đổi tên trên GitHub + cập nhật remote: 2']
```

### Problem Card #3

| Trường | Nội dung |
|---|---|
| Job Story | Khi mỗi ngày có thêm một lab mới, tôi muốn mở nhanh đúng thư mục repo của lab đang làm, để không sửa nhầm hay commit nhầm sang repo khác |
| Actor | Tôi, học viên làm nhiều lab trên cùng một máy |
| Thời điểm / bối cảnh | Đầu mỗi buổi lab, khi mở terminal hoặc IDE ở `C:\aithucchien_2` |
| Quy trình hiện tại (3–7 bước) | 1. Mở terminal ở `C:\aithucchien_2` · 2. Tìm thư mục lab giữa ít nhất 6 thư mục đặt tên không thống nhất · 3. Sửa file · 4. `git commit` mà không kiểm tra đang đứng ở repo nào · 5. Phát hiện commit nhầm, gỡ commit và làm lại ở repo đúng |
| Bottleneck (bước nào, mất bao nhiêu phút) | Bước 4: commit không kiểm tra repo (0 phút, nhưng gây lỗi). Vì các thư mục lab nằm lồng trong một repo git cha, chỉ cần đứng sai thư mục là commit vào repo cha. Bước 5 mất khoảng 10 phút mỗi lần để sửa |
| Impact (nếu không giải thì sao) | Đã commit nhầm 1–2 lần. Rủi ro đẩy bài lab hoặc file `.env` sang sai repo |
| Success metric (baseline → target) | Số lần commit nhầm repo: 1–2 lần → 0 lần trong 2 tuần tới. Đo bằng `git log` của repo cha |
| Phương án không dùng AI | Chuyển mỗi lab ra thư mục riêng ngoài repo cha (hoặc thêm vào `.gitignore` của repo cha). Đặt tên thống nhất `K5-DayXX-...`. Cho prompt terminal hiện tên repo đang đứng |
| Giả thuyết về AI (nếu có) | Không cần AI. Đây là vấn đề sắp xếp thư mục |
| Cảm nhận nhanh | No AI |

Quy trình nháp hiện tại:

```text
HIỆN TẠI — mất khoảng 13 phút mỗi lần commit nhầm (1–2 lần đến nay)

[1 Mở terminal ở C:\aithucchien_2: 1'] → [2 Tìm thư mục lab: 2']
→ [3 Sửa file] → [4 git commit, không kiểm tra repo: 0'] ← BOTTLENECK
→ [5 Phát hiện nhầm, gỡ commit, làm lại ở repo đúng: 10']
```

### Card muốn pitch nhất

- Card số: 1
- Vì sao: Hậu quả lớn nhất (mất điểm cả phần log mà không biết) và lỗi xảy ra âm thầm: không có thông báo lỗi nào trong suốt 5 ngày.
- Câu hỏi muốn nhóm phản biện: Đây có thật là vấn đề của nhiều học viên, hay chỉ do tôi bỏ sót một bước trong README?

### AI đã phản biện card thế nào

Tôi dùng prompt "PM hoài nghi" trong worksheet với Claude Code cho cả 3 card.

| Điểm yếu AI chỉ ra | Đồng ý? | Đã sửa gì |
|---|---|---|
| Card #1: actor mới chỉ có 1 người (tôi), chưa có bằng chứng người khác cũng quên cài hook | Đồng ý một phần: lỗi có thật với tôi, nhưng chưa biết có phổ biến không | Ghi vào cột "Điều còn chưa chắc" và đưa thành câu hỏi phản biện khi pitch |
| Card #2: metric "thời gian đối chiếu" không phản ánh hậu quả thật (trừ 5 điểm) | Đồng ý | Đổi metric chính thành số lần đặt sai tên trước khi đúng |
| Card #3: bottleneck "tìm thư mục" quá chung chung, chỗ gây lỗi thật là bước commit không kiểm tra repo | Đồng ý | Chuyển bottleneck sang bước 4 (commit) |
| Cả 3 card: một rule hoặc checklist có lẽ đã đủ, đừng nhảy sang AI | Đồng ý | Đặt cảm nhận nhanh là Rule / No AI, ghi rõ "không cần AI" ở mục giả thuyết |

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
| CP1 Scan | Nhờ Claude Code gợi ý problem dựa trên những việc tôi gặp trong buổi làm lab (đặt tên repo, cài hook log, lưu API key…) | Nhìn ra các việc tôi gặp thật mà tôi không nghĩ là "problem" (ví dụ hook chưa cài nên 0 log được gửi trong 5 ngày) | Cả 5 ý đều cùng một bối cảnh (thủ tục làm lab), thiếu lăng kính "Pain từ người khác". Khi tôi nhờ điền số liệu, AI không tự bịa mà đưa các mức ước lượng để tôi chọn. Khi ghi file, AI làm hỏng đường dẫn `C:\aithucchien_2` ở dòng 5 (chữ `\a` bị đổi thành ký tự lạ), và lặp lại đúng lỗi này khi điền bảng Dùng AI; cả hai lần AI tự phát hiện và sửa | Tự chọn mức thời gian và số lần theo trải nghiệm của mình; bỏ các ô không có số thật thay vì đoán. Ghi rõ trong mục 2 là ý do AI gợi ý |
| CP2 Problem Card | Nhờ soạn 3 Problem Card và đóng vai "PM hoài nghi" phản biện | Phản biện chỉ ra bottleneck card #3 đặt sai bước và metric card #2 không phản ánh hậu quả thật | AI tự chia số phút từng bước từ tổng thời gian tôi đưa, nên số phút từng bước là ước lượng | Kiểm tra lại số phút từng bước và xác nhận khớp với trải nghiệm; đồng ý 4 điểm phản biện và sửa card theo đó |
| CP3 Hội tụ | Nhờ gom cluster, vẽ cây OST và chấm điểm shortlist (không dùng AI cho phần pitch và câu hỏi phản biện) | Tách được opportunity với solution đội lốt trong cây OST | Điểm chấm là đánh giá của AI. Khi tôi nhờ viết câu hỏi phản biện "như thật", AI từ chối vì như vậy là bịa | Dùng câu hỏi gợi ý trong worksheet để tự phản biện và ghi rõ là tự phản biện; giữ lựa chọn candidate #1 sau khi đọc lại lý do |
| CP4 Kiểm chứng | Nhờ soạn bộ câu hỏi survey theo The Mom Test và assumption map | Câu hỏi chỉ hỏi hành vi đã xảy ra, có câu đo cam kết (Q10) | Tôi từng nhờ AI tạo kết quả survey giả định; AI từ chối vì RULES cấm và rubric cho C7 = 0 | Giữ phần kiểm chứng ở trạng thái chưa có dữ liệu; kết quả survey phải do tôi tự thu từ người thật |
| CP4 Research | Nhờ tìm và đọc trang chính thức của Pro Git, pre-commit, Husky | Tìm được câu nguyên văn "client-side hooks are not copied when you clone a repository" giải thích vì sao bước cài hook dễ bị bỏ sót | Một phần tóm tắt của AI sai: ban đầu nói trang `githooks` không nhắc tới clone, trong khi phần nguyên văn có; và trang Husky không hề nói script `prepare` tự chạy khi `npm install` | Chỉ giữ các ý có trích nguyên văn; tự mở lại từng link để kiểm tra trước khi nộp |
| CP5 Quy trình | Nhờ chuyển quy trình sang sơ đồ Mermaid, viết quy trình tương lai và bảng before/after | Mermaid hiển thị được trên GitHub, đánh dấu rõ bước Rule và bước con người | Thời gian quy trình tương lai (~9 phút) là ước lượng, chưa đo. | Ghi rõ trong bảng before/after là "ước lượng, cần đo lại khi dùng thật" |
| CP5–6 Problem Statement | Chỉ nhờ hướng dẫn cách viết 6 trường và phản biện; không nhờ viết thay | Gợi ý lấy từng trường từ quy trình ở mục 4 | — | Tự viết Problem Statement v0 và v1 |
| CP6 Mức can thiệp / quyết định | Nhờ đặt bài vào ma trận, so sánh 4 mức và viết tiêu chí đánh giá cho giải pháp Rule | Lập luận "vì sao không chọn No AI" dùng được bằng chứng thật: README P-155 đã ghi cài hook là bắt buộc mà vẫn bị bỏ qua | AI dễ xác nhận lại cảm nhận "Rule" có sẵn từ CP2 thay vì thử thách nó; rủi ro Value vẫn chưa được kiểm chứng | Tự chấm 4 rủi ro và tự ra quyết định, có tính đến việc giả định #1 chưa được kiểm chứng |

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
