---
theme: default
title: Tin học Ứng dụng 12 – Demo Online 1-1
colorSchema: light
transition: slide-left
mdc: true
layout: cover
---

<div class="brutal-badge">TIN HỌC ỨNG DỤNG LỚP 12 · DEMO ONLINE 1-1</div>

# Tự tạo Website Portfolio trong 60 phút

<div class="brutal-card mt-6">
  Kết hợp <u>HTML / CSS</u> và <u>Trợ lý AI</u> để xuất bản trang web mang tên chính em.
</div>

<!--
⏱️ PHÚT 00' – 01' (1 phút) | CHÀO ĐÓN 1-1
🗣️ Kịch bản:
- Chào hỏi thân thiện, kiểm tra mic/mạng và tính năng Share Screen của học sinh.
- Nói ngắn gọn: "Hôm nay chỉ có hai thầy/cô trò mình, em cứ thoải mái hỏi và bấm trực tiếp trên máy nhé!"
-->

---

<div class="brutal-badge">1. WARM-UP · KHỞI ĐỘNG</div>

# 3 câu hỏi nhanh về em

<div class="brutal-card mt-4 space-y-4">
  <p>1. Em từng dùng <u>công cụ AI</u> (ChatGPT, Gemini...) để làm gì?</p>
  <p>2. Em từng mở trang web nào thấy <u>đẹp ấn tượng</u> chưa?</p>
  <p>3. Lớp 12 rồi, em đang nhắm <u>ngành học / sở thích</u> nào?</p>
</div>

<!--
⏱️ PHÚT 01' – 06' (5 phút) | PHẦN 1: WARM-UP
🎯 Mục tiêu: Nhắc lại kiến thức nền Tin học/trải nghiệm số sẵn có (vì đây là buổi Demo đầu tiên; nếu là buổi 2 trở đi, thay câu 1-2 bằng câu hỏi ôn bài cũ) và thu thập 3 thông tin để cá nhân hóa bài học 1-1.

🗣️ Kịch bản:
- Hỏi lần lượt 3 câu, lắng nghe và ghi nhanh ra giấy: [Ngành/Trường mơ ước], [Sở thích nổi bật], [Gu màu sắc].
- Khen sự trải nghiệm thực tế của học sinh -> chuyển mượt sang Lead-in.
-->

---

<div class="brutal-badge">2. LEAD-IN · GỢI MỞ CHỦ ĐỀ</div>

# Hồ sơ nào gây ấn tượng hơn?

<div class="grid grid-cols-2 gap-6 mt-4">
  <div class="brutal-card">
    <p><b>Cách cũ: File Word</b></p>
    <p class="mt-3">• Chữ trắng đen đơn điệu</p>
    <p>• Gửi điện thoại hay <u>lỗi font</u></p>
  </div>
  <div class="brutal-card-lime">
    <p><b>Cách mới: Web Portfolio</b></p>
    <p class="mt-3">• Có <u>link thật</u> mở trên điện thoại</p>
    <p>• Có nút bấm, <u>Dark Mode</u>, dự án</p>
  </div>
</div>

<!--
⏱️ PHÚT 06' – 09' (3 phút) | PHẦN 2: LEAD-IN (1/2)
👉 Thao tác GV:
- Mở file `resources/template-portfolio.html` (hoặc gửi link đã xuất bản vào khung chat Zoom/Meet) cho HS bấm xem ngay.
- Hỏi gợi mở: "Nếu em nộp hồ sơ xét tuyển hoặc xin vào CLB, em chọn bản nào? Em đoán làm trang web này mất bao lâu?"
-->

---

<div class="brutal-badge">2. LEAD-IN · MỤC TIÊU HÔM NAY</div>

# Thử thách 60 phút hôm nay

<div class="brutal-card mt-4 space-y-4">
  <p>✅ Hiểu rõ cách <u>HTML, CSS, JS</u> tạo nên trang web.</p>
  <p>✅ Dùng <u>AI có kiểm soát</u> để sinh mã nguồn web.</p>
  <p>✅ Tự tay chỉnh sửa và <u>xuất bản link thật</u> lên Internet.</p>
</div>

<div class="brutal-warn mt-6">
  Sản phẩm cuối buổi: 1 Website mang đúng tên & phong cách của em!
