# Báo cáo nhóm — Day 02 Discovery & Problem Framing

> Bản chung của nhóm, viết trên repo do nhóm trưởng fork. Không copy file này sang repo cá nhân.
> Template chi tiết và prompt mẫu: [docs/01-worksheet.md](../../docs/01-worksheet.md). Bài mẫu: [docs/02-deliverable-example.md](../../docs/02-deliverable-example.md).

## 1. Thông tin nhóm

- Tên nhóm: Undefeated
- Thành viên: xem `TEAM.md`
- Candidate problem được chọn (1 câu): Học viên làm repo dự án có hook ghi log không biết log đã được gửi lên server chấm hay chưa, vì bước cài hook bị bỏ qua mà không có cảnh báo
- Quyết định cuối: **Not Yet** (xem mục 8)

---

## 2. Hội tụ nhóm (CP3)

Nhóm Undefeated có 1 thành viên (làm cá nhân), 5 candidate từ CP1, trong đó 3 candidate đã viết thành Problem Card ở CP2.

### 2.1. Pitch

| # | Người đưa ra | Candidate (Job Story ngắn) | Actor | Bottleneck | Câu hỏi phản biện nhận được (ai hỏi) |
|---:|---|---|---|---|---|
| 1 | Đỗ Quang Vinh | Khi bắt đầu repo dự án có yêu cầu nộp log, muốn biết chắc log đã gửi lên server chấm | Học viên AI20K làm repo có hook ghi log | Bước cài hook `pre-push` bị bỏ qua mà không có cảnh báo; trễ 5 ngày mới phát hiện | *Tự phản biện* (làm cá nhân, ở nhà; câu hỏi lấy từ bộ câu hỏi gợi ý trong worksheet CP3): "Ai ngoài bạn gặp vấn đề này? Bạn có bằng chứng không?" |
| 2 | Đỗ Quang Vinh | Khi nộp lab, muốn chắc tên repo và tên file đúng quy định | Học viên AI20K nộp lab qua GitHub | Đối chiếu tên bằng mắt, sót lỗi hoa/thường và tên nhóm; sai 2 lần ở Day 02 | *Tự phản biện* (câu hỏi từ worksheet CP3): "Nếu không có AI, cách đơn giản nhất để giảm một nửa thời gian là gì?" |
| 3 | Đỗ Quang Vinh | Khi có nhiều lab cùng lúc, muốn mở đúng repo của lab đang làm | Tôi | Commit mà không kiểm tra đang đứng ở repo nào; đã commit nhầm 1–2 lần | *Tự phản biện* (câu hỏi từ worksheet CP3): "Lần gần nhất chuyện này xảy ra là khi nào? Mất bao lâu?" |
| 4 | Đỗ Quang Vinh | Khi nhận đề lab mới, muốn nắm phải làm và nộp gì (CP1 dòng 3, không làm card) | Học viên AI20K | Đọc 6 file hướng dẫn, dưới 15 phút mỗi lab | — (không pitch) |
| 5 | Đỗ Quang Vinh | Khi tạo API key mới, muốn lưu đúng `.env` của đúng repo (CP1 dòng 4, không làm card) | Học viên AI20K | Key chỉ hiện 1 lần, phải dán tay vào `.env` | — (không pitch) |

Ghi chú: nhóm chỉ có 1 người và tôi làm bổ sung ở nhà, nên không có người khác nghe pitch. Theo RULES.md (CP3: "Tự trình bày và tự đặt câu hỏi phản biện"), tôi tự đặt cho mỗi card một câu hỏi lấy từ danh sách câu hỏi gợi ý trong worksheet, không dùng AI. Câu hỏi ở card #1 chưa trả lời được bằng bằng chứng của người khác, nên tôi đưa nó thành giả định cần kiểm chứng ở CP4.

### 2.2. Cluster

| Cluster | Các candidate | Pattern chung |
|---|---|---|
| A — Đúng quy định nộp bài | #2 (tên repo/file), #4 (đọc 6 file hướng dẫn) | Quy định nộp bài nằm rải rác trong nhiều file, học viên tự đối chiếu bằng mắt |
| B — Setup repo bị bỏ sót | #1 (hook gửi log), #5 (API key trong `.env`) | Bước setup thủ công làm một lần; bỏ sót thì không có cảnh báo, chỉ lộ ra khi đã muộn |
| C — Làm việc nhầm repo | #3 (commit nhầm repo) | Nhiều thư mục lab lồng nhau, dễ đứng sai chỗ |

### 2.3. Opportunity Solution Tree rút gọn

Gốc là **1 outcome**. Nhánh là **opportunity** (nhu cầu, pain), không phải tính năng hay công cụ.

```text
OUTCOME: Không mất điểm lab vì lỗi thủ tục (lỗi không nằm ở nội dung bài)
         — đo bằng số lỗi thủ tục bị phát hiện mỗi lab
├── Opportunity A: Không chắc bài nộp đã đúng tên và cấu trúc quy định trước deadline
├── Opportunity B: Bước setup bị bỏ sót mà không ai biết cho đến khi quá muộn
└── Opportunity C: Dễ làm việc và commit nhầm repo khi có nhiều lab cùng lúc
```

Những ý đã gạch bỏ vì là solution đội lốt opportunity:

- ~~"Thiếu script regex kiểm tên repo"~~: đây là cách giải cho opportunity A.
- ~~"Cần GitHub Action kiểm tra bài nộp"~~: solution, gắn với tên công cụ.
- ~~"Cần chatbot hỏi đáp quy định lab"~~: solution, và nhảy sang AI trước khi hiểu pain.
- ~~"Hook phải tự cài khi clone"~~: solution cho opportunity B.

### 2.4. Chấm điểm shortlist (1–5)

