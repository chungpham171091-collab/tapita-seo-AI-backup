DỮ LIỆU GIẢ ĐỊNH - KHÔNG GIAO KHÁCH

> **CHƯA CÓ SERP THẬT (một phần).** Web search chạy được nhưng chỉ trả danh sách URL và tóm tắt, không lấy được heading/word count của đối thủ: web fetch bị chặn (TMF và cleanfreak, carpetextractors trả 429; jondon.com lỗi chứng chỉ TLS hết hạn; một URL interlinksupply 404). Mục C bên dưới chỉ ghi điều thấy trong kết quả tìm kiếm, không mô tả cấu trúc heading đối thủ.
> **GATE 1 CHƯA ĐẠT.** Không mở được trang collection và 4 trang sản phẩm TMF (429, thử lại sau 60 giây vẫn 429). Fact Sheet lấy từ file export `data/inputs/shopify_products_2026-11-10.csv` (dữ liệu giả định test, mô tả rất ngắn). Mọi ô là Tier A "theo export, chưa đối chiếu trang live". Phải mở live đối chiếu giá, tồn kho, rating, mô tả trước khi viết.

## Quyết định của người đã chốt (decisions.md, Harry, 2026-11-20 17:38) và lần chạy lại
- Chạy lại lúc Cloudflare có thể đã hết chặn: mở lại collection TMF lần nữa (2 lần thử, cách nhau Retry-After 60 giây) vẫn HTTP 429. **Gate 1 vẫn CHƯA ĐẠT**, Fact Sheet vẫn lấy từ export giả định, chưa đối chiếu live. Cần Harry gửi file export live (xem needs.json).
- Title collection: ĐÃ DUYỆT đổi như đề xuất ở mục F.
- Ranh giới: collection giữ "truck mount solution hose"; product `/products/hydro-force-pro-solution-hose-100-feet` giữ "solution hose 100 ft". Trong collection không dùng "solution hose 100 ft" làm cụm nhắm; chỉ ghi "100 ft" như nhãn độ dài. Cảnh báo TRÙNG ở mục Kiểm từ khóa coi như đã xử lý, nên cập nhật keyword_mapping khi duyệt deliverables.
- Related Blogs: Harry trả lời "ko" (không có blog solution hose đủ 300 từ). Bỏ H2 Related Blogs khỏi bản viết, không link 3 blog ứng viên chưa đo. Thiếu hụt này ghi nhận: đề xuất TMF viết bài chọn và bảo quản solution hose.

Khách: tmf | Loại: collection | Skill: shopify-collection-seo-tmf | Ngày: 2026-11-20
URL: https://shop.truckmountforums.com/collections/high-pressure-solution-line-hoses
Từ khóa chính: truck mount solution hose
Từ khóa phụ: carpet cleaning solution hose; high pressure solution hose; solution hose for truck mount; solution hose quick connect
Intent (theo ghi chú): commercial

## Kiểm từ khóa
- **Keyword mapping (`deliverables/keyword_mapping_us.csv`):** "truck mount solution hose" là từ khóa chính của đúng URL này (volume 1290, level easy, intent Commercial). Không URL khác giữ làm từ khóa chính. Cảnh báo TRÙNG: file ghi dòng này hai lần và ghi note "nhóm solution hose 100 ft cũng hợp collection này; đã gán cho product" - sản phẩm `/products/hydro-force-pro-solution-hose-100-feet` nhắm "solution hose 100 ft". Cần quyết định ranh giới collection và product (xem câu hỏi 3).
- **Kế hoạch ưu tiên (`deliverables/priority_plan.csv`):** thuộc nhóm Hoses, priority 1, task collection long-form, đề xuất tháng 2026-12 (cùng collections/hoses-accessories và collections/hose-cuffs). Level easy, không có lưu ý difficult.
- **Run khác cùng từ khóa chính:** không có. Chỉ run này nhắm "truck mount solution hose" (quét RUN.md và job.json trong `runs/`). Run `2026-11-13_collection_hypothesis-published` là bài mẫu hose-cuffs, khác từ khóa.
- Level / intent: easy / Commercial.

