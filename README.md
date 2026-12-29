# Humanizer-VietAcademic

Skill cho AI agent, dùng để sửa văn học thuật tiếng Việt bị giọng AI hoặc giọng dịch từ tiếng Anh, tiếng Trung. Skill viết lại cho tự nhiên và giữ nguyên dữ kiện, số liệu, trích dẫn cùng mức chắc chắn của bản gốc.

**Trước:**
> Mô hình Transformer đóng vai trò vô cùng quan trọng, đánh dấu một bước ngoặt mang tính cách mạng trong quá trình xử lý ngôn ngữ tự nhiên. Theo các chuyên gia, đây là chiếc chìa khóa vạn năng mở ra một kỷ nguyên mới đầy hứa hẹn. Hệ thống xác thực — vốn được phát triển bởi nhóm tác giả dựa trên chuẩn OAuth 2.0 — cho phép phân quyền người dùng một cách tối ưu vượt trội. Bạn có thể thấy nó đạt độ chính xác 94.7% trên tập kiểm thử [1]. Bên cạnh những kết quả đạt được, đề tài vẫn còn tồn tại một số hạn chế nhất định như mới thử nghiệm trên 2.000 mẫu và chưa đánh giá trong điều kiện thiếu sáng. Trong thời gian tới, chúng tôi sẽ tiếp tục hoàn thiện để hướng tới tương lai tươi sáng.

**Sau:**
> Mô hình Transformer được dùng trong xử lý ngôn ngữ tự nhiên. Hệ thống xác thực do nhóm tác giả phát triển dựa trên chuẩn OAuth 2.0, cho phép phân quyền người dùng và đạt độ chính xác 94,7% trên tập kiểm thử [1]. Đề tài mới thử nghiệm trên 2.000 mẫu và chưa đánh giá trong điều kiện thiếu sáng.

## Cài đặt

**Skills CLI**, dùng cho nhiều agent. Bỏ `--global` nếu chỉ cài cho dự án hiện tại:
```bash
npx skills add kasowoies/humanizer-VietAcademic --global
npx skills update humanizer-viet-academic --global   # cập nhật
```

**Claude plugin**, cần Claude Code 2.1.142 trở lên:
```text
/plugin marketplace add kasowoies/humanizer-VietAcademic
/plugin install humanizer@humanizer
```

**Claude Desktop:** tải repo dạng ZIP rồi tải lên ở mục Skills.

**Thủ công:** chép cả thư mục repo vào thư mục skills của agent. Đừng chỉ chép `SKILL.md`, vì skill còn đọc `references/` và `patterns/`.

## Cách dùng

Gọi `/humanizer-viet-academic` (bản plugin là `/humanizer:humanizer-viet-academic`) rồi dán văn bản, hoặc nhắn bình thường:
```text
Sửa đoạn này theo văn phong học thuật tiếng Việt: [đoạn văn]
Sửa văn phong trong file chapters/chapter2.md
```

- **Dán văn bản:** nhận lại bản đã sửa. Muốn xem lỗi thì yêu cầu "liệt kê các lỗi đã sửa" hoặc "chỉ nhận xét, đừng sửa".
- **Sửa file:** skill chỉ sửa văn xuôi rồi tóm tắt thay đổi.
- **Thiếu nguồn hoặc câu mơ hồ:** skill nhận xét hoặc hỏi lại, không tự bịa thêm.
- **Văn bản đã ổn:** skill giữ nguyên.

## Học giọng văn của bạn

Skill có thể học từ bài bạn đã viết. Tạo folder sau ở thư mục gốc của dự án, rồi bỏ file `.md`, `.txt` hoặc `.tex` vào:
```text
humanizer-samples/
├── own/         # bài do chính bạn viết, để học giọng riêng
└── reference/   # bài của người khác, để học chuẩn của ngành
```

Sau đó nhắn "Học giọng văn từ bài mẫu của mình". Skill ghi `voice-profile.md` và chỉ áp dụng sau khi bạn xác nhận.

- Chỉ bỏ bài chắc chắn do người viết, nên có từ hai bài trở lên.
- Đừng để bài trong folder `samples/` đi kèm skill, vì cập nhật có thể làm mất bài.
- Dự án công khai thì thêm `humanizer-samples/` vào `.gitignore`.

Chi tiết ở [samples/README.md](samples/README.md).