</div>

<!--
⏱️ PHÚT 09' – 11' (2 phút) | PHẦN 2: LEAD-IN (2/2)
🗣️ Chốt Hook:
- "Tin học ứng dụng 12 không phải học thuộc lòng khô khan. Cuối buổi hôm nay, em sẽ mở chính trang web mang tên em trên điện thoại của mình!"
-->

---

<div class="brutal-badge">3. PRESENTATION · CẤU TRÚC WEBSITE</div>

# Một trang web gồm 3 lớp

| Thành phần | Ẩn dụ dễ nhớ | Ví dụ thực tế |
| :--- | :--- | :--- |
| `HTML` | <u>Bộ khung xương</u> | Tiêu đề tên em, đoạn giới thiệu, nút bấm |
| `CSS` | <u>Trang phục</u> | Màu nền, viền đen, cỡ chữ, bo góc |
| `JS` | <u>Hành động</u> | Bấm nút đổi Dark Mode, đồng hồ đếm ngược |

<!--
⏱️ PHÚT 11' – 14' (3 phút) | PHẦN 3: PRESENTATION (1/6)
🎯 Ý chính duy nhất: Nhận diện vai trò 3 lớp HTML – CSS – JS qua bảng so sánh trực quan.
🗣️ Hỏi tương tác 1-1: "Trên trang YouTube hay Facebook, nút 'Thích' hiện chữ là lớp nào? Còn khi bấm vào nó đổi màu xanh là lớp nào?"
-->

---

<div class="brutal-badge">3. PRESENTATION · TÌM HIỂU HTML</div>

# HTML: Viết nội dung & khung

<p class="mt-2">HTML dùng các <u>cặp thẻ mở – đóng</u> để khai báo nội dung.</p>

```html
<h1>Xin chào, mình là Minh Anh</h1>
<p>Học sinh lớp 12 · Mục tiêu: ĐH Kinh tế Quốc dân</p>
<a href="https://facebook.com">Facebook của mình</a>
```

<div class="brutal-warn mt-5">
  Ví dụ: <code>&lt;h1&gt;</code> là tiêu đề lớn · <code>&lt;p&gt;</code> là đoạn văn · <code>&lt;a&gt;</code> là đường link.
</div>

<!--
⏱️ PHÚT 14' – 17' (3 phút) | PHẦN 3: PRESENTATION (2/6)
🎯 Ý chính duy nhất: Đọc hiểu 3 thẻ HTML cơ bản nhất qua ví dụ thực tế.
🗣️ Hỏi nhanh HS: "Nếu muốn sửa câu 'ĐH Kinh tế Quốc dân' thành ngành em thích, em tìm thẻ nào?" (Đáp án: `<p>`).
-->

---

<div class="brutal-badge">3. PRESENTATION · TÌM HIỂU CSS</div>

# CSS: Trang trí giao diện

<p class="mt-2">CSS đặt trong thẻ <code>&lt;style&gt;</code> để chỉnh <u>màu sắc & bố cục</u>.</p>

```css
body {
  background-color: #F4F1EA;
  color: #0D0D0D;
}
.btn {
  background-color: #C4FF00;
  border: 3px solid #0D0D0D;
}
```

<!--
⏱️ PHÚT 17' – 19' (2 phút) | PHẦN 3: PRESENTATION (3/6)
🎯 Ý chính duy nhất: Biết CSS nằm trong `<style>` và đọc được thuộc tính màu nền (`background-color`), màu chữ (`color`), viền (`border`).
🗣️ Ví dụ trực quan: Chỉ ngay vào chính slide hiện tại đang dùng `#F4F1EA` và `#C4FF00`!
-->

---

<div class="brutal-badge">3. PRESENTATION · TÌM HIỂU JAVASCRIPT</div>

# JavaScript: Tạo sự tương tác

<p class="mt-2">JS giúp trang web <u>phản hồi khi người dùng bấm</u>.</p>

```html
<button onclick="chaoMung()">Bấm vào đây</button>

<script>
  function chaoMung() {
    alert("Chào mừng bạn đến với Web của mình!");
  }
</script>
```