## URL đã mở trong lượt này
Web search (Google US, standard mode):
- Query "truck mount solution hose": kết quả gồm jondon.com (shop-by provided_by_jon_don, solution-hose-reel-300-feet), interlinksupply.com (Hydro-Force Hydro-Coil steel braided; Parker Parflex per ft; 25 ft), shop.truckmountforums.com (Parker Parflex Blue 50, Orange 50, Hydro-Force Pro 100 ft, và chính collection này), dultmeier.com (whip hose cho solution hose reel), reach.dog (prosupply vacuum hose).
- Query "carpet cleaning solution hose high pressure quick connect": kết quả gồm reach.dog (EDIC, Sandia 15 ft 1200 PSI, Mytee combo), cleanfreak.com, webstaurantstore.com (Mytee 8500/8101, Lavex 15/25 ft), carpetextractors.com, jondon.com/supplies/hoses-and-hose-accessories/solution-hoses.html, globalindustrial.com (EDIC 343AC), Simpson 75 ft (pressure washer).
Web fetch thất bại (không đọc được nội dung): collection TMF và 4 sản phẩm TMF (429), jondon.com x2 (TLS hết hạn), interlinksupply.com hydro-coil (404), cleanfreak.com và carpetextractors.com (429).
File nội bộ đã đọc: PROJECT.md, sources.md, keyword_mapping_us.csv, priority_plan.csv, site_urls.csv, url_list.csv, shopify_products_2026-11-10.csv, top-sellers_high-pressure-solution-line-hoses.csv, references của skill.

## Gate 1

### 1a. Collection Reality Check
- [ ] URL trả 200, handle đúng: handle copy từ `site_urls.csv` (có trong danh sách), CHƯA mở được để xác nhận 200.
- Title live (theo `url_list.csv` và PROJECT.md): "Carpet Cleaning Hose Replacement - TMF Store". PROJECT.md ghi 14 sản phẩm hiển thị ngày 2026-11-09; top sellers file chỉ có 4 sản phẩm. Danh sách đầy đủ 14: [CẦN XÁC NHẬN - phải mở collection].
- **Cờ: title live KHÔNG chứa từ khóa chính.** Đề xuất đổi title collection thành dạng có "Truck Mount Solution Hose" (xem F).
- Trap handle: không thấy handle gần trùng cho collection này trong known-issues. Có cảnh báo chung về collection gần trùng; chưa kiểm collection hose khác.
- Collection sẽ link ra (chưa mở, chưa đếm sản phẩm, KHÔNG được link trong bản viết cho đến khi mở và đếm): `/collections/hose-cuffs`, `/collections/hoses-accessories`, `/collections/vacuum-hoses`, `/collections/hoser-hose-washer`.

### 1b. Product Fact Sheet (Tier A theo export 2026-11-10, chưa đối chiếu live)
| Sản phẩm (title theo export) | Giá / biến thể | Tồn kho | Rating | Loại | Cơ chế / mô tả (nguyên văn export) | Spec cứng |
|---|---|---|---|---|---|---|
| TMF Hi-Flo 2 Supra Flex Solution Hose | 189.00 (100 ft và 150 ft) | 100 ft: 19; **150 ft: 0 (hết hàng)** | [CẦN SỐ LIỆU] | solution hose | "Flexible high pressure solution hose for truck mounts. Rated 3000 PSI at 250F. Quick connects included." | 3000 PSI at 250F; ID không nêu |
| Hydro-Force Pro Solution Hose 50 Feet | 119.00 | 19 | [CẦN SỐ LIỆU] | solution hose | "50 ft solution hose with brass quick connects. 1/4 inch ID. Rated 3000 PSI." | 1/4 in ID; 3000 PSI; brass quick connects |
| Hydro-Force Pro Solution Hose 100 Feet | 199.00 | 16 | [CẦN SỐ LIỆU] | solution hose | "100 ft solution hose with brass quick connects. 1/4 inch ID. Rated 3000 PSI." | như trên |
| Parker Parflex Truckmount Solution Hose Blue 50' | 149.00 | 25 | [CẦN SỐ LIỆU] | solution hose | "Parker Parflex 50 ft blue solution hose for truck mounts. Rated 3000 PSI." | 3000 PSI; ID và đầu nối KHÔNG nêu |

