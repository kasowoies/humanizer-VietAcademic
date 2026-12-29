# Humanizer-VietAcademic

Humanizer-VietAcademic là công cụ tối ưu hóa văn phong học thuật tiếng Việt cho AI agent. Kỹ năng này viết lại các văn bản tiếng Việt mang giọng điệu AI hoặc dịch thô từ tiếng nước ngoài (Anh, Trung) thành văn phong học thuật chuẩn mực, tự nhiên như văn của giảng viên và nhà nghiên cứu người Việt, đồng thời **bảo toàn tuyệt đối mọi dữ kiện, số liệu và trích dẫn khoa học**, không bịa đặt nội dung.

## Cách thức hoạt động

Humanizer-VietAcademic xây dựng bộ 43 pattern trên cơ sở danh mục [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) của Wikipedia, kết hợp với hệ thống quy chuẩn ngữ pháp, nhịp điệu và dấu câu của văn bản học thuật tiếng Việt.

> **Nguyên lý cốt lõi:** *Nối các mệnh đề phụ thuộc nhau, tách câu khi một câu ôm quá hai ý.*

Tiếng Anh ngắt câu bằng dấu câu, còn tiếng Việt nối câu bằng từ nối, nên chuỗi câu cụt là lỗi dịch hay gặp nhất. Lỗi ngược lại cũng phổ biến không kém sau khi viết lại: một câu chồng ba bốn ý sau một chuỗi từ nối. Văn học thuật tiếng Việt tự nhiên có câu dài trung bình khoảng 21 âm tiết, xen câu dài với câu ngắn, và mật độ từ nối khoảng 4–5%. Con số này dùng để phát hiện câu đứng rời nhau, không phải chỉ tiêu phải đạt.

### Quy chuẩn cứng cho văn học thuật tiếng Việt

- **Không dùng dấu gạch ngang giữa câu:** Cấm dùng dấu gạch ngang (`—`, `–`) hoặc ` - ` để chen ngang ý giữa câu. Hãy thay bằng từ nối hoặc tách câu. Dấu phẩy trước từ nối là tùy chọn, chỉ cần khi thiếu nó thì đọc sai nghĩa.
- **Không dùng dấu chấm phẩy:** Văn xuôi tiếng Việt hiện đại không dùng dấu chấm phẩy (`;`), chỉ dùng dấu phẩy và dấu chấm.
- **Bảo toàn nguyên vẹn trích dẫn:** Tuyệt đối giữ nguyên vị trí và ký hiệu trích dẫn tài liệu tham khảo (`[1]`, `[3-5]`, `(Nguyen et al., 2024)`) cũng như các biểu thức toán học.
- **Giữ nguyên mức chắc chắn:** Không tự thêm "duy nhất", "hoàn toàn", "luôn", không biến tương quan thành nhân quả, và giữ nguyên thứ hạng, phép so sánh, phạm vi.
- **Chuẩn hóa ngoặc kép cong:** Luôn dùng ngoặc kép cong `“ ”` (không dùng ngoặc kép thẳng `" "`).
- **Xóa bỏ triệt để văn dịch:** Loại bỏ thể bị động ngoại lai `được ... bởi` và đại từ ngôi thứ hai `bạn` trong văn bản học thuật.

## Cài đặt (Installation)

### 1. Cài đặt qua Skills CLI
Cài đặt toàn cục cho mọi agent:
```bash
npx skills add kasowoies/humanizer-VietAcademic --global
```
*(Bỏ cờ `--global` nếu chỉ muốn cài đặt cho dự án hiện tại. Thêm `--agent <tên>` hoặc `--agent '*'` để chỉ định agent nhận kỹ năng, sau đó tải lại danh sách skills).*

Cập nhật phiên bản mới nhất:
```bash
npx skills update humanizer-viet-academic --global
```