**Muốn tự viết luật riêng?** Tạo một skill giọng văn đặt cạnh humanizer, ghi các cặp trước và sau lấy từ chỗ bạn sửa tay, cùng danh sách chữ nên dùng và nên tránh. Ghi rõ rằng luật riêng thắng khi hai bên khác nhau. Chỉ thêm luật khi một hướng sửa văn phong lặp lại từ hai lần, và đừng sửa thẳng vào skill này vì lần cập nhật sau sẽ ghi đè.

## Nguyên tắc

> Nối các mệnh đề phụ thuộc nhau, tách câu khi một câu ôm quá hai ý.

- Không dùng gạch ngang hay dấu chấm phẩy giữa câu. Dùng từ nối hoặc tách câu.
- Bỏ "được ... bởi" và cách xưng "bạn" trong văn học thuật.
- Dùng ngoặc kép cong `“ ”` và dấu phẩy thập phân `94,7%`.
- Giữ nguyên trích dẫn, công thức, phép so sánh và mức chắc chắn.

## Bộ 43 pattern

Bộ pattern dựa trên [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) của Wikipedia và quy chuẩn văn học thuật tiếng Việt.

<details>
<summary>Xem cả 43 pattern kèm ví dụ</summary>

### Nhóm nội dung

| # | Pattern | Trước khi sửa | Sau khi sửa |
|---|---------|--------|-------|
| 1 | **Thổi phồng tầm quan trọng và di sản** | "đánh dấu bước ngoặt mang tính cách mạng trong quá trình nhận diện hình ảnh..." | "được đề xuất vào năm 2021 nhằm phục vụ bài toán nhận diện hình ảnh" |
| 2 | **Kể tên mơ hồ để tạo uy tín** | "được nhiều chuyên gia đầu ngành nhắc đến, trong đó LeCun et al. [1] phân tích chi tiết khả năng hội tụ" | "LeCun et al. [1] phân tích chi tiết khả năng hội tụ của thuật toán này" |
| 3 | **Phân tích hời hợt với mệnh đề rỗng** | "qua đó thể hiện sự quan tâm sâu sắc và góp phần nâng cao trải nghiệm" | "để tăng cường bảo mật tài khoản" |
| 4 | **Ngôn ngữ quảng cáo, thương mại** | "cung cấp kiến trúc vi dịch vụ vô cùng mạnh mẽ và hoàn hảo, giúp giảm độ trễ xử lý dữ liệu" | "sử dụng kiến trúc vi dịch vụ để giảm độ trễ xử lý dữ liệu" |
| 5 | **Nguồn trích dẫn mập mờ** | "Theo các chuyên gia, chuyển lên đám mây là tất yếu. Trong khảo sát ở mục 4, 34 trên 40 doanh nghiệp đã chuyển" | "Trong khảo sát ở mục 4, 34 trên 40 doanh nghiệp đã chuyển hạ tầng lên đám mây" |
| 6 | **Công thức sáo rỗng trong các phần bắt buộc** | "vẫn còn một số hạn chế nhất định như mới thử nghiệm trên 2.000 mẫu... sẽ tiếp tục hoàn thiện" | "Đề tài mới thử nghiệm trên 2.000 mẫu" |

### Nhóm ngôn ngữ và ngữ pháp