Ô trống = không được mô tả. Hệ quả: không được nói chất liệu (steel braid, rubber), không nói ID của Hi-Flo 2 và Parker, không nói Parker có đầu nối, không nói hãng sản xuất Hi-Flo 2 (vendor trên trang là "TMF Store", PROJECT.md).
**Cảnh báo giá:** kết quả web search có một dòng giá 255 USD cho "Hydro-Force Pro 100 foot" (nguồn không rõ là TMF hay nhà bán khác), lệch export 199.00. Phải đối chiếu live; export là dữ liệu giả định.
Sản phẩm phụ liên quan (chỉ có trong export, chưa mở live): Quick Connects Hydro-Force Female - "Female 1/4 inch brass quick connect." (`/products/quick-connects-hydro-force-female`). Trong site_urls còn `quick-connects-hydro-force-1-4-male`, `safe-quick-connects`, `quick-connects-stainless-steel-male`, `3-8-male-parker-quick-connects`, `3-8-quick-connects-parker-female`: chưa mở, chưa biết mô tả, không viết.
Đối chiếu `references/product-corrections.md`: không có mục nào cho 4 hose này. Lưu ý chung: không mô tả từ tên (vd "Supra Flex" không suy ra gì về cấu tạo).

### 1c. Blog Whitelist
- Hose-related blog trong site_urls (CHƯA đo body, chưa mở): `/blogs/news/how-to-organize-truckmount-vacuum-hose-without-vacuum-reel`, `/blogs/news/400-foot-of-red-vacuum-hose-with-new-truckmount-video`, `/blogs/tmf-clips/ways-to-bring-hoses-over-balcony`.
- Blacklist (known-issues): `/blogs/tmf-clips/video-should-you-use-a-leader-hose` (video, 36-71 từ), `/blogs/truckmount-tips/how-to-increase-your-truckmount-vacuum-power` (video), `/blogs/tmf-clips/tips-on-wand-cuffs-to-maximize-vacuum` (video).
- Whitelist đã xác minh (known-issues) không bài nào nói về solution hose. Bài gần chủ đề nhất: `/blogs/news/carpet-walk-behind-extractor-vs-portable-vs-truck-mount` (~1,110 từ) và `/blogs/news/rotovac-system-vs-truck-mount-carpet-cleaning` (~1,060 từ) nhưng tương quan yếu. 
- Kết luận: **thiếu bài đạt chuẩn (cần 3-5).** Hai ứng viên hose còn lại phải đo body trước; nếu dưới 300 từ thì không link và báo thiếu hụt. Đề xuất TMF viết bài hướng dẫn chọn và bảo quản solution hose (khoảng trống store-side).

### 1d. Brand Facts (từ `tmf-brand-facts.md`, xác minh 27/08/2026, quá 6 tháng vào 02/2027)
Dùng được: hotline 1-800-949-7726 đi kèm giờ 9-5 EST thứ Hai-thứ Sáu (không đưa vào meta), Military pricing (link /pages/military), TMF Rewards (link /pages/loyalty), Marlin financing (link /pages/financing-marlin; hose giá thấp nên chỉ nhắc nhẹ hoặc bỏ), "thousands of professionals". Không viết: năm thành lập, ngưỡng free shipping.

## Step 4: Strategy report

### A. Search intent
Commercial: thợ truck mount cần thay hoặc nối thêm dây solution (dây dẫn dung dịch áp cao từ máy tới wand). Sẵn sàng mua cao, hành động tiếp theo: chọn độ dài và đầu nối rồi thêm giỏ. Động lực: hết dây hỏng giữa job, không muốn gọi lại khách, cần dây vừa đầu nối hiện có. (Nhận định theo thông lệ ngành, Tier D; không số liệu.)