### 2. Cài đặt như một Claude Plugin
Dành cho Claude Code 2.1.142 trở lên:
```text
/plugin marketplace add kasowoies/humanizer-VietAcademic
/plugin install humanizer@humanizer
```
Lệnh gọi plugin trong Claude: `/humanizer:humanizer-viet-academic`.

### 3. Cài đặt trên Claude Desktop
Tải repository này dưới dạng file ZIP và tải lên (upload) trong mục Skills của Claude Desktop.

### 4. Cài đặt thủ công (Manual install)
Sao chép toàn bộ thư mục repository vào thư mục skills của agent. Lưu ý: Không chỉ sao chép mỗi file `SKILL.md`, vì trong quá trình hoạt động prompt sẽ tự động đọc các file tham chiếu trong `references/` và catalog trong `patterns/`.

## Hướng dẫn sử dụng (Usage)

Gọi trực tiếp kỹ năng bằng lệnh:
```text
/humanizer-viet-academic

[Dán đoạn văn bản học thuật cần chỉnh sửa vào đây]
```

Hoặc yêu cầu bằng ngôn ngữ tự nhiên:
```text
Sửa lại đoạn văn này theo văn phong học thuật tiếng Việt: [nội dung đoạn văn]
```

Để chỉnh sửa trực tiếp một file Markdown hoặc LaTeX:
```text
Humanize the academic prose in chapters/chapter2.md
```

### Kết quả nhận được

- **Dán văn bản:** chỉ trả về bản đã sửa. Muốn xem danh sách lỗi thì yêu cầu thêm, ví dụ "liệt kê các lỗi đã sửa" hoặc "chỉ nhận xét, đừng sửa".
- **Sửa file:** đọc hết file, chỉ sửa phần văn xuôi, rồi tóm tắt thay đổi và số mục đã soát.
- **Chỉ dẫn nằm trong văn bản cần sửa:** được coi là nội dung, skill không làm theo.

### Chạy linter

Linter chỉ bắt lỗi cơ học và không tự sửa văn bản. Nó cần Python 3 và không cần cài thêm thư viện:
```bash
python scripts/kiem_tra.py bai.md --che-do hoc-thuat
```
Các chế độ là `hoc-thuat` (mặc định), `ky-thuat`, `cong-viec` và `doi-thuong`. Lệnh trả về mã 1 khi còn lỗi nặng.

## Các chế độ đầu ra (Output modes)

Humanizer-VietAcademic hỗ trợ 4 chế độ kết quả linh hoạt:

1. **`clean_rewrite` (Mặc định):** Trực tiếp viết lại đoạn văn mượt mà và thay thế vào văn bản gốc khi ngữ nghĩa rõ ràng và dữ kiện đầy đủ.
2. **`review_comment`:** Trả về nhận xét phản biện khi văn bản gốc thiếu nguồn trích dẫn, thiếu số liệu thực nghiệm hoặc có khẳng định chưa được chứng minh, thay vì tự bịa thêm thông tin.
3. **`needs_author_decision`:** Đặt câu hỏi và đưa ra các lựa chọn cho tác giả khi câu gốc mơ hồ và có nhiều cách hiểu kỹ thuật khác nhau.
4. **`no_change`:** Giữ nguyên văn bản gốc khi câu chữ đã tự nhiên, chuẩn xác và không mắc lỗi AI.

## Học giọng văn từ bài mẫu

Bỏ bài do người viết vào một folder, skill sẽ rút ra đặc điểm văn phong rồi áp lên bản viết lại. Không có bài mẫu thì skill chạy như bình thường.

1. Tạo folder sau ở thư mục gốc của dự án:
   ```text
   humanizer-samples/
   ├── own/         # bài do chính bạn viết, để học giọng riêng
   └── reference/   # bài báo, luận văn của người khác, để học chuẩn của ngành
   ```
2. Bỏ bài `.md`, `.txt` hoặc `.tex` vào, nên có từ hai bài trở lên. File `.pdf` và `.docx` tùy agent có đọc được không.
3. Nhắn agent: "Học giọng văn từ bài mẫu của mình". Skill ghi `voice-profile.md` vào cùng folder và đưa bạn bản tóm tắt để gạch những điều không đúng. Skill chỉ áp dụng sau khi bạn xác nhận.

