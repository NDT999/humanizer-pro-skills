# Humanize Vietnamese Pro — Danh mục tham chiếu (29 mẫu & Thang điểm)

Tài liệu tham chiếu chi tiết cho `humanize-vietnamese-pro`: 29 dấu hiệu văn AI & văn dịch máy trong tiếng Việt, hộp công cụ biến thiên cú pháp & ma trận `zero-expansion`, và thang điểm AI-ness 0–100.

> Các mục ghi *yếu nếu đứng một mình* chỉ cần can thiệp khi đi kèm dấu hiệu khác trong cùng đoạn hoặc khi chạy chế độ `audit`. Một từ xuất hiện đơn lẻ chưa kết luận được văn bản do AI viết.

---

## A. Dẫn dắt thay vì nói thẳng

### 1. Không chỉ X, mà còn Y
Cảnh giác với *"không chỉ X mà còn Y"*, *"không đơn thuần là"*, *"thay vì X, hãy Y"*, hoặc câu trước phủ nhận một giả định không ai đặt ra. Bỏ vế phủ định giả tạo; chỉ giữ khi đính chính thật hoặc hai vế đều có thông tin mới.
- **Trước:** Đây không chỉ là một chiếc chìa khóa mới. Đây là một cột mốc. Lần đầu tiên, tôi có một không gian của riêng mình.
- **Sau:** Chiếc chìa khóa này mở căn nhà đầu tiên tôi ở một mình.
- **Giữ lại:** Chúng tôi không làm mất bản sao lưu. Chúng tôi làm mất khóa giải mã.

### 2. Câu chốt đạo lý một dòng và câu cụt kịch tính
Cắt câu tổng kết lặp lại ý vừa nêu (*"Đó mới là chiến thắng thực sự"*, *"Hãy ngẫm nghĩ về điều đó"*, *"Tóm lại / Sau tất cả..."*). Gộp chuỗi câu cụt lặp lại về một hành động rõ ràng. Sau một ví dụ cụ thể, dừng lại luôn thay vì đặt tên cho bài học.
- **Trước:** Tôi gọi báo tin trúng tuyển cho chị gái. Chị hét lớn đến mức tôi phải đưa điện thoại ra xa tai. Đó chính là sức mạnh của sự ủng hộ từ gia đình.
- **Sau:** Lúc tôi gọi báo tin đậu việc, chị gái hét to đến mức tôi phải đưa điện thoại ra xa tai.
- **Trước:** Máy in kẹt giấy. Rồi lại kẹt. Và kẹt nữa. Chỉ trong mười phút.
- **Sau:** Máy in kẹt giấy ba lần trong mười phút.

### 3. Ẩn dụ triết lý sáo rỗng
Cảnh giác với *"về bản chất"*, *"cốt lõi của vấn đề"*, *"tiền đề của"*, *"kiến trúc của"*, *"huyết mạch của"*. Giữ ẩn dụ thật sự giúp dễ hiểu; thay ẩn dụ lên gân bằng sự việc cụ thể.
- **Trước:** Niềm tin là tiền tệ của làm việc từ xa. Về bản chất, đó là việc giữ cam kết xuyên múi giờ.
- **Sau:** Chúng ta làm việc lệch múi giờ. Tôi trông cậy vào việc bạn làm đúng phần đã hứa trong lúc tôi đang ngủ.

### 4. Mào đầu dàn dựng trước khi vào ý
Cắt câu thông báo sáo rỗng: *"Tôi rất vui mừng được chia sẻ"*, *"Hãy cùng đi sâu vào"*, *"Sự thật là"*, *"Điều ít ai nói với bạn là..."*. Gọi thẳng tên vấn đề.
- **Trước:** Đây là điều bạn cần biết. Dùng chung thư mục build giúp tiết kiệm dung lượng. Nhưng phần ít ai nói tới là gì? Một nhánh code có thể chạy nhầm mã của nhánh khác.
- **Sau:** Dùng chung thư mục build tiết kiệm dung lượng, nhưng một nhánh code có thể chạy nhầm mã của nhánh khác.

