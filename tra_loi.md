## Kích thước ba thẻ

### Ở màn hình 390 px
- Thẻ 1 (126 loài cá nước ngọt): rộng 171 px, cao 109.2 px
- Thẻ 2 (2 lần cho cá ăn mỗi ngày): rộng 171 px, cao 109.2 px
- Thẻ 3 (1 bể chạm tay): xuống dòng, rộng 358 px, cao 86.8 px

### Ở màn hình 1280 px
- Thẻ 1 (126 loài cá nước ngọt): rộng 405.3 px, cao 86.8 px
- Thẻ 2 (2 lần cho cá ăn mỗi ngày): rộng 405.3 px, cao 86.8 px
- Thẻ 3 (1 bể chạm tay): rộng 405.3 px, cao 86.8 px

### Vì sao 
Vì khung cha `.stats` dùng `display: flex;`, mặc định Flexbox có `align-items: stretch` nên các thẻ cùng một hàng sẽ tự động kéo giãn chiều cao bằng với thẻ cao nhất trong hàng đó.