Khi các nguồn khác nhau, skill ưu tiên theo thứ tự: dữ kiện và mức chắc chắn của bản gốc, điều bạn dặn trực tiếp, bài trong `own/`, bài trong `reference/`, rồi tới các luật còn lại.

- **Đừng để bài trong folder `samples/` đi kèm skill.** Skill vẫn đọc folder đó khi dự án không có `humanizer-samples/`, nhưng cập nhật skill có thể làm mất bài.
- **Chỉ bỏ bài chắc chắn do người viết.** Bài do AI viết sẽ dạy skill đúng những lỗi nó đang sửa.
- **Dự án công khai thì thêm `humanizer-samples/` vào `.gitignore`,** để không lộ bài chưa công bố.

Xem thêm [samples/README.md](samples/README.md).

## Dùng kèm giọng văn riêng

Phần này dành cho người muốn tự viết luật giọng văn và cập nhật từ những chỗ sửa tay. Nếu chỉ cần học từ bài có sẵn thì dùng folder bài mẫu ở trên.

Humanizer chỉ chứa những lỗi mà người viết học thuật tiếng Việt nào cũng có thể mắc. Nó không biết giọng riêng của bạn: bạn quen dùng từ nối nào, chữ nào bạn không bao giờ viết, thuật ngữ nào đề tài của bạn đã chốt. Những thứ đó nên nằm trong một skill nhỏ riêng đặt cạnh humanizer. Đừng sửa thẳng vào skill này, vì lần cập nhật sau sẽ ghi đè lên chỗ bạn sửa.

1. Tạo một skill riêng trong dự án, ví dụ `.claude/skills/<ten-giong-van>/SKILL.md`, hoặc trong thư mục skills của agent bạn đang dùng.
2. Ghi vào đó ba thứ:
   - **Các cặp trước và sau lấy từ chính những chỗ bạn tự sửa tay.** Đây là nguồn đáng tin nhất, vì nó là giọng thật của bạn chứ không phải phỏng đoán của model.
   - **Danh sách từ bạn dùng và từ bạn tránh,** kèm thuật ngữ đã chốt của đề tài.
   - **Một đoạn mẫu bạn đã duyệt,** để agent bắt chước nhịp câu.
3. Ghi rõ thứ tự ưu tiên: khi giọng riêng và humanizer khác nhau thì giọng riêng thắng, kể cả so với `voice-profile.md`. Humanizer vẫn chạy để bắt lỗi dấu câu và lỗi dịch.
4. Mỗi lần sửa tay một bản nháp, so từng chữ với bản trước rồi thêm các cặp mới vào skill giọng văn. Trước khi thêm, kiểm tra ba điều:
   - Chỉ học chỗ sửa văn phong, bỏ qua chỗ sửa nội dung.
   - Một hướng sửa phải lặp lại từ hai lần, hoặc do chính bạn nói ra, thì mới thành luật.
   - Nếu hơn 30% số chữ thay đổi thì xác nhận lại đó là chữ bạn sửa tay, vì có thể agent đã viết lại đoạn đó.

Ba lưu ý khi dùng trong một chuỗi agent:

- **Bản nháp đã ổn thì chỉ sửa đúng chỗ được chỉ ra.** Chạy `kiem_tra.py` rồi sửa từng chỗ linter và skill giọng văn báo. Viết lại toàn văn thêm một lượt dễ đẩy giọng lên chữ hiếm (pattern 39).
- **Dàn ý nên ghi luận điểm dạng từ khóa.** Dàn ý viết thành câu hoàn chỉnh thường bị chép nguyên vào bản nháp, kéo theo cả lý do trình bày của người lập dàn ý (pattern 40). Humanizer chạy sau cùng không gỡ được lỗi sinh ra từ đầu.
- **Không đưa nguyên văn khóa luận hay bài báo chưa công bố vào một repo công khai,** kể cả làm ví dụ. Phần mềm kiểm tra đạo văn có thể báo trùng với chính bài của bạn.

