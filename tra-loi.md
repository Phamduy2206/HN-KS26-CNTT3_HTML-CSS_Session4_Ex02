| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` | 0 vùng (toàn `div`, không có landmark role) | 0 lỗi, 0 cảnh báo | Giống bản B (xếp dọc từ trên xuống, không vỡ bố cục, không cuộn ngang) |
| B | 5 vùng | 5 vùng: `banner` (`<header>`), `navigation` (`<nav>`), `main` (`<main>`), `complementary` (`<aside>`), `contentinfo` (`<footer>`) | 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 3 vùng | 3 vùng: `banner` (`<header>`), `navigation` (`<nav>`), `main` (`<main>`) | 0 lỗi, 0 cảnh báo | Giống bản B (xếp dọc từ trên xuống, không vỡ bố cục, không cuộn ngang) |

## 3. Giải thích vì sao bản C ít vùng hơn bản B dù dùng cùng các thẻ, và vì sao trình kiểm không giúp chọn.
- **Vì sao bản C ít vùng hơn bản B**: Ở bản B, cả `<aside>` và `<footer>` đều đứng trực tiếp dưới `<body>` nên lần lượt tạo ra hai vùng landmark độc lập là `complementary` và `contentinfo`. Ở bản C:
  - `<aside>` bị đặt lồng bên trong `<article>` (vốn nằm trong `<main>`), nên trong cây trợ năng nó không còn tạo vùng landmark `complementary` độc lập cấp trang.
  - `<footer>` bị đặt lồng bên trong `<main>`, nên bị mất vai trò landmark `contentinfo` cấp trang.
- **Vì sao trình kiểm không giúp chọn**: Trình kiểm W3C chỉ kiểm tra cú pháp HTML và quy tắc hợp lệ của tài liệu. Cả 3 bản đều hợp lệ cú pháp nên đều không báo lỗi hay cảnh báo, nhưng trình kiểm không đánh giá ngữ nghĩa cấu trúc vùng (landmark) hay trải nghiệm điều hướng của người dùng trình đọc màn hình.

## 4. Chọn bản giữ lại; sửa bản C thành `ban-c-da-sua.html` đủ vùng, chỉ di chuyển thẻ, không đổi chữ.
- Chọn giữ lại **bản B**.
- Đã sửa bản C thành tệp `ban-c-da-sua.html` bằng cách di chuyển thẻ `<aside>` và `<footer>` ra đứng trực tiếp trong `<body>` (cùng cấp với `<header>` và `<main>`), không thay đổi nội dung chữ.