<!--
⏱️ PHÚT 19' – 21' (2 phút) | PHẦN 3: PRESENTATION (4/6)
🎯 Ý chính duy nhất: Thấy ngay cách 1 nút bấm kích hoạt hành động bằng `onclick` + `<script>`.
🗣️ Ví dụ thêm: Đồng hồ đếm ngược ngày thi tốt nghiệp THPT hoặc nút đổi chế độ Sáng/Tối đều chạy bằng `<script>` giống hệt cấu trúc này!
-->

---

<div class="brutal-badge">3. PRESENTATION · VÍ DỤ TRỰC TIẾP</div>

# Demo: "Hack" web bằng F12

<div class="brutal-card mt-4 space-y-4">
  <p>1. Mở một trang web quen thuộc (VD: Wikipedia, Báo điện tử).</p>
  <p>2. Nhấn chuột phải → chọn <u>Inspect (Kiểm tra)</u>.</p>
  <p>3. Sửa trực tiếp chữ (<code>HTML</code>) và màu (<code>CSS</code>) ngay trên màn hình!</p>
</div>

<!--
⏱️ PHÚT 21' – 23' (2 phút) | PHẦN 3: PRESENTATION (5/6)
👉 Thao tác GV (Demo trực tiếp 90 giây):
- Chuyển tab sang 1 trang báo hoặc Wikipedia, chuột phải -> Inspect.
- Sửa tiêu đề thành "[Tên HS] sắp đỗ Nguyện vọng 1!" và đổi màu nền chữ sang `#C4FF00`.
- Nhấn mạnh: "Mọi trang web trên đời đều mở ra nhìn thấy HTML và CSS như thế này. Không hề bí ẩn chút nào!"
-->

---

<div class="brutal-badge">3. PRESENTATION · CÔNG THỨC PROMPT 3R</div>

# Cách ra lệnh AI chuẩn kỹ sư

<div class="grid grid-cols-2 gap-6 mt-4">
  <div class="brutal-card">
    <p><b>❌ Prompt chưa tốt</b></p>
    <p class="mt-3">"Làm cho tôi 1 trang web giới thiệu bản thân."</p>
    <p class="mt-3">→ Kết quả <u>sơ sài, khó chạy</u>.</p>
  </div>
  <div class="brutal-card-lime">
    <p><b>✅ Prompt chuẩn 3R</b></p>
    <p class="mt-2">• <b>Role:</b> Chuyên gia UI/UX</p>
    <p>• <b>Req:</b> Đủ 4 mục + gu màu</p>
    <p>• <b>Rules:</b> Gộp <u>1 file <code>index.html</code></u></p>
  </div>
</div>

<!--
⏱️ PHÚT 23' – 26' (3 phút) | PHẦN 3: PRESENTATION (6/6)
🎯 Ý chính duy nhất: Đối chiếu ví dụ Prompt kém vs. Prompt chuẩn 3R (Role – Requirements – Rules).
🗣️ Lời dẫn chuyển sang Practise:
- "Bí quyết quan trọng nhất của Rules là ép AI gộp tất cả vào ĐÚNG 1 FILE `index.html` có chú thích tiếng Việt để mình mở lên chạy ngay và dễ sửa."
- "Nào, giờ em Share Screen lên để hai thầy/cô trò mình cùng thực hành bước đầu tiên nhé!"
-->

---

<div class="brutal-badge">4. PRACTISE · THỰC HÀNH CÓ HƯỚNG DẪN (1/2)</div>

# Bước 1: Tạo khung `index.html`

<div class="brutal-card mt-4 space-y-3">
  <p>1. Copy <u>Prompt 3R mẫu</u> thầy/cô gửi trong khung chat.</p>
  <p>2. Thay <code>[Tên]</code>, <code>[Ngành]</code>, <code>[Sở thích]</code> bằng thông tin của em.</p>
  <p>3. Dán code vào Notepad → lưu tên <code>index.html</code> → mở bằng Chrome.</p>
</div>