### 5. Tự dựng đối thủ để phản biện
Cắt các phản biện giả không ai nêu (*"Tôi không nói rằng..."*, *"Đừng hiểu nhầm ý tôi..."*, *"Một số người có thể cho rằng..."*). Giữ lại đánh đổi thực tế người đọc đang cân nhắc.
- **Trước:** Tôi không nói tài liệu hướng dẫn không quan trọng. Bạn có thể phân loại vấn đề theo cách khác, nhưng câu hỏi đặt ra là liệu agent có dùng được chỉ dẫn đó khi hành động hay không.
- **Sau:** Liệu agent có dùng được chỉ dẫn đó ngay lúc hành động không?
- **Giữ lại:** Khởi động lại dịch vụ sẽ làm rớt toàn bộ phiên đang hoạt động, nên chúng tôi xoay vòng token trực tiếp.

---

## B. Nhịp điệu máy móc & Bộ tứ dịch máy Anh–Việt

### 6. Bộ ba ép buộc (Forced triads)
Kiểm tra từng phần tử trong cụm ba xem có mang ý độc lập không. Giữ ba ý thật; cắt từ đệm thêm vào cho "tròn tai" (*nhanh chóng, hiệu quả và bền vững*; *kết nối, hợp tác và cộng đồng*).
- **Trước:** Buổi workshop mang lại sự kết nối, hợp tác và cộng đồng. Mỗi người mang một bản nháp đến để đọc chéo cho bạn đồng hành.
- **Sau:** Mang một bản nháp đến workshop. Bạn sẽ đổi bài với một người khác, đọc bài của họ và có người góp ý lại cho bài của mình.

### 7. Lặp cấu trúc mở câu
Khi nhiều câu liên tiếp mở đầu giống hệt nhau một cách máy móc, hãy gộp câu hoặc đổi sang mở bằng hành động. Chỉ giữ lặp đầu câu khi tạo nhịp tu từ có chủ ý.
- **Trước:** Cô kiểm tra địa chỉ. Cô kiểm tra số nhà trên cửa. Cô gõ cửa.
- **Sau:** Cô đối chiếu địa chỉ với số nhà trên cửa rồi mới gõ.

### 8. Lạm dụng dấu gạch ngang (`—`) hoặc dấu câu đơn điệu
Khi `—` nối quá nhiều mệnh đề, đổi sang dấu phẩy, dấu chấm, ngoặc đơn hoặc từ nối rõ nghĩa. Ngược lại, tránh chuỗi câu phẳng chỉ có duy nhất dấu phẩy/dấu chấm mà thiếu nhịp nghỉ tự nhiên. Giữ nguyên `—` / `–` trong trích dẫn, mã nguồn, URL và khoảng số (`20–25 °C`, `trang 12–18`). *Yếu nếu đứng một mình.*
- **Trước:** Chính sách này — được công bố không báo trước — ảnh hưởng đến hàng nghìn lao động — và có hiệu lực ngay hôm nay.
- **Sau:** Chính sách công bố bất ngờ này có hiệu lực từ hôm nay và ảnh hưởng đến hàng nghìn lao động.

### 9. Chồng chất từ rào đón
Gộp các cụm rào đón thừa (*"có thể phần nào cho thấy khả năng..."*, *"dường như có xu hướng..."*). Giữ nguyên mức độ bất định thực tế, điều kiện pháp lý và cảnh báo an toàn. *Yếu nếu đứng một mình.*
- **Trước:** Có thể phần nào lập luận rằng cuộc khảo sát dường như gợi ý lợi nhuận đang tăng.
- **Sau:** Khảo sát cho thấy lợi nhuận có thể đang tăng.

### 10. Bộ tứ dịch máy Anh–Việt (Translationese / Calques)
Tiếng Việt là ngôn ngữ đơn lập, thiên về động từ và câu chủ động ngắn gọn. Ưu tiên xử lý 4 lỗi kinh điển:

