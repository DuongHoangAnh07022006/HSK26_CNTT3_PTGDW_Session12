# Trả lời bài N3

## 1. Số quy tắc đặt `flex-basis` khớp một thẻ cây `.plant-card` (ngăn Styles)

| Bề rộng | Trước khi viết lại (desktop-first) | Sau khi viết lại (mobile-first) |
|---|---|---|
| 390 px | 3 quy tắc (`100%` có hiệu lực; `48%` và `23%` bị gạch) | 1 quy tắc (`100%` có hiệu lực) |
| 1280 px | 1 quy tắc (`23%` có hiệu lực) | 3 quy tắc (`23%` có hiệu lực; `48%` và `100%` bị gạch) |

## 2. Chiều cao phần đầu trang và bề rộng thẻ cây ở bốn bề rộng

| Bề rộng | Chiều cao `.site-header` (trước) | Bề rộng `.plant-card` (trước) | Chiều cao `.site-header` (sau) | Bề rộng `.plant-card` (sau) |
|---|---|---|---|---|
| 390 px | 112 px | 358 px (`100%`) | 112 px | 358 px (`100%`) |
| 768 px | 70.4 px | 353.3 px (`48%`) | 70.4 px | 353.3 px (`48%`) |
| 1024 px | 70.4 px | 228.2 px (`23%`) | 70.4 px | 228.2 px (`23%`) |
| 1280 px | 70.4 px | 287 px (`23%`) | 70.4 px | 287 px (`23%`) |