<!--
⏱️ PHÚT 26' – 32' (6 phút) | PHẦN 4: PRACTISE (Guided Practice 1)
👉 Thao tác GV kèm 1-1 trên màn hình HS share:
- Gửi ngay Prompt 3R mẫu vào khung chat Zoom/Meet để HS đỡ gõ lâu:
  "Đóng vai chuyên gia thiết kế web UI/UX. Hãy viết mã nguồn trang Portfolio cá nhân trong duy nhất 1 file index.html (gộp HTML, CSS, JS, có chú thích tiếng Việt). Thông tin: Tên [Tên HS], học sinh lớp 12, định hướng [Ngành], sở thích [Sở thích]. Gồm 4 phần: Banner, Giới thiệu, 3 thẻ Điểm nổi bật, Liên hệ. Giao diện hiện đại, đẹp trên điện thoại, có nút chuyển Dark/Light Mode."
- Nhắc kỹ khi lưu Notepad: chọn `Save as type: All Files (*.*)` trước khi đặt tên `index.html`.
- Dự phòng: Nếu mạng chậm/không có tài khoản AI, gửi ngay file `resources/template-portfolio.html` qua khung chat!
-->

---

<div class="brutal-badge">4. PRACTISE · THỰC HÀNH CÓ HƯỚNG DẪN (2/2)</div>

# Bước 2: Cùng đọc & sửa 2 chỗ

<div class="brutal-card mt-4 space-y-4">
  <p><b>Tương tác 1 (HTML):</b> Nhấn <code>Ctrl + F</code> tìm thẻ <code>&lt;h1&gt;</code> và sửa thành slogan của em.</p>
  <p><b>Tương tác 2 (CSS):</b> Tìm mã màu trong <code>&lt;style&gt;</code> và thử đổi sang 1 màu mới → nhấn <code>F5</code>.</p>
</div>

<div class="brutal-warn mt-5">
  Mục tiêu: Em tự thấy <u>mình điều khiển được code</u> chỉ sau 1 phím F5!
</div>

<!--
⏱️ PHÚT 32' – 38' (6 phút) | PHẦN 4: PRACTISE (Guided Practice 2)
👉 Thao tác GV:
- Dùng bút vẽ (Annotate) của Zoom/Meet chỉ đúng khu vực thẻ `<h1>` và `<style>` trên màn hình HS nếu HS tìm chậm.
- Hỏi tương tác sau khi HS bấm F5: "Em vừa sửa phần nào? Dòng đó thuộc HTML hay CSS?" -> Củng cố ngay kiến thức vừa học.
-->

---

<div class="brutal-badge">5. PRODUCTION · TỰ SUY LUẬN & SÁNG TẠO</div>

# Nhiệm vụ độc lập (9 phút)

<div class="brutal-card-lime mt-3 space-y-3">
  <p>1. <b>Tự chọn bảng màu</b> trên Google <code>color picker</code> & gắn link liên hệ thật.</p>
  <p>2. <b>Tự viết yêu cầu nâng cấp</b> thêm 1 tính năng (VD: <u>đếm ngược ngày thi THPT</u> / <u>gõ chữ tự động</u>).</p>
  <p>3. <b>Xuất bản web</b> qua <code>app.netlify.com/drop</code> (hoặc gửi file GV xuất bản giúp).</p>
</div>

<!--
⏱️ PHÚT 38' – 47' (9 phút) | PHẦN 5: PRODUCTION (HS TỰ SUY LUẬN & TỰ LÀM)
🎯 Quan trọng (đúng bản chất Production):
- Khác với Practise, ở bước này GV KHÔNG đọc từng dòng cho HS làm theo nữa!
- Để HS tự suy nghĩ cách chọn màu, tự đặt câu lệnh nâng cấp gửi AI (VD: "Hãy thêm đồng hồ đếm ngược ngày thi tốt nghiệp THPT vào đầu trang mà không làm hỏng giao diện cũ"), và tự kiểm tra kết quả.
- GV quan sát thầm lặng, chỉ gợi ý bằng câu hỏi nếu HS gặp lỗi (VD: "Em thử kiểm tra xem thẻ đóng `</div>` có bị thiếu không?").
- Cuối phút 46: Đưa lên Netlify Drop (nếu HS chưa có tài khoản thì HS gửi file `index.html` qua chat để GV kéo thả giúp trong 10 giây, tránh mất thời gian đăng ký).
-->

---

<div class="brutal-badge">5. PRODUCTION · GIÁO VIÊN CHỮA BÀI</div>

# Chữa bài & Review 1-1