| Lỗi dịch máy | Nguyên nhân từ tiếng Anh | Ví dụ lỗi | Sửa tự nhiên |
|---|---|---|---|
| **`một cách + tính từ`** | Dịch trạng từ `-ly` | Hoàn thành dự án *một cách xuất sắc* | Hoàn thành xuất sắc dự án |
| **`việc + động từ`** | Danh hóa mệnh đề (`The ...ing / To ...`) | *Việc* áp dụng công nghệ mới giúp tăng năng suất | Áp dụng công nghệ mới giúp tăng năng suất |
| **`được / bị` vô tri** | Dịch cứng `be + V3` | Cuốn sách này *được* viết bởi tác giả X | Tác giả X viết cuốn sách này |
| **Danh từ hóa `sự / quá trình / tính` + `tiến hành / thực hiện`** | Dịch hậu tố `-tion / -ment / -ity` | *Tiến hành sự đánh giá* về *quá trình phát triển* | Đánh giá dự án phát triển ra sao |

Ngoài ra, loại bỏ mở bài rập khuôn *"Nó là điều quan trọng để..."*, *"Trong thế giới ngày nay..."*.

### 11. Câu bị động giấu chủ thể
Tiếng Việt dùng *"bị"* cho điều không mong muốn, *"được"* cho điều tích cực, và ưu tiên gọi thẳng người thực hiện khi cần rõ trách nhiệm. *Yếu nếu đứng một mình.*
- **Trước:** Một lỗi đã được phát hiện từ phía hệ thống và bạn đã bị tính phí hai lần. Khoản hoàn tiền đã được thực hiện hôm nay.
- **Sau:** Bên mình lỡ tính phí bạn hai lần. Rất xin lỗi bạn, khoản tiền thừa đã được hoàn lại hôm nay.

---

## C. Thổi phồng và mượn uy tín

### 12. Từ vựng AI dùng theo cụm (Co-Occurrence Clusters)
Cảnh giác khi thấy một cụm dày đặc các từ nối và tính từ khen chung chung (theo nguyên lý đồng xuất hiện từ Kobak et al., 2025): *đáng chú ý là, bên cạnh đó, đóng vai trò then chốt, bước ngoặt, kỷ nguyên mới, tối ưu hóa, nâng tầm, đột phá, liền mạch, toàn diện, sâu sắc, bức tranh toàn cảnh, minh chứng sống động, tái định hình*. *Yếu nếu đứng một mình.*
- **Trước:** Bên cạnh đó, sự phổ biến rộng rãi của các món mì là minh chứng sống động cho dấu ấn sâu sắc của ẩm thực Ý trong bức tranh ẩm thực Somalia.
- **Sau:** Các món mì như baasto trở nên phổ biến ở Somalia từ thời thuộc địa Ý.

### 13. Thổi phồng tầm quan trọng
Không biến thay đổi nhỏ thành "cột mốc lịch sử" hoặc kịch tính hóa viễn cảnh. Giữ kế hoạch thật, giải thưởng thật, kết quả thật và chi tiết đời thường người viết tự kể.
- **Trước:** Trước đây xuất file 2 GB mất 14 phút, nay chỉ còn 11 phút. Đây là kiểu cải tiến làm thay đổi cách cả đội ngũ nghĩ về công việc.
- **Sau:** Xuất file 2 GB giờ mất 11 phút thay vì 14 phút.

### 14. Liên kết mơ hồ
Nêu rõ quan hệ thực tế thay cho *"gắn liền với"*, *"liên quan đến"*, *"tham gia vào"* khi đã biết. Giữ cách nói chung nếu nghiên cứu chỉ xác định tương quan.
- **Trước:** Từ năm mười tuổi, tôi đã tham gia vào tiệm bánh gia đình với vai trò chịu trách nhiệm gấp hộp.
- **Sau:** Năm mười tuổi, tôi phụ gấp hộp ở tiệm bánh của nhà.

### 15. Cụm đuôi giải thích gượng
Kiểm tra vế sau *"qua đó khẳng định"*, *"từ đó phản ánh"*, *"góp phần tôn vinh"*, *"tạo điều kiện thuận lợi cho"*. Giữ hệ quả thật, bỏ suy diễn gượng.
- **Trước:** Chuyến xe buýt cuối cùng nay rời bến lúc 23:15, qua đó đáp ứng nhu cầu di chuyển của những công nhân tan ca lúc 23:00.
- **Sau:** Nếu bạn tan ca lúc 23:00, bạn có 15 phút để bắt chuyến xe buýt cuối lúc 23:15.