### B. Persona
Chủ tiệm một người hoặc đội nhiều xe, truck mount. Chấm điểm bằng số lần hỏng giữa job và thời gian dựng. Tiêu chí mua: độ dài, đầu nối khớp máy và wand, mức áp suất rating, giá, còn hàng. Câu hỏi trước khi mua: dây này có sẵn đầu nối chưa, bao nhiêu feet đủ cho tòa nhà nhiều tầng, rating bao nhiêu PSI, có nối nối tiếp hai dây được không.

### C. SERP insight (hạn chế: chỉ từ kết quả tìm kiếm, không có heading đối thủ)
- Loại trang chiếm ưu thế theo kết quả: trang sản phẩm và collection của nhà bán (jondon, interlinksupply, TMF, webstaurantstore, cleanfreak), không thấy bài hướng dẫn trong top kết quả của hai query. Collection và product của chính TMF đã nằm trong kết quả.
- Mô tả kết quả thấy được: nhiều listing nêu 1/4 in quick connect, 3000 PSI, chịu nhiệt tới 250F, độ dài 15/25/50 ft, combo vacuum + solution (nguồn: tóm tắt web search ở trên, chưa mở trang).
- Khoảng trống gợi ý (cần xác nhận khi có SERP thật): ít trang giải thích cách khớp độ dài, đầu nối và rating trong một bảng. 
- Information-gain (2-3 điểm, đều phải có Tier A hoặc D):
  1. Bảng fitment: dây, độ dài, đầu nối nêu trên listing, rating, tình trạng tồn kho (Tier A).
  2. Quy tắc "rating của dây phải đạt hoặc vượt áp suất làm việc của máy và đầu nối": hướng dẫn chung Tier D, không gắn sản phẩm, kèm lưu ý đọc spec máy [CẦN NGUỒN nếu muốn nêu số].
  3. Quy trình thay dây an toàn (xả áp trước khi tháo): chỉ viết nếu có nguồn B hoặc SDS; hiện [CẦN NGUỒN], không đưa vào bản viết nếu không có.

### D. Strategy decision
| Mục | Quyết định |
|---|---|
| Intent phục vụ | Commercial, mua thay thế nhanh |
| Mục tiêu nội dung | Giúp chọn đúng dây trong 4 mã (độ dài, đầu nối), đưa về trang sản phẩm |
| Chuyển đổi | Link sản phẩm trong mục Shop by category, bảng fitment, CTA gọi hỗ trợ kèm giờ |
| Giọng | Thợ nói với thợ, thẳng, US English (giọng là [GIẢ ĐỊNH] trong PROJECT.md) |
| Độ dài | khoảng 600-900 từ (1-7 sản phẩm theo bảng skill; collection hiện có 14 sản phẩm theo PROJECT.md nên có thể thu về 450-700 nếu đa số sản phẩm ngoài 4 mã không có dữ liệu) |

### Framework Feasibility Check
- Trục độ dài (50 / 100 / 150 ft): sản phẩm trải đều được (50, 100, 150 có biến thể; 150 ft Hi-Flo hết hàng). **Dùng.**
- Trục PSI rating: cả 4 đều 3000 PSI -> không phân biệt. **Không xây khung chọn theo PSI**; chỉ nêu "cả bốn mã ghi rating 3000 PSI" trong bảng.
- Trục đường kính trong (ID): chỉ Hydro-Force Pro nêu 1/4 in. **Không dùng làm trục**; ghi ô trống "không nêu trên listing".
- Trục đầu nối: 3 trên 4 nêu (Hydro-Force brass, Hi-Flo 2 "included"); Parker không nêu. Dùng như cột thông tin, không làm khung kết luận.
- Khuyến nghị đầu bảng phải là sản phẩm còn hàng (Hi-Flo 2 100 ft, Hydro-Force Pro 50/100, Parker 50 đều có hàng theo export).

