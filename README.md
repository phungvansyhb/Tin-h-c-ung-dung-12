# Tin học Ứng dụng 12 — Giáo án & Slidev

Bộ giáo án trình chiếu **Slidev** môn Tin học Ứng dụng lớp 12 theo phong cách **Neo-Brutalism** và cấu trúc sư phạm 6 phần (`Warm-up` → `Lead-in` → `Presentation` → `Practise` → `Production` → `Wrap-up`).

## Cấu trúc thư mục

- `slides.md` — Giáo án buổi dạy thử **Demo Online 1-1 (60 phút)**: *Tự tạo Website Portfolio với HTML/CSS & AI* (kèm kịch bản chi tiết trong Presenter Notes).
- `style.css` — Theme Neo-Brutalism chuẩn (5 biến `--brutal-*`, cỡ chữ nội dung `>= 28px`).
- `instructions/teaching-slide-rules.md` — Bộ quy tắc chuẩn thiết kế slide & giáo án.
- `AGENTS.md` — Hướng dẫn tự động cho AI Agent tuân thủ `instructions/teaching-slide-rules.md`.
- `resources/template-portfolio.html` — Website Portfolio mẫu dùng để demo ở phần Lead-in và dự phòng khi thực hành.

## Cách chạy trình chiếu (Dạy Online 1-1)

```bash
npm install
npm run dev
```

1. Mở `http://localhost:3030` để **Share Screen** cho học sinh xem slide.
2. Mở `http://localhost:3030/presenter` trên màn hình riêng để xem **giáo án từng phút, kịch bản lời thoại và đồng hồ đếm ngược 60 phút**.