### 16. Văn quảng cáo sáo rỗng
Thay *"tọa lạc tại trái tim của"*, *"tầm nhìn ngoạn mục"*, *"đẳng cấp"*, *"không thể bỏ qua"* bằng những gì người đọc thực sự thấy hoặc nhận được.
- **Trước:** Nhà nghỉ duyên dáng của chúng tôi tự hào sở hữu vị trí đắc địa không đối thủ ngay đối diện bến phà.
- **Sau:** Xuống phà nhìn sang bên kia đường là thấy nhà nghỉ của chúng tôi.

### 17. Mượn uy tín mơ hồ
Khi *"các chuyên gia nhận định"*, *"nhiều nghiên cứu chỉ ra"* thay cho lập luận, nêu rõ nguồn nếu có; không có thì bỏ lời dẫn rỗng.
- **Trước:** Các chuyên gia cho rằng chữ nhỏ trên hóa đơn gây nhầm lẫn. Trong thử nghiệm của chúng tôi, bảy trên mười người bỏ sót hạn thanh toán.
- **Sau:** Chúng tôi nhờ mười người đọc thử hóa đơn thì bảy người bỏ sót hạn thanh toán in chữ nhỏ.

### 18. Tránh động từ đơn giản (*là*, *có*)
Dùng *là*, *có* thay cho *"đóng vai trò là"*, *"sở hữu"*, *"tự hào mang đến"* khi cùng nghĩa.
- **Trước:** Phòng tranh đóng vai trò là không gian trưng bày của nhóm và sở hữu bốn phòng riêng biệt.
- **Sau:** Đây là phòng tranh của nhóm, gồm bốn phòng riêng.

---

## D. Định dạng máy móc

### 19. In đậm trang trí
Bỏ kiểu in đậm từng danh từ đầu dòng khi nhãn chỉ lặp lại nội dung. Giữ lại định nghĩa, các bước thực hiện, cảnh báo và nhãn so sánh.
- **Trước:** `- **Tìm kiếm:** Tính năng tìm kiếm nay kiểm tra cả số hóa đơn.`
- **Sau:** Bạn có thể tìm theo số hóa đơn.

### 20. Tiêu đề màu mè và emoji trang trí
Bỏ tiêu đề lặp ý, đường kẻ trang trí và emoji gắn đầu mọi mục.
- **Trước:** `## 🚀 Tất cả 6 lựa chọn trên cùng một màn hình`
- **Sau:** `## So sánh 6 lựa chọn`

### 21. Dấu ngoặc kép
Theo định dạng tài liệu đích với văn bản viết mới. Bảo toàn nguyên vẹn trích dẫn trực tiếp sẵn có và dấu ngoặc gốc. *Yếu nếu đứng một mình.*

---

## E. Tàn dư từ khung chat và bản nháp

### 22. Câu xã giao của chatbot
Xóa lời chào, lời khen, lời mời hỗ trợ còn sót: *"Câu hỏi rất hay!"*, *"Bạn nói hoàn toàn đúng!"*, *"Hy vọng thông tin này hữu ích"*, *"Bạn có muốn tôi phân tích sâu hơn không?"*. Giữ lại yêu cầu thật trong thư từ.

### 23. Lời rào về giới hạn tri thức hoặc suy đoán
Xóa bình luận về mốc dữ liệu huấn luyện hoặc suy diễn động cơ từ khoảng trống thông tin.
- **Trước:** Thông tin về thời thơ ấu của bà không được công bố rộng rãi, điều này cho thấy bà thích giữ đời sống kín tiếng.
- **Sau:** Các nguồn hiện có không ghi nhận thông tin về thời thơ ấu của bà.

### 24. Câu mở đầu lặp lại tiêu đề
Dưới tiêu đề "Thời gian hoạt động", bỏ câu *"Thời gian hoạt động rất quan trọng."* Đi thẳng vào thông tin mới.

### 25. Kể lể về chính tài liệu
Cắt *"Bảng dưới đây so sánh..."*, *"Được tổng hợp từ..."* nếu không giúp ích. Giữ nguồn gốc dữ liệu, phương pháp tái lập và quy ước đọc bảng. *Yếu nếu đứng một mình.*

---

## F. Viết sai đối tượng đọc