| Candidate | Actor rõ | Quy trình rõ | Pain có bằng chứng | Impact đo được | Vừa sức lab | So sánh được No AI/Rule/Workflow/Agent | Nhóm hiểu domain | Tổng |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| #1 Log không được gửi lên server chấm | 4 | 5 | 3 | 4 | 5 | 4 | 5 | **30** |
| #2 Đặt sai tên repo/file | 4 | 4 | 3 | 5 | 5 | 3 | 5 | **29** |
| #3 Commit nhầm repo | 3 | 4 | 2 | 3 | 5 | 3 | 5 | **25** |

Lý do một số điểm:

- **Pain có bằng chứng = 3 (card #1, #2):** có bằng chứng thật nhưng mới từ một người (tôi). Card #3 được 2 vì chỉ xảy ra 1–2 lần và chưa có dấu vết cụ thể.
- **Impact đo được = 5 (card #2):** hậu quả ghi thẳng trong rubric (trừ 5 điểm). Card #1 được 4 vì mất điểm phần log là có thật nhưng chưa biết chính xác bao nhiêu điểm.
- **So sánh được các mức = 3 (card #2, #3):** một regex hoặc việc sắp xếp lại thư mục gần như giải quyết hết, nên không có nhiều để so sánh giữa các mức. Card #1 được 4 vì có thể so sánh rõ giữa checklist, rule cảnh báo và kiểm tra tự động.

**Candidate được chọn:** #1. Khi bắt đầu làm trong repo dự án có yêu cầu nộp log quá trình làm việc, học viên muốn biết chắc log đã được ghi và gửi lên server chấm, để không mất điểm phần log mà không hề hay biết.

**Vì sao chọn:**

- Lỗi xảy ra âm thầm: 5 ngày (25/11–30/11/2026) không có log nào được gửi, không có thông báo lỗi nào. Đây là bottleneck cụ thể ở một bước (cài hook), không phải cảm giác chung chung.
- Candidate này đại diện cho cả cluster B (cùng pattern với #5 lưu API key), nên giải được một pattern chứ không chỉ một sự cố.
- Còn chỗ chưa chắc (người khác có gặp không) để kiểm chứng ở CP4. Đây là điều cần có để Define có ý nghĩa.

**Vì sao loại các candidate còn lại:**

- **#2 Đặt sai tên repo/file:** điểm gần bằng #1, nhưng cách giải gần như hiển nhiên (một regex hoặc đọc kỹ mẫu tên) nên ít điều để khám phá. Lỗi cũng tự lộ ra khi tôi đối chiếu, khác với #1 là lỗi âm thầm.
- **#3 Commit nhầm repo:** bằng chứng yếu nhất (1–2 lần), chỉ ảnh hưởng đến tôi, và nguyên nhân là cách tôi tự sắp xếp thư mục. Sắp xếp lại thư mục là giải xong, không cần đi qua Problem Statement.
- **#4, #5:** không làm Problem Card ở CP2; #5 đã được gộp vào cluster B cùng với #1.

**Xử lý bất đồng (nếu có):** Không có. Nhóm 1 người nên không có bất đồng giữa các thành viên.

---

## 3. Kiểm chứng + research giải pháp đã có (CP4)

### 3.1. Assumption Map

| # | Giả định | Loại (Value / Usability / Feasibility / Viability) | Quan trọng (1–5) | Đã có bằng chứng (1–5) | Kiểm chứng trước? |
|---:|---|---|---:|---:|---|
| 1 | Học viên khác cũng bỏ sót bước cài hook, hoặc không biết log của mình đã được gửi lên server chấm hay chưa | Value | 5 | 1 | **Có, kiểm chứng đầu tiên.** Nếu sai (mọi người đều thấy dòng `Submitted` ngay lần push đầu), problem chỉ còn là sơ suất cá nhân của tôi |
| 2 | Không có log trên server chấm thì học viên thật sự bị mất điểm | Value | 5 | 3 | Có. README của P-155 ghi cài hook là "bắt buộc với học viên AI20K" và AI logs là deliverable #4 của Demo Day, nhưng chưa rõ bị trừ bao nhiêu điểm. Hỏi coach |
| 3 | Thiếu hook và key còn là placeholder đều kiểm tra được hoàn toàn bằng rule, không cần AI | Feasibility | 4 | 4 | Không. Đã thấy trong P-155: hook là file `.git/hooks/pre-push`, `.env.example` có placeholder cố định `<get-your-api-key-from-dashboard-phoenix>`, `submit_log.py` in dòng kết quả rõ ràng |
| 4 | Học viên sẽ đọc kết quả OK/FAIL và sửa ngay, thay vì bỏ qua | Usability | 4 | 1 | Để sau. Chỉ kiểm chứng được khi có bản thử. Survey Q8 cho biết hiện họ có tự kiểm tra gì không |
| 5 | Dòng `[ai-log] Submitted N entries` đủ nổi bật để học viên nhận ra giữa output dài của `git push` | Usability | 3 | 2 | Để sau. Survey Q4 cho biết có bao nhiêu người đang kiểm tra bằng dòng này |
| 6 | Repo template của khóa học cho phép thêm bước kiểm tra vào script setup có sẵn | Viability | 3 | 2 | Để sau. P-155 đã có sẵn `scripts/setup.sh` và `scripts/setup_hooks.ps1`, nhưng chưa biết ban tổ chức có nhận thay đổi không |

Chấm điểm: **Quan trọng** = nếu giả định sai thì bài có sụp không (5 = sụp hoàn toàn). **Đã có bằng chứng** = bằng chứng hiện có mạnh đến đâu (1 = chỉ là tôi đoán, 5 = đã thấy rõ).

```text
              Bằng chứng THẤP            Bằng chứng CAO
Quan trọng   ┌─────────────────────────┬──────────────────────┐
  CAO        │ #1 người khác cũng gặp   │ #3 kiểm tra bằng rule │
             │ #4 đọc kết quả OK/FAIL   │ #2 mất log = mất điểm │
             │  ← KIỂM CHỨNG TRƯỚC      │   (một phần)          │
             ├─────────────────────────┼──────────────────────┤
  THẤP       │ #5 dòng Submitted rõ     │                      │
             │ #6 template cho phép sửa │                      │
             └─────────────────────────┴──────────────────────┘
```

Giả định nhóm kiểm chứng trong buổi này: **#1.** Cách kiểm chứng là micro survey 10 câu theo The Mom Test (`report/assets/cp4-survey-questions.md`); Q3, Q5, Q6 đo trực tiếp giả định này. Giả định #2 sẽ được hỏi thêm với coach.

### 3.2. Kiểm chứng

Cách đã dùng: **Log của chính tôi** (repo P-155). Bộ câu hỏi survey đã soạn (`report/assets/cp4-survey-questions.md`) nhưng **chưa thu được câu trả lời nào**: tôi làm bài bổ sung tại nhà, không gặp được bạn học hay coach trong buổi. Không có buổi phỏng vấn nào.

> Mục này **không có dữ liệu từ người khác**. Mọi tín hiệu dưới đây đến từ trải nghiệm của một người (tôi), nên giả định #1 vẫn **chưa được kiểm chứng**.

Interview snapshot: **không có** (chưa phỏng vấn ai).

Tổng hợp:

| Nguồn | Số người / số mẫu | Tín hiệu xác nhận | Tín hiệu phản bác |
|---|---:|---|---|
| Log của tôi trên repo P-155 (25/11–30/11/2026) | 1 người, 1 repo | 5 ngày push mà không có log nào được gửi, không có thông báo lỗi; chỉ phát hiện khi tự mở `.ai-log` và đọc `scripts/submit_log.py` | README của P-155 **có ghi** bước cài hook là bắt buộc. Lỗi có thể chỉ do tôi đọc lướt, không phải do quy trình |
| Survey CP4 (Google Form) | 0 câu trả lời | — | — |
| Research (mục 3.3) | 3 nguồn tài liệu | Pro Git xác nhận client-side hook không được copy khi clone; pre-commit và Husky tồn tại để xử lý đúng việc cài hook sau clone, cho thấy đây là vấn đề chung của Git | Research chỉ cho thấy vấn đề kỹ thuật có thật, **không** cho biết học viên AI20K có gặp hay không |

**Nhóm đã sửa problem thế nào sau kiểm chứng:** Vì chưa có dữ liệu từ người khác và có một tín hiệu phản bác (README đã ghi rõ bước này), tôi không mở rộng problem mà thu hẹp lại:

- Actor ở Problem Statement v1 đổi từ "học viên AI20K" thành "học viên clone repository có tích hợp Git hook nhưng chưa thực hiện setup" (mục 7).
- Impact ở v1 ghi rõ "chưa kiểm chứng với người dùng khác".
- Quyết định là **Not Yet**, kèm ngưỡng dừng: cần ít nhất 5 câu trả lời survey trước 02/12/2026, 23:59 (mục 8).

### 3.3. Research giải pháp đã có

| Công cụ / case / pattern | Link | Giải bước nào trong quy trình? | Điểm mạnh | Khoảng trống / rủi ro | Bài học cho nhóm |
|---|---|---|---|---|---|
| Git: hook phía client không đi theo khi clone (tài liệu Pro Git 8.3 và tài liệu `githooks`) | https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks · https://git-scm.com/docs/githooks | Không giải bước nào. Giải thích **vì sao bước 3 (cài hook) là bottleneck**: Pro Git ghi rõ "client-side hooks are **not** copied when you clone a repository" | Nguồn chính thức. Cho biết có `core.hooksPath` để đổi thư mục hook sang một thư mục nằm trong repo | Đổi `core.hooksPath` cũng là một lệnh `git config` mà mỗi người phải tự chạy sau khi clone | Bottleneck không phải lỗi riêng của tôi mà do cách git thiết kế: mọi repo dựa vào hook phía client đều cần một bước cài thủ công sau khi clone |
| pre-commit (framework quản lý git hook) | https://pre-commit.com/ | Bước 3 (cài hook) bằng lệnh `pre-commit install`. Có thêm cách tự động: `git config --global init.templateDir` + `pre-commit init-templatedir`, khi đó repo nào clone về cũng có sẵn hook | Trang chủ ghi rõ: mỗi lần clone, chạy `pre-commit install` "should always be the first thing you do". Lệnh in ra dòng xác nhận hook đã được cài | Vẫn phải nhớ chạy một lệnh sau mỗi lần clone (đúng lỗi tôi gặp). Cách tự động cần cấu hình toàn máy một lần trước đó | Ngay cả công cụ phổ biến cũng không loại bỏ được bước thủ công. Cách giảm rủi ro thực tế là **in xác nhận rõ ràng** khi cài xong, tức là thêm tín hiệu ở bước 4–5 |
| Husky (công cụ git hook cho dự án JavaScript) | https://typicode.github.io/husky/get-started.html | Bước 3 (cài hook): `npx husky init` tạo script trong thư mục `.husky/` và cập nhật script `prepare` trong `package.json`, gắn việc cài hook vào bước cài dependency | Gắn cài hook vào một bước dev vốn đã phải làm (cài package), nên khó quên hơn. Có thể tắt bằng `HUSKY=0` | Chỉ dùng cho dự án có Node/npm. Repo P-155 là Python, không dùng được trực tiếp. Có thể bị tắt (`HUSKY=0`) mà người dùng không biết | Pattern đáng học: **gắn bước cài hook vào một bước setup bắt buộc khác** (với P-155 là chạy script setup hoặc cài môi trường Python), thay vì để thành một bước riêng dễ bỏ qua |

Ghi chú: các link trên được Claude Code mở và trích dẫn ngày 30/11/2026. Tôi đã tự mở lại từng link để kiểm tra.

**Kết luận từ research:** chưa có công cụ nào loại bỏ hoàn toàn bước cài hook thủ công sau khi clone. Các công cụ phổ biến xử lý theo 2 cách: gắn việc cài hook vào một bước setup bắt buộc (Husky), hoặc in xác nhận rõ ràng khi cài xong (pre-commit). Cả hai cách đều ở mức **Rule**, không cần AI. Điều này củng cố cảm nhận "Rule" ở CP2.

---

## 4. Quy trình trước/sau (CP5)

> Quy trình hiện tại dựa trên trải nghiệm thật của tôi với repo P-155 (25/11–30/11/2026). CP4 (survey) chưa có kết quả; nếu survey cho thấy người khác làm khác, tôi sẽ cập nhật quy trình này.

### 4.1. Quy trình hiện tại

Sơ đồ (ASCII, Mermaid hoặc link ảnh trong `report/assets/`):

```mermaid
flowchart LR
  A["1. Tạo API key trên Phoenix<br/>3 phút"] --> B["2. Dán key vào .env<br/>2 phút"]
  B --> C["3. Cài hook pre-push theo README<br/>0 phút: bị bỏ qua<br/>⚠ BOTTLENECK"]
  C --> D["4. Làm việc + git push hằng ngày<br/>log không được gửi, không báo lỗi"]
  D --> E["5. Tự kiểm tra .ai-log, đọc script<br/>10 phút, sau 5 ngày"]
  style C fill:#fde2e2,stroke:#c0392b
```

| Bước | Actor | Input | Output | Thời gian / tần suất | Ghi chú |
|---:|---|---|---|---|---|
| 1 | Học viên | Trang API keys trên Phoenix | API key (chỉ hiện 1 lần) | 3 phút, 1 lần/repo | Mất key thì phải thu hồi và tạo lại |
| 2 | Học viên | API key | `.env` có `AI_LOG_API_KEY` | 2 phút, 1 lần/repo | `.env` nằm trong `.gitignore`, không commit |
| 3 | Học viên (theo README) | Hướng dẫn trong README | Hook `pre-push` trong `.git/hooks/` | 0 phút: bước bị bỏ qua | **Bottleneck.** Không có gì nhắc hay cảnh báo khi thiếu hook |
| 4 | Học viên + công cụ AI + git | Prompt, code | Commit và push; `.ai-log` không được gửi | Hằng ngày, 5 ngày liền | Lỗi âm thầm: `git push` vẫn thành công |
| 5 | Học viên | Thư mục `.ai-log`, `scripts/submit_log.py` | Tìm ra nguyên nhân, cài hook | 10 phút, sau 5 ngày | Chỉ phát hiện vì tự chủ động kiểm tra |

**Bottleneck chính:** Bước 3. Cài hook là bước thủ công, chạy một lần, và không có tín hiệu nào báo khi bị bỏ qua. Vì vậy lỗi chỉ lộ ra ở bước 5, sau 5 ngày không có log nào được gửi lên server chấm.

### 4.2. Quy trình tương lai

Ghi rõ bước nào **Rule**, bước nào **AI**, bước nào **con người**, **boundary** ở đâu, **phương án quay về** khi AI sai.

```mermaid
flowchart LR
  A["1. Chạy script setup<br/>tự cài hook + tạo .ai-log<br/>1 phút · RULE"] --> B["2. Tạo key + dán vào .env<br/>5 phút · CON NGƯỜI"]
  B --> C["3. Script kiểm tra setup<br/>hook có chưa, key có phải placeholder không<br/>1 phút · RULE"]
  C --> D{"4. Học viên đọc kết quả<br/>OK / FAIL<br/>1 phút · CON NGƯỜI"}
  D -- FAIL --> B
  D -- OK --> E["5. Làm việc + git push<br/>hook in 'Submitted N entries'<br/>· RULE"]
  E --> F["6. Xác nhận dòng Submitted<br/>ở lần push đầu<br/>1 phút · CON NGƯỜI"]
```

```text
TƯƠNG LAI — khoảng 9 phút, biết ngay ở lần push đầu tiên

[1 Script setup tự cài hook: 1']           ← RULE
→ [2 Tạo key + dán .env: 5']               ← CON NGƯỜI
→ [3 Script kiểm tra setup: 1']            ← RULE
→ [4 Đọc kết quả OK/FAIL: 1']              ← CON NGƯỜI (FAIL thì quay lại bước 2)
→ [5 Làm việc + git push]                  ← RULE (hook in "Submitted N entries")
→ [6 Xác nhận dòng Submitted lần đầu: 1']  ← CON NGƯỜI

Không có bước nào dùng AI: thiếu hook hay key sai đều kiểm tra được bằng rule.

Boundary:
- Script KHÔNG được tự tạo key hay tự ghi key vào .env. Key do học viên tự lấy và tự dán.
- Script KHÔNG được in giá trị key ra terminal, và KHÔNG được commit .env.
- Script chỉ báo OK/FAIL. Học viên là người xác nhận ở bước 4 và bước 6.

Phương án quay về: script kiểm tra lỗi hoặc không chạy được
→ quay về checklist thủ công: kiểm tra .git/hooks/pre-push có tồn tại,
  chạy tay "python scripts/submit_log.py" và đọc dòng kết quả.
```

### 4.3. Before / after

| Chỉ số | Trước | Sau (kỳ vọng) | Ghi chú |
|---|---:|---:|---|
| Số bước | 5 | 6 | Thêm 2 bước kiểm tra (3, 6), nhưng bỏ bước tự dò lỗi (bước 5 cũ) |
| Tổng thời gian | ~15 phút + trễ 5 ngày mới biết | ~9 phút, biết ngay lần push đầu | Thời gian "sau" là ước lượng, cần đo lại khi dùng thật |
| Số bước thủ công | 5 | 3 (bước 2, 4, 6) | Cài hook và kiểm tra setup chuyển sang rule |
| Bottleneck chính | Cài hook thủ công, bỏ qua không có cảnh báo | Tạo key trên Phoenix (vẫn thủ công, nhưng có kiểm tra ngay sau) | |
| Rủi ro mới phát sinh | — | Script báo OK sai; script vô tình in lộ key; học viên quen bấm qua mà không đọc kết quả OK/FAIL | Giảm bằng boundary ở 4.2 và bước xác nhận 6 |

---

## 5. Problem Statement v0 (CP5)

| Trường | Nội dung |
|---|---|
| **Actor** | Học viên AI20K sử dụng repository dự án có tích hợp Git hook `pre-push` để tự động gửi AI log lên server chấm bài. |
| **Quy trình** | Học viên tạo API key trên Phoenix → lưu API key vào file `.env` → cài hook `pre-push` theo hướng dẫn README → làm việc, commit và push code hằng ngày → hook gửi log lên server → học viên kiểm tra kết quả gửi log. |
| **Bottleneck** | Bước cài đặt Git hook `pre-push` sau khi clone repository. Đây là thao tác thủ công, dễ bị bỏ qua và không có cảnh báo khi chưa cài. Vì vậy, dù `git push` vẫn thành công, AI log không được gửi lên server. |
| **Impact** | Học viên có thể mất dữ liệu log phục vụ chấm điểm, không biết mình đang gặp lỗi và chỉ phát hiện sau nhiều ngày. Trong trường hợp thực tế của dự án, lỗi kéo dài 5 ngày (25/11–30/11/2026), khiến log không được gửi lên server. Ngoài ra, học viên mất thời gian kiểm tra thủ công và tìm nguyên nhân. |
| **Success Metric** (baseline → target, cách đo) | Thời gian phát hiện lỗi: từ 5 ngày xuống còn ngay lần push đầu tiên. Thời gian xử lý quy trình: từ khoảng 15 phút xuống khoảng 9 phút. Tỷ lệ phát hiện thiếu hook: mục tiêu 100% trong các test case. Cách đo: ghi nhận thời điểm setup, thời điểm phát hiện lỗi, tổng thời gian xử lý và chạy thử script với các trường hợp có/không có hook, API key hợp lệ/không hợp lệ. |
| **Boundary** (AI không được làm gì; khi nào cần con người kiểm tra — HITL) | Không sử dụng AI để tự tạo hoặc tự ghi API key vào `.env`; không được hiển thị API key trên terminal hoặc commit file `.env`. Script chỉ được kiểm tra điều kiện và trả về OK/FAIL, không tự ý thay đổi thông tin nhạy cảm. Con người phải tự tạo và nhập API key, kiểm tra kết quả OK/FAIL sau setup và xác nhận dòng `Submitted N entries` sau lần push đầu tiên. Nếu kiểm tra thất bại, học viên phải kiểm tra thủ công và xử lý trước khi tiếp tục. |

Các số liệu baseline và target trên lấy theo quy trình trước/sau được ghi trong báo cáo nhóm (mục 4.3). Target là kỳ vọng thiết kế, chưa phải kết quả pilot đã được xác nhận.

Phản biện nhận được (từ AI hoặc nhóm khác) và nhóm có đồng ý không:

**Tự phản biện:**

Ban đầu, mình cho rằng vấn đề chính chỉ là học viên quên cài Git hook sau khi clone repository. Tuy nhiên, qua quá trình research và tự phản biện, mình nhận ra nguyên nhân sâu hơn là quy trình setup không có cơ chế kiểm tra và cảnh báo khi hook chưa được cài.

Một thông tin quan trọng từ tài liệu Pro Git là client-side hooks không được tự động copy khi clone repository. Điều này giúp mình hiểu rằng đây không đơn thuần là lỗi thao tác cá nhân mà còn là đặc điểm trong cách Git hoạt động.

Mình đồng ý với phản biện này. Vì vậy, thay vì chỉ bổ sung hướng dẫn trong README, mình chọn giải pháp Rule: tự động cài hook bằng script setup, kiểm tra hook và API key, sau đó hiển thị OK/FAIL để học viên biết trạng thái hệ thống.

Mình không chọn AI Agent vì các điều kiện cần kiểm tra đều có thể xác định bằng những quy tắc đúng/sai rõ ràng. Sử dụng AI trong trường hợp này sẽ làm tăng độ phức tạp, chi phí và rủi ro bảo mật mà không mang lại lợi ích tương xứng.

Do dự án được thực hiện một mình nên chưa có phản biện trực tiếp từ thành viên khác. Đây là kết quả tự phản biện kết hợp với research tài liệu kỹ thuật.

**Phản biện từ Claude Code** (prompt phản biện Problem Statement trong worksheet: chỉ ra lỗ hổng, không viết lại):

| # | Lỗ hổng | Đồng ý? | Sửa ở v1 |
|---:|---|---|---|
| 1 | Success Metric có 3 chỉ số. "Tỷ lệ phát hiện thiếu hook 100% trong test case" đo **giải pháp** (script), không đo **problem**. Chỉ số "15 → 9 phút" là ước lượng, không phải pain chính | Đồng ý | Giữ 1 metric chính: thời gian phát hiện lỗi hook |
| 2 | Boundary nhắc tới "script" và OK/FAIL, tức là giải pháp đã lọt vào Problem Statement v0 (worksheet: "Problem Statement không chứa giải pháp") | Đồng ý | Boundary chỉ còn phân chia con người / công cụ / HITL |
| 3 | Impact "có thể mất dữ liệu log phục vụ chấm điểm" chưa được kiểm chứng (giả định #2 trong assumption map) | Đồng ý | Thêm ghi chú "chưa kiểm chứng với người dùng khác" |
| 4 | Actor ghi là "học viên AI20K" nói chung, nhưng bằng chứng hiện chỉ đến từ 1 người (giả định #1 chưa kiểm chứng) | Đồng ý | Thu hẹp actor thành học viên clone repo nhưng chưa setup |
| 5 | Phần tự phản biện ở trên đã nói tới việc chọn Rule và không chọn Agent. Đây là nội dung của CP6 (mục 6), không phải phản biện Problem Statement v0 | Đồng ý | Phần chọn mức can thiệp chuyển sang mục 6; v1 không bàn lại |

---

## 6. Mức can thiệp AI (CP6)

### 6.1. Ma trận độ mơ hồ × độ phức tạp

Bài của nhóm nằm ở ô: **Độ mơ hồ thấp × Độ phức tạp thấp**. Đây là ô mà Rule hoặc Workflow đơn giản thường là đủ.

Vì sao:

- **Độ mơ hồ thấp:** mọi câu hỏi cần trả lời đều có đúng/sai rõ ràng. File `.git/hooks/pre-push` có tồn tại hay không. `AI_LOG_API_KEY` trong `.env` có còn là placeholder `<get-your-api-key-from-dashboard-phoenix>` hay không. Lần push có in dòng `[ai-log] Submitted N entries` hay không. Không có đầu ra nào kiểu "nhiều cách viết đều chấp nhận được".
- **Độ phức tạp thấp:** chỉ 2–3 kiểm tra độc lập, đọc từ một nguồn duy nhất là repo trên máy. Bước sau không phụ thuộc vào kết quả suy luận của bước trước.

### 6.2. So sánh 4 mức

| Mức | Phương án cho bài của nhóm | Đủ khi nào | Rủi ro | Chọn? |
|---|---|---|---|---|
| **No AI** (sửa quy trình) | Viết checklist "sau khi clone: cài hook, dán key, push thử, tìm dòng Submitted"; nhắc trong README | Học viên luôn đọc và làm đủ checklist | **Đã thất bại trong thực tế:** README của P-155 đã ghi cài hook là "bắt buộc… chạy một lần" mà tôi vẫn bỏ qua suốt 5 ngày. Research (pre-commit) cũng cho thấy hướng dẫn "hãy chạy lệnh này sau khi clone" vẫn để lại bước dễ quên | Không (giữ làm phương án quay về) |
| **Rule** | Script setup tự cài hook; script kiểm tra in OK/FAIL cho 2 điều kiện (có hook, key không phải placeholder); hook in rõ dòng `Submitted N entries` | Mọi lỗi cần phát hiện đều mô tả được bằng điều kiện cố định (if/else) | Script báo OK sai; script vô tình in lộ key; học viên bỏ qua dòng FAIL | **Có** |
| **Workflow** | Thêm một bước AI đọc output `git push` hoặc file log rồi giải thích lỗi bằng lời | Lỗi đa dạng, không liệt kê trước được | Thêm chi phí API và độ trễ cho mỗi lần push; AI có thể giải thích sai một lỗi mà rule đã phát hiện chính xác; phải gửi log ra ngoài | Không |
| **Agent** | AI tự dò repo, tự cài hook, tự sửa `.env`, tự push thử | Các bước không định trước được và cần tự quyết bước tiếp theo | Agent tự sửa `.env` hoặc tự xử lý key vi phạm boundary (key do học viên tự quản lý). Rủi ro lộ key và commit nhầm `.env` | Không |

**Mức chọn:** Rule

**Vì sao không chọn mức đơn giản hơn:** No AI (checklist, hướng dẫn trong README) chính là cách đang dùng và đã thất bại: README của P-155 ghi rõ bước cài hook là bắt buộc, nhưng bước này vẫn bị bỏ qua 5 ngày mà không có tín hiệu nào. Vấn đề không phải thiếu hướng dẫn, mà là **thiếu cảnh báo khi bỏ sót**. Muốn có cảnh báo tự động thì cần ít nhất một rule chạy được.

**Vì sao không chọn mức cao hơn:** mọi điều cần kiểm tra đều có đúng/sai rõ ràng (6.1), nên rule phát hiện được 100% các trường hợp tôi đã gặp. Thêm AI không làm tăng khả năng phát hiện mà chỉ thêm chi phí, độ trễ, và một kiểu sai mới (AI giải thích sai).

### 6.3. AI Canvas rút gọn

**Không áp dụng** vì nhóm chọn Rule (theo hướng dẫn worksheet CP6, mục "Nếu nhóm chọn No AI hoặc Rule").

Vì sao bài toán không cần AI dự đoán hay tạo nội dung:

- Có đúng/sai rõ ràng: hook có hoặc không, key là placeholder hoặc không, dòng `Submitted` xuất hiện hoặc không.
- Rule xử lý được toàn bộ các trường hợp đã gặp. Không có phần nào cần đọc hiểu ngôn ngữ, tóm tắt hay phán đoán.
- Đầu vào nhạy cảm (API key trong `.env`) không nên đưa cho một mô hình AI đọc.

### 6.4. Hai câu hỏi của Google PAIR

**Không áp dụng** vì nhóm chọn Rule. Tuy vậy, câu hỏi "sai kiểu nào tệ hơn" vẫn hữu ích cho thiết kế rule: **bỏ sót** (báo OK khi log thật ra không được gửi) tệ hơn **báo nhầm** (báo FAIL khi thật ra ổn). Bỏ sót lặp lại đúng lỗi âm thầm 5 ngày, còn báo nhầm chỉ khiến học viên mất 1–2 phút kiểm tra lại. Vì vậy rule nên nghiêng về báo FAIL khi không chắc.

---

## 7. Problem Statement v1 + tiêu chí đánh giá (CP6)

| Trường | Nội dung |
|---|---|
| **Actor** | Học viên clone repository có tích hợp Git hook nhưng chưa thực hiện setup. |
| **Quy trình** | Học viên tạo API key trên Phoenix → lưu API key vào file `.env` → cài hook `pre-push` theo hướng dẫn README → làm việc, commit và push code hằng ngày → hook gửi log lên server → học viên kiểm tra kết quả gửi log. |
| **Bottleneck** | Bước cài đặt Git hook `pre-push` sau khi clone repository. Đây là thao tác thủ công, dễ bị bỏ qua và không có cảnh báo khi chưa cài. Vì vậy, dù `git push` vẫn thành công, AI log không được gửi lên server. |
| **Impact** | Vấn đề có thể khiến log không được gửi lên server trong nhiều ngày, làm người dùng mất thời gian tìm lỗi và ảnh hưởng đến quá trình chấm điểm. Tuy nhiên, đây mới là tác động ghi nhận từ trải nghiệm cá nhân, **chưa kiểm chứng với người dùng khác**. |
| **Success Metric** (baseline → target, cách đo) | **Thời gian phát hiện lỗi hook chưa được cài đặt.** Baseline: 5 ngày (25/11–30/11/2026) mới phát hiện lỗi. Target: phát hiện ngay trong lần `git push` đầu tiên sau khi clone và setup repository. Cách đo: ghi nhận thời điểm clone repo, thời điểm phát hiện hook chưa được cài và thời gian từ lúc phát sinh đến lúc phát hiện. |
| **Boundary** | **Con người:** tự tạo API key, bảo mật thông tin cá nhân, kiểm tra cấu hình và xác nhận log đã được gửi thành công. **Công cụ:** không được in API key ra terminal, gửi key đến bên thứ ba hoặc commit key lên repository; chỉ sử dụng key đúng mục đích xác thực; không được tự động commit thông tin nhạy cảm; không được tự ý thay đổi dữ liệu hoặc cấu hình quan trọng khi chưa có sự đồng ý của người dùng. **HITL:** khi có lỗi liên quan đến API key, quyền truy cập hoặc gửi log thất bại, con người cần kiểm tra và quyết định cách xử lý. |
| **AI intervention point** | Không có. Mọi điều cần kiểm tra đều có đúng/sai rõ ràng (hook có hay không, key là placeholder hay không, dòng `Submitted` có xuất hiện hay không), và đầu vào nhạy cảm (API key) không nên đưa cho AI đọc (mục 6.3). |
| **Mức chọn** | Rule |
| **Rủi ro & người kiểm tra** | Rủi ro lo nhất: API key bị lộ, hoặc log không được gửi lên server nhưng người dùng lại tưởng đã gửi thành công. Người kiểm tra: học viên trực tiếp sử dụng repository. Học viên xác nhận cấu hình, kiểm tra dòng `[ai-log] Submitted N entries` khi push (học viên không xem được dashboard Phoenix). Nếu có lỗi bất thường, nhờ người hướng dẫn hoặc người có chuyên môn kiểm tra thêm. |

**Thay đổi so với v0 và lý do:**

| Trường | v0 | v1 | Vì sao đổi |
|---|---|---|---|
| Actor | Học viên AI20K sử dụng repository có hook `pre-push` | Học viên clone repository có tích hợp Git hook nhưng chưa thực hiện setup | Bằng chứng mới đến từ trải nghiệm của một người, chưa đủ cơ sở để khẳng định tất cả học viên AI20K đều gặp vấn đề (phản biện #4) |
| Success Metric | 3 chỉ số: thời gian phát hiện lỗi, thời gian xử lý 15 → 9 phút, tỷ lệ phát hiện thiếu hook 100% | 1 chỉ số chính: thời gian phát hiện lỗi hook chưa được cài | Mục tiêu quan trọng nhất là phát hiện vấn đề sớm, tránh mất log kéo dài (phản biện #1) |
| Boundary | Nhắc tới "script" và OK/FAIL | Chỉ phân chia trách nhiệm con người / công cụ / HITL, không nêu giải pháp | Problem Statement không chứa giải pháp (phản biện #2) |
| Impact | "Có thể mất dữ liệu log phục vụ chấm điểm…" | Giữ tác động đã quan sát, thêm ghi chú "chưa kiểm chứng với người dùng khác" | Tác động mới ghi nhận từ trải nghiệm cá nhân (phản biện #3) |
| AI intervention point, Mức chọn, Rủi ro & người kiểm tra | Chưa có | Không có AI; Rule; rủi ro lộ key hoặc tưởng đã gửi log | Trường mới của v1 theo CP6 |

**Phản biện v1 từ Claude Code** (chỉ ra lỗ hổng, không viết lại) và cách nhóm xử lý:

| # | Lỗ hổng | Đồng ý? | Đã sửa |
|---:|---|---|---|
| 1 | Boundary ghi công cụ "không được… **đọc** API key", nhưng hook bắt buộc phải đọc key trong `.env` để gửi log | Đồng ý | Đổi thành: không in key ra terminal, không gửi đến bên thứ ba, không commit; chỉ dùng key để xác thực |
| 2 | Baseline ghi "**có thể** mất đến 5 ngày", trong khi 5 ngày là số đã xảy ra thật. Chữ "có thể" làm yếu bằng chứng duy nhất đang có | Đồng ý | Ghi 5 ngày (25/11–30/11/2026) |
| 3 | Target "phát hiện ngay trong **lần kiểm tra** đầu tiên" ngầm giả định đã có một bước kiểm tra (tức giải pháp) | Đồng ý | Đổi thành "lần `git push` đầu tiên" |
| 4 | Người kiểm tra "đối chiếu trạng thái log trên server": chưa rõ học viên có xem được log trên dashboard Phoenix hay không | Đồng ý: học viên không xem được dashboard | Người kiểm tra chỉ dựa vào dòng `[ai-log] Submitted N entries` khi push |

**Tiêu chí đánh giá đầu ra của AI (3–5 tiêu chí):**

Nhóm chọn Rule, nên tiêu chí viết cho **giải pháp không dùng AI** (script setup + script kiểm tra + dòng xác nhận của hook).

| # | Tiêu chí | Đạt khi | Không đạt khi |
|---:|---|---|---|
| 1 | Phát hiện thiếu hook | Repo chưa có `.git/hooks/pre-push` thì script kiểm tra in **FAIL** kèm lệnh cài | Thiếu hook mà script vẫn in OK (bỏ sót, đúng lỗi 5 ngày) |
| 2 | Phát hiện key chưa điền | `AI_LOG_API_KEY` còn là placeholder hoặc để trống thì in **FAIL** | Key placeholder mà vẫn in OK |
| 3 | Không lộ key | Không có lần chạy nào in giá trị key ra terminal hay ghi vào file được commit | Giá trị key xuất hiện trong output hoặc trong commit |
| 4 | Xác nhận gửi log rõ ràng | Lần push đầu tiên sau setup in dòng `[ai-log] Submitted N entries → 200` hoặc thông báo lỗi rõ | Push xong không có dòng nào cho biết log được gửi hay không |
| 5 | Có đường quay về | Khi script kiểm tra lỗi, output chỉ ra bước kiểm tra tay (xem `.git/hooks/pre-push`, chạy `python scripts/submit_log.py`) | Script lỗi mà học viên không biết làm gì tiếp |

---

## 8. Quyết định (CP6)

### 8.1. Bốn rủi ro

| Rủi ro | Câu hỏi | Mức độ rủi ro (Thấp = an toàn / TB / Cao = nguy hiểm) | Lý do / bằng chứng |
|---|---|---|---|
| **Value** | Người dùng có thật sự cần và sẽ dùng không? | **Cao** | Giả định #1 (người khác cũng gặp) mới có bằng chứng 1/5: chỉ từ trải nghiệm của tôi, survey CP4 chưa thu được câu trả lời. Giả định #2 (mất log thì mất điểm) mới đúng một phần: README ghi cài hook là "bắt buộc", nhưng chưa rõ bị trừ bao nhiêu điểm |
| **Usability** | Người dùng có dùng được, có hiểu và sửa được đầu ra không? | **TB** | Đầu ra chỉ là OK/FAIL và dòng `Submitted N entries`, dễ hiểu. Nhưng giả định #4 (học viên đọc FAIL và sửa ngay) và #5 (dòng `Submitted` đủ nổi bật) mới có bằng chứng 1–2/5. Học viên không xem được dashboard Phoenix nên dòng `Submitted` là tín hiệu duy nhất |
| **Feasibility** | Có đủ dữ liệu, công cụ, kỹ năng để làm không? | **Thấp** | Giả định #3 có bằng chứng 4/5: hook là một file cố định, placeholder trong `.env.example` cố định, `submit_log.py` đã in dòng kết quả. P-155 đã có sẵn `scripts/setup_hooks.ps1`. Chỉ cần rule, không cần dữ liệu hay mô hình AI |
| **Viability** | Có hợp chi phí, pháp lý, quy định tổ chức không? Ai vận hành? | **TB** | Chi phí gần bằng 0 (không gọi API), key không rời máy học viên. Nhưng giả định #6 (ban tổ chức nhận thay đổi vào repo template) chưa kiểm chứng. Nếu không được nhận, mỗi học viên phải tự giữ script, không ai vận hành chung |

### 8.2. Kết luận

**Quyết định:** **Not Yet**

**Lý do:** Giải pháp Rule làm được (Feasibility thấp) và rẻ, nhưng rủi ro Value đang Cao: chưa có bằng chứng nào ngoài trải nghiệm của chính tôi rằng học viên khác cũng bỏ sót hook hay không biết log đã gửi chưa. Làm script lúc này có nguy cơ giải một vấn đề chỉ của một người.

**Nếu Go — pilot nhỏ nhất:** Không áp dụng ở thời điểm này. Khi đủ bằng chứng để Go, pilot nhỏ nhất là thêm 2 kiểm tra (có hook, key không phải placeholder) vào `scripts/setup_hooks.ps1` trên repo P-155 của chính tôi, chạy thử 4 trường hợp (có/không hook × key hợp lệ/placeholder).

**Nếu Not Yet — cần kiểm chứng gì trước:**

1. Giả định #1: gửi survey CP4 (`report/assets/cp4-survey-questions.md`), thu ít nhất 5 câu trả lời từ học viên đã làm repo có hook. Đọc Q3, Q5, Q6 theo bảng "Cách đọc kết quả".
2. Giả định #2: hỏi coach thiếu AI log thì bị trừ bao nhiêu điểm.

**Nếu No-Go — nên làm gì thay AI:** Không áp dụng (bài đã chọn Rule, không dùng AI). Nếu kết quả kiểm chứng phản bác giả định #1, quay về No AI: một dòng checklist cá nhân "push lần đầu phải thấy dòng `Submitted`".

**Ngưỡng dừng:** Đến 02/12/2026, 23:59 cần ít nhất 5 câu trả lời survey. Ngưỡng xác nhận vấn đề là ít nhất 3/5 người gặp lỗi (chọn "3 ngày trở lên" / "vẫn chưa chắc" ở Q5, hoặc kể được một lần log không được gửi ở Q6). Nếu có dưới 3 người gặp lỗi, quay lại bước Problem Framing để xem xét lại vấn đề và đối tượng người dùng. Nếu đến hạn chưa đủ 5 câu trả lời, giữ Not Yet và thu hẹp actor thành "chính tôi".

---

## 9. Hạn chế và hướng tiếp theo

-

## 10. Tài liệu tham khảo

-
