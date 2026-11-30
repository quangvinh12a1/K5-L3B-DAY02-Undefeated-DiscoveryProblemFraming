# CP4 — Bộ câu hỏi micro survey

> Mục tiêu: kiểm chứng giả định "học viên khác cũng không biết chắc log làm việc đã được gửi lên server chấm (Phoenix) hay chưa".
> Đối tượng: học viên AI20K đã làm ít nhất một repo dự án có hook ghi log. Không khảo sát thành viên nhóm mình.
> Cách gửi: Google Form vào nhóm chat lớp. Mục tiêu 5–10 câu trả lời (từ 20 câu trả lời trở lên thì có thể được bonus B2).
> Câu hỏi soạn theo The Mom Test: chỉ hỏi về chuyện đã xảy ra, không hỏi "bạn có muốn…" và không giới thiệu giải pháp.
> Bộ câu hỏi được soạn với sự hỗ trợ của Claude Code. Mọi câu trả lời phải đến từ người thật.

---

**Lời mở đầu trên form (dán nguyên văn):**

> Mình đang tìm hiểu cách các bạn làm việc với phần log AI trong repo dự án (bài Day 02). Form khoảng 2 phút, không thu họ tên hay email. Không có câu trả lời đúng sai. Mình chỉ muốn biết chuyện đã thật sự xảy ra với bạn.

---

## Phần 1 — Lọc người trả lời

**Q1. Bạn đã từng làm repo dự án có yêu cầu nộp log AI (ví dụ cài hook, điền `AI_LOG_API_KEY` vào `.env`) chưa?** *(chọn 1)*
- Rồi
- Chưa → kết thúc form

**Q2. Bạn đang học lớp nào?** *(chọn 1)*
- L3A
- L3B
- Khác

## Phần 2 — Hành vi đã xảy ra

**Q3. Lần gần nhất bạn kiểm tra xem log đã thật sự được gửi lên server chấm là khi nào?** *(chọn 1)*
- Trong tuần này
- Tuần trước
- Lâu hơn
- Chưa bao giờ kiểm tra

**Q4. Lần gần nhất đó, bạn đã kiểm tra bằng cách nào?** *(chọn nhiều)*
- Xem dòng `[ai-log] Submitted ...` trong terminal khi `git push`
- Mở thư mục `.ai-log` xem file
- Xem trên dashboard Phoenix
- Hỏi bạn hoặc coach
- Không kiểm tra
- Khác: ___

**Q5. Từ lúc clone repo đến lúc bạn chắc chắn log đã được gửi thành công, mất bao lâu?** *(chọn 1)*
- Ngay lần push đầu tiên
- 1–2 ngày
- 3 ngày trở lên
- Đến giờ vẫn chưa chắc

**Q6. Đã có lần nào bạn phát hiện log KHÔNG được gửi (hook chưa cài, sai key, thiếu `.env`…) chưa? Nếu có, kể ngắn lần gần nhất: chuyện gì xảy ra, phát hiện sau bao lâu, mất bao lâu để sửa.** *(trả lời ngắn)*

**Q7. Lần đó (hoặc lúc setup), bước nào làm bạn mất nhiều thời gian hoặc bối rối nhất?** *(chọn 1)*
- Tạo và lưu API key
- Điền `.env`
- Cài hook `pre-push`
- Kiểm tra log đã gửi chưa
- Không bước nào khó
- Khác: ___

**Q8. Hiện bạn đang làm gì để chắc log không bị sót?** *(trả lời ngắn; ví dụ: checklist riêng, hỏi bạn, không làm gì)*

## Phần 3 — Mức độ đáng giải

**Q9. Chuyện "không chắc log đã được gửi" gây phiền cho bạn ở mức nào?** *(thang 1–5)*
1 = không hề, vì mình chưa từng gặp · 5 = rất phiền, đã từng mất thời gian hoặc lo bị mất điểm

**Q10. Bạn có sẵn lòng cho mình xem nhanh output terminal lúc `git push` gần nhất (che key) để mình đối chiếu không?** *(chọn 1)*
- Có, nhắn mình
- Không

> Q10 đo **cam kết**, không đo lời khen. Ai đồng ý cho xem là tín hiệu mạnh hơn một câu "ý hay đấy".

---

## Cách đọc kết quả (ghi vào báo cáo nhóm mục 3.2)

| Tín hiệu | Ủng hộ giả định | Phản bác giả định |
|---|---|---|
| Q3 | Nhiều người "Chưa bao giờ kiểm tra" | Đa số kiểm tra trong tuần này |
| Q5 | Nhiều người chọn "3 ngày trở lên" hoặc "vẫn chưa chắc" | Đa số "Ngay lần push đầu tiên" |
| Q6 | Có câu chuyện cụ thể về log không được gửi | Không ai từng gặp |
| Q9 | Điểm trung bình ≥ 3 | Điểm trung bình ≤ 2 |

Ghi lại **cả tín hiệu phản bác**, dù nhỏ. Ví dụ: "4/7 người thấy dòng Submitted ngay lần push đầu" là một phát hiện quan trọng, có thể buộc phải thu hẹp actor thành "học viên clone repo mà không chạy script setup".