### 26. Giải thích lại điều người đọc đã biết
Trong thư/phản hồi, đưa quyết định hoặc đáp án lên đầu. Cắt bối cảnh người đọc tự cung cấp; giữ bằng chứng và việc cần làm tiếp theo.
- **Trước:** Như bạn đã biết, chúng ta thống nhất 99% yêu cầu phải dưới 400 ms. Nay đã có kết quả. Trong 41.228 yêu cầu, 99,4% dưới 400 ms. Vì vậy hôm nay có thể phát hành.
- **Sau:** Hôm nay phát hành được rồi. Trong 41.228 yêu cầu, 99,4% chạy dưới 400 ms, vượt mục tiêu 99%.

---

## G. Đặc trưng nghiên cứu bổ sung cho tiếng Việt

### 27. Phạm vi giả (False Ranges)
Cảnh giác với kiểu mở rộng giả tạo *"Từ những buổi gặp nhỏ đến các chiến dịch toàn cầu"* không xác định rõ ranh giới thật. Nêu thẳng đối tượng thực tế.
- **Trước:** Từ sinh viên mới ra trường đến các tập đoàn đa quốc gia, nền tảng này thay đổi cách mọi người làm việc.
- **Sau:** Sinh viên mới ra trường và nhóm nhân sự doanh nghiệp đều dùng nền tảng này để chia sẻ tài liệu.

### 28. Cấu trúc Bánh kẹp (Sandwich) & Cân bằng hai mặt rỗng
Phá khuôn mẫu: mở bài khái quát (*"Trong bối cảnh hiện nay..."*) → liệt kê đúng 3 ý (*Thứ nhất, Thứ hai, Thứ ba*) → kết bài tóm tắt (*"Tóm lại..."*). Cắt công thức *"Mặc dù X mang lại nhiều lợi ích, tuy nhiên chúng ta vẫn phải đối mặt với một số thách thức nhất định..."* khi không nêu thách thức hay số liệu cụ thể.
- **Trước:** Mặc dù làm việc từ xa mang lại nhiều lợi ích lớn, tuy nhiên doanh nghiệp vẫn cần đối mặt với một số thách thức nhất định.
- **Sau:** Làm việc từ xa giúp giảm thời gian đi lại, nhưng nhân sự mới khó hòa nhập nếu thiếu phản hồi trực tiếp từ đồng nghiệp.

### 29. Lạm dụng đại từ nhân xưng & Lệch thanh điệu Hán-Việt
- **Lược chủ ngữ/đại từ tự nhiên:** Do cú pháp tiếng Anh, AI thường lặp dày đặc *nó, họ, bạn, điều này*. Trong tiếng Việt, lược bớt khi ngữ cảnh đã rõ giúp câu thoáng và tự nhiên hơn.
- **Cân bằng Hán-Việt / Thuần Việt:** Tránh nhồi từ Hán-Việt nặng nề, sách vở vào bài blog, email hoặc mạng xã hội (*sử dụng phương thức* → *dùng cách*, *triển khai thực hiện* → *làm / chạy*, *đối diện với sự gia tăng* → *tăng lên*).
- **Trước:** Họ đã cập nhật ứng dụng của họ. Điều này giúp họ tiết kiệm thời gian của họ khi sử dụng phương thức mới.
- **Sau:** Nhóm vừa cập nhật ứng dụng, tiết kiệm đáng kể thời gian thao tác.

---

## Hộp công cụ Biến thiên cú pháp & Burstiness tiếng Việt

