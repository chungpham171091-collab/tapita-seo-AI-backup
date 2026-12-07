# Quy trình hằng ngày

## Tổng quan
| Khi nào | Ai | Làm gì | Kết quả ở đâu |
| --- | --- | --- | --- |
| Mỗi sáng, tự chạy (scheduled task) | Claude | Xử lý lead mới, kiểm trả lời, soạn follow-up đến hạn | Bảng Sales Board + thông báo |
| Sau đó ~15 phút | Keenan | Duyệt nháp, gọi lead hạng A | Chat với Claude hoặc Desk |
| Khi khách trả lời | Claude soạn, Keenan duyệt | Trả lời, làm proposal | Desk ticket + Deal |
| Thứ Sáu | Claude | Tổng kết tuần | Bảng + chat |

## A. Xử lý lead mới (mỗi sáng)
1. Lấy file lead của ngày (nguồn: [CẦN XÁC NHẬN: email / Drive / tải lên chat]).
2. Gộp các dòng cùng store (`Shopify URL`). Một store, một lead.
3. Với mỗi store: tìm Account theo `Shopify_URL` / `Shopify_Storeid`; lấy Contacts; tìm Deal đang mở; tìm ticket Desk theo email store.
4. Áp `02-lead-scoring.md`: loại, chấm, xếp hạng, gán gói.
5. Hạng A, B, C chưa có Deal mở: **tạo Deal** Stage = New, Deal_Heat theo hạng, Next_Step = việc tiếp theo, Owner = Keenan.
6. Soạn lời chào đầu theo `05-email-templates.md` thành **nháp trên Desk** (ticket outbound, chưa gửi). Hạng A: soạn kèm gợi ý gọi hoặc nhắn trực tiếp.
7. Cập nhật bảng và gửi Keenan bản tóm tắt: số lead mới, số bị loại và lý do, top 5 hạng A, số nháp chờ duyệt.

## B. Kiểm trả lời và follow-up đến hạn (mỗi sáng)
- Ticket có trả lời mới của khách → đánh dấu "Khách trả lời", Deal_Heat lên một bậc, soạn nháp trả lời.
- Deal chưa có trả lời, đến hạn theo nhịp dưới đây → soạn nháp follow-up tiếp theo và chuyển Stage.

| Lần | Ngày (tính từ lần chào đầu) | Stage sau khi gửi |
| --- | --- | --- |
| Chào đầu | 0 | Value Proposition |
| Follow-up 2 | +2 ngày làm việc | Follow Up |
| Follow-up 3 | +5 ngày làm việc | Follow up 3 |
| Follow-up cuối | +10 ngày làm việc | Final Follow Up |
| Không trả lời sau lần cuối 5 ngày | - | Closed-Lost, Reason = Lack of response |

## C. Proposal
Khi khách quan tâm: Claude soạn proposal theo `06-proposal-template.md` (Claude Doc, tải Word/PDF), Keenan duyệt, gửi trong ticket, Stage = Quotation Created, điền `Quotation_URL`, `Amount`. Nhắc báo giá theo Quotation follow Up 1 → Final (cách nhau 3 ngày làm việc).

## D. Quy tắc duyệt
- **Giai đoạn đầu (ít nhất 2 tuần): mọi tin gửi khách đều chờ Keenan duyệt.**
- Keenan trả lời trong chat: `gửi 1, 3` · `sửa 2: <ý>` · `bỏ 4: <lý do>`.
- Sau khi mẫu ổn định, Keenan có thể ghi vào đây: "Lead hạng C, lời chào đầu theo mẫu: tự gửi". Chưa ghi thì không tự gửi.

## E. Tổng kết tuần (thứ Sáu)
Số lead theo gói và hạng; tỷ lệ trả lời theo gói và theo mẫu email; deal chuyển giai đoạn; deal thua và lý do; đề xuất sửa mẫu hoặc cách chấm.

## F. Bàn giao khi chốt
Deal sang Quotation Accepted → tạo project SEO trong Javis (trang Projects, Import template) với thông tin store, rồi Stage = Information briefing.
