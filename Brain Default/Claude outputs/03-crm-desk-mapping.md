# Bản đồ dữ liệu Zoho CRM và Zoho Desk

> Đọc từ CRM và Desk thật ngày 2026-12-07. Không cần tạo trường mới: Deals đã có đủ pipeline.

## Zoho CRM

### Accounts (mỗi store một bản ghi, do các app đẩy về)
| Mục đích | Trường (api_name) |
| --- | --- |
| Khoá store | `Shopify_Storeid`, `Shopify_URL` (myshopify), `Domain` / `Website` |
| Email store | `Shopify_Email` |
| Quốc gia | `Country` |
| Shopify plan | `Shopify_Plan_Name`, `Shopify_Plan_Displayname` |
| Tuổi store | `Store_Created_At`, `Store_Creation_Time` |
| Ngành | `Business_Industry`, `PB_Business_Description`, `PB_Target_Customer` |
| SEO & Speed | `Schema_App_Status`, `Schema_Plan`, `Schema_Plan_Amount`, `SEO_Features_Enabled`, `SEO_Upgrade_Time`, `SEO_Downgrade_Time` |
| AI Blog | `Tapita_App_Status`, `Tapita_Plan`, `Plan_Amount` |
| SeoKit (app thu tiền dịch vụ; đang trả phí = khách dịch vụ hiện tại, không chào) | `SeoKit_App_Status`, `SeoKit_Plan`, `SeoKit_Plan_Amount` |
| Google Feed | `Google_Feed_App_Status`, `Google_Feed_Plan`, `Google_Feed_Connect_Status` |
| Grouptify | `Grouptify_App_Status`, `Grouptify_Plan`, `Grouptify_Plan_Amount`, `Grouptify_Number_of_Product_Groups`, `Grouptify_Total_Products`, `GBundle_*`, `GSizechart_*`, `GSwatch_*` |
| Dịch vụ đang dùng | `SEO_Service`, `GEO_Service`, `Ad_Service`, `Website_Development` |
| Đánh giá | `SEO_Rating`, `Grouptify_Rating`, `GG_Feed_Rating` |
| Cờ sales | `Not_Suitable` (không hợp để outreach), `Sent_Outreached_Email`, `Outreach_Customer_replied`, `Customer_Tier` |
| Ghi chú | `CS_Notes`, `CS_ID_Notes` |

### Contacts
Gắn với Account. Email người nhận follow-up lấy ở đây; không có thì dùng `Shopify_Email` của Account.

### Deals (pipeline bán)
| Mục đích | Trường | Giá trị dùng |
| --- | --- | --- |
| Tên | `Deal_Name` | `<Store> - <Gói>` |
| Store | `Account_Name` (lookup), `Contact_Name` | |
| Giai đoạn | `Stage` | xem bảng giai đoạn bên dưới |
| Độ nóng | `Deal_Heat` | Cold, Warm, Hot, Super Hot |
| Loại dịch vụ | `Service_Type`, `SEO_Services_Type`, `Speed_Service`, `Paid_Service_Type` | theo `01-products-and-packages.md` |
| Người phụ trách | `Owner`, `Agents` | Keenan |
| Việc tiếp theo | `Next_Step`, `Closing_Date` | |
| Kênh đã follow-up | `Follow_up_options` | "Sent follow Up from Desk" |
| Báo giá | `Quotation_URL`, `Amount`, `Budget`, `Payment_Inteval` | |
| Thua | `Reason_For_Loss__s` | Lack of response, Price, Lost Interest... |
| Liên kết ticket | `Description` (ghi `Desk ticket #<số>`) | |
| Pipeline | `Pipeline` | Standard |

### Giai đoạn Deal dùng cho quy trình này
| Bước của mình | Stage trên CRM |
| --- | --- |
| Mới vào, đã chấm | New |
| Đã gửi lời chào đầu | Value Proposition |
| Follow-up lần 2 | Follow Up |
| Follow-up lần 3 | Follow up 3 |
| Follow-up cuối | Final Follow Up |
| Đã gửi báo giá / proposal | Quotation Created |
| Nhắc báo giá | Quotation follow Up 1 → 2 → 3 → Final |
| Đang thương lượng | Negotiation/Review |
| Chấp nhận | Quotation Accepted |
| Bàn giao triển khai | Information briefing → Master Plan created → Launched |
| Tạm dừng | On-hold |
| Mất | Closed-Lost to Competition (+ `Reason_For_Loss__s`) |

## Zoho Desk

- Department hiện có: **Tapita** (mặc định, id 754781000000006907) và **Theme**. Chưa có department Sales.
  - Đề xuất: dùng department Tapita, đặt **Category = "Sales"** hoặc tag `sales` cho ticket outbound để team lọc. Nếu muốn tách hẳn, admin tạo department "Sales" (việc của admin, Claude không tự tạo).
- **Gửi follow-up qua Desk:**
  1. Tạo ticket outbound cho contact (`createTicket`, kiểu `sendAsEmail`), tiêu đề theo mẫu.
  2. Nội dung soạn thành **nháp** (`draftsReply`). Keenan duyệt trong Desk hoặc trong chat, rồi gửi (`sendDraft`). Có thể dùng `sendForReview` để gửi qua người duyệt.
  3. Khách trả lời → vào cùng ticket, mọi agent đều thấy.
  4. Ghi số ticket vào Deal (`Description`) và đánh `Follow_up_options = Sent follow Up from Desk`.
- **From address:** phải là địa chỉ đã cấu hình trong Desk. [CẦN XÁC NHẬN: dùng địa chỉ nào cho sales]
- Store đã có ticket hỗ trợ đang mở: **trả lời trong ticket đó** thay vì mở ticket mới, trừ khi nội dung khác hẳn.