| Phép biến đổi | Tác động cấu trúc | Tương thích `zero-expansion` |
|---|---|---|
| **Tách câu (Clause Split)** | Chia câu phức dài thành hai câu ngắn hơn | ✅ Giữ (0 hoặc −1 từ) |
| **Gộp câu (Sentence Fusion)** | Nối hai câu cụt liền kề thành câu mượt hơn | ⚖️ Cân nhắc (để ý từ nối) |
| **Đảo chủ–bị động (Voice Inversion)** | Chuyển `được/bị` vô tri ↔ chủ động rõ chủ thể | ✅ Giữ (±0–2 từ) |
| **Đưa trạng ngữ lên đầu (Topicalization)** | Chuyển trạng từ thời gian/nơi chốn lên đầu câu | ✅ Giữ (0 từ) |
| **Đảo trật tự thông tin** | Đưa kết quả/hệ quả lên trước nguyên nhân | ✅ Giữ (0 từ) |
| **Chuyển đổi danh–động từ** | Bỏ `sự/việc/quá trình`, trả về động từ | ✅ Giữ (giảm từ thừa) |
| **Thay từ 1:1** | Đổi từ mơ hồ sang từ cụ thể đúng ngữ cảnh | ✅ Giữ (0 từ) |
| **Chêm từ nối** | Thêm *Tuy nhiên / Hơn nữa / Do đó* | ❌ Tắt khi `zero-expansion` |
| **Chêm mệnh đề giải thích** | Thêm phần chú thích/bổ sung dài | ❌ Tắt khi `zero-expansion` |
| **Câu chuyển đoạn** | Thêm câu nối chủ đề giữa các đoạn | ❌ Tắt khi `zero-expansion` |

---

## Thang điểm AI-ness tiếng Việt (0–100) — Dùng ở chế độ `audit`

Điểm càng thấp = càng tự nhiên. Chấm 5 tiêu chí (mỗi tiêu chí 0–20 điểm):

| Tiêu chí | Tối đa | Yếu tố làm tăng điểm |
|---|---|---|
| 1. Dẫn dắt & Sáo ngữ | 20 | *Không chỉ... mà còn...*, câu chốt đạo lý, phạm vi giả, cân bằng hai mặt rỗng |
| 2. Nhịp điệu, Burstiness & Cấu trúc | 20 | Câu đều 25–30 từ, cấu trúc bánh kẹp, lặp mở câu, nhồi từ nối cơ học |
| 3. Thổi phồng & Bộ tứ dịch máy | 20 | Cụm từ AI đồng xuất hiện, `một cách/việc/được-bị/sự-quá trình`, Hán-Việt lệch ngữ cảnh |
| 4. Định dạng & Tàn dư chatbot | 20 | In đậm trang trí, emoji đầu mọi tiêu đề, câu xã giao chatbot, rác Unicode ẩn |
| 5. Giọng văn, Xưng hô & Người đọc | 20 | Lệch xưng hô, lặp đại từ *nó/họ/điều này*, giải thích lại điều người đọc đã biết |

**Thang phân loại:** `0–15` Tự nhiên như người viết | `16–35` Nhẹ dấu AI | `36–65` Rõ dấu AI | `66–100` Đậm đặc văn AI.

### Mẫu báo cáo `audit`
```markdown
### Báo cáo kiểm toán AI-ness
- **Điểm AI-ness:** `[Trước]/100` → `[Sau]/100` (`[Phân loại]`)
- **Số từ:** `[Trước]` → `[Sau]` (`[Chế độ: natural | zero-expansion]`)
- **Dọn Unicode:** `[Đã xóa X ký tự ẩn; chuẩn hóa Y dấu cách đặc biệt | Không có]`

### Các lỗi chính đã sửa
- `[Mẫu #]` Mô tả ngắn gọn thay đổi

### Gợi ý chèn chất liệu sống (tùy chọn — người viết tự bổ sung)
- 1–2 vị trí nên tự thêm số liệu thật, tên địa phương, ví dụ hoặc góc nhìn cá nhân để bài bớt chung chung.
```

---

## Nguồn tham khảo
- [`blader/humanizer`](https://github.com/blader/humanizer) (v5.0.0, MIT License)
- [`Turnitout-Humanizer`](https://github.com/AhmadHassan-BTed/Turnitout-Humanizer) (biến thiên cú pháp, burstiness, khóa số từ)
- Kobak et al. (2025), *Science Advances* (từ vựng dư thừa, đồng xuất hiện theo cụm, vùng nóng diễn giải)
- *ViDetect* (`arXiv:2405.03206`), *VietBinoculars* (`arXiv:2509.26189`), *VietAIDetector* & VLSP (nghiên cứu phát hiện văn AI tiếng Việt)
- Madaan et al., *Self-Refine* (tự kiểm chứng phản biện để phá *self-bias*)
- Ngôn ngữ học hậu biên tập dịch máy Anh–Việt (Bộ tứ *một cách – việc – được/bị – danh từ hóa*)