<div class="brutal-card mt-4 space-y-4">
  <p>📱 <b>Bước 1:</b> Mở <u>link thật trên điện thoại</u> của em.</p>
  <p>🔍 <b>Bước 2:</b> GV chữa 2 lỗi thực tế (cỡ chữ, tương phản màu, tràn khung mobile).</p>
  <p>⭐ <b>Bước 3:</b> Chốt <u>điểm mạnh tư duy</u> của em hôm nay.</p>
</div>

<!--
⏱️ PHÚT 47' – 53' (6 phút) | PHẦN 5: PRODUCTION (GV CHỮA BÀI TRỰC TIẾP)
🎯 Mục tiêu: Thể hiện năng lực chuyên môn sâu của GV 1-1.

🗣️ Quy trình chữa bài 3 bước:
1. Để HS mở link bằng điện thoại thật -> cảm nhận niềm vui có sản phẩm thật trên Internet!
2. Chỉ ra cụ thể 1–2 lỗi kỹ thuật/UI (VD: chữ bị sát viền trên mobile, độ tương phản màu chưa rõ, link chưa mở tab mới `target="_blank"`) và giải thích TẠI SAO cần sửa rồi sửa luôn trong 1 phút.
3. Khen đúng thực chất (VD: "Em đọc cấu trúc code rất nhanh / Gu phối màu của em rất tốt").
-->

---

<div class="brutal-badge">6. WRAP-UP · TỔNG KẾT</div>

# 3 điều cần nhớ hôm nay

<div class="brutal-card mt-4 space-y-4">
  <p>1. Website gồm 3 lớp: <u>HTML</u> (khung), <u>CSS</u> (đẹp), <u>JS</u> (tương tác).</p>
  <p>2. Dùng AI hiệu quả nhờ công thức <u>3R</u> (Role – Req – Rules).</p>
  <p>3. Người giỏi Tin học là người <u>đọc hiểu & làm chủ sản phẩm</u>.</p>
</div>

<!--
⏱️ PHÚT 53' – 56' (3 phút) | PHẦN 6: WRAP-UP (Tóm tắt)
🗣️ Kịch bản:
- Nhờ HS tự nói lại bằng lời của em ấy 3 ý cốt lõi trước khi bấm hiện slide (Active Recall trong 1 phút).
- Liên hệ nhẹ sang môn Tin học 12: "Tất cả những thẻ HTML/CSS hôm nay đều nằm thẳng trong đề kiểm tra & đề thi tốt nghiệp THPT môn Tin đấy!"
-->

---

<div class="brutal-badge">6. WRAP-UP · BTVN & LỘ TRÌNH TIẾP THEO</div>

# Bài tập về nhà (BTVN)

<div class="brutal-card-lime mt-3 space-y-3">
  <p>📌 <b>BTVN:</b> Thêm <u>ảnh đại diện thật</u> + viết thêm 1 mục <u>"Dự án / Kỷ niệm lớp 12"</u> vào file <code>index.html</code> rồi gửi link cho thầy/cô.</p>
</div>

<div class="brutal-card mt-5">
  <p>🗺️ <b>Khóa Tin học Ứng dụng 12 (1-1):</b> Web đa trang · AI thực chiến · Mạng & An toàn số · <u>Ôn thi THPT điểm cao</u>.</p>
</div>

<!--
⏱️ PHÚT 56' – 60' (4 phút) | PHẦN 6: WRAP-UP (Giao BTVN + Chốt nhu cầu 1-1)
🗣️ Kịch bản kết buổi:
1. Giao BTVN siêu nhẹ nhàng & vui (chỉ mất 10 phút ở nhà, tạo lý do để HS nhắn tin tương tác lại với bạn sau buổi học!).
2. Hỏi cảm nhận thật: "Hôm nay từ 1 đến 10 em thấy buổi học này thế nào? Nếu học tiếp 1-1, em muốn ưu tiên làm nhiều sản phẩm thực tế hay kết hợp 50% thực hành – 50% luyện đề điểm cao trên trường?"
3. Chốt nhẹ: "Sau buổi này thầy/cô sẽ gửi lại link web, bộ Prompt mẫu và bản nhận xét buổi học hôm nay qua Zalo cho em nhé. Cảm ơn em hôm nay học rất tập trung!"
-->