| # | Pattern | Trước khi sửa | Sau khi sửa |
|---|---------|--------|-------|
| 7 | **Lạm dụng từ ngữ AI đặc trưng** | "bức tranh toàn cảnh... đi sâu vào... kiến tạo nền tảng vững chắc" | "phân tích tổng quan thị trường bán dẫn để làm cơ sở cho việc hoạch định chính sách" |
| 8 | **Tránh dùng từ 'là' và 'có'** | "PostgreSQL đóng vai trò là hệ quản trị cơ sở dữ liệu..." | "PostgreSQL là hệ quản trị cơ sở dữ liệu quan hệ mã nguồn mở" |
| 9 | **Cặp cấu trúc đối xứng lặp lại** | "không chỉ giúp tối ưu bộ nhớ mà còn tăng tốc... không chỉ xử lý số liệu mà còn..." | "tối ưu bộ nhớ, tăng tốc độ thực thi và hỗ trợ phân tích ngữ nghĩa" |
| 10 | **Gượng ép ghép nhóm bộ ba, bộ bốn** | "đảm bảo tính trực quan, tính dễ hiểu, tính rõ ràng và tính bảo mật" | "trực quan và bảo mật" |
| 11 | **Đổi tên gọi tùy tiện và lặp đầu câu** | "tác giả... người viết... nhà nghiên cứu luân phiên trong cùng đoạn" | Dùng nhất quán một danh xưng ("nhóm nghiên cứu") |
| 12 | **Phạm vi giả định 'từ X đến Y'** | "khảo sát từ cấu trúc vi mạch bán dẫn đến chính sách kinh tế vĩ mô" | "khảo sát cấu trúc vi mạch bán dẫn và chính sách kinh tế vĩ mô" |
| 13 | **Bị động dịch thô và sai đại từ xưng hô** | "Dữ liệu được thu thập bởi hệ thống. Bạn có thể thấy nó hoạt động..." | "Hệ thống thu thập dữ liệu rất nhanh" |
| 14 | **Dịch thô thuật ngữ sang từ lệch ngành** | "Tổng quan y văn cho thấy khoảng trống trong y văn về khả năng diễn giải" | "Tổng quan tài liệu cho thấy các nghiên cứu trước còn bỏ ngỏ khả năng diễn giải" |

### Nhóm văn phong và trình bày

| # | Pattern | Trước khi sửa | Sau khi sửa |
|---|---------|--------|-------|
| 15 | **Dấu gạch ngang và chấm phẩy giữa câu (— / – / ;)** | "Mô hình đạt độ chính xác 95%; thời gian huấn luyện giảm 30%." | "Mô hình đạt độ chính xác 95% và thời gian huấn luyện giảm 30%." |
| 16 | **Lạm dụng in đậm (Bold)** | "Mô hình **Transformer** sử dụng cơ chế **Self-Attention**..." | "Mô hình Transformer sử dụng cơ chế Self-Attention..." |
| 17 | **Danh sách gạch đầu dòng in đậm tiêu đề** | "- **Hiệu năng:** Tăng 20%.\n- **Chi phí:** Tiết kiệm 15%." | "Tốc độ xử lý tăng 20% và tài nguyên phần cứng tiết kiệm được 15%" |
| 18 | **Viết hoa kiểu Title Case ở tiêu đề** | "## Phân Tích Hiệu Năng Của Thuật Toán" | "## Phân tích hiệu năng của thuật toán" |
| 19 | **Sử dụng Emoji và biểu tượng trang trí** | "💡 **Kết quả chính:** Đạt 95%" | "Mô hình đạt độ chính xác 95%" |
| 20 | **Dấu ngoặc kép thẳng** | `gọi là "học sâu"` | `gọi là “học sâu”` |
| 21 | **Diễn giải nhét trong ngoặc đơn** | "kỹ thuật Top-k (chỉ giữ lại k từ có xác suất cao nhất)" | "kỹ thuật Top-k, chỉ giữ lại k từ có xác suất cao nhất" |
| 22 | **Chỉ mục tham chiếu để trong ngoặc** | "số lần lặp thí nghiệm (mục 3.2)" | "số lần lặp thí nghiệm trình bày ở mục 3.2" |

### Nhóm dấu vết chatbot

| # | Pattern | Trước khi sửa | Sau khi sửa |
|---|---------|--------|-------|
| 23 | **Lời chào và xã giao của Chatbot** | "Chắc chắn rồi! Dưới đây là phần mở đầu... Chương này trình bày kiến trúc hệ thống... Hy vọng hữu ích cho bạn!" | "Chương 3 trình bày kiến trúc hệ thống và quy trình xử lý dữ liệu" |
| 24 | **Tuyên bố giới hạn tri thức và phỏng đoán** | "Chưa công bố công khai, nhiều khả năng nhóm tác giả đã áp dụng nén..." | "Thông tin chi tiết về thuật toán chưa được công bố" |
| 25 | **Giọng điệu nịnh nọt, tán đồng thái quá** | "Câu hỏi của bạn rất hay! Bạn hoàn toàn đúng khi nhận định rằng chi phí phần cứng là một rào cản lớn" | "Chi phí phần cứng là một rào cản lớn" |

### Nhóm sáo rỗng và rào đón