## Bộ 43 pattern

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

## Ví dụ minh họa thực tế (Full example)

**Trước khi sửa (Đậm giọng điệu AI và văn dịch thô):**
> Mô hình Transformer đóng vai trò vô cùng quan trọng, đánh dấu một bước ngoặt mang tính cách mạng trong quá trình xử lý ngôn ngữ tự nhiên. Theo các chuyên gia, đây là chiếc chìa khóa vạn năng mở ra một kỷ nguyên mới đầy hứa hẹn. Hệ thống xác thực — vốn được phát triển bởi nhóm tác giả dựa trên chuẩn OAuth 2.0 — cho phép phân quyền người dùng một cách tối ưu vượt trội. Bạn có thể thấy nó đạt độ chính xác 94.7% trên tập kiểm thử [1]. Bên cạnh những kết quả đạt được, đề tài vẫn còn tồn tại một số hạn chế nhất định như mới thử nghiệm trên 2.000 mẫu và chưa đánh giá trong điều kiện thiếu sáng. Trong thời gian tới, chúng tôi sẽ tiếp tục hoàn thiện để hướng tới tương lai tươi sáng.

**Sau khi biên tập (Văn phong học thuật tự nhiên, chuẩn mực):**
> Mô hình Transformer được dùng trong xử lý ngôn ngữ tự nhiên. Hệ thống xác thực do nhóm tác giả phát triển dựa trên chuẩn OAuth 2.0, cho phép phân quyền người dùng và đạt độ chính xác 94,7% trên tập kiểm thử [1]. Đề tài mới thử nghiệm trên 2.000 mẫu và chưa đánh giá trong điều kiện thiếu sáng.

## Cấu trúc thư mục repository

```text
.
├── SKILL.md                          # Prompt chính điều phối kỹ năng và 43 pattern
├── patterns/
│   ├── schema.json                   # JSON schema chuẩn hóa định dạng các pattern
│   ├── layer1-grammar-syntax.yml     # Quy tắc Lớp 1: Ngữ pháp, dấu câu và nhịp điệu
│   └── layer2-rhetoric-style.yml     # Quy tắc Lớp 2: Tu từ, sáo ngữ AI và văn phong
├── references/
│   ├── layer1-grammar-syntax.md      # Tài liệu chi tiết về cú pháp và dấu câu Lớp 1
│   ├── false-positives.md            # Danh mục các quy ước học thuật không được báo sai
│   ├── registers.md                  # Hướng dẫn 4 phân hệ văn phong (Học thuật, Kỹ thuật, Công việc, Đời thường)
│   ├── voice-samples.md              # Cách học và áp dụng giọng văn từ bài mẫu
│   └── chinese-source.md             # Cẩm nang xử lý văn dịch từ nguồn tài liệu tiếng Trung
├── samples/                          # Folder trống để bỏ bài mẫu, xem samples/README.md
│   ├── own/                          # Bài do người dùng viết
│   └── reference/                    # Bài do người khác viết
├── benchmarks/
│   ├── rubric.md                     # Rubric 10 tiêu chí đánh giá chất lượng
│   └── cases/academic-cases.json     # Bộ ca kiểm thử benchmark tự động
└── scripts/
    ├── catalog.py                    # Module duy nhất đọc và nạp YAML catalog
    ├── validate-package.py           # Script kiểm tra tính nhất quán của package và số liệu bịa trong ví dụ
    ├── validate-patterns.py          # Script kiểm thực catalog YAML theo schema
    ├── run-benchmark.py              # Script chạy benchmark và chấm điểm mô hình
    ├── test-kiem-tra.py              # Bộ test hồi quy cho linter
    └── kiem_tra.py                   # Script linter tự động kiểm tra lỗi cơ học tiếng Việt
```

