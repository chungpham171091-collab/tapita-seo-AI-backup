---
slug:
client:
stage: prospect
domain:
canonical_url:
market:
google_domain:
site_type:
platform:
theme:
scope:
owner:
approver:
priority:
own_dr:
branded_keywords: remove
report_day:
skill_blog: harry-content
skill_collection: shopify-collection-seo
skill_product: harry-optimization
skill_eeat: tapita-eeat-check
skill_reference: harry-reference-check
compliance:
test_data: no
notes:
---

# PROJECT: <tên khách>

> Điền MỘT lần, cập nhật khi khách đổi yêu cầu. Mọi workflow đọc file này và không hỏi lại. Đây là nơi duy nhất ghi thông tin khách.
> Khối đầu file: mỗi dòng một giá trị, không xuống dòng. stage: prospect | client | paused | lost. market ví dụ en-GB. google_domain ví dụ google.co.uk. canonical_url ghi đủ https và www hay không www. site_type: ecommerce, service, saas, publisher. own_dr: Domain Rating của site trên Ahrefs (dùng để xếp level từ khóa). branded_keywords: remove (mặc định, bỏ từ khóa branded khi lọc Ahrefs) hoặc keep (khi khách bán theo brand). test_data: yes khi thư mục khách đang chứa dữ liệu giả định để test (liệt kê trong HYPOTHESIS.md của khách). scope cách nhau bằng dấu chấm phẩy (seo;content;geo).
> Skill: mỗi dòng `skill_<loại việc>` là skill dùng cho loại việc đó (blog, collection, product, refresh, planning, tech, report, offpage, geo, links...), `skill_eeat` và `skill_reference` là skill kiểm tra ở bước QA, `compliance` là skill kiểm claim riêng của khách. Nhiều skill thì cách nhau bằng dấu phẩy. Ghi đúng tên thư mục trong skills/, không có thì để trống.
> Phần chữ bên dưới: mỗi mục có một dòng hướng dẫn (bắt đầu bằng >) và khung để điền. Thay chữ trong [ ] bằng thông tin thật; ô còn [ ] là CHƯA ĐIỀN, agent không dùng như thông tin thật. Thêm dòng hay bảng theo số lượng thực tế. Chưa biết thì ghi [CẦN XÁC NHẬN], không đoán. Mỗi thông tin lấy từ web thì ghi URL nguồn.
> Sau khi sửa khối đầu file, chạy `python tools/seo_ops.py build` để cập nhật registry.

## Thông tin doanh nghiệp
> Khách là ai, bán gì, cho ai, khác đối thủ ở đâu. Mỗi ý một dòng, kèm URL nguồn nếu lấy từ web.
- Khách là ai: [tên thương hiệu, mô hình kinh doanh] (nguồn: [URL])
- Bán gì: [nhóm sản phẩm hoặc dịch vụ chính]
- Bán cho ai: [nhóm khách hàng, khu vực]
- Số năm hoạt động, quy mô: [nếu có, kèm nguồn]
- Điểm khác biệt đã kiểm chứng: [1 đến 3 điểm, kèm bằng chứng]
- Liên hệ hiển thị trên site: [hotline, email, giờ hỗ trợ]

## Tên store và hãng sản xuất
> Đâu là tên store, đâu là thương hiệu nhà sản xuất. Agent dùng mục này để không nhầm brand khi viết.
- Tên store: [tên hiển thị trên site]
- Brand / hãng sản xuất đang bán:
| Brand | Nhóm sản phẩm | Store là hãng hay đại lý | Nguồn |
| --- | --- | --- | --- |
| [brand 1] | [nhóm] | [hãng / đại lý ủy quyền / bán lại] | [URL] |

## Ưu đãi đang áp dụng thật
> Chỉ ghi ưu đãi đang áp dụng, kèm URL nguồn. Agent chỉ được nhắc ưu đãi có trong bảng này.
| Ưu đãi | Điều kiện | Áp dụng cho | URL nguồn | Kiểm ngày |
| --- | --- | --- | --- | --- |
| [Freeship] | [đơn từ ...] | [toàn site / nhóm hàng] | [URL] | [YYYY-MM-DD] |
| [Bảo hành] | [...] | [...] | [URL] | [YYYY-MM-DD] |
| [Đổi trả] | [... ngày] | [...] | [URL] | [YYYY-MM-DD] |

## Mục tiêu và KPI
> Ghi rõ đâu là mục tiêu, đâu là số thực tế tính đến ngày nào. Không tự đặt KPI thay khách.
- Mục tiêu chính của khách: [ví dụ tăng doanh thu từ organic cho nhóm X]
| KPI | Thực tế (tính đến [YYYY-MM-DD]) | Mục tiêu | Hạn | Nguồn số liệu |
| --- | --- | --- | --- | --- |
| [Organic clicks] | [số] | [số] | [YYYY-MM] | [GSC] |

## Nhóm sản phẩm ưu tiên
> Theo thứ tự ưu tiên của khách. Kế hoạch từ khóa và job content bám theo bảng này.
| Thứ tự | Nhóm sản phẩm | URL collection | Lý do ưu tiên |
| --- | --- | --- | --- |
| 1 | [nhóm] | [URL] | [biên lợi nhuận cao / mùa vụ / khách yêu cầu] |
| 2 | [nhóm] | [URL] | [...] |

## Đối thủ chính
> 3 đến 5 đối thủ cùng bán nhóm hàng, kèm URL. Ghi rõ khách đã xác nhận hay mình tự tìm.
| Đối thủ | URL | Bán chung nhóm nào | Khách đã xác nhận? |
| --- | --- | --- | --- |
| [đối thủ 1] | [URL] | [nhóm] | [có / chưa] |
| [đối thủ 2] | [URL] | [nhóm] | [có / chưa] |
| [đối thủ 3] | [URL] | [nhóm] | [có / chưa] |

## Tone of voice và wording khách yêu cầu
> Cách viết khách muốn. Có câu mẫu khách thích thì dán vào.
- Giọng văn: [ví dụ thẳng, thực tế, thợ nói với thợ]
- Xưng hô với người đọc: [you / bạn / anh chị...]
- Từ và cách nói nên dùng: [...]
- Từ và cách nói tránh dùng (không phải claim cấm): [...]
- Chính tả, đơn vị: [ví dụ tiếng Anh Mỹ, inch, USD]
- Câu mẫu khách thích: [dán nguyên văn]

## Từ cấm và claim cấm
> Gạch rõ từng mục. Vi phạm mục này là lỗi P1 ở bước QA.
| Từ / claim cấm | Lý do (luật, khách yêu cầu) | Dùng thay bằng |
| --- | --- | --- |
| [ví dụ "best in the world"] | [không chứng minh được] | [cách nói được phép] |

## Kỹ thuật
> Thông tin cho technical audit và các bước kiểm sau khi đăng.
- Đa ngôn ngữ / đa thị trường: [không / có: liệt kê]
- Hreflang: [không / có]
- Template riêng của theme: [ví dụ product.landing]
- App ảnh hưởng SEO: [ví dụ app review, app SEO]
- Người sửa theme bên khách: [tên / dev agency]

## Danh sách URL
`data/inputs/site_urls.csv` (cột type,url; type gồm homepage, collection, product, blog, page). Cập nhật khi site đổi.

## Ghi chú đặc biệt
> Những gì không thuộc các mục trên nhưng team phải biết trước khi làm.
- [ví dụ mọi bài cần người duyệt bên khách đồng ý trước khi đăng]
