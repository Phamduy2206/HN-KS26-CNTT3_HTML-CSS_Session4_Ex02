| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` | 0 vùng (toàn `div`, không có landmark role) | 0 lỗi, 0 cảnh báo | Giống bản B (xếp dọc từ trên xuống, không vỡ bố cục, không cuộn ngang) |
| B | 4 vùng  | 4 vùng: `banner` (`<header>`), `navigation` (`<nav>`), `main` (`<main>`), `complementary` (`<aside>`) | 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 3 vùng  | 3 vùng: `banner` (`<header>`), `navigation` (`<nav>`), `main` (`<main>`) | 0 lỗi, 0 cảnh báo | Giống bản B (xếp dọc từ trên xuống, không vỡ bố cục, không cuộn ngang) |

## 3. Giải thích vì sao bản C ít vùng hơn bản B dù dùng cùng các thẻ, và vì sao trình kiểm không giúp chọn.
- **Vì sao bản C ít vùng hơn bản B**: Ở bản B, `<aside>` nằm trực tiếp dưới `<body>` nên tạo vùng `complementary` riêng. Ở bản C, `<aside>` bị đặt lồng bên trong `<article>` (vốn nằm trong `<main>`), nên trong cây trợ năng nó không còn tạo vùng landmark `complementary` độc lập cấp trang như bản B.
- **Vì sao trình kiểm không giúp chọn**: Trình kiểm W3C chỉ kiểm tra cú pháp HTML và quy tắc hợp lệ của tài liệu. Cả 3 bản đều hợp lệ cú pháp nên đều không báo lỗi/cảnh báo, nhưng trình kiểm không đánh giá ngữ nghĩa cấu trúc hay trải nghiệm điều hướng của trình đọc màn hình.

## 4. Chọn bản giữ lại; sửa bản C thành `ban-c-da-sua.html` đủ vùng, chỉ di chuyển thẻ, không đổi chữ.
- Chọn giữ lại **bản B**.
