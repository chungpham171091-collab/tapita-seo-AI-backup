# Chấm điểm lead (0-100)

> Khung ban đầu, chỉnh sau 2-3 tuần theo deal thật. Mỗi lead phải kèm 1 dòng lý do nêu các tín hiệu đã cộng điểm.

## Bước 0: Loại trước khi chấm
Không chấm, ghi lý do và bỏ qua nếu:
- Account có `Not_Suitable = true`.
- Đã có Deal đang làm dịch vụ (Launched, On-going Project, Payment Due) → báo Keenan, không chào.
- Đã có Deal đang mở được chạm trong 7 ngày qua → chỉ cập nhật, không tạo việc mới.
- Store đóng (`closedstore`), store dùng tên miền dev, hoặc email rỗng.

## Bước 1: Ý định mua (tối đa 40)
| Tín hiệu | Điểm |
| --- | --- |
| Ticket Desk hỏi về dịch vụ, gói, giá, "help with SEO", "professional service", "package" | +25 |
| Vừa lên gói trả phí (Upgraded / Paid) trong 14 ngày | +15 |
| Đang trả phí bất kỳ app Tapita | +10 |
| Ticket "ready to get started" / vừa mua gói dịch vụ | đánh dấu **CHĂM SÓC**, không chào bán |
| Bật nhiều tính năng (setup ≥ 5) | +5 |
| Không mở app / không bật tính năng nào | 0 |

## Bước 2: Độ phù hợp (tối đa 40)
| Tín hiệu | Điểm |
| --- | --- |
| Store stage Established | +20 |
| Low traffic, tuổi store > 1 năm, có review widget | +12 |
| Low traffic khác | +6 |
| New store (< 90 ngày) | +3 |
| Shopify plan Shopify / Grow / Advanced / Plus | +10 (Plus +15) |
| Shopify plan Basic | +3 |
| Ngành bị hạn chế ads (pharmacy, vape, adult...) | +5 và gán gói Ads-restricted |
| Thị trường có giá trị cao (US, UK, CA, AU, EU) | +5 |

## Bước 3: Độ gấp (tối đa 20)
| Tín hiệu | Điểm |
| --- | --- |
| Hoạt động (install, ticket, CRM activity) trong 2 ngày | +10 |
| Ticket đang mở chưa ai trả lời | +10 |
| Came back (cài lại) | +5 |

## Xếp hạng
| Điểm | Hạng | Deal_Heat | Cách làm |
| --- | --- | --- | --- |
| ≥ 60 | A | Hot | Keenan tự liên hệ trong ngày, có thể gọi hoặc chat |
| 40-59 | B | Warm | Follow-up cá nhân hoá qua Desk |
| 20-39 | C | Cold | Email theo mẫu gói, ít cá nhân hoá |
| < 20 | D | - | Không làm, để nhóm nuôi dưỡng tự động |

## Gán gói
Theo cột Package trong file lead. Nếu tín hiệu cho thấy gói khác hợp hơn (ví dụ store Grouptify nhưng ticket hỏi SEO), ghi cả hai và nói lý do.
