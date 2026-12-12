# Quy tắc làm Slide giảng dạy (Slidev · Neo-Brutalism)

Khi soạn mới hoặc chỉnh sửa giáo án / slide giảng dạy bằng Slidev trong repository này, **BẮT BUỘC** tuân thủ đầy đủ 3 nhóm quy tắc sau:

## 1. Hình thức
- **Cỡ chữ tương ứng `> 28pt` trên PPT:** Trên canvas Slidev (`980x552`), cỡ chữ nội dung chính tối thiểu `28px` (`h1` 42px–48px, `h2` 32px, khối code 22px–24px). Tuyệt đối không dùng chữ nhỏ li ti (`text-xs`, `text-sm`, `text-base`).
- **Nhiều ví dụ:** Mọi khái niệm đều phải có ví dụ trực quan, gần gũi với học sinh (code mẫu ngắn, so sánh thực tế, demo trực tiếp).
- **Mỗi slide một ý chính rành mạch:** Không nhồi nhét nhiều ý/thẻ phức tạp lên cùng 1 slide; nội dung dài phải tách thành nhiều slide thoáng mắt.
- **Gạch chân các ý quan trọng:** Dùng `<u>...</u>` hoặc class `.brutal-u` để nhấn mạnh các từ khóa và ý cốt lõi trên từng slide.
- **Presenter Notes:** Nhúng mốc thời gian, mục tiêu sư phạm và kịch bản lời dẫn vào comment cuối mỗi slide (`<!-- ... -->`).

## 2. Cấu trúc nội dung bài giảng gồm 6 phần bắt buộc
Mọi bài giảng phải theo đúng thứ tự 6 phần:
1. **Warm-up:** Nhắc lại bài học cũ nếu có (hoặc kích hoạt kiến thức nền nếu là buổi đầu/demo).
2. **Lead-in:** Gợi mở chủ đề của bài học hôm nay.
3. **Presentation:** Nội dung kiến thức chủ đề (mỗi slide 1 ý chính, nhiều ví dụ).
4. **Practise:** Bài tập có hướng dẫn, tương tác cùng giáo viên.
5. **Production:** Bài tập để học sinh tự suy luận & tự làm => giáo viên chữa bài.
6. **Wrap-up:** Tóm tắt nội dung bài + Bài tập về nhà (BTVN).

## 3. Theme Slide (Neo-Brutalism)
Sử dụng chính xác 5 biến CSS trong `style.css` (với `colorSchema: light` trong frontmatter Slidev):
- `--brutal-bg: #F4F1EA` — Nền slide
- `--brutal-ink: #0D0D0D` — Chữ, viền 3px, bóng đổ cứng
- `--brutal-yellow: #FFE500` — **Dành riêng** cho tiêu đề (`h1`, `h2`) và nền trang Cover
- `--brutal-lime: #C4FF00` — Dùng để nhấn mạnh ý (`<u>`, `.brutal-u`, `.brutal-card-lime`, `.brutal-warn`, inline code)
- `--brutal-white: #FFFFFF` — Nền thẻ nội dung `.brutal-card` và bảng
