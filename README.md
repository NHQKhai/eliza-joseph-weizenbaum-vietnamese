# Eliza Joseph Weizenbaum Vietnamese

![Ảnh bìa](./ảnh%20bìa.png)

## Giới thiệu

**Eliza Joseph Weizenbaum Vietnamese** là một phiên bản web tiếng Việt lấy cảm hứng từ ELIZA, chatbot kinh điển do Joseph Weizenbaum giới thiệu năm 1966. Dự án mô phỏng trải nghiệm trò chuyện kiểu terminal cổ điển, dùng các mẫu câu và phản hồi tiếng Việt để tạo cảm giác đối thoại đơn giản, hoài cổ và dễ thử nghiệm trực tiếp trên trình duyệt.

Tác giả: **NHQKhai**

## Demo

GitHub Pages: https://nhqkhai.github.io/eliza-joseph-weizenbaum-vietnamese/

## Tính năng

- Giao diện terminal phosphor xanh theo phong cách máy tính cổ.
- Chatbot ELIZA tiếng Việt chạy hoàn toàn phía client.
- Hỗ trợ lệnh `/help`, `/clear` và lịch sử nhập bằng phím mũi tên.
- Tab xem mã nguồn mô phỏng MAD-SLIP ngay trong trang.
- Không cần backend, database hoặc bước build.

## Cấu trúc project

```text
.
├── index.html
├── eliza.mad
├── ảnh bìa.png
└── README.md
```

## Chạy local

Vì đây là static site, bạn có thể mở trực tiếp `index.html` trong trình duyệt.

Nếu muốn chạy bằng server local:

```bash
python -m http.server 8000
```

Sau đó mở:

```text
http://localhost:8000
```

## Deploy GitHub Pages

Dự án được cấu hình để host bằng GitHub Pages từ branch `main`, thư mục root.

URL dự kiến:

```text
https://nhqkhai.github.io/eliza-joseph-weizenbaum-vietnamese/
```

## Ghi chú

ELIZA là một chương trình hội thoại lịch sử trong lĩnh vực xử lý ngôn ngữ tự nhiên. Phiên bản này là một bản tái hiện học thuật/giải trí bằng tiếng Việt, không phải công cụ tư vấn tâm lý hoặc y tế.

## Tác giả

**NHQKhai**