### E. Outline (không H1; collection title là H1)
**Intro (50-70 từ).** Câu đầu chứa "truck mount solution hose". Nêu: dây solution đưa dung dịch áp cao từ truck mount tới wand; collection gồm các dây theo độ dài 50, 100 ft và quick connect; người mua chọn theo độ dài, đầu nối, rating. Link 1 contextual tới `/collections/hoses-accessories` (sau khi mở và đếm).

**H2: Shop Truck Mount Solution Hose by Length** (khu duy nhất được gọi tên sản phẩm)
- Mở bằng đoạn văn 2 câu.
- 50 ft: [Hydro-Force Pro Solution Hose 50 Feet](/products/hydro-force-pro-solution-hose-50-feet), [Parker Parflex Truckmount Solution Hose Blue 50'](/products/parker-parflex-truckmount-solution-hose-blue-50).
- 100 ft: [Hydro-Force Pro Solution Hose 100 Feet](/products/hydro-force-pro-solution-hose-100-feet), [TMF Hi-Flo 2 Supra Flex Solution Hose](/products/tmf-hi-flo-2-supra-flex-hose-carpet-cleaning) (100 ft còn hàng; biến thể 150 ft hết hàng - nêu rõ nếu còn đúng khi kiểm live, dùng nguyên văn thời gian giao nếu listing có).
- Mỗi sản phẩm một câu, chỉ dùng chữ trong Fact Sheet. Giá chỉ nêu nếu khớp live ngày giao.
- Collection coverage: 4 trên 14 sản phẩm; phải mở collection để link thêm đến loại sản phẩm mà bài lập luận (đầu nối). Mục tiêu 80%+ cho collection dưới 15 sản phẩm: khó đạt nếu 10 sản phẩm còn lại không có dữ liệu; báo trong summary.

**H2: Solution Hose Quick Connect Fitment** (bảng)
Bảng: Hose | Length | Connectors stated on listing | Rating stated | Stock. Hàng: 4 hose như Fact Sheet; ô không nêu ghi "not listed". Thêm 1-2 câu tóm tắt sau bảng. Link đầu nối: [Quick Connects Hydro-Force Female](/products/quick-connects-hydro-force-female) và male tương ứng chỉ sau khi mở listing xác nhận mô tả (hiện chỉ biết "Female 1/4 inch brass quick connect").
Chứa từ khóa phụ "solution hose quick connect" và "high pressure solution hose" (rating 3000 PSI theo listing).

**H2: How to Choose a Carpet Cleaning Solution Hose**
Đoạn mở + bullet: (1) độ dài theo tuyến làm việc (Tier D, không số liệu); (2) khớp đầu nối với máy và wand (Tier D); (3) kiểm rating dây không thấp hơn spec máy, đọc manual máy [không nêu số]. Kết "In short, ..." một câu quyết định. Không nêu tên sản phẩm trong mục này. Từ khóa phụ: "carpet cleaning solution hose".

**H2: Solution Hose for Truck Mount: Care and Replacement**
CHỈ ghi nếu có nguồn B hoặc Tier D chắc chắn: kiểm vết gập, rò ở đầu nối, thay khi hỏng (Tier D, hướng dẫn chung). Quy trình xả áp: [CẦN NGUỒN], bỏ nếu không có. Từ khóa phụ: "solution hose for truck mount".

**H2: Why Buy Truck Mount Solution Hose at TMF Store** (60-100 từ)
3-4 ý từ brand facts: hỗ trợ kỹ thuật bằng điện thoại kèm giờ, đánh giá của thợ thật (chỉ nếu collection có review - kiểm), Military pricing (link), TMF Rewards (link). Không năm thành lập, không free shipping.

**H2: FAQ** (5-7 câu, 20-40 từ mỗi câu, không tên sản phẩm)
1. What is a truck mount solution hose? (Tier D)
2. What does a high pressure solution hose connect? (Tier D)
3. How long should a solution hose be? (Tier D, không số cụ thể ngoài thông lệ không số)
4. Do solution hoses come with quick connects? (nêu "một số mã có, kiểm bảng fitment"; không đặt tên sản phẩm)
5. How do I match solution hose fittings to my wand and machine? (Tier D)
6. Can I use a longer solution hose without losing performance? [CẦN NGUỒN] - bỏ nếu không có nguồn.
7. Is solution hose different from vacuum hose? (Tier D; link `/collections/vacuum-hoses` sau khi mở)

**H2: Related Blogs** - BỎ theo quyết định của Harry (không có blog solution hose đủ 300 từ). Không link blog trong bản viết này.

**META**

### F. On-page SEO
- Collection title live "Carpet Cleaning Hose Replacement - TMF Store" thiếu từ khóa chính. Đề xuất: "Truck Mount Solution Hose - Carpet Cleaning Hose Replacement | TMF Store" (giữ "Carpet Cleaning Hose Replacement" vì term đã có trong title live; độ dài kiểm khi chốt). Cần người duyệt đổi title collection.
- Meta Title đề xuất (59 ký tự đo bằng đếm ký tự): `Truck Mount Solution Hose | High Pressure Hoses | TMF Store`
- Meta Description đề xuất (143 ký tự, không có số điện thoại, có brand-model): `Shop truck mount solution hose in 50 and 100 ft lengths: Hydro-Force Pro, Parker Parflex and TMF Hi-Flo 2 Supra Flex. Order from the TMF Store.`
  Ghi chú: không nêu 150 ft vì biến thể hết hàng; không nêu "quick connects" vì Parker không nêu đầu nối. Meta description hiện tại trong `url_list.csv` là bản chung ("Browse our range").
- Quy tắc dấu: chỉ gạch nối `-`, không em dash. Từ khóa chính: tối thiểu 2 lần mỗi 1.000 từ, có ở meta title, meta description, ít nhất một H2, câu đầu intro (đã đặt).

### G. Link plan (anchor và vị trí)
| Anchor | URL | Vị trí | Trạng thái |
|---|---|---|---|
| Hydro-Force Pro Solution Hose 50 Feet | /products/hydro-force-pro-solution-hose-50-feet | Shop by length | trong site_urls |
| Parker Parflex Truckmount Solution Hose Blue 50' | /products/parker-parflex-truckmount-solution-hose-blue-50 | Shop by length | trong site_urls |
| Hydro-Force Pro Solution Hose 100 Feet | /products/hydro-force-pro-solution-hose-100-feet | Shop by length | trong site_urls |
| TMF Hi-Flo 2 Supra Flex Solution Hose | /products/tmf-hi-flo-2-supra-flex-hose-carpet-cleaning | Shop by length | trong site_urls |
| Quick Connects Hydro-Force Female | /products/quick-connects-hydro-force-female | Fitment | cần mở listing |
| hoses and accessories | /collections/hoses-accessories | Intro | chưa mở, chưa đếm |
| vacuum hoses | /collections/vacuum-hoses | FAQ 7 | chưa mở, chưa đếm |
| hose cuffs | /collections/hose-cuffs | Fitment hoặc FAQ | chưa mở, chưa đếm |
| military pricing / TMF Rewards | /pages/military, /pages/loyalty | Why Buy | từ brand facts, kiểm 200 |
Không self-link; mỗi link một lần. Blog: xem 1c.

## Rủi ro và việc thiếu
1. Gate 1 chưa đạt vì không mở được trang live. Phải đối chiếu live trước khi viết.
2. Rating và số review không có trong export: [CẦN SỐ LIỆU]. Không viết "highly rated".
3. 10 trong 14 sản phẩm của collection chưa có dữ liệu.
4. Không có blog hose đủ điều kiện.
5. Dữ liệu export là giả định (test_data: yes); bản giao khách phải dùng dữ liệu thật.

DỪNG ở Step 4: chờ người duyệt outline trước khi viết (seo-content-draft).
