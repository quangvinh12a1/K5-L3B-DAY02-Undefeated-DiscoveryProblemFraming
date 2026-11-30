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
| Pitch Problem Card | Không có người nghe pitch (nhóm 1 người, làm bổ sung ở nhà). Tôi trình bày 3 card trong bảng pitch mục 2.1 báo cáo nhóm và chọn card #1 làm card muốn pitch nhất | Card #1 (log không được gửi lên server chấm) trở thành candidate được chọn |
| Phản biện bài của bạn khác | Câu hỏi tôi đã đặt: không có, vì nhóm chỉ có 1 người | — |
| Nhận phản biện | Câu hỏi tôi nhận được: tự phản biện bằng 3 câu hỏi gợi ý trong worksheet CP3 (ví dụ "Ai ngoài bạn gặp vấn đề này? Bạn có bằng chứng không?"), cộng phản biện của AI ở CP2 (vai "PM hoài nghi") | Tôi đã sửa gì: đổi bottleneck card #3 từ "tìm thư mục lab" sang "commit không kiểm tra repo"; đổi metric card #2 sang số lần đặt sai tên; đưa câu hỏi "ai khác gặp vấn đề này" thành giả định #1 cần kiểm chứng ở CP4 |
| Gom cluster / cây OST | Gom 5 candidate thành 3 cluster; vẽ cây OST với outcome "Không mất điểm lab vì lỗi thủ tục"; gạch bỏ 4 ý là solution đội lốt | Mục 2.2–2.3 báo cáo nhóm |
| Chọn candidate problem | Chấm điểm shortlist 3 card theo 7 tiêu chí; chọn #1 (30 điểm), ghi lý do loại #2, #3, #4, #5 | Mục 2.4 báo cáo nhóm |
| Kiểm chứng / research | Viết assumption map 6 giả định; soạn bộ câu hỏi survey 10 câu theo The Mom Test; research 3 nguồn (Pro Git, pre-commit, Husky) và tự mở lại từng link | Mục 3.1, 3.3 báo cáo nhóm và `report/assets/cp4-survey-questions.md`. Survey chưa thu được câu trả lời |
| Quy trình nhóm | Vẽ quy trình hiện tại và tương lai (Mermaid), bảng before/after; xác nhận số phút từng bước | Mục 4 báo cáo nhóm |
| Problem Statement | Tự viết v0; nhận 5 điểm phản biện từ Claude Code, đồng ý 4 điểm; viết v1 (thu hẹp actor, giữ 1 metric chính, bỏ giải pháp khỏi Boundary, ghi Impact chưa kiểm chứng); nhận thêm 4 điểm phản biện v1 và sửa cả 4 | Mục 5, 7 báo cáo nhóm |
| Mức can thiệp AI | Đặt bài vào ma trận, so sánh 4 mức, chọn Rule, viết 5 tiêu chí đánh giá cho giải pháp không dùng AI | Mục 6 và tiêu chí đánh giá ở mục 7 báo cáo nhóm |
| Quyết định | Chấm 4 rủi ro (Value Cao, Usability TB, Feasibility Thấp, Viability TB); chọn Not Yet; đặt ngưỡng dừng đến 02/12/2026: ít nhất 5 câu trả lời survey, dưới 3/5 người gặp lỗi thì quay lại Problem Framing | Mục 8 báo cáo nhóm |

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

Mình thấy thiếu nhất là một người cùng trao đổi và phản biện ý tưởng. Khi làm một mình, mình có thể tự quyết định mọi thứ nhanh hơn, nhưng đôi khi không nhận ra những điểm chưa hợp lý trong cách tiếp cận của mình. Nếu có thêm một người đồng hành, mình nghĩ sẽ dễ phát hiện lỗi và có nhiều góc nhìn khác nhau hơn.

**6.2. Nhóm có lúc nào bị "solution-first" (nghĩ giải pháp trước khi hiểu vấn đề) không? Lúc đó nhóm nhận ra và xử lý thế nào?**

Có. Đôi lúc mình muốn bắt tay vào làm hoặc tìm cách triển khai ngay khi vừa đọc yêu cầu mà chưa phân tích kỹ vấn đề. Điều này khiến mình có thể tập trung vào một giải pháp chưa thực sự phù hợp. Sau đó mình nhận ra cần hiểu rõ mục tiêu, yêu cầu và nguyên nhân trước khi lựa chọn cách giải quyết.

Lúc phát hiện hook chưa được cài ở repo P-155, ý đầu tiên của mình là nghĩ đến việc viết script để tự động cài hook, vì mình muốn xử lý vấn đề nhanh và tránh phải cài thủ công nhiều lần. Tuy nhiên, sau đó mình nhận ra cần tìm hiểu nguyên nhân tại sao hook chưa được cài trước khi nghĩ đến giải pháp tự động hóa.

**6.3. Tôi có đổi ý sau khi bị phản biện không? Kể một lần cụ thể.**

Ban đầu mình thường nghĩ rằng chỉ cần giải pháp chạy được và đáp ứng yêu cầu cơ bản là ổn. Nhưng khi nhìn lại dưới góc độ người sử dụng và tính thực tế của giải pháp, mình nhận ra giải pháp chạy được chưa chắc đã là giải pháp tốt. Sau đó, mình chú ý hơn đến tính chính xác, khả năng mở rộng và trải nghiệm người dùng.

