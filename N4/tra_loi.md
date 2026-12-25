# N4. Kích thước ba thẻ số liệu
 
| Thẻ | 390 px (rộng × cao) | 1280 px (rộng × cao) |
|---|---|---|
| Thẻ 1 (126) | 171 × 109.2 px | 405.3 × 86.8 px |
| Thẻ 2 (2) | 171 × 109.2 px | 405.3 × 86.8 px |
| Thẻ 3 (1) | 358 × 86.8 px (xuống dòng) | 405.3 × 86.8 px |
 
## Vì sao hai thẻ cùng hàng cao bằng nhau mà không cần đặt height?
 
.stats là hộp linh hoạt theo hàng và giữ align-items mặc định (stretch). Chiều cao của mỗi dòng do thẻ có nội dung cao nhất quyết định, các thẻ còn lại trên dòng đó (đang để height: auto) được kéo giãn cho bằng
 
Ở 390 px, nhãn "lần cho cá ăn mỗi ngày" xuống hai dòng nên thẻ 2 cao 109.2 px, thẻ 1 được kéo giãn theo. Thẻ 3 nằm ở dòng riêng nên chỉ cao theo nội dung của nó (86.8 px)
 