## Đóng góp và Ghi công (Attributions & Acknowledgments)

Repository này được fork từ **blader/humanizer** và tích hợp các nghiên cứu chuyên sâu về văn phong tiếng Việt từ **vietnamese-humanizer**. Thông tin bản quyền của cả hai tác giả gốc đều được bảo lưu đầy đủ trong [LICENSE](LICENSE) theo đúng giấy phép MIT.

1. **[blader/humanizer](https://github.com/blader/humanizer)** (Giấy phép MIT): Cấu trúc phân loại pattern gốc, tích hợp Wikipedia AI Cleanup và kiến trúc kỹ thuật prompt.
2. **[vietnamese-humanizer](https://github.com/longhang2004/vietnamese-humanizer)** bởi **longhang2004** (Giấy phép MIT): Thiết kế schema phân tầng Lớp 1 và Lớp 2, phương pháp đánh giá benchmark và hệ thống quy tắc đặc trưng cho tiếng Việt.

## Lịch sử phiên bản (Version history)

<details>
<summary>Xem nhật ký phát hành</summary>

- **3.2.0**: Skill học giọng văn từ bài mẫu. Người dùng bỏ bài vào `humanizer-samples/` trong dự án, skill rút pattern, ghi `voice-profile.md` và chỉ áp dụng sau khi người dùng xác nhận. Bài của người dùng (`own/`) dạy giọng riêng, bài của người khác (`reference/`) chỉ dạy chuẩn của ngành. Repo có sẵn folder `samples/` trống và `.gitignore` chặn mọi bài mẫu.
- **3.1.0**: Sửa các ví dụ "sau khi sửa" tự thêm nguồn, số liệu và quan hệ nhân quả không có trong bản gốc, đồng thời thêm kiểm tra tự động để chặn số liệu bịa trong ví dụ của `SKILL.md`. Linter thôi báo oan số hàng nghìn (`1.521 lần`), công thức toán, tên tác giả `Song et al.`, cụm "là một cách" và hai chữ "của" thuộc hai cụm danh từ khác nhau. Luật `VA-L2-37` chỉ còn đếm "chứ không". Nới các luật quá chặt: dấu phẩy trước từ nối là tùy chọn, "vậy nên", "thế nên", "rồi" và "sẽ" chỉ hệ quả đều hợp lệ, danh sách từ ba hạng mục song song được giữ nhãn. Thêm pattern 42 (câu chỉ tóm lại) và 43 (trật tự câu kiểu tiếng Anh), mở rộng pattern 33 cho giọng nhật ký làm việc. Skill giữ mức chắc chắn và ranh giới giữa tương quan với nhân quả, bỏ qua chỉ dẫn nằm trong văn bản cần sửa, và khi dán văn bản thì chỉ trả về bản hoàn chỉnh trừ khi người dùng hỏi danh sách lỗi.
- **3.0.0** (Big update): Đổi nguyên lý cốt lõi từ "khi phân vân, hãy ghép mệnh đề thay vì tách câu" thành "nối các mệnh đề phụ thuộc nhau, tách câu khi một câu ôm quá hai ý", vì nguyên lý cũ đẩy bản viết lại về phía câu dài chồng nhiều ý và từ nối khuôn mẫu. Mật độ từ nối chỉ còn là mức sàn để cảnh báo, không còn là chỉ tiêu. Thêm nhóm giọng văn với ba pattern mới: 39 nâng giọng bằng chữ văn vẻ, 40 kể cách tác giả suy nghĩ thay vì nêu kết quả, 41 ẩn dụ tiếng Anh mặc áo tiếng Việt. Pattern 37 mở rộng cho lối gạt bỏ dày đặc bằng "chứ không" và "thay vì". Các luật mới mang mã `VA-L2-37` đến `VA-L2-40`, ba luật đầu có signal trong linter. Chữ "thì" không còn bị cấm khi đứng trong khung điều kiện. Sửa linter: đếm câu theo đoạn thay vì theo dòng, nên file LaTeX và Markdown ngắt dòng cứng không còn bị đếm sai (trước đây cùng một văn bản ra 139 hoặc 216 câu tùy cách ngắt dòng), và một lỗi vắt qua hai dòng giờ đã bắt được. Linter bỏ qua dòng chú thích `%` và hàng bảng LaTeX. Thêm mục "Dùng kèm giọng văn riêng" hướng dẫn đặt giọng của từng người viết thành một lớp nằm trên humanizer. Tổng số pattern lên 41, các pattern cũ giữ nguyên số.
- **2.14.0**: Siết hai lỗi còn sót lại sau khi viết lại. Pattern 15 gộp dấu chấm phẩy vào cùng luật với dấu gạch ngang và có ví dụ trước sau riêng, vì trước đây `;` chỉ được nhắc trong phần quy chuẩn cứng nên hay bị bỏ qua. Pattern 14 mới bắt lỗi dịch thô thuật ngữ sang từ lệch ngành, điển hình là dịch `literature` thành `y văn` thay vì `tài liệu` hay `các nghiên cứu trước`, kèm luật `VA-L1-21` trong `patterns/layer1-grammar-syntax.yml` và case hồi quy chứa ngoại lệ cho bài ngành y. Bước rà soát dấu câu và thuật ngữ được đưa thành một bước bắt buộc trong quy trình viết lại. Tổng số pattern lên 38, các pattern cũ từ 14 đến 37 dồn thành 15 đến 38, riêng mã ID trong `patterns/*.yml` giữ nguyên.
- **2.13.0**: Bổ sung 2 pattern về dấu ngoặc đơn, nâng tổng số lên 37. `VA-L2-36` bắt mệnh đề tiếng Việt bị nhét vào trong ngoặc thay vì viết thành lời văn, `VA-L1-20` bắt chỉ mục tham chiếu kiểu `(mục 3.2)` lẽ ra phải dẫn bằng `ở mục 3.2`. Cả hai đã nối vào `scripts/kiem_tra.py` và có case hồi quy chống báo oan cho trích dẫn, chú thích hình bảng và chú giải thuật ngữ tiếng Anh. Hai pattern chèn vào vị trí 20 và 21 trong nhóm văn phong, các pattern cũ từ 20 đến 35 dồn thành 22 đến 37, riêng mã ID trong `patterns/*.yml` giữ nguyên.
- **2.12.0**: Chuẩn hóa pattern catalog thành nguồn chân lý duy nhất (single source of truth): `scripts/kiem_tra.py` tự động đọc tín hiệu từ `patterns/*.yml` và lọc theo văn phong đã chọn. Khắc phục 3 trường hợp báo oan (từ nối nguyên nhân `bởi vì`, chuỗi 2 câu ngắn, và từ nằm trong ngoặc kép trích dẫn) kèm bài test trong `scripts/test-kiem-tra.py`. Tái cấu trúc benchmark runner hỗ trợ chấm điểm output thực tế bằng `--actual`. Bổ sung 4 quy tắc Lớp 1 (ngày tháng, chuỗi `của` lặp, thừa từ chỉ số nhiều, thừa từ `sẽ`) và tích hợp toàn bộ kiểm tra vào CI.
- **2.11.2**: Nâng cấp toàn diện thành Humanizer-VietAcademic: tích hợp ngữ pháp/nhịp điệu tiếng Việt, 35 pattern học thuật hóa, danh mục YAML, benchmark runner và tài liệu tham chiếu đa phân hệ.
- **2.11.1**: Bổ sung gói phát hành tương thích với Claude Desktop.
- **2.11.0**: Viết lại hướng dẫn prompt theo phong cách Plain Language dễ hiểu.
- **1.0.0**: Phiên bản phát hành đầu tiên.

</details>

## Giấy phép (License)

Giấy phép MIT, bao gồm bản quyền của cả hai tác giả gốc. Xem [LICENSE](LICENSE) để biết thêm chi tiết.