| # | Pattern | Trước khi sửa | Sau khi sửa |
|---|---------|--------|-------|
| 26 | **Cụm từ đệm rườm rà** | "Nhằm mục đích để nâng cao độ chính xác, việc áp dụng mô hình là cần thiết" | "Để nâng cao độ chính xác, cần áp dụng mô hình" |
| 27 | **Từ ngữ rào đón, thiếu dứt khoát** | "Kết quả phần nào có thể xem là tương đối khả quan ở mức độ nhất định" | "Kết quả thử nghiệm tương đối khả quan" |
| 28 | **Kết bài lạc quan sáo rỗng** | "Tương lai tươi sáng đang mở ra cho ngành AI với những bước tiến vượt bậc" | Kết bài bằng kết quả hoặc hướng nghiên cứu có sẵn trong bài |
| 29 | **Động từ phụ tiếng Trung & thành ngữ sáo ngữ** | "tiến hành thực hiện việc phân tích đối với các mẫu dữ liệu" | "phân tích các mẫu dữ liệu thu thập được" |
| 30 | **Lên gân triết lý, giả vờ hé lộ chân lý** | "Vấn đề cốt lõi thực chất nằm ở chỗ các vi dịch vụ giao tiếp qua mạng có độ trễ cao" | "Các vi dịch vụ giao tiếp qua mạng có độ trễ cao" |
| 31 | **Thông báo sắp trình bày điều gì** | "Hãy cùng tìm hiểu giao thức TCP. Giao thức này đảm bảo truyền dữ liệu tin cậy..." | "Giao thức TCP đảm bảo truyền dữ liệu tin cậy qua cơ chế bắt tay ba bước" |
| 32 | **Lặp lại tiêu đề ngay câu đầu tiên** | "### 3.1. Kiến trúc hệ thống\nKiến trúc hệ thống đóng vai trò quan trọng..." | Trình bày trực tiếp nội dung kiến trúc ngay dưới tiêu đề |
| 33 | **Mô tả phiên bản cũ hoặc nhật ký làm việc** (giờ chạy, số lần gửi lại, chữ nội bộ) | "Hàm này được viết lại để dùng bảng băm O(1), thay cho cách tiếp cận cũ tốn O(n²)" | "Hàm dùng bảng băm với độ phức tạp tìm kiếm O(1)" |
| 34 | **Câu cụt kịch tính, ngắt câu gãy khúc** | "Hệ thống không ghi nhận lỗi. Không cảnh báo. Chỉ âm thầm ghi log." | "Hệ thống không ghi nhận lỗi và không cảnh báo mà chỉ âm thầm ghi log" |
| 35 | **Ẩn dụ, ví von sáo mòn** | "Dữ liệu sạch là chiếc chìa khóa vạn năng mở ra cánh cửa thành công..." | "Mô hình học máy cần dữ liệu sạch để đạt kết quả tốt" |
| 36 | **Mở đầu bộc bạch giả tạo** | "Thành thật mà nói, việc tối ưu thời gian phản hồi là..." | "Tối ưu thời gian phản hồi là một thách thức không đơn giản" |
| 37 | **Phòng thủ, giải thích cho thắc mắc không ai hỏi** (kể cả ba lần "chứ không" trong một đoạn) | "Điều này không có nghĩa là chúng tôi phủ nhận vai trò của RDBMS, nhưng NoSQL phù hợp hơn..." | "Cơ sở dữ liệu NoSQL phù hợp hơn trong trường hợp này" |
| 38 | **Đưa phương án giả định để tự bác bỏ** | "Một phương án dễ nghĩ đến là khởi động lại dịch vụ hàng giờ, nhưng... Hệ thống giải phóng bộ nhớ tự động" | "Hệ thống giải phóng bộ nhớ tự động" |

### Nhóm giọng văn

Các lỗi này hay xuất hiện nhất khi bản viết lại được yêu cầu "học thuật hơn".