Một lần cụ thể là ở Problem Card #3: bottleneck ban đầu mình ghi là "tìm thư mục lab", sau phản biện thì đổi thành "commit mà không kiểm tra đang đứng ở repo nào". Ban đầu mình chưa hoàn toàn đồng ý vì nghĩ việc tìm đúng thư mục là trở ngại trực tiếp khiến hook không hoạt động. Nhưng sau khi suy nghĩ lại, mình thấy vấn đề sâu hơn là quy trình commit chưa có bước kiểm tra repo và hook. Việc tìm thư mục chỉ là khó khăn trước mắt, còn thiếu bước kiểm tra mới là nguyên nhân khiến lỗi dễ lặp lại.

**6.4. Kết quả kiểm chứng (phỏng vấn/survey/research) có làm tôi bất ngờ không? Điều gì?**

Điều làm mình bất ngờ nhất là có những lỗi hoặc vấn đề không xuất hiện ngay khi làm mà chỉ phát hiện khi kiểm tra và thử nghiệm kỹ hơn. Mình cũng nhận ra việc research và đọc kỹ quy định quan trọng hơn mình nghĩ, vì đôi khi một chi tiết nhỏ cũng có thể ảnh hưởng đến toàn bộ hướng triển khai.

Cụ thể, khi research mình đọc được trong Pro Git rằng hook phía client không được copy khi clone repository. Mình khá bất ngờ vì trước đó mình nghĩ khi clone repository thì các thành phần cần thiết, bao gồm cả hook, sẽ được giữ nguyên. Thông tin này giúp mình hiểu rằng đây không hẳn là lỗi do thao tác cá nhân mà còn liên quan đến cơ chế hoạt động của Git. Từ đó mình hiểu tại sao cần có hướng dẫn hoặc script cài hook riêng cho từng người.

**6.5. Điều khó nhất khi viết Problem Statement là gì?**

Phần khó nhất với mình là chuyển những gì mình hiểu thành một giải pháp có cấu trúc rõ ràng. Việc nghĩ ra ý tưởng có thể khá nhanh, nhưng giải thích tại sao chọn giải pháp đó, nó giải quyết vấn đề gì và có những hạn chế nào lại khó hơn. Điều này đòi hỏi mình phải hiểu vấn đề thực sự chứ không chỉ biết cách triển khai.

**6.6. Nếu làm lại, tôi sẽ đổi gì? Tôi sẽ phản biện nhóm mạnh hơn ở điểm nào?**

Nếu được làm lại, mình sẽ dành nhiều thời gian hơn cho bước phân tích yêu cầu và research trước khi bắt đầu làm. Mình cũng sẽ chia nhỏ công việc thành từng bước, kiểm tra kết quả sau mỗi phần thay vì làm liên tục đến cuối mới kiểm tra. Quan trọng nhất, mình sẽ chủ động đặt câu hỏi và phản biện chính giải pháp của mình để tránh đi quá xa theo một hướng chưa phù hợp.

Nếu làm lại, mình sẽ tự scan khoảng 10 ý tưởng hoặc nguyên nhân có thể xảy ra trước khi hỏi AI. Sau đó mình sẽ gửi survey hoặc tìm người phản biện để kiểm chứng các giả định. Mình nghĩ cách này giúp bản thân chủ động suy nghĩ, tránh phụ thuộc quá sớm vào AI và có cơ sở tốt hơn để lựa chọn giải pháp.

**6.7. Hiểu bài:** giải thích bằng 5–8 câu, không nhìn tài liệu, chuỗi *problem → quy trình → metric → boundary → mức can thiệp AI → quyết định* của bài nhóm mình.

1. **Problem:** Học viên clone repository có tích hợp Git hook nhưng chưa chạy setup gặp tình trạng hook không được cài, khiến AI log không được gửi lên server mà bản thân không biết.
2. **Quy trình:** Bottleneck nằm ở bước cài đặt Git hook sau khi clone repository. Đây là bước thủ công, dễ bị bỏ qua và không có cơ chế cảnh báo khi thiếu hook.
3. **Metric:** Đo thời gian phát hiện lỗi hook chưa được cài, baseline là 5 ngày (25/11–30/11/2026), target là phát hiện ngay trong lần `git push` đầu tiên.
4. **Boundary:** Công cụ không được in API key ra terminal, gửi key cho bên thứ ba hoặc commit key lên repository. Con người phải tự tạo, bảo mật API key, kiểm tra cấu hình và xác nhận log gửi thành công qua dòng `[ai-log] Submitted N entries`.
5. **Mức can thiệp:** Chọn Rule-based automation vì vấn đề có điều kiện kiểm tra rõ ràng như hook đã cài hay chưa, API key có tồn tại hay không. Không chọn mức thấp hơn vì chỉ hướng dẫn thủ công không đảm bảo người dùng thực hiện; không chọn AI Agent vì không cần AI tự đưa ra quyết định phức tạp, dễ tăng chi phí và rủi ro bảo mật.
6. **Quyết định:** Not Yet – chưa đủ bằng chứng để quyết định triển khai chính thức. Vấn đề hiện mới được xác nhận với 1 người (bản thân người thực hiện dự án), survey hiện có 0 câu trả lời. Ngưỡng dừng: đến 02/12/2026, 23:59 cần ít nhất 5 câu trả lời survey, ngưỡng xác nhận vấn đề là ít nhất 3/5 người gặp lỗi; nếu có dưới 3 người gặp lỗi, quay lại bước Problem Framing để xem xét lại vấn đề và đối tượng người dùng.

---

## 7. Tài liệu tham khảo

-
