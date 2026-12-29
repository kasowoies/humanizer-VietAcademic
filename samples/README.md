# Bài mẫu để skill học giọng văn

Bỏ bài vào đây để bản viết lại gần với giọng của bạn hơn. Folder trống thì skill vẫn chạy bình thường.

## Nên để bài ở đâu

**Để trong dự án của bạn, không để trong folder này.** Mỗi lần cập nhật, skill có thể được cài vào một thư mục mới và bài để ở đây sẽ mất. Tạo folder sau ở thư mục gốc của dự án:

```text
humanizer-samples/
├── own/               # bài do chính bạn viết
├── reference/         # bài báo, luận văn do người khác viết
└── voice-profile.md   # skill tự tạo, bạn sửa được
```

Skill tìm `humanizer-samples/` trong dự án trước. Không có thì mới đọc folder `samples/` này.

## Bỏ gì vào đâu

| Folder | Skill học | Skill không học |
|---|---|---|
| `own/` | Từ nối và chữ hay dùng, cách đặt phẩy, nhịp câu, cách mở và kết đoạn | Nội dung, số liệu, luận điểm |
| `reference/` | Thuật ngữ, độ dài câu, cách trình bày bảng và danh sách của ngành | Giọng riêng và câu chữ của tác giả đó |

- **Chỉ bỏ bài chắc chắn do người viết.** Bài do AI viết hoặc AI đã viết lại sẽ dạy skill đúng những lỗi nó đang sửa. Skill không nhận ra chắc chắn loại bài này, nên khi nghi ngờ nó sẽ hỏi bạn.
- **Bài dịch để trong `reference/`** và ghi rõ là bài dịch trong tên file. Skill chỉ học thuật ngữ từ bài đó.
- Nên có từ hai bài trở lên. Pattern chỉ gặp ở một bài được ghi là "tạm thời".
- Dùng file `.md`, `.txt` hoặc `.tex`. File `.pdf` và `.docx` tùy agent có đọc được không.

## Cách dùng

Nhắn agent: "Học giọng văn từ bài mẫu của mình". Skill rút pattern, ghi `voice-profile.md` rồi đưa bạn bản tóm tắt để gạch những điều không đúng. Những lần sau nó chỉ đọc file này. Khi thêm bài mới, skill sẽ học lại.

## Bài chưa công bố

Repo của skill không theo dõi bài bạn bỏ vào đây. Nếu dự án của bạn công khai, hãy thêm `humanizer-samples/` vào `.gitignore` của dự án đó.