| # | Pattern | Trước khi sửa | Sau khi sửa |
|---|---------|--------|-------|
| 39 | **Nâng giọng bằng chữ văn vẻ** | "được tường minh hóa trong Bảng 4.2, song phương pháp vẫn khuyết khả năng..." | "Bảng 4.2 trình bày kết quả. Phương pháp chưa xử lý được..." |
| 40 | **Kể cách tác giả suy nghĩ thay vì nêu kết quả** | "Đọc theo hàng thì không hàng nào đạt đủ bốn tiêu chí, và chỗ trống hiện ra bằng mắt" | "Chưa thuật toán nào đáp ứng đủ cả bốn tiêu chí" |
| 41 | **Ẩn dụ tiếng Anh mặc áo tiếng Việt** | "đều chạm vào bài toán... không kỹ thuật nào phủ hết... được thả vào" | "đều giải quyết một phần bài toán... chưa giải quyết đầy đủ... được đưa vào" |
| 42 | **Câu chỉ tóm lại hoặc trỏ mục** | "giảm số lần đọc đĩa từ 40 xuống 5. Như vậy, bộ nhớ đệm giúp giảm số lần đọc đĩa." | "giảm số lần đọc đĩa từ 40 xuống 5." |
| 43 | **Trật tự câu kiểu tiếng Anh** | "Quyết định dùng SQLite được đưa ra sau khi nhóm so sánh ba hệ quản trị" | "SQLite được chọn sau khi nhóm so sánh ba hệ quản trị" |

</details>

## Linter

Linter bắt lỗi cơ học và không tự sửa văn bản. Chỉ cần Python 3:
```bash
python scripts/kiem_tra.py bai.md --che-do hoc-thuat
```

Các chế độ là `hoc-thuat` (mặc định), `ky-thuat`, `cong-viec` và `doi-thuong`. Lệnh trả về mã 1 khi còn lỗi nặng.

## Cấu trúc repo

| Đường dẫn | Nội dung |
|---|---|
| `SKILL.md` | Prompt chính |
| `patterns/` | Luật dạng YAML và `schema.json` |
| `references/` | Hướng dẫn chi tiết, agent chỉ đọc khi cần |
| `samples/` | Folder trống để bỏ bài mẫu |
| `benchmarks/` | `rubric.md` và bộ case `academic-cases.json` |
| `scripts/` | Linter `kiem_tra.py`, bộ đọc luật `catalog.py` và các script kiểm tra `test-kiem-tra.py`, `validate-package.py`, `validate-patterns.py`, `run-benchmark.py` |

Muốn sửa skill thì đọc [AGENTS.md](AGENTS.md) trước.

## Lịch sử phiên bản

<details>
<summary>Xem các bản phát hành</summary>

- **3.2.0**: Học giọng văn từ bài mẫu trong `humanizer-samples/`, chỉ áp dụng sau khi người dùng xác nhận.
- **3.1.0**: Sửa các ví dụ tự thêm dữ kiện và chặn số liệu bịa trong ví dụ của `SKILL.md`. Linter bớt báo oan số hàng nghìn, công thức, tên tác giả, "là một cách" và chuỗi "của". Nới luật về dấu phẩy, từ nối, "sẽ" và danh sách song song. Thêm pattern 42 và 43, mở rộng pattern 33. Dán văn bản thì chỉ trả về bản hoàn chỉnh.
- **3.0.0**: Đổi nguyên lý cốt lõi sang "nối mệnh đề phụ thuộc nhau, tách câu ôm quá hai ý". Mật độ từ nối chỉ còn là mức sàn để cảnh báo. Thêm pattern 39 đến 41. Linter đếm câu theo đoạn, bỏ qua chú thích và hàng bảng LaTeX.
- **2.14.0**: Gộp dấu chấm phẩy vào pattern 15. Thêm pattern 14 về thuật ngữ dịch lệch ngành.
- **2.13.0**: Thêm hai pattern về dấu ngoặc đơn.
- **2.12.0**: Linter đọc luật từ `patterns/*.yml`. Benchmark chấm được kết quả thật bằng `--actual`. Đưa các kiểm tra vào CI.
- **2.11.2**: Chuyển thành Humanizer-VietAcademic, thêm luật tiếng Việt, catalog YAML và benchmark.
- **2.11.1**: Thêm gói cho Claude Desktop.
- **2.11.0**: Viết lại prompt theo Plain Language.
- **1.0.0**: Bản đầu tiên.

</details>

## Ghi công và giấy phép

Repo được fork từ [blader/humanizer](https://github.com/blader/humanizer) (cấu trúc pattern và prompt gốc), kết hợp thiết kế luật và benchmark từ [vietnamese-humanizer](https://github.com/longhang2004/vietnamese-humanizer) của longhang2004. Cả hai dùng giấy phép MIT.

Giấy phép MIT, xem [LICENSE](LICENSE).
